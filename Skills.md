# Skills

Every skill hean-harness ships, grouped by purpose. Run a skill by typing its command, or ask for the task in plain words and Claude picks the matching skill.

## Setup

### doctor

Reports what hean-harness installed on this machine and what no longer matches: missing files, files edited since install, and anything the environment still needs. It changes nothing.

Run: `/hean-harness:doctor`

### implementation-defaults

Shows, clears or sets your saved implementation preference: the dev mode (subagent-driven or main session) and whether each task's commit is kept. The preference applies in every repository on the machine, inside implementation runs only; outside a run, Claude commits whenever you ask. You can also just ask in chat, for example "switch to commit per task".

Run: `/hean-harness:implementation-defaults show|clear|commits on|off|mode subagent|main`

### org-roles

Lists each logged-in Salesforce org with its saved role (development, pipeline, research or production) and whether deploys are allowed. The org write gate checks these roles before any deploy, so save them before your first org write. Run it with no argument to answer every missing value, or with `review` to check every org.

Run: `/hean-harness:org-roles [status|review|set <alias> ...|remove <alias>]`

### setup

Installs hean-harness on this machine and in the current repository: rules, memories, agents, the status line, the `claude` shell alias, the task tools, the Opus advisor and auto-update. It shows a dry run and asks before changing anything, and records every change so `uninstall` can reverse it. Run it again after a plugin update to refresh the installed copies.

The Salesforce rules and memories install only when the repository root has `sfdx-project.json`. Elsewhere, setup installs only the general rules and memories and says what it skipped, so a session there spends no tokens on content it will never use. Running setup again in a repository without `sfdx-project.json` removes Salesforce rules and memories an earlier run installed, and keeps your own files.

Run: `/hean-harness:setup`

#### Status line

Setup adds a three-line status line:

- **Line 1:** the folder, starting at the project's root folder name, then the branch, the default org, the context used and the current turn's tokens.
- **Line 2:** your commit preference, the orgs agents may deploy to (🔓), and how many other saved orgs are connected.
- **Line 3:** the session name, model, effort, the session's token count and its estimated cost.

Above the prompt, the `[9] orgs` button opens the full list of saved orgs, one row each. Type `9` into an empty prompt to open or close it.

#### Naming answer

In an SFDX repository, setup asks once for the Apex and LWC naming prefix or suffix, offering one based on the existing names. New classes and components must then match it.

### uninstall

Reverses every change setup made, then removes the plugin itself. It shows what it will reverse and asks first. Your own rules and memories, files git tracks, `.claude/manifest/` and `.claude/worktrees/` are kept, and any installed file you edited is backed up to `~/.claude/hean-harness/backups/` before removal.

Run: `/hean-harness:uninstall`

## Development lifecycle

### branch-compliance

Checks a branch, and its uncommitted changes when it is checked out, against every rule the plugin's commit hooks enforce: the per-story manifest, naming, Apex class headers, the flow checks, runbook stages, inline Apex queries and `SeeAllData`. It lists each rule the branch breaks. Commits made before a hook existed, on a machine without the plugin, or with `--no-verify` are caught here. The `sfdx-project-reviewer` agent runs it.

Run: ask whether the branch is compliant, or to check the branch against the hooks.

### commit-format

Turns the `@WORK-ID: Summary` commit subject requirement on or off for the current repository. Setup asks about it once; this skill changes the answer later.

Run: `/hean-harness:commit-format on|off|status`

### create-pr

Opens a GitHub PR on any base branch. It finds the Linear stories on the branch, writes the change bullets and the deployment steps, can add screenshots, and shows you the body before submitting. Nothing is sent until you type `yes`. Deployment PRs, hotfix PRs and the version PR are opened by `env-release-pr`, `hotfix` and `version-bump` instead.

Run: ask to open a PR.

### deprecate-flow

Retires or rebuilds a Flow through the Jenkins pre and post deploy manifests. Both deactivate the flow and stage an Obsolete copy of it in `runbooks/pre-deploy/metaData/flows/`. A deprecation removes the source from `force-app` and deletes every version after the main deploy. A rebuild deletes every version before the main deploy and keeps the source, so the main deploy recreates the flow.

The version list runs down to 1 from a top above the highest version in the connected org and every org saved with `org-roles`. That top is at least 80, or 120 once any org reaches version 80, and always 25 above the highest. You can name a higher top, never a lower one.

Before the confirmation step, it stops when the copy names a component the release deletes or a field or object the branch adds. Version deletion cannot be undone, so it asks for confirmation before writing anything.

Run: ask to deprecate or rebuild a flow.

### env-release-pr

Opens or updates a deployment PR between the long-lived branches: UAT (`integration` → `release`) or Production (`release` → `master`). The body lists one row per Linear story with its subject, assignee and sprint, plus the runlist link. Stories a hotfix already deployed are named in the closing report.

Each deployment has a Linear release issue. The PR body ends with `Resolves <release ID>`, so Linear links the PR to it. The skill reads the runlist link and, for a new PR, the deployment date from that issue, and asks only for what it cannot find.

If the request does not say UAT or Production, the skill asks. It assigns nobody unless you name people. Nothing is submitted until you type `yes`.

Run: `/hean-harness:env-release-pr [uat|prod] [PR number] [--work-id <release ID>] [--runlist <link>] [--assignee <login>] [--reviewer <login>]`

### finish-implementation

