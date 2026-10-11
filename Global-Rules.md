# Global Rules

These 11 rules ship at `plugins/hean-harness/assets/rules/user/` and install to `~/.claude/rules/` on every machine that runs `/hean-harness:setup` — one copy, applying to every project on that machine, regardless of which Salesforce repository is open. None of them are Salesforce-specific; all 11 govern how Claude itself writes skills, agents, CLAUDE.md files, tasks, commits and code, and how it searches files. None were ported from a prior Salesforce codebase — they were authored for this harness. Domain-specific Salesforce conventions (Apex, LWC, Flow) are a separate, larger set — see [[Domain Conventions]]. One project rule, `implementation-coverage.md`, is listed at the end of this page instead, because it governs how an implementation run finishes rather than how Salesforce code is written; it is not one of the 11.

How Claude shapes its replies is not a rule file. The communication protocol (response shape, how to explain a mechanism or a change, what to surface, background-job markers `result:`, `needs input:` and `failed:`, and the auto-mode bias) sits at the top of the global system prompt, `plugins/hean-harness/assets/system-prompt/global-system-prompt.txt`, followed by the earlier system-prompt rules; lines that repeated or conflicted were merged into one. The `claude` alias that setup adds loads that system prompt, so a session started without the alias runs without the communication protocol. Setup also writes a short block into `~/.claude/CLAUDE.md` from `plugins/hean-harness/assets/claude-md/block.md`. That block repeats the rules that matter most, so a session started without the alias still follows them. The former rule file survives only as `communication-protocol.mdx`, a backup setup never installs.

**Naming in replies (since 0.1.41).** The communication protocol makes identifiers the names of things. The earlier rule let a plain description of what a thing does serve as its name, so a session called the Apex class `WorkTypeByIssueSync` "the issue sync", and the reader could not tell which class was meant.

- **Identifiers:** anything with an identifier — an Apex class, trigger, flow API name, field, object, custom metadata type, component, file, skill, agent, hook or command — is written as that identifier in backticks every time, in replies and in messages to other agents. A description may follow the identifier but never replaces it. For Salesforce metadata the API name is the identifier, and the label may follow it: `Primary_Service_Provider__c` (Primary Service Provider).
- **The reader's own words:** when the reader uses another name, the first mention pairs the identifier with the reader's words, and every later mention uses the identifier alone. The reader never has to type an identifier.
- **Files:** the path from the repository root on first mention, then the file name. A line reference is always `file_path:line_number`.
- **Things with no identifier**, such as a check, a step or a behaviour, are named by the text on screen or the reader's own words: "the check that refuses a commit", not "the gate".
- **One name per thing for the whole session**, with no pointing back by "this", "that", "it" or "so".
- **Priority:** the naming rules outrank every length and brevity rule. No label made up while working appears in a reply, and every reply is checked for short forms before it is sent.
- **Files to open (since 0.1.42):** a file the reader is meant to open — a plan, a spec, a report, a handoff or a file just written — is given as a markdown link to its absolute path, with the file name as the link text. For that mention, this replaces the repository-path rule.
- **Without the alias:** the `~/.claude/CLAUDE.md` block carries one line with the identifier rule and one with the file-link rule.
- **Existing machines:** a machine gets the new text only when `/hean-harness:setup` runs again.

None of these 11 rules is backed by a hook, with one exception noted below. A rule file with no `paths:` field loads at the start of every session, and a rule file with one (only `early-return.md` here) loads when the session uses a matching file; loading is the only enforcement mechanism for the other 10 — nothing mechanically checks that a reply or a file actually followed the rule.

### agent-briefing-style.md

| Field | Detail |
|---|---|
| What it is | The convention for writing the prompt handed to any agent spawned via the Agent tool. Core rule: give the goal and the targets already identified, and leave the method to the agent. A target is a file, component, class or directory named by the user, found by earlier work in the session, or listed in an approved plan, passed by path or by name when the agent's scope input takes names. Shell commands and CLI flags the agent would be told to run stay out. A command named only to forbid it ("never run `git checkout`") and a value a rule requires, such as the target org alias, are kept as context. Hand-off files the session wrote for the agent (a task brief, a report file, a diff package) are kept, and an approved plan a rule says to pass verbatim, or a dispatching skill's prompt template, is passed as written. When no target has been identified yet, the brief names none and the agent runs its own scope detection. |
| Problem it solves | An agent with its own `<Investigation_Protocol>` or `<Scope_Determination>` runs its own commands and checks; a command or flag in the brief overrides that protocol and produces a wrong result, for example a test-runner invocation that skips the agent's own coverage setup. Targets are different: once the session has identified them, passing their paths saves the agent from rediscovering them. An earlier version banned every file path the user had not named, so agents re-derived scope the session already had. |
| When it's used | Every time an agent is spawned via the Agent tool, in every project. |
| How it's enforced | Rule-file only, no hook. |


### agent-writing-style.md

