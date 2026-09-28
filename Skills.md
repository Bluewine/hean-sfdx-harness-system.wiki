# Skills

Every skill hean-harness ships, grouped by purpose. Two directories that look like skills are excluded — see the footnote.

## Setup

### doctor
**What it is:** Reads the installation state and reports what's missing, changed, or out of date, without changing anything.
**Problem it solves:** After install, files can drift — edited by hand, removed, or left behind by an older plugin version — with no single place to check that.
**When it's used:** Explicit user request (`/hean-harness:doctor`), typically right after setup or when something seems wrong.
**How it's enforced:** Model-invoked via its frontmatter description; read-only (`allowed-tools: Bash, Read`), changes nothing.

### implementation-defaults
**What it is:** Shows, clears, or sets the machine-wide implementation preference (dev mode: subagent-driven or main-session; commits: on or off) directly from a typed argument.
**Problem it solves:** Without a way to change the saved preference directly, changing your mind would mean clearing it and re-triggering the two-question prompt.
**When it's used:** Explicit user request, typed as `/hean-harness:implementation-defaults show|clear|commits on|off|mode subagent|main`.
**How it's enforced:** Explicit-call-only — `disable-model-invocation: true` in frontmatter, so it never fires from a description match.

### org-roles
**What it is:** Shows each logged-in Salesforce org with its saved role (development/pipeline/research/production) and the CLI default, and saves the user-confirmed role and deploy permission.
**Problem it solves:** Without a saved, per-org record of which org is safe to deploy to, the org write gate has nothing to check a write against.
**When it's used:** Both — explicit request (`/hean-harness:org-roles`) to set up or check roles, and read automatically by other skills/hooks (`org-write-gate.mjs`, `jenkins-pre-post-deploy`, the plan-mode research rule) before any org write.
**How it's enforced:** Model-invoked by description for the interactive flow; the saved data is enforced elsewhere by `org-write-gate.mjs`, which refuses any org write until roles are saved.

### setup
**What it is:** Installs the whole hean-harness environment into a repository — rules, memories, agents, status line, shell alias, task-tools setting, auto-update — and records every change for uninstall.
**Problem it solves:** Rule files, memories, and the status line can't be carried by a plugin natively and have no other way to reach a project; without an installer each needs manual copying.
**When it's used:** Explicit user request, once per machine/repository (`/hean-harness:setup`), and again after an update to refresh installed copies.
**How it's enforced:** Model-invoked by description; always shows a dry run and asks before changing anything.

### uninstall
**What it is:** Reverses every change setup made — shell alias, copied rules/memories, the repo's `.claude` folder, `.mcp.json` — then uninstalls the plugin itself.
**Problem it solves:** An installer with no matching uninstaller leaves permanent, hard-to-trace changes on a machine someone wants fully clean.
**When it's used:** Explicit user request only (`/hean-harness:uninstall`).
**How it's enforced:** Model-invoked by description; always shows what would be reversed and asks first.

## Development lifecycle

### branch-manifest
**What it is:** Generates `.claude/manifest/{work-id}.xml`, a package.xml listing every Salesforce component added or modified on the branch since its merge-base, whether committed, staged, unstaged, or untracked.
**Problem it solves:** A deploy or PR needs an exact component list; hand-building it from memory misses untracked or unstaged files and drifts as the branch grows.
**When it's used:** Both — direct user request, and automatically as a step inside `create-pr` and `update-pr`, which call its script directly rather than re-deriving scope themselves.
**How it's enforced:** Model-invoked by description for direct use; invoked as a direct script call (not a fresh model decision) when another skill uses it as a step.

### commit-format
**What it is:** Turns the `@WORK-ID: Summary` commit-subject requirement on or off for the current repository, installing or removing the commit-msg hook accordingly.
**Problem it solves:** Some teams want every commit traceable to a work item and some don't, so the requirement itself has to be a per-repository switch rather than a fixed rule.
**When it's used:** Explicit user request (`/hean-harness:commit-format on|off|status`); also asked once automatically the first time `setup` runs in a repository.
**How it's enforced:** Model-invoked by description; the format itself, once on, is enforced by `commit-message-gate.mjs` and an installed `commit-msg` git hook — not by this skill. See [[Hooks]].

### create-pr
**What it is:** Assembles and opens a GitHub PR — resolves the base branch and every Linear story on it, writes "what was done"/Sonar/Framework bullets, detects runbook deployment steps, optionally captures screenshots, then calls `gh pr create`.
**Problem it solves:** Composing a consistent, complete PR body by hand for a multi-story branch is tedious and error-prone, and inconsistent bodies make review harder.
**When it's used:** Explicit user request — any PR-open request on any base branch, except the three PRs `release-pr`, `uat-hotfix`, and `version-bump` open as their own step.
**How it's enforced:** Model-invoked by description; waits for an explicit "yes" on the rendered body before submitting anything to GitHub.

