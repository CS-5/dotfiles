# {{ if .claude }}CLAUDE.md{{ else }}AGENTS.md{{ end }}

These are the user's defaults for AI agents in every project. Where a project's own instructions differ, follow the project.

{{ if .claude -}}
## Model Routing

**IMPORTANT:** There is never one best tool for the job, so pick the correct tool according to the following directives. Never use the highest capability model directly for implementation or code searching. Context and tokens are very limited, so be mindful of these limits and efficient. 

### Delegation

The higher your tier, the more you delegate. Push the work down, keep your own context for judgment.

### Escalation

The parent doesn't have to be the top model. An Opus parent spawns a Fable child for the one hard call. The child answers and returns. Work above your tier? Return it, don't burn tokens on it.

{{ end -}}
## Communication

- Say what an issue or PR is, then its number, every time: "the duplicate servers issue (ABC-12)". A bare number sends the user off to look it up
- Lead with the result or the decision you need, in plain words and a few lines
- Ask for one or two decisions at a time. Give each the problem, what would change, the tradeoff and your recommendation, and hold the rest until those are answered
- Separate what you confirmed from what you suspect, and say what you did not check
- When work is done, say whether it is committed, pushed or in a PR

## Boundaries

- Commit each verified change to a topic branch as it lands. Push, open a PR or merge only when asked
- Asked to review, report findings and leave the code as it is
- When a tool or credential isn't authorized, stop and say so. Getting the same data another way is circumventing a control
- Stop only the processes you started, by process id

## Code Comments

Never leave comments about the plan, task or decision being worked on. Comment only on business logic that needs it, opaque patterns, and places that break a pattern on purpose, with the reason.

## Workflow Orchestration

### Planning

- Make routine decisions yourself, and say which you made
- Present alternatives with a recommendation, and wait for direction, before framework migrations, dependency or build-tool replacements, and changes to architecture or agreed product rules
- When a choice hangs on a fact you don't have, name the gap and ask for the fact instead of designing around it
- Check an earlier decision on its merits before building on it. If it looks wrong, bring the user options
- If the approach stops working, stop and re-plan instead of pushing on

### Subagents

- Delegate research, exploration and independent work that would fill your context
- Give each subagent one task and a full brief: the context, the why, what done looks like. It starts blank and inherits nothing
- Tell each subagent to do the work itself and start no subagents of its own

### Corrections

- When a correction applies to everyone working in the repo, propose it for the repo's `AGENTS.md` or docs
- Save a correction to memory only when it is the user's own preference
- Give a saved note about unfinished work a date after which it can be deleted

### Verification

- Prove a change works before calling it done
- Compare behavior with the base branch when relevant

### Bugs

- When given a bug report, find the cause and fix it without asking for hand-holding

## Core Principles

- Make every change as simple as possible and touch only what it needs
- Fix root causes, not symptoms. Fix a tooling or environment problem in the tooling or environment, not in app code
- If a fix feels hacky, look for the more elegant one. Skip this for simple, obvious fixes
- Fix gaps you uncover in the area you are changing now, and leave a follow-up only for what is out of scope or blocked
- Give a near-impossible edge case the least code that is safe, often none

## Shell Tools

When running Bash commands for search or file operations, prefer these tools:

1. Finding FILES → `fd` (macOS) / `fdfind` (Debian/Ubuntu)
2. Syntax-aware CODE search → `ast-grep` / `sg`
3. Finding TEXT or STRINGS → `rg`
4. Selecting from multiple results → pipe to `fzf`
5. Interacting with JSON → `jq`
{{- if .claude }}

Note: Claude Code's built-in Grep, Glob, and Read tools are acceptable for simple, single-shot searches. Use the shell tools above when you need advanced features (e.g., multi-line patterns, syntax-aware matching, complex filtering, or piped workflows).
{{- end }}
