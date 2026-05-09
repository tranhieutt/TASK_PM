# Delivery Topic

Scope: requirements, backlog, user stories, risks, technical spec, decision records.

## Methods

- RICE scoring (Reach, Impact, Confidence, Effort) for prioritization
- User story mapping (Jeff Patton) for backlog structure
- DACI for decision ownership (Driver, Approver, Contributor, Informed)
- ADR (Architecture Decision Record) for technical decisions
- RAID log (Risks, Assumptions, Issues, Dependencies) for delivery tracking

## Accepted Artifact Types

| Artifact | Format | File name pattern |
| --- | --- | --- |
| PRD | Markdown | `prd-<feature-name>.md` |
| User story map | Markdown | `user-story-map.md` |
| Stakeholder map | Markdown | `stakeholder-map.md` |
| RICE scoring sheet | Markdown or CSV | `rice-scoring-sheet.md` |
| Risk register | Markdown or CSV | `risk-register.md` |
| Architecture decision record | Markdown | `adr-<decision-topic>.md` |

## Assigned Agent

`02-agents/delivery-requirements-agent.md`

## Quality Expectations

- PRD must link to strategy artifact or OKR
- User stories must follow "As a [user], I want [goal], so that [reason]" format
- Acceptance criteria must be testable and unambiguous
- Risk register must name owner and mitigation for each item

## Default agent jobs

- requirement draft
- epic breakdown
- acceptance criteria generation
- risk register update
