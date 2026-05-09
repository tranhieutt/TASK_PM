# Lessons

Record corrected rules after mistakes or repeated errors. One entry per pattern.

---

## Entry Format

```
### YYYY-MM-DD — <pattern name>
- mistake: what went wrong
- corrected rule: what to do instead
- trigger: situation that activates this rule
```

---

### 2026-05-09 — Workspace started without operational files

- mistake: `run-log.md` and `lessons.md` referenced in CLAUDE.md but not created at init
- corrected rule: create `run-log.md`, `lessons.md`, and `naming-conventions.md` before first task run
- trigger: any new TASK Framework workspace initialization

### 2026-05-09 — Agent definitions missing at launch

- mistake: `02-agents/` only contained a template with no real agents defined
- corrected rule: define at least one agent per active domain before assigning tasks
- trigger: when a topic is activated and no agent exists for it