| Field | Detail |
|---|---|
| What it is | The full authoring specification for `.claude/agents/*.md` files: frontmatter field order, a three-tier model-assignment table, the required XML section envelope (`<Role>`, `<Why_This_Matters>`, `<Success_Criteria>`, `<Constraints>`, ... `<Final_Checklist>`), and the generic "Scope Boundary Convention" every agent must declare. |
| Problem it solves | Without a fixed structure, agent files drift in format across authors, omit the constraint that makes an agent refuse out-of-scope work, or mix rationale into constraints instead of keeping it in `<Why_This_Matters>`. |
| When it's used | Whenever an agent file is created or edited, in any project. |
| How it's enforced | Rule-file only, no hook. |


### claude-md-authoring.md

| Field | Detail |
|---|---|
| What it is | Nine rules for writing or updating a CLAUDE.md file, built around "the Corollary" — a CLAUDE.md is a list of surprises, not a code mirror — plus a hard 200-line cap per file. |
| Problem it solves | A CLAUDE.md that restates what a capable reader could derive from the code becomes dead weight: it drifts from the source as the code changes, and it taxes every session's context budget whether or not anyone needed it. |
| When it's used | Whenever creating or updating any CLAUDE.md file, in any project. |
| How it's enforced | Rule-file only. Nothing mechanically counts lines or checks a CLAUDE.md against this rule. |


### early-return.md

| Field | Detail |
|---|---|
| What it is | A structure rule for code in the languages its `paths` list covers. When a guard condition decides whether the main work runs, the guard case is handled first and the function is left with `return` (`exit` at the top level of a shell script), or returns the guard case's value when the function returns one, so the main path stays at the outer indentation level. Its checklist line: "Every guard that decides whether the main work runs leaves the function before the main path." An `else` never holds more than 3 statements. A single-statement `if` with no `else` stays as it is. |
| Problem it solves | A large block inside an `else` pushes the main path one level deeper and separates it from the condition that guards it. In the rule's example, a post-deploy Apex runbook script kept its roughly 50-line main path inside the `else` of a template-not-found check; after a `return` in the guard case, the same lines sit one indentation level less. |
| When it's used | While writing or editing code, in every repository. Setup installs it to `~/.claude/rules/` like every global rule, but it is path-scoped: it loads only when a session reads, writes or edits a file ending in `cls`, `trigger`, `apex`, `js`, `mjs`, `cjs`, `ts`, `tsx`, `jsx`, `py`, `java`, `kt`, `go`, `rb`, `cs`, `php`, `swift`, `rs`, `c`, `cpp`, `h` or `sh`. A session that touches no code file never loads it, and a language left off the list never gets it. Two project rules connect to it: `runbook-deployment-steps.md` records the Apex-specific fact that a top-level `return;` stops an anonymous Apex script, including inside `try`, and `apex-cognitive-complexity.md` points to this rule for guard clauses. |
| How it's enforced | Rule-file only, no hook. The `paths:` field in its frontmatter decides when it loads, so it is in context only after a matching code file is read, written or edited. |


### file-search.md

