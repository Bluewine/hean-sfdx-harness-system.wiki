# Global Rules

Setup installs these 11 rules to `~/.claude/rules/`, so they apply in every project on the machine. They cover how Claude writes code, commits, agents, skills and CLAUDE.md files, and how it searches files. The Salesforce rules for Apex, LWC and Flow are on [[Domain Conventions]].

Each rule is guidance Claude reads at session start. No hook checks it, except where an entry says so.

## Reply style

How Claude shapes its replies is set by the system prompt that the `claude` alias loads, not by a rule file. Two parts matter most:

- **Names:** Claude names every class, flow, field, file, skill or command by its exact identifier in backticks, so you always know which one is meant.
- **Files to open:** a file Claude wants you to open is given as a link.

Setup also adds a short block to `~/.claude/CLAUDE.md`, so a session started without the alias still follows the key rules.

## Rules

### agent-briefing-style.md

When Claude hands work to an agent, it gives the goal and the files or classes already found, and leaves the method to the agent. It does not tell the agent which commands to run, because those would override the agent's own steps.

### agent-writing-style.md

The required structure for agent files in `.claude/agents/`: frontmatter order, model choice, the section layout, and the rule that every agent refuses work outside its stated role. An agent names the skills it uses in its steps, never in a `skills:` field, so a skill loads only when its step runs.

### claude-md-authoring.md

A CLAUDE.md lists only what would surprise someone reading the code, and stays under 200 lines. Anything the code already shows is left out, because it goes stale.

### early-return.md

When a check decides whether the main work runs, the code handles that case first and returns, so the main path is not buried inside an `else`. It loads only when Claude works on a code file.

### file-search.md

Every search starts from the project root and covers the whole repository. Before saying something does not exist, Claude runs the same search for a file it knows exists, so a broken search is not reported as "not found".

### implementation-commits.md

Asks the two implementation questions once per machine (subagent-driven or main session; commit per task or no commits) and says what each answer means. The answers apply only inside an implementation run started by `/hean-harness:start-implementation`. With "no commits", tasks are still committed during the run, and `finish-implementation` undoes those commits at the end so you review the result. Outside a run, Claude commits whenever you ask, in any words. The `commit-approval-gate.mjs` hook refuses push and hard reset during a "no commits" run (see [[Hooks]]).

### no-body-separators-or-trailing-blanks.md

Meta-files (CLAUDE.md, rules, skills, agents, memories) have no `---` lines outside frontmatter and no blank lines at the end.

### no-commit-attribution-trailers.md

Commit messages and PR descriptions never carry a line naming Claude, the model or the session, such as `Co-Authored-By: Claude`. `version-bump` and `env-release-pr` also check their PR bodies for these lines before submitting.

### skill-frontmatter-description-style.md

How to write a skill's frontmatter. `description:` says what the skill does, in one sentence of 20 to 45 words in one of two set forms. `when_to_use:` says when to use it, with the phrases a user would type. These two fields are all Claude sees before choosing a skill, so vague ones make the wrong skill run.

### task-list.md

Any work with two or more steps gets a task list, one task per step, each marked done as soon as it finishes.

### writing-style-meta-files.md

Rules, skills and agents are written as direct, checkable instructions in bullets or numbered steps, with no filler or hedging.

## Project rule

### implementation-coverage.md

A project rule, installed only in the Salesforce repository where setup runs. When an implementation changes Apex or LWC, Claude runs `/hean-harness:test-changed` before finishing and keeps adding tests until every touched file is at 100% coverage. A line no test can reach is reported with the reason and the code change that would make it testable. Claude does not finish until you accept any remaining gaps.
