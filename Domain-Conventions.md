# Domain Conventions

**Status: partly written up — `lwc-conventions.md` has an entry below; the other rules are listed only.**

This page is reserved for the 20 Salesforce domain-convention rules shipped at project scope (`plugins/hean-harness/assets/rules/project/` → installed only into the Salesforce repository where `/hean-harness:setup` runs, never into `~/.claude/rules/`). Unlike the 11 rules on [[Global Rules]], these govern Apex, LWC, Flow, and SLDS conventions rather than how Claude itself behaves. A 21st project rule, `implementation-coverage.md`, is documented on [[Global Rules]] instead. The plan is to split them into their own per-domain pages rather than one combined page, once that write-up happens.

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

## lwc-conventions.md

| Field | Detail |
|---|---|
| What it is | The LWC development conventions, in ten sections: template formatting; colouring and sizing `lightning-icon` (a class on the icon element setting the colour token plus `color` for Experience Cloud sites, and `transform: scale()` for size, because nothing on the host crosses the shadow boundary the size class sits behind); no undocumented attribute values on base components; CSS `@keyframes` with `animation-delay` instead of JS timers for visual sequencing; Jest async flushing with a `flushPromises()` helper; emitting each wire state at most once per Jest file; never setting `Case.AccountId` through `createRecord`; JSDoc on every controller method; running Jest as `npx jest`, never `npm run test:unit`; and keeping a component's labels in `labels.js`. |
| Problem it solves | Each section records a failure that produces no error. An undocumented `variant` or a token set on a parent is silently ignored; an Experience Cloud reset stylesheet repaints icons in the text colour; a `@keyframes` imported from a shared CSS-only module never runs because the compiler renames it without renaming the reference; repeated wire emissions corrupt the wire registry for the next test file in the same Jest worker; `npm run test:unit -- --collectCoverageFrom` measures the whole repository instead of the given path. |
| When it's used | Every time an LWC component is created, edited or reviewed. The rule loads when Claude works on a matching `.html`, `.css`, `.js` or `.ts` file under `force-app/main/`. |
| How it's enforced | Path-scoped rule file only, no hook. Jest does not catch the animation failure, because jsdom does not run CSS animations, so the rule gives a browser check for animations (keyframe names in `document.styleSheets`, `getComputedStyle(el).animationName`, `document.getAnimations({ subtree: true })`). |

**Keyframes and shared CSS-only modules (section 4).** Every `@keyframes` stays in the same CSS file as the `animation` that uses it, never in a CSS-only module shared with `@import 'c/<module>'`; duplicating keyframes across components is the accepted cost. Class rules and `:host` custom properties from a CSS-only module do apply to the importing component. Each CSS-only module needs its own `moduleNameMapper` entry in `jest.config.js`, because `sfdx-lwc-jest` resolves `c/<module>` only with Jest's configured extensions, which exclude `.css`. A CSS-only module holds only `.css` and `.js-meta.xml`, never a `.js` file.

**Labels in `labels.js` (section 10).**

- **The file:** each LWC keeps all its `@salesforce/label` imports in its own `labels.js`, which default-exports one label map and has no named exports. The controller does `import LABELS from './labels'; label = LABELS;` and reads any label JavaScript needs outside the template from the same `LABELS` object. Map keys stay the keys the template already reads, so the template does not change.
- **The reason:** readability only. A controller with dozens of label imports opens with them before any logic. There is no lazy loading and no runtime gain.
- **Gradual migration:** when a story changes an LWC that imports labels and has no `labels.js`, moving its labels is part of that story, planned as its own task and commit before the story's other changes to that LWC. Only LWCs the story already changes are migrated, and a migrated LWC counts as a touched file for every coverage and review rule. An implementer that finds such an LWC with no migration task planned does not migrate it; it stops and reports the missing task to its caller.
- **Jest:** existing `jest.mock('@salesforce/label/c.X', ..., { virtual: true })` lines stay unchanged, because a test file's mocks apply to every module the test loads, including `labels.js`. The component's Jest suite is run after the move.
- **Coverage scope:** `/hean-harness:test-changed` counts any non-test `.js` or `.html` file in an LWC folder, such as `labels.js`, as a change to that component.
