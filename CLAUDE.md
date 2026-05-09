# Agent Operating Guide

This repository is a TASK Framework workspace for agentic product management.

TASK means:

- `T` Topics: product domains and scope.
- `A` Agents: role definitions and task execution patterns.
- `S` Skills: PM judgment, rubrics, and quality bars.
- `K` Knowledge: durable, reviewed product artifacts.

Use this file as repo-level behavior. Use folder README files for local rules.

## Folder Contract

| Path | Role |
| --- | --- |
| `00-inbox/` | Raw intake before sorting. |
| `01-topics/` | Topic definitions and domain scope. |
| `02-agents/` | Agent definitions and templates. |
| `03-skills/` | PM skill profile and review rubrics. |
| `04-knowledge/` | Reviewed or in-review product artifacts. |
| `05-operations/` | Workflow, run logs, lessons, naming, governance. |
| `sources/` | Crawled articles and source notes. |

## Default Workflow

Follow `05-operations/task-loop.md`.

1. Define topic from `01-topics/`.
2. Pick or create agent in `02-agents/`.
3. Apply rubric from `03-skills/`.
4. Save reviewed output into `04-knowledge/`.
5. Record process notes in `05-operations/`.

## Planning

Use explicit plan for non-trivial work:

- tasks with 3+ steps
- architectural or folder-structure changes
- changes that affect agent behavior
- changes that affect accepted knowledge

For small edits, act directly and report result.

When a task needs tracking, write or update:

- `05-operations/run-log.md`

Run-log entry should include:

- date
- task
- topic
- files changed
- verification
- next action

## Agent Strategy

Agents should be scoped by topic and output contract.

Create or update agent definitions in:

- `02-agents/`
- `02-agents/templates/agent-definition-template.md`

Each agent must state:

- topic scope
- allowed knowledge files
- output format
- review checklist
- handoff target in `04-knowledge/`

Use subagents only when available, allowed by current tool policy, and useful for independent work. Keep one task per subagent.

## Skill And Review Rules

Use `03-skills/quality-bar.md` before moving output into `04-knowledge/`.

Accepted knowledge should have:

- clear domain
- source references
- explicit assumptions
- owner or decision maker
- artifact status
- open questions
- next action

Do not treat agent draft as accepted knowledge until PM review completes.

## Knowledge Rules

Store durable output in `04-knowledge/<domain>/`.

Use these domains:

- `strategy`
- `generation`
- `analysis`
- `delivery`
- `people`

Prefer:

- Markdown for narrative artifacts
- CSV for tabular artifacts
- one artifact per file
- kebab-case filenames
- front matter from `05-operations/artifact-template.md`

Keep raw material in `00-inbox/` or `sources/` until processed.

## Verification Before Done

Before marking work complete:

- inspect changed files
- verify folder placement matches TASK
- run relevant checks when code or automation exists
- mention any skipped verification

For documentation-only edits, verification can be:

- file exists
- links/paths match repo structure
- content matches TASK workflow

## Self-Improvement Loop

After user correction or repeated mistake, update:

- `05-operations/lessons.md`

Lesson entry should include:

- date
- mistake pattern
- corrected rule
- example trigger

Keep lessons short and actionable.

## Core Principles

- Simplicity first.
- Minimal impact.
- Root cause over temporary fix.
- Keep folder structure legible to humans and agents.
- Preserve source context.
- Make next agent run easier than current run.
