# Spec-Driven Dev Core — Templates

## Frontend — `pages/xxx.md`

```markdown
# Page name

> **Route** `...` · One-line summary

## Key files
| File | Role |

## Data flow
(One sentence + paths)

## Cross-cutting dependencies
- [../cross-cutting/yyy.md](../cross-cutting/yyy.md)

## Backend / integration
- [../../<api-service>/docs/modules/xxx.md](../../<api-service>/docs/modules/xxx.md)

## Change log
See [CHANGELOG.md](../CHANGELOG.md)
```

## Backend — `modules/xxx.md`

```markdown
# Xxx API

> **Business module** · One-line summary

## Route table
## Key files
## Data model
## Request contract
## Local integration
## Related docs
- Frontend: [../../<web-app>/docs/pages/...](...)
- Admin: [../../<admin-app>/docs/pages/...](...)
- Foundation: [../foundation/...](...)
```

## Frontend — `cross-cutting/xxx.md`

```markdown
# Mechanism name

> **Cross-cutting** · Scope of impact

(Conventions, key files, examples; no page-specific business. Link to pages hub.)
```

## Backend — `foundation/xxx.md`

```markdown
# Mechanism name

> **Infrastructure** · Business example in [modules/xxx.md](../modules/xxx.md)

(Layer responsibilities and conventions; no business field tables.)
```

## Hub — `architecture.md`

```markdown
# Architecture overview

## Route / menu index
## Layer and cross-cutting index
## Cross-subproject spec map (if any)
## New module checklist
```

## Hub — `pages/<main>.md` (web-style Frontend)

```markdown
# Main page / dashboard

## Sections or features
## Data flow
## Cross-cutting links
## Topic specs (links)
```

## CHANGELOG entry

```markdown
## YYYY-MM-DD

- **What changed**: One sentence. See [`pages/xxx.md`](pages/xxx.md) / [`modules/xxx.md`](modules/xxx.md).
```

## `DOCS-GUIDE.md` minimal skeleton

```markdown
# Documentation guide

Subproject type: Frontend | Backend

- After code changes → CHANGELOG + one matching spec
- Frontend: `pages/` + `cross-cutting/`
- Backend: `modules/` + `foundation/`
- New capability → new spec + hub; same capability → edit only, do not add a new file
```

## Project type cheat sheet

| Type | Directories | Hub | Business spec | Mechanism spec |
|------|-------------|-----|---------------|----------------|
| **Single-end Frontend** | Frontend half only | `pages/<main>.md` or `architecture.md` | `pages/` | `cross-cutting/` |
| **Single-end Backend** | Backend half only | `architecture.md` | `modules/` | `foundation/` |
| Public web (one of multi-end) | Frontend half | `pages/<main>.md` | `pages/` | `cross-cutting/` |
| Admin (one of multi-end) | Frontend half | `architecture.md` | `pages/` | `cross-cutting/` |
| API (one of multi-end) | Backend half | `architecture.md` | `modules/` | `foundation/` |

For single-end projects, **create only the two columns for your row**—you do not need the full table.
