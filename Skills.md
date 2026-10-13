# Skills

Every skill hean-harness ships, grouped by purpose.

## Setup

### doctor
| Field | Detail |
|---|---|
| What it is | Reads the installation state and reports what's missing, changed, or out of date, without changing anything. |
| Problem it solves | After install, files can drift — edited by hand, removed, or left behind by an older plugin version — with no single place to check that. |
| When it's used | Explicit user request (`/hean-harness:doctor`), typically right after setup or when something seems wrong. |
| How it's enforced | Model-invoked via its frontmatter description; read-only (`allowed-tools: Bash, Read`), changes nothing. In an SFDX repository it also shows the saved Apex and LWC naming answer, or that it will be asked at the next implementation or setup. |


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
| When it's used | Both — explicit request (`/hean-harness:org-roles [status \| review \| set <alias> ... \| remove <alias>]`) to set up or check roles, and read automatically by other skills/hooks (`org-write-gate.mjs`, `jenkins-pre-post-deploy`, the plan-mode research rule) before any org write. |
| How it's enforced | Model-invoked by description for the interactive flow; the saved data is enforced elsewhere by `org-write-gate.mjs`, which refuses any org write until roles are saved. |

- **Missing values:** `org-roles.mjs status` ends with one line per missing value: `!! ASK — ROLE NOT SAVED: <alias> (<username>)` for a logged-in org with no saved role, and `!! ASK — BRANCH NOT SAVED: <alias> (<username>), a pipeline org` for a pipeline org saved without a branch.
- **Default run:** asks about every `!! ASK` value in one run, and reports and stops when there is none. Each question offers a proposal first, marked "(Recommended)", and says where it came from: the alias, the CI and deploy configuration found through the discovery steps in the `org-roles.md` rule, or a skill such as `release-pr`. Questions go four to a question window, and a value the user already stated is not asked again.
- **`review`:** asks about every org. An org with every value saved gets one question, "<alias> — keep <role> · branch <branch> · deploy <yes\|no>?", with `Keep (saved)` first, then `Change role`, `Change branch` (pipeline orgs only) and `Change deploy permission`. A change option asks only that value, with the saved value listed first. `Keep (saved)` saves nothing.
- **Not logged in:** a pipeline org saved without a branch gets an `!! ASK` line even when it is not logged in on this machine, but saving its branch needs that org logged in.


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

**Status line.** Setup sets the `statusLine` setting in `~/.claude/settings.json` to a short launcher written inline in the setting, with `refreshInterval: 5`. On every run, the launcher finds the plugin's current version folder through Claude Code's `installed_plugins.json` and runs `assets/statusline/statusline-command.mjs` from there, so a plugin update reaches the status line without running setup again. When setup finds an older copied script at `~/.claude/hean-harness/statusline-command.mjs`, it removes it.

- **Line 1:** 📁 the path from `~`; 🌿 the branch, with the worktree folder name in brackets in a linked worktree; ☁️ the CLI default org (from `SF_TARGET_ORG`, then the project config, then the machine-wide config); 📊 context used; `↑ ↓` the current turn's tokens; 🏷️ the session name.
- **Line 2:** 💾 the saved commit preference (`commits: per task`, `none` or `not set`), then the project's saved orgs, each as `<icon> <label>:<alias>[<branch>]`, with `label:alias[branch]` in purple.
  - **Order:** development, then pipeline orgs ordered by branch (`work-*`, `integration`, `release*`, any other), then production, joined by `→`. Research orgs follow after a `│`, joined by `·`.
  - **Icons and labels:** development 🛠️ `dev`; pipeline 🧱 `build` for `work-*`, 🧪 `qa` for `integration`, 🎭 `uat` for `release*`, 🚚 the branch name for any other branch, or `pipeline` when no branch is saved; production 🏦 `prod`; research 🔭 `research`.
  - **Alias:** the org's alias; the username when it is logged in without an alias; `-` when it is not logged in.
  - **Branch in brackets:** the development org shows the session's branch while it starts with `work-`, and no brackets otherwise. The `work-*` pipeline org shows the session's branch while it starts with `work-`, and otherwise its saved branch. Every other org shows its saved branch, and no brackets when none is saved.
  - **Example:** `💾 commits: none │ 🛠️ dev:mydev[work-ABC-123] → 🧱 build:mybuild[work-ABC-123] → 🧪 qa:myqa[integration] → 🎭 uat:myuat[release] → 🏦 prod:-[master] │ 🔭 research:myresearch`
  - **No orgs:** with no saved roles it shows `🔌 no org roles saved · /hean-harness:org-roles`, and with none logged in `🔌 no org connected`. The orgs appear only in an SFDX project or a repository with saved roles.
