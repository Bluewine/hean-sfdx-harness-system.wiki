# Domain Conventions

**Status: pending — not yet written up.**

This page is reserved for the 20 Salesforce domain-convention rules shipped at project scope (`plugins/hean-harness/assets/rules/project/` → installed only into the Salesforce repository where `/hean-harness:setup` runs, never into `~/.claude/rules/`). Unlike the 10 rules on [[Global Rules]], these govern Apex, LWC, Flow, and SLDS conventions rather than how Claude itself behaves. A 21st project rule, `implementation-coverage.md`, is documented on [[Global Rules]] instead. The plan is to split them into their own per-domain pages rather than one combined page, once that write-up happens.

Current inventory, by domain (source: `plugins/hean-harness/assets/rules/project/`):

**Apex**
- apex-cognitive-complexity.md
- apex-docstring-comments.md
- apex-naming-conventions.md
- apex-query-consolidation.md
- apex-service-query-atomicity.md
- apex-test-conventions.md
- sfcore-apex-pattern.md

**LWC**
- lwc-conventions.md
- lwc-css-placement.md
- lwc-naming-conventions.md
- lwc-wes-conventions.md
- slds-responsive-grid.md

**Flow**
- flow-conventions.md

**Process / cross-cutting**
- commit-message-format.md
- linear-story-resolution.md
- local-static-analysis.md
- metadata-drift-check.md
- org-roles.md
- plan-mode-sf-research-workflow.md
- runbook-deployment-steps.md

Tracked as `pending` in this repository's `docs/wiki-coverage.md`.
