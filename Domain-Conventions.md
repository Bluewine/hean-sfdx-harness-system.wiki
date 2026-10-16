# Domain Conventions

Setup installs these 20 project rules into the repository where it runs, not into `~/.claude/rules/`. Claude follows them when it writes Apex, LWC or Flow, or plans and commits work. Setup installs them only in a Salesforce project, one with `sfdx-project.json` at its root. Elsewhere it installs only `commit-message-format.md` and `linear-story-resolution.md`. A 21st project rule, `implementation-coverage.md`, is on [[Global Rules]].

## Apex

- `apex-cognitive-complexity.md`
- `apex-docstring-comments.md`
- `apex-naming-conventions.md`
- `apex-query-consolidation.md`
- `apex-service-query-atomicity.md`
- `apex-test-conventions.md`
- `sfcore-apex-pattern.md`

## LWC

- `lwc-conventions.md`, described below
- `lwc-css-placement.md`
- `lwc-naming-conventions.md`
- `lwc-wes-conventions.md`
- `slds-responsive-grid.md`

### lwc-conventions.md

The everyday LWC conventions. Claude reads it whenever it works on a component's `.html`, `.css`, `.js` or `.ts` file. Most of its points prevent a mistake that produces no error:

- **Icons:** colour and size `lightning-icon` on the icon itself, because settings on a parent are silently ignored.
- **Base components:** use only documented attribute values.
- **Animations:** use CSS `@keyframes` in the component's own CSS file, not JavaScript timers. Jest cannot check animations, so check them in the browser.
- **Jest:** run tests with `npx jest`, flush promises with a `flushPromises()` helper, and emit each wire state at most once per test file.
- **Labels:** keep a component's label imports in its own `labels.js`. When a story changes a component that has none, moving its labels is part of that story.

## Flow

- `flow-conventions.md`

## Process

- `commit-message-format.md`
- `linear-story-resolution.md`
- `local-static-analysis.md`
- `metadata-drift-check.md`
- `org-roles.md`
- `plan-mode-sf-research-workflow.md`
- `runbook-deployment-steps.md`
