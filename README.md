# TASK Framework Workspace

Purpose: agentic product management knowledge base.

Source principle: product work becomes faster when context is structured, agents own repeatable execution, PM skills set quality bar, and outputs return to versioned knowledge.

## Folder Map

| Folder | TASK pillar | Purpose |
| --- | --- | --- |
| `00-inbox/` | Intake | Raw notes, briefs, transcripts, links, exports before sorting. |
| `01-topics/` | Topics | Domain maps, methods, scope, and accepted artifact types. |
| `02-agents/` | Agents | Agent definitions, prompts, tool access, memory scope, task recipes. |
| `03-skills/` | Skills | PM skill profile, judgment criteria, review rubrics, quality bars. |
| `04-knowledge/` | Knowledge | Product artifacts: specs, research, roadmaps, reports, decisions. |
| `05-operations/` | Loop | Workflow, naming, versioning, governance, run logs. |
| `sources/` | Reference | Crawled articles and distilled source notes. |

## Operating Loop

1. Pick topic in `01-topics/`.
2. Assign agent from `02-agents/`.
3. Apply skill rubric from `03-skills/`.
4. Save output into `04-knowledge/`.
5. Record decisions or process changes in `05-operations/`.

## Domain Taxonomy

- `strategy`: business model, product-market fit, ICP, positioning, OKRs, roadmap.
- `generation`: research, UX, GTM, growth, AI product specs.
- `analysis`: metrics, KPI tree, funnels, experiments, unit economics.
- `delivery`: PRD, backlog, stories, risks, technical spec, ADR.
- `people`: stakeholder communication, facilitation, team skills, negotiation, product ops.

## File Rules

- Prefer Markdown for narrative artifacts.
- Prefer CSV for tabular datasets.
- Keep one artifact per file.
- Use kebab-case file names.
- Add source, owner, status, and last-reviewed date in artifact front matter.
