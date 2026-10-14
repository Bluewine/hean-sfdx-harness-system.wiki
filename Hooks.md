# Hooks

Hooks run on their own, at session start and end or before and after Claude's tool calls. You never call one. A hook that refuses a command says why and what to do next. There are 13 hooks, plus one mod that counts tokens for the status line.

## Session start and end

### check-installed.mjs

At session start, says when hean-harness is not installed, when the `claude` alias that loads its rules is missing, or when the status line needs `/hean-harness:setup` again. It only prints a message and never stops the session.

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

In an SFDX repository, refuses a commit on a story branch when `.claude/manifest/<WORK-ID>.xml` does not list what the commit records. The refusal prints one command that updates and stages the manifest. Run that command on its own, then commit again. Commits typed in a terminal get the same check from the `pre-commit` hook setup installs.

### runbook-stage-gate.mjs

Refuses a commit that adds a runbook or destructive-changes file to a pre or post deploy folder whose step the repository's `deploy.yml` does not list. Jenkins would never deploy that file. Move it to a stage that runs its step, or add the step after checking with the team.

### org-write-gate.mjs

Refuses any Salesforce CLI command, or the Jenkins pre and post deploy script, that writes to an org not saved as a deploy target. Queries, retrieves, test runs and validate-only deploys are not checked. Save org roles with the `org-roles` skill.

### commit-approval-gate.mjs

Refuses a commit you have not approved. A commit passes when your saved preference is "commit per task" or your latest message asks for a commit. During a "no commits" subagent-driven run it also refuses `git push` and `git reset --hard` until `finish-implementation` has run.

### git-identity-guard.mjs

In a repository that signs commits with GPG, refuses a `user.email` change or a push that would leave commits unverified on GitHub, and explains how to fix the commits.

### naming-check.mjs

Refuses a new Apex class or Lightning Web Component whose name does not match the repository's saved naming answer, and gives the expected name. Existing files and edits are never checked. Only you change the answer, by running setup again.

## After a file is written

### runbook-compile-check.mjs

Compiles each runbook Apex script, without running it, at the older API version Jenkins uses, and tells Claude straight away when it fails. It also refuses a commit of a script whose current content has not compiled.

## Your messages and answers

### commit-lifecycle-events.mjs

Records your messages and your answers to the implementation questions, so `commit-approval-gate.mjs` knows whether a commit was approved. It never blocks anything.

## Mod

### statusline-meter.mjs

Counts the session's tokens, subagents included, and saves the totals for line 3 of the status line. It needs Claude Code 2.1.287 or later.
