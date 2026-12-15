# Hooks

Hooks run on their own, at session start and end or before and after Claude's tool calls. You never call one. A hook that refuses a command says why and what to do next. There are 20 hooks, plus one mod that counts tokens and draws the org strip for the status line.

## Session start and end

### check-installed.mjs

At session start, says when hean-harness is not installed, when setup is older than the plugin, when the `claude` alias is missing, or when the status line needs `/hean-harness:setup` again. It only prints a message and never stops the session.

### worktree-share.mjs

Inside a linked git worktree, shares the main checkout's ignored files (`.mcp.json`, agent memories and installed rules) with the worktree, so both use the same copy. When the two copies differ, Claude asks you per file which one to keep.

## Before a command runs

### git-add-force-guard.mjs

Refuses `git add -f` and `git add --force`, so a file `.gitignore` excludes is never added by accident.

### flow-description-gate.mjs

Stops a commit of a changed Flow until its description has a dated change-log entry for the change. The `flow-description-comment` skill writes the entry and the commit runs again.

### commit-message-gate.mjs

When the commit format is on for the repository, refuses a commit subject that does not match `@WORK-ID: Summary`. Turn the format on or off with the `commit-format` skill.

### manifest-commit-check.mjs

In an SFDX repository, refuses a commit on a story branch when `.claude/manifest/<WORK-ID>.xml` does not list what the commit records. The refusal prints one command that updates and stages the manifest. Run that command on its own, then commit again.

### runbook-stage-gate.mjs

Refuses a commit that adds a runbook or destructive-changes file to a pre or post deploy folder whose step the repository's pipeline file does not list. Jenkins would never deploy that file. The pipeline file is `deploy.yml`, or `runlist.yaml` when there is no `deploy.yml`. When the steps live in another file, save its path with the plugin's `pipeline-file.mjs` script, or save `none` when the project has no pipeline file. Move it to a stage that runs its step, or add the step after checking with the team.

### flow-collection-filter-gate.mjs

In an SFDX repository, refuses a commit that records a Flow Collection Filter condition whose left side is not the current item or one of its fields. Such a condition deploys and runs, but Flow Builder shows it as invalid. The refusal names the flow and the element, and says to write the condition as a formula instead.

### flow-feature-toggle-gate.mjs

Refuses a commit that adds a Get Records read of `Feature_Toggle__mdt` or `Child_Feature_Toggle__mdt` to a flow that is not record-triggered before-save. Those flows read toggles with the `FeatureToggleInvocableAction` Apex action. A before-save flow cannot call actions, so it may keep one Get Records per toggle type. The hook refuses only when your development org has the toggle package, and remembers the org's answer for 7 days.

### flow-before-save-update-gate.mjs

Refuses a commit when a record-triggered before-save flow it adds or changes has an Update Records element on the triggering record, even one the flow already had. Set the fields on `$Record` with an Assignment element instead; Salesforce saves them without an Update Records element. Flows the commit does not touch are not checked, and deleting a flow is allowed.

### apex-class-header-gate.mjs

On a branch with a work ID, refuses a commit when a new Apex class under `force-app/` has a class comment that does not end with `@since <date> <WORK-ID>`, or when an edited class has no `@changes <date> <WORK-ID>: <what changed>` line for the story. A class keeps at most 5 `@changes` lines, and the oldest is deleted.

### org-write-gate.mjs

Refuses any Salesforce CLI command, or a Jenkins pre and post deploy runner (the plugin's own or a project's script), that writes to an org not saved as a deploy target. Queries, retrieves, test runs and validate-only deploys are not checked. Save org roles with the `org-roles` skill.

### commit-approval-gate.mjs

During an implementation run started with "no commits", refuses `git push` and `git reset --hard` until `finish-implementation` has run, so the run's per-task commits are not pushed or lost before you review them. It never refuses a commit, and outside a run it refuses nothing.

### apex-inline-query-gate.mjs

In a project that uses the SFCORE repository pattern, refuses a commit that adds an inline query to an Apex class: SOQL or SOSL in square brackets, `Database.query` and similar calls, `Search.query` or `Search.find`. Every query goes through `SFCORE_IRepository` instead. Only lines the branch adds are checked, so a class with older inline queries can still be edited. `SFCORE_*` classes, test classes and runbook files are not checked.

### apex-see-all-data-gate.mjs

Refuses a commit that records an Apex test class using `SeeAllData=true`, unless you approved that class. Claude asks you in a question headed "SeeAllData", and your "Approve" click is saved for that class in `.claude/hean-harness.json`. `SFCORE_*` classes and runbook files are not checked.

### git-identity-guard.mjs

In a repository that signs commits with GPG, refuses a `user.email` change or a push that would leave commits unverified on GitHub, and explains how to fix the commits. For a push that names no branch, it checks the branches git is set to send, not only the current branch.

### naming-check.mjs

Refuses a new Apex class or Lightning Web Component whose name does not match the repository's saved naming answer, and gives the expected name. Existing files and edits are never checked. Only you change the answer, by running setup again.

## After a file is written

### runbook-compile-check.mjs

Compiles each runbook Apex script, without running it, at the older API version Jenkins uses, and tells Claude straight away when it fails. When the script uses an Apex class from the same stage's `metaData/classes/` folder, it first deploys that class to your development org, as Jenkins does, then compiles again. It also refuses a commit of a script whose current content has not compiled.

### lwc-code-analyzer-check.mjs

In an SFDX repository, runs the Salesforce code analyzer on every LWC or Aura JavaScript, HTML or CSS file under `force-app/` that Claude writes, with the same rules as the CI pipeline. Claude fixes each finding at Moderate or higher straight away, without asking. Findings the file already had are fixed too, but only with changes that keep the code's behaviour the same, and Claude lists them for you. Before Claude runs `git commit` or `git push`, the hook refuses while a file in it still has a finding or could not be checked; commits and pushes typed in a terminal are not checked.

## Your answers

### commit-lifecycle-events.mjs

Saves your answers to the implementation questions and starts the implementation run that `commit-approval-gate.mjs` checks. It never blocks anything.

## Mod

### statusline-meter.mjs

Counts the session's tokens, subagents included, and saves the totals for line 3 of the status line. It also draws the org strip above the prompt: type `9` into an empty prompt, or press `[9] orgs`, to see every saved org, and `[9] hide orgs` closes it. It needs Claude Code 2.1.287 or later.

## Commits typed in a terminal

In an SFDX repository whose `.githooks/` folder git does not track, the git `pre-commit` hook that setup installs runs nine checks for commits typed in a terminal or an IDE: the per-story manifest, Collection Filter conditions, feature toggle reads, before-save updates of the triggering record, Apex class headers, inline Apex queries, `SeeAllData` in test classes, flow description history, and feature flag delivery. Claude Code runs the last two through `flow-description-history-gate.mjs` and `flow-feature-flag-delivery-gate.mjs`.

The flow description history check refuses a commit that edits or removes description text a flow already had. The feature flag delivery check works only when your development org has the feature toggle package. It refuses a commit that adds a flow that reads no child feature toggle. It also refuses a new Active flow or a new active child toggle that `sfdx-project.json` does not list for deactivated delivery. It refuses a commit that chains a new block of automation into an existing record-triggered flow without a child toggle gate. When the check cannot tell whether added flow elements are a new block or an extension of an existing one, the refusal names the command that records an "extension" answer for that exact staged content.

Run setup again after a plugin update so it runs the current checks.