- **Line 3:** 🧠 model · ⚡ effort, then 🚕 `<new> new + <cached> cached` tokens for the session and `≈$` cost, Claude Code's list-price estimate (`cost.total_cost_usd`). The token figures come from the `statusline-meter.mjs` mod (see [[Hooks]]).
- **Errors:** when the plugin folder cannot be found, the line reads `⚠ hean-harness status line: plugin not found — run /hean-harness:setup`. When the script fails, it reads `⚠ hean-harness status line: the status line script failed — run /hean-harness:doctor`.

**Per-story manifest check for terminal commits.** The `manifest-commit-check.mjs` hook (see [[Hooks]]) checks the per-story manifest on commits made in Claude Code. Setup adds the same check for commits typed in a terminal.

- **The `pre-commit` hook:** `.githooks/pre-commit` is installed only in a repository that has `sfdx-project.json` and whose `.githooks/` folder git does not track. The hook is installed whatever the `commit-format` choice. A repository that tracks its own `.githooks/` gets no `pre-commit` hook, so only its commits made in Claude Code are checked. The hook runs a copy of the check that setup's `Manifest check` step refreshes in `~/.claude/hean-harness/hooks/` on every run, because the plugin's own folder moves when the plugin updates. The hook skips commits Claude Code runs itself, since `manifest-commit-check.mjs` has already checked them. It refuses only a stale manifest and lets the commit through on any error.

**Naming answer.** Setup saves each repository's Apex and LWC naming answer under `naming` in the main checkout's `.claude/hean-harness.json`, which every worktree shares. The `naming-check.mjs` hook refuses new names that do not match it (see [[Hooks]]), and the `apex-naming-conventions.md` and `lwc-naming-conventions.md` rules read it instead of running a shell scan.

- **The question:** when a type has no answer, the `Naming` step prints `!! ASK — NAMING NOT CHOSEN` with a suggestion, and setup asks one question per unanswered type: the suggestion, "No prefix or suffix", or a typed answer. A saved answer is reused and never asked again.
- **Flags:** `--naming-apex <spec>` and `--naming-lwc <spec>`, where `<spec>` is `use=no` or `use=yes,prefix=X,suffix=Y`, leaving out an empty token.
- **The suggestion:** `scripts/naming.mjs suggest` scans the existing class and component names in Node, so it gives the same result under zsh and bash. It suggests a prefix or suffix only when at least 60% of the names, and at least 3, share it.
- **`scripts/naming.mjs`:** `status` (exit 0 when both types are answered, 2 when not, 1 outside an SFDX project), `suggest`, `set apex|lwc --use yes|no [--prefix X] [--suffix Y]`, and `expect apex|lwc <name>` (exit 0 match, 3 mismatch). `set` refuses an answer that breaks the plugin's validation, for example a suffix ending in `Test`, or an Apex prefix and suffix longer than 20 characters together, which keeps class names under the 40-character limit.

**Git hooks on a setup rerun.** Setup recognises its `commit-msg` and `pre-commit` hooks by the hash it recorded when it installed them.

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

**What uninstall deletes in the repository's `.claude` folder.** Uninstall removes only the plugin's own files there.

- **Deleted:** the rules and memories setup copied, `.claude/hean-harness.json`, `.claude/inputs/apex-classes.txt` (only that file; `.claude/inputs/` goes only when left empty, and a symlinked `.claude/inputs` is never followed), skill output under `.claude/skills/*/output/` (such as rendered pull request bodies and reports), and folders left empty. The `.githooks/commit-msg` and `.githooks/pre-commit` hooks setup installed are deleted too: a hook setup replaced is restored, and one edited since setup is copied to `~/.claude/hean-harness/backups/` first. Outside the repository, uninstall deletes the manifest check copy in `~/.claude/hean-harness/hooks/` and the status line's token meter files in `~/.claude/hean-harness/meter/`.
- **Removal through `/plugin`:** removing hean-harness through `/plugin` instead of `/hean-harness:uninstall` leaves the manifest check copy in place, so `.githooks/pre-commit` keeps checking terminal commits until `/hean-harness:uninstall` runs or `~/.claude/hean-harness/hooks/` is deleted.
- **Kept:** the user's own rules and memories, new agent memory files, `settings.local.json`, `.claude/worktrees/`, `.claude/manifest/`, and any file git tracks. Uninstall never enters `.claude/manifest/` or `.claude/worktrees/` and never follows symlinks, so untracked files in a worktree survive.
- **Edited files:** setup records a fingerprint of each rule and memory file it copies. A rule or memory edited after setup is copied to `~/.claude/hean-harness/backups/` before it is deleted or restored, in the home folder and the repository alike.
- **Setup run from a worktree:** setup also records the main checkout's `.claude` folder, so uninstall removes the main checkout's `.claude/hean-harness.json`, where the saved answers live, and its report says which folder entry is the main checkout.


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
| What it is | Assembles and opens a GitHub PR — resolves the base branch and every Linear story on it, writes "what was done"/Sonar/Framework bullets, detects runbook deployment steps, optionally captures screenshots, then calls `gh pr create`. It reads the repository's `deploy.yml` first and derives an automatic row only for a step `deploy.yml` lists; for each changed file whose stage step is missing, it prints a `!!` line in its reply, never in the PR body. |
| Problem it solves | Composing a consistent, complete PR body by hand for a multi-story branch is tedious and error-prone, and inconsistent bodies make review harder. |
| When it's used | Explicit user request — any PR-open request on any base branch, except the three PRs `release-pr`, `uat-hotfix`, and `version-bump` open as their own step. |
| How it's enforced | Model-invoked by description; waits for an explicit "yes" on the rendered body before submitting anything to GitHub. |


