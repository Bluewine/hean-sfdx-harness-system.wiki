# Skills

Every skill hean-harness ships, grouped by purpose. Two directories that look like skills are excluded — see the footnote.

## Setup

### doctor
| Field | Detail |
|---|---|
| What it is | Reads the installation state and reports what's missing, changed, or out of date, without changing anything. |
| Problem it solves | After install, files can drift — edited by hand, removed, or left behind by an older plugin version — with no single place to check that. |
| When it's used | Explicit user request (`/hean-harness:doctor`), typically right after setup or when something seems wrong. |
| How it's enforced | Model-invoked via its frontmatter description; read-only (`allowed-tools: Bash, Read`), changes nothing. |


### implementation-defaults
| Field | Detail |
|---|---|
| What it is | Shows, clears, or sets the machine-wide implementation preference (dev mode: subagent-driven or main-session; commits: on or off) directly from a typed argument. The preference lives in `~/.claude/hean-harness/implementation.json` and applies in every repository; asking in chat (for example "switch to commit per task") and clicking the answer changes it too. |
| Problem it solves | Without a way to change the saved preference directly, changing your mind would mean clearing it and re-triggering the two-question prompt. |
| When it's used | Explicit user request, typed as `/hean-harness:implementation-defaults show\|clear\|commits on\|off\|mode subagent\|main`. |
| How it's enforced | Explicit-call-only — `disable-model-invocation: true` in frontmatter, so it never fires from a description match. |


### org-roles
| Field | Detail |
|---|---|
| What it is | Shows each logged-in Salesforce org with its saved role (development/pipeline/research/production) and the CLI default, and saves the user-confirmed role and deploy permission. The roles are saved in the main checkout's `.claude/hean-harness.json`, which every linked worktree of the repository reads and writes, the same way Claude Code keeps `settings.local.json` in the main checkout. |
| Problem it solves | Without a saved, per-org record of which org is safe to deploy to, the org write gate has nothing to check a write against. |
| When it's used | Both — explicit request (`/hean-harness:org-roles`) to set up or check roles, and read automatically by other skills/hooks (`org-write-gate.mjs`, `jenkins-pre-post-deploy`, the plan-mode research rule) before any org write. |
| How it's enforced | Model-invoked by description for the interactive flow; the saved data is enforced elsewhere by `org-write-gate.mjs`, which refuses any org write until roles are saved. |


### setup
| Field | Detail |
|---|---|
| What it is | Installs the whole hean-harness environment into a repository — rules, memories, agents, status line, shell alias, task-tools setting, Opus advisor, auto-update — and records every change for uninstall. |
| Problem it solves | Rule files, memories, and the status line can't be carried by a plugin natively and have no other way to reach a project; without an installer each needs manual copying. |
| When it's used | Explicit user request, once per machine/repository (`/hean-harness:setup`), and again after an update to refresh installed copies. A rerun reverts the previous install first, so a rule or memory edited since the last setup is copied to `~/.claude/hean-harness/backups/` before setup replaces it; setup does not print which files it backed up. Run inside a linked git worktree, setup installs the project rules into the worktree's `.claude/rules/`; where those files are links to the main checkout's, it writes through them and updates the main checkout's rules too, and Claude says so before running it there. |
| How it's enforced | Model-invoked by description; always shows a dry run and asks before changing anything. |

**Advisor step.** Setup turns on Claude Code's advisor with Opus by writing two keys to `~/.claude/settings.json`; the change takes effect from the next session.

- `env.CLAUDE_CODE_ENABLE_EXPERIMENTAL_ADVISOR_TOOL = "1"` only skips Anthropic's server-side on/off switch for the advisor. It does not choose a model, and it is not in Anthropic's published documentation, so a later Claude Code version can rename or drop it.
- `advisorModel = "opus"` chooses the advisor model.
- The advisor works only on the Anthropic API.
- Claude Code refuses an advisor less capable than the main model, so a user whose main model is Fable runs without one.
- `/advisor off` turns the advisor off in a session.
- Uninstall removes both keys and restores any value the user had before setup replaced it.

