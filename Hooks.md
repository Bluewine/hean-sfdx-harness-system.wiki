# Hooks

All 13 hooks below, and the mod at the end of the page, are registered in `plugins/hean-harness/hooks/hooks.json`. A hook is never invoked by request — it runs automatically whenever its event and matcher fire, at every session start or end or tool call it matches, regardless of which skill or agent issued it.

## SessionStart

### check-installed.mjs

| Field | Detail |
|---|---|
| What it is | Checks, at the start of a session, whether the hean-harness environment is installed on this machine and whether the shell alias that loads its rules and system prompt is still present in the startup file. It also checks whether the status line is a copied script, which does not update with the plugin. |
| Problem it solves | A session started with a plain `claude` (no alias) silently loses the rules and system prompt with no indication anything is missing — the session just runs in a degraded state. |
| When it's used | Every `SessionStart` event, automatically, in every session. |
| How it's enforced | Read-only and non-blocking — it prints a message naming what's missing (not installed, or alias not found) and the exact command to fix it; for a copied status line it says to run `/hean-harness:setup` again, then always exits 0. It never fails or alters a session on its own. |


## SessionStart and SessionEnd

### worktree-share.mjs

| Field | Detail |
|---|---|
| What it is | Inside a linked git worktree, turns the worktree's git-ignored `.mcp.json`, agent memory files (`.claude/agent-memory/<agent>/*`) and installed rules (`.claude/rules/*.md`) into symlinks to the main checkout's files, so a write in either place changes one file. A file that exists only in the worktree moves to the main checkout; an identical copy becomes a link after a backup. |
| Problem it solves | `git worktree add` checks out committed files only, so a new worktree starts without the ignored files setup and the agents keep in the main checkout, and anything written there stays behind when the worktree is removed. |
| When it's used | Automatically, at every `SessionStart` and `SessionEnd` inside a linked worktree; it covers only worktrees where a Claude Code session starts or ends. At session end it links and moves silently. At session start it also lists every file whose two copies differ, and says so when the worktree has its own `.claude/hean-harness.json`, which the plugin does not read; the main checkout's copy is the one used. |
| How it's enforced | Never blocks and never fails a session. When two copies differ it changes nothing; the session-start message tells Claude to ask, per file, "Merge", "Keep worktree copy" or "Keep main copy", and to apply the answer with `scripts/worktree-share.mjs resolve --file <file> --keep worktree\|main\|merged [--merged-from <file>]`, which saves the replaced copy to `~/.claude/hean-harness/backups/`. It skips files git tracks, files under a symlinked folder, and the user's own symlinks; `.sf/config.json` is not shared. The same script also has `status` (list each shared file and what would happen) and `sync` (link what can be linked, list what differs). |


## PreToolUse — Bash

### git-add-force-guard.mjs

| Field | Detail |
|---|---|
| What it is | Blocks `git add -f` / `git add --force`. |
| Problem it solves | `.gitignore` entries are a deliberate team decision; force-adding a file past them is easy to do by accident (e.g. when a command fails and `-f` looks like the fix) and puts something back that was deliberately excluded. |
| When it's used | Every Bash tool call, automatically — it scans all `&&`/`\|\|`/`;`/`\|`/newline-separated command segments for a `git add` carrying `-f`/`--force` (including bundled short flags). |
| How it's enforced | Hard deny — the tool call is refused outright with no bypass, and the user must be asked before any force-add. |


### flow-description-gate.mjs

| Field | Detail |
|---|---|
| What it is | Blocks a commit of staged Salesforce Flow metadata (`*.flow-meta.xml`) until the Flow's description has been checked for a dated change-log entry covering the staged change. |
| Problem it solves | Flow description change-logs go stale silently — nothing else catches a Flow edit that never got a corresponding dated entry. |
| When it's used | Automatically, on any `git commit` where the target repository has staged Flow files whose diff hash doesn't match the last diff this gate recorded as checked. Also fires if a command stages Flow files and commits in the same call, since the gate can't see files a command stages itself. |
| How it's enforced | Hard deny, pointing at the `flow-description-comment` skill (see [[Skills]]) to add the entry; that skill re-stages the files and records the diff hash via `--mark-verified`, so the retried commit passes. |