### deprecate-flow
| Field | Detail |
|---|---|
| What it is | Generates the flow-specific delta for a Jenkins pre/post-deploy destructive-changes manifest — deactivates a flow, clears its errored interviews, removes its source, and lists every version down to 1. |
| Problem it solves | Deleting a Flow isn't like deleting other metadata: its bare API name deletes nothing, and every version must be listed individually after deactivation, so a generic destructive-change process silently fails on flows. |
| When it's used | Explicit user request, when a flow needs to be fully retired (or rebuilt) via the Jenkins destructive-deploy path. |
| How it's enforced | Model-invoked by description; has a hard confirmation gate before writing any file, since version deletion cannot be rolled back. It first checks that the repository's `deploy.yml` lists every step the intent needs: for a deprecation, `pre.metadata`, the `pre` commands-file step and `post.metadata-destruct`; for a rebuild, `pre.metadata`, the `pre` commands-file step and `pre.metadata-destruct`. When a step is missing, it stops before the gate, writes nothing, and names each missing key. It never switches to the other stage on its own, because the stage decides when the deletion runs relative to the main deploy. A repository with no `deploy.yml` is reported at the gate. |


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


### flow-version-cleanup
| Field | Detail |
|---|---|
| What it is | Finds every flow in one org that is at the platform's 50-version limit and deletes its oldest non-Active versions through Tooling API requests from the Salesforce CLI. |
| Problem it solves | At 50 versions, saving or deploying the flow fails. Deleting versions by hand in Setup is slow, and Apex can reach the Tooling API only through an HTTP callout, which needs a Remote Site Setting or Named Credential deployed to the org. The CLI calls the Tooling API directly and needs nothing deployed. |
| When it's used | Explicit user request (`/hean-harness:flow-version-cleanup [org alias or username] [--count <N, default 5>]`). |
| How it's enforced | Model-invoked by description. One confirmation before anything is deleted, and the deletion runs through `scripts/flow-version-cleanup.mjs`, which refuses to delete in an org that is not a saved deploy target. |

- **Selection:** the skill finds the flows itself and never asks which ones. For each flow at the limit, it deletes the N lowest-numbered non-Active versions (Obsolete, Draft, InvalidDraft); N defaults to 5. The Active version is never deleted. A flow at the limit with no Active version is skipped and listed. Before sending, it rereads the org and does not send a version that is already gone, has become Active, or is no longer among the oldest N.
- **Method:** only Salesforce CLI Tooling API requests: `sf data query --use-tooling-api` to read the versions, then `sf api request rest` POSTs to `/tooling/composite/batch` with 25 deletes per request, one request at a time, because two requests on the same flow at once fail with `UNABLE_TO_LOCK_ROW`. It never uses Apex, a metadata deploy, a Remote Site Setting or a Named Credential, and never deletes `FlowInterview` records to unlock a version.
- **Org roles:** the read-only plan step never asks about the org's role. When the org is not a saved deploy target, the one confirmation offers to allow writes for this run only. The skill then opens the org once and resets the saved role at the end of the run, whatever the outcome, including a failure, an interruption or a timeout. If the reset fails, it prints the command to run. The `apply` step refuses on its own when the org is not a deploy target, because `org-write-gate.mjs` never sees the `sf` calls the script makes.
- **Report:** version counts per flow before and after, and each failure grouped by error code. `DEPENDENCY_EXISTS` means a paused or failed flow interview, or a survey's branding set or Survey Version, still uses the version. `UNABLE_TO_LOCK_ROW` is retried once. Exit codes: 0 all deleted, 3 some failed, 1 could not run.
- **Temporary files:** the plan file and the request bodies live in the OS temp folder, never in the project, and are removed at the end.
- **Plan shown in the reply:** before the confirmation question, the skill writes the full table of flows at the limit in its reply, one row per flow, because command output is not shown to the user. The question then refers to "the N flows listed above". When nothing is to be deleted, any skipped flows are listed in the reply too.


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
| How it's enforced | Model-invoked by description; requires an explicit "yes" at a consolidated checkpoint before anything reaches GitHub. It checks the body file for an attribution line (`Co-Authored-By`, "Generated with Claude", a session URL) after writing it and again just before submitting, which also catches a line added by a hand edit, and strips any hit. When it updates an existing PR that has no assignee, it adds `--add-assignee @me`; existing assignees are kept, and it still never changes the title, base or head. |