### deprecate-flow
**What it is:** Generates the flow-specific delta for a Jenkins pre/post-deploy destructive-changes manifest — deactivates a flow, clears its errored interviews, removes its source, and lists every version down to 1.
**Problem it solves:** Deleting a Flow isn't like deleting other metadata: its bare API name deletes nothing, and every version must be listed individually after deactivation, so a generic destructive-change process silently fails on flows.
**When it's used:** Explicit user request, when a flow needs to be fully retired (or rebuilt) via the Jenkins destructive-deploy path.
**How it's enforced:** Model-invoked by description; has a hard confirmation gate before writing any file, since version deletion cannot be rolled back.

### finish-implementation
**What it is:** Closes the implementation run recorded for the session, and, for a subagent-driven "no commits" run, undoes its per-task commits so every change sits uncommitted for review.
**Problem it solves:** A subagent-driven "no commits" run still needs each task committed while it runs, so its own review can read the diff — this reconciles that with the user's request for uncommitted output.
**When it's used:** Explicit user request, once per run, after the last task and any final review.
**How it's enforced:** Model-invoked by description; never runs `git reset`, `git commit`, or `git push` itself.

### flow-description-comment
**What it is:** Reads each staged flow's top-level `<description>` change log, adds or sharpens the newest entry only when the staged diff isn't already covered by it, then retries the commit.
**Problem it solves:** A flow's description is the only change history an admin sees in Setup, and it decays fast without a consistent, enforced way to keep it current and readable.
**When it's used:** Fully automated — invoked whenever `git commit` is attempted with a staged flow lacking a verified description entry.
**How it's enforced:** Hook-triggered (`flow-description-gate.mjs` on `PreToolUse`/`Bash`), not model-invoked from a description match. See [[Hooks]].

### flow-trigger-order
**What it is:** Reports which record-triggered flows share an object and trigger timing, and the order the platform actually runs them in, including ties and async paths.
**Problem it solves:** Trigger order between flows isn't visible anywhere in Setup; without this, resolving it means manually cross-checking every flow's XML.
**When it's used:** Explicit user request (`/hean-harness:flow-trigger-order [ObjectApiName] [--flow FlowApiName]`).
**How it's enforced:** Model-invoked by description; read-only, never modifies a flow.

### linear-start-issue
**What it is:** Parses a Linear issue link or ID, checks for uncommitted changes, and creates a `work-{ISSUE-ID}` branch from the latest `integration`.
**Problem it solves:** Starting work consistently (right branch name, right base, no silently-carried uncommitted changes) is easy to get wrong by hand, and later skills parse the work ID straight out of the branch name.
**When it's used:** Explicit user request, given a Linear link or ID.
**How it's enforced:** Model-invoked by description.