### commit-message-gate.mjs

| Field | Detail |
|---|---|
| What it is | Refuses a `git commit -m` subject that doesn't match `@WORK-ID: Capitalised imperative summary` (optionally `-XX` team suffix, optionally a `[Sonar]` tag). |
| Problem it solves | A commit subject with no work-item reference can't be traced back to what asked for the change once the diff is the only record left. |
| When it's used | Automatically, on every `git commit` whose message is given literally on the command line, and only in a repository whose saved commit-format choice is "on" — a repository with no saved choice (including every repository setup never ran in) passes every subject. |
| How it's enforced | Hard deny with the required pattern and examples in the refusal. Paired with the `commit-format` skill (turns the per-repo choice on/off, see [[Skills]]) and the `commit-message-format` rule (documents the same pattern, see [[Domain Conventions]]); `assets/githooks/commit-msg` repeats the identical check for commits typed outside Claude Code. |


### manifest-commit-check.mjs

| Field | Detail |
|---|---|
| What it is | Refuses a `git commit` whose per-story manifest, `.claude/manifest/<WORK-ID>.xml`, does not list what the commit records. It rebuilds the manifest with `branch-manifest --from-index` from what the commit records — the merge-base to the commit, never uncommitted or untracked files — and compares the result with the committed copy. Before the command runs, it builds the index the commit will record in a temporary file: the current index, what an earlier `git add` in the same call stages, `-a`, or, for `git commit <paths>`, HEAD plus the files under those paths. Its logic lives in `scripts/lib/manifest-check.mjs`, which the git `pre-commit` hook shares. |
| Problem it solves | When the per-story manifest is first built and committed at PR time, a user who has already committed and pushed gets an extra commit, push and Jenkins run when the PR is opened, and later rounds of changes leave the manifest stale. Checking every commit keeps the manifest current as the branch grows; the PR skills keep their own manifest step as a second check. |
| When it's used | Automatically, on a `git commit` that changes files under a `packageDirectories` path, on a branch whose name has a work ID, in an SFDX repository where setup ran (`.claude/hean-harness.json` exists). Skipped on hotfix and back-merge branches (`*-HF`, `*-BM`, `hotfix-*`), while a merge, cherry-pick, revert or rebase is in progress, for `--dry-run`, for an `--amend` that adds no changes, and when git ignores the manifest. |
| How it's enforced | Hard deny when the committed manifest differs or is missing. The check writes nothing into the repository: the rebuilt file goes to `~/.claude/hean-harness/manifest-check/<repo-hash>/<WORK-ID>.xml`, and the refusal prints one command that copies the file into place and stages it, plus the components added and dropped. When the manifest has nothing left to list, the command is `git -C '<root>' rm -f .claude/manifest/<WORK-ID>.xml` instead. The command must run as its own Bash call before the commit is retried: a call that chains both is checked before its first command runs, so the check still sees the old manifest. The hook does not fail closed. When it cannot run — `sf` missing, no base branch, the staging not readable from the command's text (a variable, a glob, a pathspec file, picked hunks), or the rebuild passing its own 50-second limit, which ends before Claude Code's 60-second hook timeout — the commit goes through with `!! The per-story manifest was not checked: <reason>.` For commits typed in a terminal, the git `pre-commit` hook that setup installs runs the same check; see the setup entry on [[Skills]]. |


### runbook-stage-gate.mjs

