# Global Rules

These 9 rules ship at `plugins/hean-harness/assets/rules/user/` and install to `~/.claude/rules/` on every machine that runs `/hean-harness:setup` — one copy, applying to every project on that machine, regardless of which Salesforce repository is open. None of them are Salesforce-specific; all 9 govern how Claude itself writes skills, agents, CLAUDE.md files, tasks, and commits. None were ported from a prior Salesforce codebase — they were authored for this harness. Domain-specific Salesforce conventions (Apex, LWC, Flow) are a separate, larger set — see [[Domain Conventions]].

How Claude shapes its replies is not a rule file. The communication protocol (response shape, how to explain a mechanism or a change, what to surface, background-job markers `result:`, `needs input:` and `failed:`, and the auto-mode bias) sits at the top of the global system prompt, `plugins/hean-harness/assets/system-prompt/global-system-prompt.txt`, followed by the earlier system-prompt rules; lines that repeated or conflicted were merged into one. The `claude` alias that setup adds loads that system prompt, so a session started without the alias runs without the communication protocol. The former rule file survives only as `communication-protocol.mdx`, a backup setup never installs.

None of these 9 rules is backed by a hook, with one exception noted below. A rule file with no `paths:` field loads at the start of every session; that is the only enforcement mechanism for the other 8 — nothing mechanically checks that a reply or a file actually followed the rule.

### agent-briefing-style.md

| Field | Detail |
|---|---|
| What it is | The convention for writing the prompt handed to any agent spawned via the Agent tool. Core rule: provide the goal, never the implementation. |
| Problem it solves | An agent with its own `<Investigation_Protocol>` owns its own discovery process. Pre-supplying a shell command, a file path, or a pre-resolved scope in the prompt overrides that process and produces a wrong result, even when the override was well-intentioned. |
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
| What it is | Forbids every generated trailer naming the assistant, model, session or tool in a git commit message — `Co-Authored-By: Claude ...`, `Claude-Session: <url>`, and any trailer name it does not list. It overrides a system reminder that supplies attribution lines, never asks whether one particular trailer is wanted, and never tells a subagent to add one. Pull request descriptions keep the reminder's line unless the user says otherwise, and a trailer already in a pushed commit stays. |
| Problem it solves | Harness system reminders supply attribution trailers and present them as required, so without an overriding rule every commit picks one up. A commit message carries the work item reference and the description of the change, nothing else. The rule replaces a project memory that applied only in the repository setup ran for; as a global rule it applies in every repository on the machine. |
| When it's used | Whenever a git commit message is written, in every repository. |
| How it's enforced | Rule-file only. No hook inspects commit messages for trailers. |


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