### memory-review
**What it is:** Reviews every new or changed memory file (main memory and each agent's memory) against a commit-worthiness test, presents a verdict per file, and stages accepted files or rolls back rejected ones — index line included.
**Problem it solves:** Not every captured memory is fit to share — some are personal, environment-tied, or already obvious from a failure's own output — and without review, low-value memories dilute the ones that matter.
**When it's used:** Both — explicit user request, and automatically triggered once new/changed memory files exist.
**How it's enforced:** Model-invoked by description for the manual case; never runs `git commit` itself either way — the user always commits.

### open-work-report
**What it is:** Lists one row per Linear story with commits not yet merged to `integration`, showing subject, assignee, sprint, and whether its commits are fully pushed, partially pushed, or only local.
**Problem it solves:** There is no single view of work that exists only on one machine or is at risk of being lost; only git refs (not Linear) can answer that.
**When it's used:** Explicit user request (`/hean-harness:open-work-report`).
**How it's enforced:** Model-invoked by description; read-only against git and Linear.

### release-pr
**What it is:** Builds the periodic UAT deployment PR (`integration` → `release`) — dedupes the commit range into one row per Linear story, calls out stories already shipped by a hotfix, and opens or updates the PR.
**Problem it solves:** A release PR's story list must be reconstructed correctly from a commit range every time; building it by hand or copying a prior PR's body reproduces past mistakes.
**When it's used:** Explicit user request, for the fixed `integration`→`release` deployment PR only (never a story PR or the separate `release`→`master` Production Release PR).
**How it's enforced:** Model-invoked by description; requires an explicit "yes" at a consolidated checkpoint before anything reaches GitHub.

### start-implementation
**What it is:** Runs the saved machine-wide dev-mode/commit preference before the first change of an implementation, asking the two implementation questions only when nothing is saved yet.
**Problem it solves:** Without an automatic check, the user would be asked how they want to work on every single implementation.
**When it's used:** Explicit user request, once per implementation run, before the first change.
**How it's enforced:** Model-invoked by description; never writes the preference file itself.

### update-pr
**What it is:** Regenerates an existing open PR's body — re-derives bullets and automatic deployment steps while preserving manual steps and existing screenshots unless asked to redo them — then submits via `gh pr edit`.
**Problem it solves:** A PR body goes stale as commits land, but a full re-render from scratch would discard manually-recorded deployment steps and screenshots only a human could supply.
**When it's used:** Explicit user request — any request to refresh an open PR's body, except the three PRs `release-pr`, `uat-hotfix`, and `version-bump` manage themselves.
**How it's enforced:** Model-invoked by description; waits for an explicit "yes" before submitting.

### test-changed
**What it is:** Resolves Apex + LWC test scope transitively from working-tree changes (flows referencing LWCs, Apex call stacks up to 5 levels), then spawns `apex-tester` and/or `lwc-tester` in parallel with that pre-computed scope.
**Problem it solves:** The right test scope is often wider than the changed files themselves; without transitive resolution, a test run can pass while missing an affected component entirely.
**When it's used:** Explicit user request, typically right after development, before opening a PR.
**How it's enforced:** Model-invoked by description; never spawns an agent until scope resolution is complete. See [[Agents]].

## CI/CD

### jenkins-pre-post-deploy
**What it is:** Runs the Jenkins pipeline's `pre` and `post` deploy phases against the connected org — skipping the main `deploy` phase — via one confirmed, unattended script invocation.
**Problem it solves:** Testing a pre/post-only change (like a flow deprecation) normally requires pushing a commit and waiting on CI; this runs the same real, irreversible phases locally instead.
**When it's used:** Explicit user request, one confirmation up front, no intervention after.
**How it's enforced:** Model-invoked by description; the org write gate still checks the target org before anything runs.

### uat-hotfix
**What it is:** Detects which of four phases (branch/setup, implementation, UAT promotion, back-merge) an in-flight UAT hotfix is in, from git state alone, then executes only that phase and stops at its human gate.
**Problem it solves:** A hotfix spans days and several approvals; nothing about its phase can be inferred from the branch name alone once `hotfix-{ID}` is mid-flight or deleted, so phase detection must come from durable git evidence every time.
**When it's used:** Explicit user request, given a work item ID, repeatedly across the hotfix's lifetime.
**How it's enforced:** Model-invoked by description; stops at each phase's human gate rather than proceeding on its own judgment.

### version-bump
**What it is:** Post-UAT housekeeping on `integration` — raises the `package.json` version by one, deletes every spent runbook item outside a fixed keep-list (and whatever the user holds back), then opens the version PR.
**Problem it solves:** Runbook items are one-time deploy instructions that become misleading clutter once shipped; without discipline they accumulate indefinitely.
**When it's used:** Explicit user request, after a UAT deployment PR has merged (never for a hotfix, which uses a different back-merge path).
**How it's enforced:** Model-invoked by description; requires one explicit confirmation naming the full delete-list before anything is deleted.

## Utilities

### hean
**What it is:** A prompt wrapper that appends three fixed answer rules (verify current information, draft only in the final answer, no mannered prose) to the user's message and inlines `superpowers:brainstorming` at load time.
**Problem it solves:** Reasoning-requiring messages should get the same baseline answer discipline every time; relying on the model to remember it per-message is less reliable than injecting it at skill load.
**When it's used:** In place of `superpowers:brainstorming` — for messages needing reasoning before acting (a new feature, a bug investigation, a design question, a multi-part request), never both together.
**How it's enforced:** Model-invoked by its frontmatter `when_to_use` description; falls back to invoking `superpowers:brainstorming` directly if its shell injection fails.

### soql-bindvar-resolver
**What it is:** Given a Salesforce Apex debug log, resolves `bindVar` placeholders in SOQL queries back to concrete values and traces the originating method from the call stack, optionally producing a Markdown or PDF report.
**Problem it solves:** A debug log's `bindVar1`, `bindVar2` tokens are opaque without manually cross-referencing scattered `VARIABLE_ASSIGNMENT` lines; this automates that trace.
**When it's used:** Explicit user request, given a debug log file.
**How it's enforced:** Model-invoked by description.

**Excluded:** `commit-walk-sync` and `sync-to-branch` each ship only a `SKILL.mdx` file, not `SKILL.md`. Claude Code discovers skills by that exact filename, so neither is a real, working skill right now — they are not documented above as functioning skills.