| Field | Detail |
|---|---|
| What it is | Refuses a `git commit` that records a runbook or destructive-changes file in a stage folder whose step the repository's `deploy.yml` does not list. Its path-to-step mapping lives in `scripts/lib/deploy-steps.mjs`, which `runbook-compile-check.mjs` shares, and it reads what the commit records the same way `manifest-commit-check.mjs` does. |
| Problem it solves | Each repository's `deploy.yml` lists the steps the shared Jenkins library runs in the pre and post stages, and the library runs only those. A file in a stage folder whose step is not listed is never deployed, and nothing reports it; a hand deploy of the same file succeeds. |
| When it's used | Automatically, on every `git commit` in a repository with `deploy.yml` at its root, when the commit adds or changes: a file under `runbooks/<stage>-deploy/metaData/` other than `.keep`, which needs `<stage>.metadata[].sourceFolder`; a `runbooks/<stage>-deploy/apex/*.apex` script, which needs `<stage>.runAnonymousScriptFromDir`; a new command line in `runbooks/<stage>-deploy/sf/commands.txt` (blank lines, `#` comments and the `version` placeholder don't count) or any other file under `sf/`, which needs `<stage>.runSFCommandFromFile` or `<stage>.runSFDXCommandFromFile`; or a new `<members>` entry in `deletePackage/<stage>/destructiveChanges<Stage>.xml`, which needs `<stage>.metadata-destruct`. A deletion is never refused. Skipped while a merge, cherry-pick, revert or rebase is in progress. Silent in a repository with no `deploy.yml`. |
| How it's enforced | Hard deny. The refusal names each file, the missing `deploy.yml` key, and the other stage when that stage runs the step. It says to move the file to a stage that runs its step, or to ask the user before adding the step to `deploy.yml`, because a new step changes what Jenkins runs for every release. The hook does not fail closed: an unreadable `deploy.yml`, or one with neither `pre:` nor `post:`, lets a commit that records a stage-folder file through with a `!! The runbook stage check did not run: <reason>.` line. Staging the command text cannot name, or an index git cannot build, does the same. It calls no `sf`; its timeout is 30 seconds. The `runbook-deployment-steps.md` project rule states the same requirement for the session, and `create-pr`, `update-pr` and `deprecate-flow` read `deploy.yml` too (see [[Skills]]). |


### org-write-gate.mjs

| Field | Detail |
|---|---|
| What it is | Refuses an `sf`/`sfdx` command, or the project's Jenkins pre/post-deploy script, that writes to a Salesforce org not saved as a place agents may deploy to. |
| Problem it solves | The CLI's default org is a per-machine setting a developer can point elsewhere and forget to change back, and nothing in the command text shows which org it will actually hit — a text-only instruction can't catch that; only a gate reading the resolved target org can. |
| When it's used | Automatically, on any Bash call containing a recognized org-writing command (deploy, source delete, `apex run`, data create/update/delete/upsert, permset assignment, community publish, package install, agent activate/deactivate, sandbox/scratch delete). It also counts as a write `sf api request rest` with `POST`, `PUT`, `PATCH`, `DELETE` or `--file`, and `sf api request graphql` with a mutation, a body it cannot read, or a body given as a variable; a REST `GET` stays allowed. Queries, retrieves, describes, test runs, `deploy validate`, and `--dry-run` are never checked. |
| How it's enforced | Roles come from the main checkout's `.claude/hean-harness.json`, so inside a worktree the gate uses the roles saved in the main checkout. Hard deny when no roles are saved for the project, when the resolved org has no saved role or isn't marked a deploy target, or when the org can't be read from the command text (e.g. a shell variable). Paired with the `org-roles` skill (saves the roles, see [[Skills]]) and the `org-roles` rule (documents discovery, see [[Domain Conventions]]). |


### commit-approval-gate.mjs

| Field | Detail |
|---|---|
| What it is | Refuses a `git commit` the user has not approved, and refuses `git push` and `git reset --hard` while a "no commits" subagent-driven run still has per-task commits to undo. Any other push or reset passes. |
| Problem it solves | A commit made without the user seeing the change first turns "review before it's recorded" into "review what's already recorded" — which in practice gets skipped. |
| When it's used | Automatically, on every `commit`/`push`/`reset` call, checked against session state (the user's latest prompt, the saved machine-wide dev-mode/commit preference, or an open subagent-driven "no commits" run's own per-task review) that `commit-lifecycle-events.mjs` records. |
| How it's enforced | A commit passes when the saved preference is "commit per task", when the user's latest message asks for a commit, or during an open subagent-driven "no commits" run, whose task reviews read the commits; with no saved preference it is refused until the two implementation questions are answered. Otherwise it is a hard deny. It also denies `push` and `reset --hard` while a "no commits" subagent-driven run still has per-task commits waiting to be undone, until `/hean-harness:finish-implementation` undoes them and leaves every change unstaged in the working tree. Paired with the `start-implementation`/`finish-implementation` skills and the `implementation-commits` rule (see [[Skills]] and [[Global Rules]]). |