### start-implementation
| Field | Detail |
|---|---|
| What it is | Runs the saved machine-wide dev-mode/commit preference before the first change of an implementation, asking the two implementation questions only when nothing is saved yet. |
| Problem it solves | Without an automatic check, the user would be asked how they want to work on every single implementation. |
| When it's used | Explicit user request, once per implementation run, before the first change. |
| How it's enforced | Model-invoked by description; never writes the preference file itself. Its step 3 checks the repository's Apex and LWC naming answer in an SFDX project (`naming.mjs status`) before the execution method starts. When a type has no answer, it asks once per unanswered type, offering the answer the existing names suggest, "No prefix or suffix", or a typed answer, and saves it with `naming.mjs set`. It never asks when an answer is saved. |


### update-pr
| Field | Detail |
|---|---|
| What it is | Regenerates an existing open PR's body — re-derives bullets and automatic deployment steps while preserving manual steps and existing screenshots unless asked to redo them — then submits via `gh pr edit`. It reads the repository's `deploy.yml` first and derives an automatic row only for a step `deploy.yml` lists; for each changed file whose stage step is missing, it prints a `!!` line in its reply, never in the PR body. |
| Problem it solves | A PR body goes stale as commits land, but a full re-render from scratch would discard manually-recorded deployment steps and screenshots only a human could supply. |
| When it's used | Explicit user request — any request to refresh an open PR's body, except the three PRs `release-pr`, `uat-hotfix`, and `version-bump` manage themselves. |
| How it's enforced | Model-invoked by description; waits for an explicit "yes" before submitting. |

**Screenshot folder.** `create-pr` and `update-pr` save screenshots under the repository's main checkout, even when the session works in a linked worktree: `SHOTS_ROOT=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")`. The skills use that folder for the save, the body line, the "saved at" message and the cleanup, so a path reads `<main checkout>/.claude/skills/create-pr/output/screenshots/<WORK-ID>/<file>` (`update-pr` uses its own `update-pr/output/` folder) instead of a path through `.claude/worktrees/<name>/`. Outside a worktree the two folders are the same. The screenshot question, capture, caption and drag-in note are unchanged.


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

**PR bodies.** All three hotfix PRs build their body from `create-pr`'s own files, rules and checks. Phases, branches, gates, commit messages and the review file are unchanged.

- **PRs:** PR 1 is `work-{ID}-HF` → `hotfix-{ID}`; PR 2 is `hotfix-{ID}` → `release`; PR 3 is `work-{ID}-BM` → `integration`. All three carry the same story bullets and deployment steps. PR 3 adds the bullet "The QA swimlane builds from `integration` again".
- **Story and template:** the Linear story lookup as `create-pr` does it, including its manual fallback, filling `create-pr`'s `templates/pr-body.md`. The title is `@{ID}: <Summary>`, 77 characters or fewer.
- **Bullets:** `create-pr`'s `bullets.md`, with commits sorted into the main, Sonar and Framework sections.
- **Deployment steps:** the table per `runbook-deployment-steps.md` and the repository's `deploy.yml`. The manual-steps question is asked once, at PR 1, and its answers are reused for PRs 2 and 3.
- **Screenshots:** `create-pr`'s question and capture flow, asked once per PR, with files saved in `$SHOTS_ROOT/.claude/skills/uat-hotfix/output/screenshots/{ID}/`. The offer to delete them after the PR is created applies to that folder.
- **Body check:** `create-pr`'s template-marker and attribution checks run on the body file before `gh pr create`.


### version-bump
| Field | Detail |
|---|---|
| What it is | Post-UAT housekeeping on `integration` — raises the `package.json` version by one, deletes every spent runbook item outside a fixed keep-list (and whatever the user holds back), then opens the version PR. |
| Problem it solves | Runbook items are one-time deploy instructions that become misleading clutter once shipped; without discipline they accumulate indefinitely. |
| When it's used | Explicit user request, after a UAT deployment PR has merged (never for a hotfix, which uses a different back-merge path). |
| How it's enforced | Model-invoked by description; requires one explicit confirmation naming the full delete-list before anything is deleted. It checks the PR body for an attribution line (`Co-Authored-By`, "Generated with Claude", a session URL) after writing it and after each revision, and strips any hit. It opens the PR with `--assignee @me`, assigned to the GitHub account that opens it. |
