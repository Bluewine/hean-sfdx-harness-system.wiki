# Agents

hean-harness ships five subagents. Claude sends work to one when you ask for it by name, and `/hean-harness:test-changed` starts the two test agents on its own. `developer`, `lwc-tester` and `sfdx-deployer` keep their memories in `.claude/agent-memory/<agent-name>/` in the repository.

### apex-tester

Brings Apex classes to 100% test coverage. It deploys the classes and their tests to your development org, runs the tests, and reports coverage per class. When a class falls short, it writes a test plan for each uncovered part instead of guessing. For a line no test can reach as written, the plan names a behaviour-preserving change for `developer` to make, such as an extracted method or an injected dependency; only a line no such change reaches is reported as a gap. Without a class list it uses the changed files in your working tree.

#### Coverage measurement

The agent measures coverage by running the `hean-harness:apex-coverage` skill, so your project needs no coverage script of its own. It counts only the tests the run executed. It needs a development org saved with `/hean-harness:org-roles`, and an org where "Store Only Aggregated Code Coverage" is turned off.

### developer

Implements Salesforce changes: Apex, LWC, Flow and other metadata. It reads the project's conventions and the existing code first, makes the smallest change that works, and does not report a task done until the tests pass and every class and component it touched is at 100% coverage. After 3 failed attempts at the same problem, it stops and reports what it tried.

The Salesforce conventions and the 100% coverage target apply to code under `force-app/`. A runbook Apex class for a pre-deploy or post-deploy stage follows `runbook-deployment-steps.md` instead and gets no test class. When such a class starts asynchronous work, the agent stops and asks how to proceed.

To reach a line no test can reach as written, it refactors the class or component it is working on, for example by extracting a method or injecting a dependency, as long as behaviour, output, the signatures callers use and performance stay the same. It makes these refactors without asking and lists them in its report. It fixes every code analyzer finding a hook reports straight away, and lists the findings the file already had under "Pre-existing code analyzer findings".

### lwc-tester

Writes Jest tests that bring LWC components to 100% coverage of statements, branches, functions and lines. Every test checks real behaviour. It never uses a test that proves nothing or a comment that hides a line from coverage. To reach a line no test can reach as written, it refactors the component without changing its behaviour, output, `@api` properties or performance, for example by moving a helper to its own module, and lists the refactor in its report. A line it still cannot reach is reported with the code change that would make it testable. Like `developer`, it fixes every code analyzer finding a hook reports and lists the ones the file already had.

### sfdx-project-reviewer

Reviews a branch or a pull request against the rules the plugin's commit hooks enforce. It runs the `branch-compliance` skill and turns each finding into one short sentence that names the file or component. It reads only and changes nothing.

### sfdx-deployer

Deploys the current branch's changes to an org. It refreshes the branch manifest with `branch-manifest` first, so components added since the last build are included, then deploys once and reports the result. When the org write gate refuses the deploy, it reports the refusal and stops.