### git-identity-guard.mjs

| Field | Detail |
|---|---|
| What it is | Refuses a `git config` that sets or removes `user.email` to a value not on the repository's GPG signing key, and refuses a `git push` that would send a commit whose committer email isn't on that key. |
| Problem it solves | GitHub marks a signed commit verified only when the committer email is a UID on the signing key; a repository requiring verified signatures rejects the push outright — by which point the commits already exist and need rewriting. The usual trigger is a `user.email` change in the shared `~/.gitconfig`, which breaks every repository and worktree on the machine at once. |
| When it's used | Automatically, on every `git config`/`git push` call, but only in a repository that actually signs commits with OpenPGP (`commit.gpgsign` true, `user.signingkey` set, `gpg.format` unset or `openpgp`). |
| How it's enforced | Hard deny, listing exactly which commits fail and a concrete repair (amend, `rebase --exec`, or a manual fix when a merge is in range). It never blocks on its own failure to read the key. |


## PreToolUse — Bash and Write

### naming-check.mjs

| Field | Detail |
|---|---|
| What it is | Refuses a new Apex class or Lightning Web Component whose name does not match the repository's saved naming answer, `naming.apex` and `naming.lwc` in the main checkout's `.claude/hean-harness.json`. Each answer says whether a prefix, a suffix, both or neither is used. A suffix ends the production name, and `Test` always comes last: `ABC_AccountService_UK`, `ABC_AccountService_UKTest`. The answer and its validation live in `scripts/lib/naming.mjs`. |
| Problem it solves | A new class or component named against the project's convention is easy to create and costly to rename once other code references it. The `apex-naming-conventions.md` and `lwc-naming-conventions.md` rules read the saved answer, and this hook refuses a name that does not match it. |
| When it's used | Automatically, on every Write and Bash call, including those made by subagents. Checked: a Write of a `.cls` or `.cls-meta.xml` file that does not exist yet under a `classes` folder in a package folder; a Write into a package folder's `lwc/<name>/` folder that does not exist yet; a `mkdir` that creates such an `lwc/<name>` folder; and `sf apex generate class` or `sf lightning generate component --type lwc`, including their `sf template generate` forms and `sfdx force:` aliases. Never refused: existing files, edits, renames, triggers, Aura components, files outside the package folders, folders starting with `_` (such as `__tests__`), files written through Bash (`cat > … <<EOF`, `tee`, redirects), `cp -r`, a type saved as "no prefix or suffix", a type with no saved answer, and an unreadable settings file. |
| How it's enforced | Hard deny. The refusal names the reason and the expected name (a test name adds `Test` at the end). It says that only the user changes the saved answer, by rerunning `/hean-harness:setup` or running `naming.mjs set`. Any error lets the call through. Timeout 10 seconds. Setup asks for the answer when none is saved (`!! ASK — NAMING NOT CHOSEN`), `/hean-harness:start-implementation` asks before the first change, and `/hean-harness:doctor` shows it; see [[Skills]]. |

## PostToolUse (matcher: Write|Edit) and PreToolUse — Bash

### runbook-compile-check.mjs

