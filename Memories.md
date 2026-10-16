# Memories

A memory is a short file that records one fact, piece of feedback or project decision, so later sessions remember it. There are two kinds:

- **Project memories:** in `~/.claude/projects/<project-key>/memory/`. Setup adds a starting set: general memories in every repository, plus Salesforce memories in a repository with `sfdx-project.json` at its root.
- **Agent memories:** in `.claude/agent-memory/<agent-name>/` in the repository, for `developer`, `lwc-tester` and `sfdx-deployer`. Setup adds them only in a Salesforce project.

Review new and changed memories with `/hean-harness:memory-review` before you commit them.
