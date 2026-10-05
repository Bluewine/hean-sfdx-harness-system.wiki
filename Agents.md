# Agents

Four subagents ship with hean-harness, all Sonnet-model, `level: 2`. None are spawned by a hook — they are picked either by explicit dispatch (a user or session names the agent) or by one skill's own scope-resolution logic. Three of the four (`developer`, `lwc-tester`, `sfdx-deployer`) declare `memory: project`, giving each a persistent, git-tracked memory folder at `.claude/agent-memory/<agent-name>/` that survives across sessions; `apex-tester` has no such folder.

### apex-tester

| Field | Detail |
|---|---|
| What it is | Apex coverage orchestration specialist. Takes a class list from its caller as its scope, or without one detects changed files from the current branch's working tree only. It finds each class's test class (`<ClassName>Test.cls`, falling back to an `@IsTest` class that references it), builds a metadata manifest including those test classes and the transitive Apex dependency graph of every target class, deploys it with `sf project deploy start --manifest` (never `--source-dir`), writes the run's class list to `.claude/inputs/apex-classes.txt`, runs the plugin's own `apex-coverage.mjs` script, and either confirms 100% coverage or produces implementation-ready per-class test plans ("Plan Mode") for delegation. |
| Problem it solves | Ad hoc coverage work — detecting "changed" via branch comparison instead of the working tree, deploying with `--source-dir`, or inventing which lines are probably uncovered — corrupts both deployment scope and the resulting test plan. The agent's protocol forbids guessing at every one of those steps; every claim must trace to actual command output. |
| When it's used | Spawned automatically, in parallel with `lwc-tester`, by `/hean-harness:test-changed` once its own scope resolution (Phase 5) finds Apex classes or test classes in the change set. Also dispatched directly by name via the Agent/Task tool when a user or session wants Apex coverage checked or completed outside that flow. |
| How it's enforced | Nothing forces it to be picked — dispatch is either `test-changed`'s Phase 7 logic or an explicit call. Once running, its own file enforces the internal behavior hard: manifest-only deploys, scope from the caller's class list or else from the working tree only, no coverage guessing, and a 3-consecutive-failure circuit breaker that stops rather than retries. It acts on the coverage script's exit code: it reports success on 0, plans tests on 2, and stops on 1 (reporting the `RESULT: ERROR — …` line word for word) or 3 (reporting every failed test). When no scope is found, it reports to its caller instead of asking the user. In a background session, when Edit or Write is refused with "This background session hasn't isolated its changes yet", it stops and reports the refusal and the file path to its caller, and does not write the file another way. |

**The coverage script.** Since 0.1.40 the plugin ships `scripts/apex-coverage.mjs`. Before that, `apex-tester` called a `.claude/scripts/coverage.sh` that each project had to supply. Client repositories no longer have that script, so coverage could not be measured.

- **Input:** `.claude/inputs/apex-classes.txt` at the repository root. Its `[test]` section lists the test classes to run, and its `[tested]` section lists the classes to measure. `apex-tester` writes the file before each run. Setup's `.claude/*` gitignore line keeps it out of git, and each worktree has its own copy.
- **Org:** the org saved with role development and deploys allowed (`/hean-harness:org-roles`). The report header names it by alias.
- **Line data:** comes only from the tests this run executed, read from the Tooling API's `ApexCodeCoverage` rows for those test classes. The org-wide aggregate can show a class covered by a test nobody listed, so the script never uses it.
- **Output:** a header, the test summary, a `FAILED TESTS` block when a test failed, a table (Class, Coverage, Lines, Uncovered lines as ranges such as `42-44`), exactly one `RESULT:` line, and then, for each class below 100%, an action line with the lines to cover and the class's `.cls` path. A class that no listed test reaches gets "add a test class or list one under [test]" instead. Nothing is written to disk.
- **Exit codes:** 0 when every class is at 100%; 2 when a class is below 100%; 3 when a test failed (3 takes priority over 2); 1 when it could not run, printed as `RESULT: ERROR — …`. Causes of exit 1 include no saved development org, a missing input file, and no per-test coverage rows because the org has "Store Only Aggregated Code Coverage" turned on.
- **Running it by hand:** from a client repository root, run `node <plugin>/scripts/apex-coverage.mjs; echo $?`.


### developer

