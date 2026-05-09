# Naming Conventions

## Files

- Use kebab-case for all file names: `my-artifact-name.md`
- No spaces, no underscores, no camelCase
- Be descriptive and domain-specific: `competitor-analysis-matrix.md` not `analysis.md`
- Include artifact type in name where helpful: `-report`, `-spec`, `-template`, `-log`, `-map`

## Folders

- Use numeric prefix for ordered folders: `00-inbox`, `01-topics`, etc.
- Domain subfolders use plain kebab-case: `strategy`, `generation`, `analysis`, `delivery`, `people`

## Artifact Statuses

Use exactly these values in front matter `status:` field:

| Status | Meaning |
| --- | --- |
| `draft` | Usable for discussion, not reviewed |
| `review` | Awaiting PM or stakeholder review |
| `accepted` | Approved for reuse by agents |
| `archived` | Retained for history, not current |

## Dates

- Use ISO 8601: `YYYY-MM-DD`
- Always record `created` and `last_reviewed` in artifact front matter

## Agent Files

- Named by domain + job: `<domain>-<job>-agent.md`
- Example: `strategy-research-agent.md`, `delivery-requirements-agent.md`

## Knowledge Files

- Stored under `04-knowledge/<domain>/`
- Named by artifact type: `competitor-analysis-matrix.md`, `north-star-metric.md`
- One artifact per file

## Versioning

- Use Git commits as version history
- Do not version-suffix filenames (no `v2`, `_final`, `_new`)
- Archive old artifacts by setting `status: archived` in front matter