Ends the implementation run in every repository the session started one in. For a run started with "no commits", in either dev mode, it undoes each repository's per-task commits back to that run's first commit, so every change is left uncommitted for your review, and reports per repository.

Run: `/hean-harness:finish-implementation`, after the last task.

### flow-description-comment

Keeps each Flow's description change log current. When you commit a changed Flow, a hook stops the commit, this skill adds a new dated entry naming the work ID on top, and the commit runs again. Entries already committed are never changed; only the newest entry, when this branch added it, may be rewritten. You never run it yourself.

### flow-trigger-order

Shows which record-triggered flows run on the same object and timing, and the order the platform runs them in, including ties and async paths. It changes nothing.

Run: `/hean-harness:flow-trigger-order [ObjectApiName] [--flow FlowApiName]`

### flow-version-cleanup

Finds every flow in an org that has reached the 50-version limit, or that has at least the number of versions you name with `--flows-with`. From each one it deletes the oldest inactive versions: 5 by default, the number you give with `--delete-oldest`, or all but the newest ones you keep with `--keep-recent`. `--keep-recent` works only together with `--flows-with`, so it never applies to every flow. The active version is never deleted. You can give the numbers in plain words, such as "for flows with 30 or more versions keep the latest 15"; when a number could mean either deleting or keeping, the skill asks. Before asking anything, it shows a table of the flows at the limit and the versions it will delete, and shows the table again next to the delete option, so you see the list where you choose. It asks once before deleting.

Run: `/hean-harness:flow-version-cleanup [org alias] [--flows-with <N>] [--delete-oldest <N> | --keep-recent <N>]`

### linear-start-issue

Creates a `work-{ISSUE-ID}` branch from the latest `integration`, given a Linear link or issue ID. It stops first if you have uncommitted changes.

Run: ask to start a Linear issue, with its link or ID.

### merge-pr

Merges an approved PR with a merge commit whose subject starts with the work ID from the PR title, for example `@ABC-123: Merge pull request #684 from org/work-ABC-123`. GitHub has no setting for a custom merge commit message, so this skill builds it. The PR must be open, not a draft, and approved. When the title has no work ID, it asks for one. Running it with a PR URL is the request to merge, so it does not ask for confirmation. After a merge into `integration`, it goes on to update the open UAT release PR with `env-release-pr`.

Run: `/hean-harness:merge-pr <PR URL>`

### start-implementation

Applies your saved implementation preference before the first change, and asks the two implementation questions only when nothing is saved. A run is recorded per repository: starting one in a second repository keeps the first repository's run. In an SFDX repository it also asks for the naming answer when none is saved.

Run: `/hean-harness:start-implementation`

### update-pr

Refreshes an open PR's body after new commits. It rebuilds the bullets and automatic deployment steps, and keeps manual steps and screenshots unless you ask to redo them. Nothing is sent until you type `yes`.

Run: ask to update a PR.

## CI/CD

### hotfix

Drives a hotfix from start to finish across its four phases: branch setup, implementation, UAT promotion and back-merge. Each time you run it, it works out the current phase from git, does only that phase, and stops at the next approval. Running it counts as asking for the commits its steps make. A hotfix may reuse its story's work ID.

Run: `/hean-harness:hotfix [uat|prod] <WORK-ID>`

#### Hotfix type

Every run first shows the `package.json` version on `master`, `release` and `integration`, and decides the type from them:

- **`release` ahead of `master`:** a UAT-only hotfix, with no version bump.
- **`release` equal to `master`:** a UAT + Production hotfix. The version goes up by one on the hotfix branch (from `release`) and on the back-merge (from `integration`).

A `prod` request while `release` is ahead is refused, because `release` holds changes not yet approved and signed off. A `uat` request while the two are equal is refused too.

#### PR titles

Each of the three hotfix PRs gets its own title:

- **Into the hotfix branch:** `@{work ID}: ` plus the Linear title, with any `[Hotfix]` tag removed.
- **Into `release`:** `@{work ID}: [Hotfix] ` plus the Linear title, with the tag moved to the front.
- **Back-merge into `integration`:** `@{work ID}: Backmerge`.

### jenkins-pre-post-deploy

Runs the Jenkins `pre` and `post` deploy phases against the connected org, skipping the main deploy. Use it to test a pre or post only change, such as a flow deprecation, without pushing a commit. Each phase runs only the steps the repository's `deploy.yml` lists, or `runlist.yaml` when there is no `deploy.yml`, and the summary marks the other steps "not in <file>". The plugin ships the runner, so the project needs no script of its own. It asks once, then runs unattended.

Run: ask to run the Jenkins pre and post deploy.

### site-publish

Adds the publish line for an Experience Cloud site to `runbooks/post-deploy/sf/commands.txt`, so the Jenkins post-deploy stage republishes the site and nobody has to publish it by hand. It takes the site name from your request, uses the repository's only site when you name none, and asks when there are several. It never adds a site twice, removes empty lines between commands because Jenkins stops reading at the first one, and never publishes against an org itself.

Run: `/hean-harness:site-publish [site name]`, or ask to add the site publish step.

### version-bump

Housekeeping on `integration` after a UAT deployment PR merges. It raises the `package.json` version by one, deletes spent runbook items except the ones you keep, and opens the version PR. It lists everything it will delete and asks before deleting. Running it counts as asking for the commits its steps make.

Run: ask for the version bump.
