# Memories

Memories have no global tier. Every memory is scoped either to a project (`~/.claude/projects/<project-key>/memory/`, seeded from `plugins/hean-harness/assets/memories/project/` — 60+ files today) or to one agent (`<repo>/.claude/agent-memory/<agent-name>/`, seeded from `assets/memories/agent/{developer,lwc-tester,sfdx-deployer}/`). Each file records one fact, one piece of feedback, or one project decision. New and changed entries go through `/hean-harness:memory-review` for an accept/reject decision before they're kept.
