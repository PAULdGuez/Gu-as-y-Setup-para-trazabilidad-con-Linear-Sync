# Agent Configuration — GOJI Technologies

## Git Setup (once per repo)

```bash
git config user.name "Your Name"
git config user.email "your-linear-email@company.com"
```

## Branches

- **Odoo.sh repos:** work directly on `staging`. Never create remote branches (each remote branch incurs cost).
- **Other repos:** branches are fine — use Linear's suggested format: `name/goj-XXX-description`.

## Commits

- Always include a Linear identifier: `feat: description [GOJ-XXX]`
- **One identifier per commit.** Never write `[GOJ-100] [GOJ-200]` in the same commit.
- Never invent identifiers — use the one assigned by Linear.
- Prefixes: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`

## Push

- Push at least once a day to register activity.

## Linear States

- Move to **Done** directly when finished. Do not stop at "In Review".
- **Never reopen a Done task.** If adjustments are needed, create a new issue with an explicit title (e.g., `fix: adjust validation from GOJ-241`). Use the new identifier in commits.

## Hour Tracking

- **Non-epic tasks:** hours = number of commits × 0.2h (default, admin-configurable).
- **Epics:** hours = `epic: done` timestamp − `epic: start` timestamp.
- To request a correction, leave a comment in the Odoo daily summary chatter (while in Draft state).

## Epic Markers (@lead responsibility)

Before dispatching workers:
```
git commit --allow-empty -m "epic: start [GOJ-XXX]"
git push
```

After all workers finish:
```
git commit --allow-empty -m "epic: done [GOJ-XXX]"
git push
```

- Sub-issue commits use their own identifier `[GOJ-YYY]`, not the parent epic's.
- If a worker fails, wait for resolution before committing `epic: done`.

## beads ↔ Linear Sync (@lead responsibility)

- Every beads issue must have a mirror in Linear (1:1).
- Linear is the source of truth for timesheets and Odoo traceability.
- Do not create Linear issues until ready to dispatch workers.
- Epic structure must match:

```
beads:                        Linear:
itgoji-abc (epic)        ←→  GOJ-100 (parent issue)
  itgoji-abc.1 (task 1)  ←→  GOJ-101 (sub-issue)
  itgoji-abc.2 (task 2)  ←→  GOJ-102 (sub-issue)
```

## Quick Reference

| Action | Rule |
|--------|------|
| Commit format | `feat: description [GOJ-XXX]` (1 identifier) |
| Odoo.sh branch | Work on `staging`, no remote branches |
| Finish a task | Move to "Done" in Linear |
| Need to fix a Done task | New issue, new identifier |
| Hour adjustment | Comment on Odoo daily summary chatter (Draft state) |
| View timesheets | Odoo → Project → Linear Sync → Timesheets → My Summaries |