| Field | Detail |
|---|---|
| What it is | Compiles every runbook Apex script (`runbooks/pre-deploy/apex/*.apex` or `runbooks/post-deploy/apex/*.apex`) at the API version the Jenkins pipeline runs it at, and refuses a commit of a script whose staged content has not compiled. Its logic lives in `scripts/lib/runbook-compile.mjs`. |
| Problem it solves | Jenkins runs each runbook script with jsforce's `tooling.executeAnonymous` at the default API version of the jsforce copy its pipeline libraries load — 42.0 at the time of writing — which is older than the metadata deploy version. A script that passes `sf apex run` locally can fail in Jenkins with "No such column", "Invalid type" or "Variable does not exist", and dynamic SOQL does not avoid it. |
| When it's used | After every Write or Edit of a runbook script: it reads the pipeline's version from the jsforce copy the pipeline runner loads from the repository's own `node_modules`, never assuming one. It then compiles the script compile-only against the saved development deploy target, behind the guard `if (true) { return; } else {}`, so nothing in the script runs. It compiles with `sf apex run --file <guarded copy> --api-version <pipeline version> --target-org <development alias> --json`, with a 45-second timeout and colour output off. The CLI signs in on its own; the check never reads an access token, because `sf org display --json` redacts it. A write to any stage-folder file whose step `deploy.yml` does not list (see `runbook-stage-gate.mjs`) adds a `!!` warning, and a runbook script in a stage that runs no anonymous Apex is not compiled. Before every `git commit` that stages a runbook script, including `git add … && git commit`, `git commit -a` and `git commit <paths>`, it checks that the staged content compiled. `node <plugin>/hooks/runbook-compile-check.mjs --check <file>` runs the same compile by hand for a script written some other way. |
| How it's enforced | After a write it never blocks; it adds context to the session. A failed compile returns context starting with "!!" that names the line and the problem. When the element is newer than the pipeline's version, it says to move the logic into a `force-app` Apex class with a new enough `apiVersion` plus a test class in the coverage target, and to reduce the script to a call of that class. A passing compile returns one line naming the version and the org, and records the file's content as compiled. The stage warning never blocks either; it says a commit of the file is refused until the file moves or the step is added. At commit time it is a hard deny while any staged script's content has no recorded pass (a script in a stage that runs no anonymous Apex needs none, because `runbook-stage-gate.mjs` refuses its commit), including when no development deploy target is saved, and when a command stages scripts interactively and commits in the same call. When the pipeline's version cannot be read (for example before `npm install`), it warns and allows the commit. The `runbook-deployment-steps.md` project rule's "Pipeline API version" subsection states the same requirement for the session. |


## PostToolUse (matcher: AskUserQuestion) and UserPromptSubmit

### commit-lifecycle-events.mjs

| Field | Detail |
|---|---|
| What it is | Records the session state that `commit-approval-gate.mjs` reads to decide whether a commit is approved — a new user message ends the prior turn's approval or grants one when it asks for a commit; an `AskUserQuestion` answer to the two implementation questions updates the saved machine-wide preference and can start an implementation run. |
| Problem it solves | The approval gate needs to know, at commit time, whether the user asked for this specific commit or already set a standing preference — that has to be captured as it happens, in-session, before the gate needs it. |
| When it's used | Automatically, on every user prompt and every `AskUserQuestion` response, in every session. |
| How it's enforced | It never blocks anything itself — it is the write side of the state `commit-approval-gate.mjs` reads and enforces. |


## Mod (`modules` in hooks.json)

### statusline-meter.mjs

| Field | Detail |
|---|---|
| What it is | Claude Code mod that adds up the token usage the API reports for every turn of the session, subagent turns included, and for each request of the current main turn. It writes the totals to `~/.claude/hean-harness/meter/<session-id>.json`, where the status line reads them. It is loaded through `"modules"` in `hooks.json`, not as a hook event, and needs Claude Code 2.1.287 or later. |
| Problem it solves | Only a mod receives each turn's and each request's usage, and the status line command does not. Without the mod, the status line has no session token totals: line 3 shows `🚕 –` and line 1 leaves out `↑ ↓`. |
| When it's used | Automatically, in every session where mods load. It resets the current turn's count when a main turn starts. `/clear` starts a new session, so the meter starts again; `/resume` returns to the session's file and continues its count. |
| How it's enforced | Never blocks anything; it only writes the meter file, and a failed write leaves the status line showing the figures it last read. The status line creates the `meter/` folder and deletes meter files older than 30 days, at most once a day. Uninstall deletes the whole `meter/` folder. |