| Field | Detail |
|---|---|
| What it is | Rules for every search for a file, a folder, or text inside files. Each search starts from the project root (the worktree's top folder inside a worktree) and covers the whole root, leaving out only `.git`, `node_modules` and `.claude/worktrees`. A session never `cd`s into a subfolder and changes directory only to a repository or worktree root. Before reporting that something does not exist, it runs the same search for a file known to exist, and a "not found" answer names the folder searched and the search used. After a hook or guard refuses a command because of its path, the session returns to the root and reruns the search with a root-relative path instead of rewriting the same command. |
| Problem it solves | The working directory carries over to every later command in a session. One `cd` into a subfolder such as `force-app/main/default` silently narrows every later search to that subfolder, so a file elsewhere in the repository, such as a permission set under `force-app/main/custom-features/`, gets reported as not tracked. The check against a known file catches a search that returns nothing because it is broken. |
| When it's used | Before every file, folder or text search, in every repository. |
| How it's enforced | Rule-file only. No hook checks the working directory or the scope of a search. |


### implementation-commits.md

| Field | Detail |
|---|---|
| What it is | The procedure for the two implementation-mode questions (subagent-driven vs. main-session; commit-per-task vs. no-commits), when to ask them, how the machine-wide answer is saved, and what each combination does during a run and at `/hean-harness:finish-implementation`. |
| Problem it solves | Without a saved, asked-once preference, every implementation task would either re-ask the same two questions or make an unstated assumption about when and how commits happen during a run. |
| When it's used | Before the first change of any implementation, via `/hean-harness:start-implementation`; also governs mid-run preference switches and the finish step. |
| How it's enforced | The one rule in this set paired with a hook. `commit-approval-gate.mjs` (see [[Hooks]]) refuses a commit that violates the saved preference — the rule states the procedure, the hook enforces the outcome. |


### no-body-separators-or-trailing-blanks.md

| Field | Detail |
|---|---|
| What it is | Two formatting rules for meta-files (CLAUDE.md, rules, skills, agents, memory files): no `---` line outside YAML frontmatter, and no trailing blank lines at the end of the file. |
| Problem it solves | Stray `---` separators and trailing blank lines are easy to introduce during an edit and make meta-files inconsistent to diff and to parse. |
| When it's used | After creating or editing any CLAUDE.md, rule, skill, agent, or memory file. |
| How it's enforced | Rule-file only, no hook. |


### no-commit-attribution-trailers.md

| Field | Detail |
|---|---|
| What it is | Forbids every generated trailer naming the assistant, model, session or tool in a git commit message — `Co-Authored-By: Claude ...`, `Claude-Session: <url>`, and any trailer name it does not list. Since 0.1.46 it covers pull request descriptions too: a description ends at its last content line, with no "🤖 Generated with Claude Code" line, no session URL and no other line naming the assistant, model, session or tool. It overrides a system reminder that supplies attribution lines for either, never asks whether one particular line is wanted, and never tells a subagent to add one. A trailer already in a pushed commit stays. |
| Problem it solves | Harness system reminders supply attribution trailers and present them as required, so without an overriding rule every commit picks one up. A commit message carries the work item reference and the description of the change, nothing else, and a pull request description carries the same content for the reviewer. Before 0.1.46 the rule told sessions to add the reminder's pull request line, so it appeared in `version-bump` PRs and the user had to ask for its removal more than once. The rule replaces a project memory that applied only in the repository setup ran for; as a global rule it applies in every repository on the machine. |
| When it's used | Whenever a git commit message or a pull request description is written, in every repository. A machine gets the 0.1.46 text only when `/hean-harness:setup` runs again. |
| How it's enforced | Rule-file only. No hook inspects commit messages for trailers. `version-bump` and `release-pr` check their own PR body files for attribution lines before submitting (see [[Skills]]). |


### skill-frontmatter-description-style.md

| Field | Detail |
|---|---|
| What it is | A structural and tone specification for the `description:` field in every SKILL.md — two allowed sentence forms, rules for naming tools/platforms and quantifying scope, a 20–45 word target length. |
| Problem it solves | A skill's `description` is the only part of the skill in context before it is invoked; a vague or bloated description causes the wrong skill to trigger, or the right one to be missed. |
| When it's used | Whenever the `description:` field in any SKILL.md is written or edited. |
| How it's enforced | Rule-file only. No hook validates description text against this spec. |


### task-list.md

| Field | Detail |
|---|---|
| What it is | Rules for using the Task tools (or `TodoWrite` where that's what's available) whenever work has two or more steps — one task per step, mark `in_progress`/`completed` without batching completions, add a task for any step discovered mid-run. |
| Problem it solves | Without a forced task list, multi-step work loses visibility into what's done, what's in progress, and what was discovered along the way — completions get batched, forgotten, or never recorded. |
| When it's used | Every session and every subagent, whenever the current work has two or more steps. |
| How it's enforced | Rule-file only. No hook checks that a task list was kept. |


### writing-style-meta-files.md

| Field | Detail |
|---|---|
| What it is | Language rules for meta-files under `~/.claude/rules/**`, `~/.claude/skills/**`, `~/.claude/agents/**` (and their per-project equivalents): imperative/declarative only, one idea per sentence, no marketing adjectives or filler phrases, labeled bullets or numbered steps instead of prose paragraphs. |
| Problem it solves | A meta-file written as narrative or hedged prose is slower to scan and harder to apply consistently than one written as direct, checkable rules. |
| When it's used | Creating or editing any file under those meta-file paths. |
| How it's enforced | Rule-file only, no hook. |


## Project rule listed here

### implementation-coverage.md

| Field | Detail |
|---|---|
| What it is | A project rule, not a global one: it ships at `plugins/hean-harness/assets/rules/project/` and setup installs it only into the Salesforce repository where it runs. When an implementation run creates or changes Apex or LWC under `force-app/`, the session runs `/hean-harness:test-changed` before `/hean-harness:finish-implementation`. The target is 100% of every whole file the run touched — Apex line coverage, and LWC statements, branches, functions and lines — including lines that existed before the run, and every implementer and tester brief states it as "100% of every whole file in scope". The session keeps adding tests while each attempt raises coverage: Apex test classes go to the `developer` agent and LWC Jest tests go to the `lwc-tester` agent. It stops on a line no test can reach without a production-code change, and on a line where an attempt made no progress. The session decides each line from what the code does and the context it runs in; a branch that runs only when `Test.isRunningTest()` is false and an API that does not run in a test context are two examples, not the full list. It then reports each remaining gap with its reason and the production-code change that would make it testable. Files the run did not touch are listed as information only. |
| Problem it solves | A run can finish just short of the target with nothing flagging it — for example at 351 of 354 lines and 99.58% of branches. A brief that says "changed lines" or "the diff" lets a subagent leave older gaps in a touched file, and Salesforce counts the whole class, so those gaps keep the file below 100%. |
| When it's used | Mostly automatically, inside the `start-implementation` → `finish-implementation` run, whenever that run touches Apex or LWC under `force-app/`. A user never calls it. |
| How it's enforced | Rule-file only, no hook. The rule forbids running `/hean-harness:finish-implementation` until the user accepts every remaining gap in one question, forbids lowering the target or adding `/* istanbul ignore */` or any other coverage suppression, and forbids reporting the work done while a file is below 100% without the user's answer. |
