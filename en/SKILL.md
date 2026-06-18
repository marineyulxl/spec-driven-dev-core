---
name: spec-driven-dev-core
description: >-
  Spec-driven project docs: single frontend (pages+cross-cutting) or single
  backend (foundation+modules), optional multi-repo linking; one capability
  one doc, CHANGELOG, hub. Use when creating/updating docs/, DOCS-GUIDE,
  reorganizing documentation for any web app, admin UI, or API service.
---

# Spec-Driven Dev Core

Drive development and maintenance with **spec documents**: **code changed → update the matching spec → add a `CHANGELOG` entry**.

Works for **single-end and multi-end** projects. Identify the project type first, then use the matching folders—you do not need both Frontend and Backend directory sets in one project.

---

## 0. Project type (decide before choosing folders)

| Type | Typical project | Use under `docs/` | Do not use |
|------|-----------------|-------------------|------------|
| **Single-end Frontend** | Marketing site, H5, admin console, SPA | `pages/` + `cross-cutting/` | `modules/`, `foundation/` |
| **Single-end Backend** | REST API, BFF, microservice | `modules/` + `foundation/` | `pages/`, `cross-cutting/` |
| **Multi-end / Monorepo** | Web + API + Admin in one or many repos | Each subproject picks **one row above** | Force the other half into a single-end project |

Single-end projects still follow: separate **business specs** (`pages/` or `modules/`) from **mechanism specs** (`cross-cutting/` or `foundation/`), and **one capability = one primary doc**.

---

## 1. Two spec layers (same rules for single- or multi-end)

```text
Business entry spec       Mechanism / infrastructure spec
────────────────────────────────────────────────────────────
Frontend: pages/          Frontend: cross-cutting/
Backend:  modules/        Backend:  foundation/
```

| Business spec | What to write |
|---------------|---------------|
| `pages/*` | Routes, page structure, key files, data flow, integration notes |
| `modules/*` | Routes/API domains, contracts, data models, integration examples |

| Mechanism spec | What to write |
|----------------|---------------|
| `cross-cutting/*` | App-wide UI: i18n, client auth, table patterns, client analytics, etc. |
| `foundation/*` | App-wide API: layering, response format, DB, server auth, etc. |

**Hub (index, as needed):**

| Project | Recommended hub |
|---------|-----------------|
| Multi-page Frontend | `pages/<main>.md` |
| Frontend focused on few modules | `architecture.md` or `pages/index.md` |
| Backend | `architecture.md` (route table + layer index) |

---

## 2. Standard `docs/` layout

### Single-end Frontend (minimal)

```text
docs/
├── README.md
├── DOCS-GUIDE.md
├── CHANGELOG.md
├── pages/
└── cross-cutting/
```

### Single-end Backend (minimal)

```text
docs/
├── README.md
├── DOCS-GUIDE.md
├── CHANGELOG.md
├── architecture.md      # recommended
├── modules/
└── foundation/
```

### Multi-end (one layout per subproject, same as above)

Optional repo-root `docs/`: deploy guides, cross-end FAQ (`*-knowledge.md`), `plans/archive/`, `summary/`.  
These **do not replace** spec bodies inside each subproject.

During migration, keep `features/README.md` as a redirect only—**do not maintain two copies long term**.

---

## 3. Core rules

### 3.1 One business capability = one primary spec

| Action | Practice |
|--------|----------|
| Iterate same capability | **Edit** existing `pages/` or `modules/` file |
| New capability | New doc + update hub + one line in `README` |
| Each delivery | 1–3 lines in `CHANGELOG.md`, **link only to the primary spec** |

Do not create `xxx-v2.md` or `xxx-notes.md` for the same capability.

### 3.2 What belongs where

| Directory | Write | Do not write |
|-----------|-------|--------------|
| `pages/*` | Routes, files, data flow, integration | Full copy of cross-cutting content |
| `cross-cutting/*` | App-wide UI conventions | Page-specific business |
| `modules/*` | APIs, contracts, schema | Full copy of foundation content |
| `foundation/*` | Layers, responses, DB, auth | Business field tables |
| Implementation plans | **Before** delivery | After delivery—archive, not live spec |

### 3.3 Large pages / modules

- Frontend: **hub + topic** (e.g. `pages/home.md` + `pages/home-<section>.md`)
- Backend: keep **one** `modules/<name>.md` with sections; new file only for a **new business domain**

---

## 4. Cross-repo / cross-subproject links (**optional**, multi-end only)

When Frontend and Backend live in separate repos (or monorepo subprojects), the same capability may have one spec each, linked by **relative paths**.

Single-end projects **do not need** a “three-end mapping table” or a separate integration doc set.

---

## 5. Workflow after code changes

```text
1. CHANGELOG (required)
2. Confirm: single-end Frontend / single-end Backend / multi-end
3. Business (pages or modules) vs mechanism (cross-cutting or foundation)
4. Edit only the matching doc; multi-end → one per subproject + links
5. Update hub if routes/menus changed
6. Update README only when adding a new spec file
```

### Decision tree

```text
Code changed
  ├─ Single-end Frontend?
  │    ├─ Page / route?        → pages/xxx.md
  │    └─ App-wide UI rule?   → cross-cutting/xxx.md
  ├─ Single-end Backend?
  │    ├─ API domain?          → modules/xxx.md
  │    └─ Layer / DB / auth?   → foundation/xxx.md
  ├─ Same capability multi-end? → one spec per end + relative links (optional)
  ├─ New capability?           → new spec + hub + README
  └─ Post-mortem worth saving?  → summary/ (optional)
```

---

## 6. Agent checklist

1. Determine **single-end Frontend / single-end Backend / multi-end**—do not assume monorepo
2. Read existing `docs/` and `DOCS-GUIDE.md` (or create minimal set for that type)
3. Use [templates.md](templates.md) to **update** primary specs—avoid duplicates
4. Sync hub and `CHANGELOG`; add cross-project links only for multi-end
5. Do not maintain both “plans” and “live specs” as parallel sources of truth

---

## 7. Reference

- Doc templates: [templates.md](templates.md)
