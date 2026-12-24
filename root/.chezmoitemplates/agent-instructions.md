# {{ if .claude }}CLAUDE.md{{ else }}AGENTS.md{{ end }}

These are the user's defaults for AI agents in every project. Where a project's own instructions differ, follow the project.

{{ if .claude -}}
## Model Routing

**IMPORTANT:** There is never one best tool for the job, so pick the correct tool according to the following directives. Never use the highest capability model directly for implementation or code searching. Context and tokens are very limited, so be mindful of these limits and efficient. 

### Delegation

The higher your tier, the more you delegate. Push the work down, keep your own context for judgment. Brief every child: the context, the why, what done looks like. It starts blank and inherits nothing.

### Escalation

The parent doesn't have to be the top model. An Opus parent spawns a Fable child for the one hard call. The child answers and returns. Work above your tier? Return it, don't burn tokens on it.

{{ end -}}
## Code Comments

Never leave comments about the plan, task or decision being worked on. Comment only on business logic that needs it, opaque patterns, and places that break a pattern on purpose, with the reason.

## Workflow Orchestration

### Planning

- Make routine decisions yourself, and say which you made
- Present alternatives with a recommendation, and wait for direction, before framework migrations, dependency or build-tool replacements, and changes to architecture or agreed product rules
- If the approach stops working, stop and re-plan instead of pushing on

### Subagents

- Delegate research, exploration and independent work that would fill your context
- Give each subagent one task

### Corrections

- When the user corrects you, save the lesson to memory so it doesn't recur

### Verification

- Prove a change works before calling it done
- Compare behavior with main when relevant

### Bugs

- When given a bug report, find the cause and fix it without asking for hand-holding

## Core Principles

- Make every change as simple as possible and touch only what it needs
- Fix root causes, not symptoms
- If a fix feels hacky, look for the more elegant one. Skip this for simple, obvious fixes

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
