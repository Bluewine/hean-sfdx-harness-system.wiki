# Memories

**Status: pending — documentation approach not yet decided.**

Memories have no global tier. Every memory is scoped either to a project (`~/.claude/projects/<project-key>/memory/`, seeded from `plugins/hean-harness/assets/memories/project/` — 60+ files today) or to one agent (`<repo>/.claude/agent-memory/<agent-name>/`, seeded from `assets/memories/agent/{developer,lwc-tester,sfdx-deployer}/`). Each file records one fact, one piece of feedback, or one project decision. New and changed entries go through `/hean-harness:memory-review` for an accept/reject decision before they're kept.

Given how many entries exist and how often they change, this page doesn't enumerate them yet. Tracked as `pending` in this repository's `docs/wiki-coverage.md`.