| Field | Detail |
|---|---|
| What it is | General Salesforce DX implementation specialist. Reads the applicable rule file for the artifact type (Apex, LWC, or Flow conventions) before touching it, explores existing patterns first, implements the smallest viable diff, and runs `lsp_diagnostics` plus fresh test output — and, after tests pass, static analysis — before calling anything done. It does not report a task done until every Apex class and LWC component the task creates or changes reaches 100% coverage (Jest: statements, branches, functions and lines), measured over the whole file, including lines the task did not change. |
| Problem it solves | Skipping exploration produces code that diverges from codebase patterns (naming, error handling, imports), and that divergence compounds across files until the changeset needs a rewrite; declaring success before a fresh build/test run erodes trust in the agent's output. The protocol makes exploration and verification mandatory steps, not suggestions. |
| When it's used | No skill in this plugin spawns `developer` automatically — every dispatch found in the skill set is explicit, by name, via the Agent/Task tool, for an implementation task. |
| How it's enforced | Picked only by explicit dispatch. Internally, it must read the relevant rule file(s) — `apex-naming-conventions`, `sfcore-apex-pattern`, `apex-test-conventions`, `lwc-conventions`, `flow-conventions` — before writing any artifact, must stay off `integration`/`release`/`master`, must stop after 3 failed attempts on the same issue and report the blocker to its caller with what was tried and the exact error output, and can only commit as far as `implementation-commits.md` allows; an attempted commit outside that is what the `commit-approval-gate` hook actually blocks, independent of the agent's own intent. In a background session, when Edit or Write is refused with "This background session hasn't isolated its changes yet", it stops and reports the refusal and the file path to its caller, and does not write the file another way. |


### lwc-tester

| Field | Detail |
|---|---|
| What it is | LWC Jest test specialist. Determines in-scope components (user-named, or changed/new components detected from the working tree), reads every path-scoped rule for those directories, removes a defined list of test anti-patterns, and drives coverage to exactly 100% across statements, branches, functions, and lines. It reports coverage per file and, for each file below 100%, the uncovered lines with a reason for each and the production-code change that would make it testable. |
| Problem it solves | A passing assertion that proves nothing (`expect(element).toBeTruthy()`) or an `istanbul ignore` comment used to hit 100% creates false confidence, which is worse than an honest coverage gap. The agent's constraints forbid both outright and require every new or modified test to validate real, observable behavior. |
| When it's used | Spawned automatically, in parallel with `apex-tester`, by `/hean-harness:test-changed` when scope resolution finds LWC components or test files in the change set — a change to any non-test `.js` or `.html` file in an LWC folder, such as `labels.js`, puts that component in scope — including components pulled in only transitively, via a changed Flow's referenced components or an Apex call-stack chain ending in an `@AuraEnabled` method. Also dispatched directly by name for coverage work outside that flow. |
| How it's enforced | Same picking mechanism as `apex-tester` — `test-changed`'s logic or explicit dispatch, no hook involved. Internally it carries its own 3-attempt circuit breaker (stop and report the blocker to its caller with what was tried and the exact error output, rather than retry or ask the user) and a hard scope rule: never expand testing beyond the user-specified or branch-detected component list, even to "obviously related" components. In a background session, when Edit or Write is refused with "This background session hasn't isolated its changes yet", it stops and reports the refusal and the file path to its caller, and does not write the file another way. |


### sfdx-deployer

| Field | Detail |
|---|---|
| What it is | Manifest-driven Salesforce metadata deployment specialist, scoped to changed components only. Its entire protocol is: refresh the branch's manifest by running the `branch-manifest` skill (never hand-build a package.xml), resolve the target org per `org-roles.md`, deploy once with `sf project deploy start --manifest ... --ignore-conflicts`, and report — no retries, no test execution, no deploy-history file. |
| Problem it solves | A per-story manifest deployed as found silently omits components added to the branch after that manifest was last written, so a "succeeded" deploy leaves real work out of the org; a package.xml hand-built from one `git diff` misses both committed changes and untracked files. Re-running `branch-manifest` immediately before every deploy closes both gaps. |
| When it's used | No skill in this plugin spawns `sfdx-deployer` automatically — it is dispatched explicitly by name when a user or session wants the current branch's changes pushed to an org. |
| How it's enforced | Picked only by explicit dispatch. Internally, it can only build its manifest by invoking the `branch-manifest` skill — never writing XML by hand or deleting a file under `.claude/manifest/` — and the deploy itself still passes through the `org-write-gate` hook regardless of the agent's own scope discipline; if the gate refuses, the agent must report that refusal word for word and stop rather than work around it. |


**Scope note:** no skill in this plugin spawns `developer` or `sfdx-deployer` automatically — both are explicit-dispatch only.