**Per-story manifest check for terminal commits (since 0.1.42).** The `manifest-commit-check.mjs` hook (see [[Hooks]]) checks the per-story manifest on commits made in Claude Code. Setup adds the same check for commits typed in a terminal.

- **The `pre-commit` hook:** `.githooks/pre-commit` is installed only in a repository that has `sfdx-project.json` and whose `.githooks/` folder git does not track. The hook is installed whatever the `commit-format` choice. A repository that tracks its own `.githooks/` gets no `pre-commit` hook, so only its commits made in Claude Code are checked. The hook runs a copy of the check that setup's `Manifest check` step refreshes in `~/.claude/hean-harness/hooks/` on every run, because the plugin's own folder moves when the plugin updates. The hook skips commits Claude Code runs itself, since `manifest-commit-check.mjs` has already checked them. It refuses only a stale manifest and lets the commit through on any error.

**Git hooks setup installed earlier (since 0.1.42).** Setup recognises its `commit-msg` and `pre-commit` hooks by the hash it recorded when it installed them.

- **Unedited copy from an older plugin:** updated on the next setup run, without asking.
- **Copy edited since install, or installed before setup recorded hashes:** kept, with a `!! KEPT` line. `--replace-githook` replaces it and keeps a backup.
- **`core.hooksPath`:** left unset, with a `!!` line, while `.git/hooks/` holds active hooks (any file except git's `*.sample` examples), so those hooks keep running. The checks in `.githooks/` stay off for terminal commits until those hooks are moved or `core.hooksPath` is set by hand.
- **`commit-format off`:** removes only the `commit-msg` hook. `core.hooksPath` stays `.githooks` while the plugin's `pre-commit` hook is installed there.


### uninstall
| Field | Detail |
|---|---|
| What it is | Reverses every change setup made — shell alias, copied rules/memories, settings.json keys (restoring any earlier value), the plugin's own files in the repo's `.claude` folder, `.mcp.json` — then uninstalls the plugin itself. |
| Problem it solves | An installer with no matching uninstaller leaves permanent, hard-to-trace changes on a machine someone wants fully clean. |
| When it's used | Explicit user request only (`/hean-harness:uninstall`). |
| How it's enforced | Model-invoked by description; always shows what would be reversed and asks first. |

**What uninstall deletes in the repository's `.claude` folder.** Uninstall removes only the plugin's own files there; it no longer empties the folder.

- **Deleted:** the rules and memories setup copied, `.claude/hean-harness.json`, `.claude/inputs/apex-classes.txt` (only that file; `.claude/inputs/` goes only when left empty, and a symlinked `.claude/inputs` is never followed), skill output under `.claude/skills/*/output/` (such as rendered pull request bodies and reports), and folders left empty. The `.githooks/commit-msg` and `.githooks/pre-commit` hooks setup installed are deleted too: a hook setup replaced is restored, and one edited since setup is copied to `~/.claude/hean-harness/backups/` first. Outside the repository, uninstall deletes the manifest check copy in `~/.claude/hean-harness/hooks/`.
- **Removal through `/plugin`:** removing hean-harness through `/plugin` instead of `/hean-harness:uninstall` leaves the manifest check copy in place, so `.githooks/pre-commit` keeps checking terminal commits until `/hean-harness:uninstall` runs or `~/.claude/hean-harness/hooks/` is deleted.
- **Kept:** the user's own rules and memories, new agent memory files, `settings.local.json`, `.claude/worktrees/`, `.claude/manifest/`, and any file git tracks. Uninstall never enters `.claude/manifest/` or `.claude/worktrees/` and never follows symlinks, so untracked files in a worktree survive.
- **Edited files:** setup records a fingerprint of each rule and memory file it copies. A rule or memory edited after setup is copied to `~/.claude/hean-harness/backups/` before it is deleted or restored, in the home folder and the repository alike.
- **Setup run from a worktree:** setup also records the main checkout's `.claude` folder, so uninstall removes the main checkout's `.claude/hean-harness.json`, where the saved answers live, and its report says which folder entry is the main checkout.
- **Installs made before 0.1.31:** those have no recorded fingerprint, so uninstall compares each file with the plugin's own copy instead. A file the user never touched but a plugin update changed can therefore get one extra backup.


## Development lifecycle

### commit-format
| Field | Detail |
|---|---|
| What it is | Turns the `@WORK-ID: Summary` commit-subject requirement on or off for the current repository, installing or removing the commit-msg hook accordingly. The answer is saved in the main checkout's `.claude/hean-harness.json`, so every linked worktree of the repository uses the same one. |
| Problem it solves | Some teams want every commit traceable to a work item and some don't, so the requirement itself has to be a per-repository switch rather than a fixed rule. |
| When it's used | Explicit user request (`/hean-harness:commit-format on\|off\|status`); also asked once automatically the first time `setup` runs in a repository. |
| How it's enforced | Model-invoked by description; the format itself, once on, is enforced by `commit-message-gate.mjs` and an installed `commit-msg` git hook — not by this skill. See [[Hooks]]. |


### create-pr
| Field | Detail |
|---|---|
| What it is | Assembles and opens a GitHub PR — resolves the base branch and every Linear story on it, writes "what was done"/Sonar/Framework bullets, detects runbook deployment steps, optionally captures screenshots, then calls `gh pr create`. |
| Problem it solves | Composing a consistent, complete PR body by hand for a multi-story branch is tedious and error-prone, and inconsistent bodies make review harder. |
| When it's used | Explicit user request — any PR-open request on any base branch, except the three PRs `release-pr`, `uat-hotfix`, and `version-bump` open as their own step. |
| How it's enforced | Model-invoked by description; waits for an explicit "yes" on the rendered body before submitting anything to GitHub. |


### deprecate-flow
| Field | Detail |
|---|---|
| What it is | Generates the flow-specific delta for a Jenkins pre/post-deploy destructive-changes manifest — deactivates a flow, clears its errored interviews, removes its source, and lists every version down to 1. |
| Problem it solves | Deleting a Flow isn't like deleting other metadata: its bare API name deletes nothing, and every version must be listed individually after deactivation, so a generic destructive-change process silently fails on flows. |
| When it's used | Explicit user request, when a flow needs to be fully retired (or rebuilt) via the Jenkins destructive-deploy path. |
| How it's enforced | Model-invoked by description; has a hard confirmation gate before writing any file, since version deletion cannot be rolled back. |


### finish-implementation
| Field | Detail |
|---|---|
| What it is | Closes the implementation run recorded for the session, and, for a subagent-driven "no commits" run, undoes its per-task commits so every change sits uncommitted for review. |
| Problem it solves | A subagent-driven "no commits" run still needs each task committed while it runs, so its own review can read the diff — this reconciles that with the user's request for uncommitted output. |
| When it's used | Explicit user request, once per run, after the last task and any final review. |
| How it's enforced | Model-invoked by description; never runs `git reset`, `git commit`, or `git push` itself. |


### flow-description-comment
| Field | Detail |
|---|---|
| What it is | Reads each staged flow's top-level `<description>` change log, adds or sharpens the newest entry only when the staged diff isn't already covered by it, then retries the commit. |
| Problem it solves | A flow's description is the only change history an admin sees in Setup, and it decays fast without a consistent, enforced way to keep it current and readable. |
| When it's used | Fully automated — invoked whenever `git commit` is attempted with a staged flow lacking a verified description entry. |
| How it's enforced | Hook-triggered (`flow-description-gate.mjs` on `PreToolUse`/`Bash`), not model-invoked from a description match. See [[Hooks]]. |


### flow-trigger-order
| Field | Detail |
|---|---|
| What it is | Reports which record-triggered flows share an object and trigger timing, and the order the platform actually runs them in, including ties and async paths. |
| Problem it solves | Trigger order between flows isn't visible anywhere in Setup; without this, resolving it means manually cross-checking every flow's XML. |
| When it's used | Explicit user request (`/hean-harness:flow-trigger-order [ObjectApiName] [--flow FlowApiName]`). |
| How it's enforced | Model-invoked by description; read-only, never modifies a flow. |


### linear-start-issue
| Field | Detail |
|---|---|
| What it is | Parses a Linear issue link or ID, checks for uncommitted changes, and creates a `work-{ISSUE-ID}` branch from the latest `integration`. |
| Problem it solves | Starting work consistently (right branch name, right base, no silently-carried uncommitted changes) is easy to get wrong by hand, and later skills parse the work ID straight out of the branch name. |
| When it's used | Explicit user request, given a Linear link or ID. |
| How it's enforced | Model-invoked by description. |


### release-pr
| Field | Detail |
|---|---|
| What it is | Builds the periodic UAT deployment PR (`integration` → `release`) — dedupes the commit range into one row per Linear story, calls out stories already shipped by a hotfix, and opens or updates the PR. |
| Problem it solves | A release PR's story list must be reconstructed correctly from a commit range every time; building it by hand or copying a prior PR's body reproduces past mistakes. |
| When it's used | Explicit user request, for the fixed `integration`→`release` deployment PR only (never a story PR or the separate `release`→`master` Production Release PR). |
| How it's enforced | Model-invoked by description; requires an explicit "yes" at a consolidated checkpoint before anything reaches GitHub. |


### start-implementation
| Field | Detail |
|---|---|
| What it is | Runs the saved machine-wide dev-mode/commit preference before the first change of an implementation, asking the two implementation questions only when nothing is saved yet. |
| Problem it solves | Without an automatic check, the user would be asked how they want to work on every single implementation. |
| When it's used | Explicit user request, once per implementation run, before the first change. |
| How it's enforced | Model-invoked by description; never writes the preference file itself. |


### update-pr
| Field | Detail |
|---|---|
| What it is | Regenerates an existing open PR's body — re-derives bullets and automatic deployment steps while preserving manual steps and existing screenshots unless asked to redo them — then submits via `gh pr edit`. |
| Problem it solves | A PR body goes stale as commits land, but a full re-render from scratch would discard manually-recorded deployment steps and screenshots only a human could supply. |
| When it's used | Explicit user request — any request to refresh an open PR's body, except the three PRs `release-pr`, `uat-hotfix`, and `version-bump` manage themselves. |
| How it's enforced | Model-invoked by description; waits for an explicit "yes" before submitting. |


## CI/CD

### jenkins-pre-post-deploy
| Field | Detail |
|---|---|
| What it is | Runs the Jenkins pipeline's `pre` and `post` deploy phases against the connected org — skipping the main `deploy` phase — via one confirmed, unattended script invocation. |
| Problem it solves | Testing a pre/post-only change (like a flow deprecation) normally requires pushing a commit and waiting on CI; this runs the same real, irreversible phases locally instead. |
| When it's used | Explicit user request, one confirmation up front, no intervention after. |
| How it's enforced | Model-invoked by description; the org write gate still checks the target org before anything runs. |


### uat-hotfix
| Field | Detail |
|---|---|
| What it is | Detects which of four phases (branch/setup, implementation, UAT promotion, back-merge) an in-flight UAT hotfix is in, from git state alone, then executes only that phase and stops at its human gate. |
| Problem it solves | A hotfix spans days and several approvals; nothing about its phase can be inferred from the branch name alone once `hotfix-{ID}` is mid-flight or deleted, so phase detection must come from durable git evidence every time. |
| When it's used | Explicit user request, given a work item ID, repeatedly across the hotfix's lifetime. |
| How it's enforced | Model-invoked by description; stops at each phase's human gate rather than proceeding on its own judgment. |


### version-bump
| Field | Detail |
|---|---|
| What it is | Post-UAT housekeeping on `integration` — raises the `package.json` version by one, deletes every spent runbook item outside a fixed keep-list (and whatever the user holds back), then opens the version PR. |
| Problem it solves | Runbook items are one-time deploy instructions that become misleading clutter once shipped; without discipline they accumulate indefinitely. |
| When it's used | Explicit user request, after a UAT deployment PR has merged (never for a hotfix, which uses a different back-merge path). |
| How it's enforced | Model-invoked by description; requires one explicit confirmation naming the full delete-list before anything is deleted. |


**Excluded:** `commit-walk-sync` and `sync-to-branch` each ship only a `SKILL.mdx` file, not `SKILL.md`. Claude Code discovers skills by that exact filename, so neither is a real, working skill right now — they are not documented above as functioning skills.
