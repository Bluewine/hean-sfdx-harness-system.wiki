# hean-harness reference

This wiki holds everything about hean-harness beyond installing it. For install, update, and uninstall steps, see the [README](https://github.com/Bluewine/hean-sfdx-harness-system#readme) in the main repository.

Every page uses the same four facts per component: what it is, what problem it solves, when it's used, and how it's enforced.

## Pages

- [[Skills]] — every skill the plugin ships, grouped by Setup, Development lifecycle, CI/CD, and Utilities.
- [[Agents]] — the four subagents (`apex-tester`, `developer`, `lwc-tester`, `sfdx-deployer`).
- [[Hooks]] — the thirteen automatic hooks that run at session start and end or gate tool calls, grouped by triggering event, and the mod that counts tokens for the status line.
- [[Global Rules]] — the eleven rules that ship to every project on a machine and govern how Claude behaves, not Salesforce conventions, plus the project rule `implementation-coverage.md`.
- [[Domain Conventions]] — the twenty Salesforce-specific (Apex/LWC/Flow) convention rules; `lwc-conventions.md` has a full entry and the others are listed.
- [[Memories]] — what memories are and where they live.
