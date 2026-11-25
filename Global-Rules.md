# Global Rules

Setup installs these 11 rules to `~/.claude/rules/`, so they apply in every project on the machine. They cover how Claude writes code, commits, agents, skills and CLAUDE.md files, and how it searches files. The Salesforce rules for Apex, LWC and Flow are on [[Domain Conventions]].

Each rule is guidance Claude reads at session start. No hook checks it, except where an entry says so.

## Reply style

How Claude writes replies, asks questions and checks facts is set by `~/.claude/hean-harness/global-system-prompt.md`, not by a rule file. Setup copies that file and imports it from the first line of `~/.claude/CLAUDE.md`, so every session gets it, with or without the `claude` alias. The parts that matter most:

- **Names:** Claude names every class, flow, field, file, skill or command by its exact identifier in backticks, so you always know which one is meant. A field always carries its object, such as `Location.Operating_Hours__c`.
- **Files to open:** a file Claude wants you to open is given as a link.
- **Questions:** Claude describes the situation before a question, asks one decision per question and at most three questions per message, and never asks what it can look up or what you already answered.
- **Checking before asking:** before calling an org's state unknown, Claude searches the git history of the branch that deploys to that org, the code that created the records, the other orgs and what you already said. A file missing from a branch today does not prove the component is gone from the org, because deleting a file deletes nothing in the org.
- **Challenges:** when you question a claim, Claude checks it again with a tool before replying.
- **Your decisions:** when Claude records a decision, it quotes your words and marks its own readings as its own call.
- **Tests:** a test runs until it answers its question; one stopped early is reported as "not answered".
- **Skills inside a task:** when a skill says to stop, it ends that skill, not your task; Claude goes on with the task's remaining steps.

The `~/.claude/CLAUDE.md` block also repeats the key rules, in case the import cannot load. Run `/hean-harness:setup` after a plugin update to get the current text.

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

Asks the two implementation questions once per machine (subagent-driven or main session; commit per task or no commits) and says what each answer means. The answers apply only inside an implementation run started by `/hean-harness:start-implementation`. With "no commits", tasks are still committed during the run, and `finish-implementation` undoes those commits at the end so you review the result. Outside a run, Claude commits whenever you ask, in any words. The `commit-approval-gate.mjs` hook refuses push and hard reset in every repository with an open "no commits" run (see [[Hooks]]).

### no-body-separators-or-trailing-blanks.md

Meta-files (CLAUDE.md, rules, skills, agents, memories) have no `---` lines outside frontmatter and no blank lines at the end.

### no-commit-attribution-trailers.md

Commit messages and PR descriptions never carry a line naming Claude, the model or the session, such as `Co-Authored-By: Claude`. `version-bump` and `env-release-pr` also check their PR bodies for these lines before submitting.

### skill-frontmatter-description-style.md

How to write a skill's frontmatter. `description:` says what the skill does, in one sentence of 20 to 45 words in one of two set forms. `when_to_use:` says when to use it, with the phrases a user would type. These two fields are all Claude sees before choosing a skill, so vague ones make the wrong skill run.

### task-list.md

Any work with two or more steps gets a task list, one task per step, each marked done as soon as it finishes.

### writing-style-meta-files.md

Rules, skills and agents are written as direct, checkable instructions in bullets or numbered steps, with no filler or hedging. A skill's success path ends with what it reports and that it is done, never with "stop", so a calling session does not end its own task.

## Project rule

### implementation-coverage.md

A project rule, installed only in the Salesforce repository where setup runs. When an implementation changes Apex or LWC, Claude runs `/hean-harness:test-changed` before finishing and keeps adding tests until every touched file is at 100% coverage. To reach a line no test can reach as written, Claude refactors the class or component it touched, for example by extracting a method or injecting a dependency, as long as behaviour, output, the signatures callers use and performance stay the same. These refactors need no approval and are listed in the report. A line no test reaches even after such a refactor is reported with the reason and the code change that would make it testable. Claude does not finish until you accept any remaining gaps.
