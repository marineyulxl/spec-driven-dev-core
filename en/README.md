# spec-driven-dev-core

**Generic** project documentation conventions: organize `docs/` with **specs** so everyone knows **which doc to edit after a code change**.

- Not tied to any repo, industry, or stack
- Works for single-end, multi-end, single-package, and monorepo setups
- For **Cursor Agent** execution and **developers** aligning on maintenance habits

Core loop: **code changed → update the matching spec → add a `CHANGELOG` entry**.

---

## What is this?

A **reusable** doc layering and maintenance rule set—not the documentation content of any one project.

| Principle | Meaning |
|-----------|---------|
| **Business vs mechanism** | Business capabilities in one place; app-wide rules (auth, response format, i18n, etc.) elsewhere |
| **One capability, one spec** | Edit in place + CHANGELOG; no `v2` or “supplement” docs for the same thing |
| **Hub index** | When entries grow, use `architecture.md` or a main entry doc—don’t rely on numbered order |
| **Use half the layout** | UI/surface only → Frontend half; services/APIs only → Backend half |

Folder names (`pages/`, `modules/`, etc.) are **conventional placeholders**. Rename if your project prefers, but keep the separation of concerns.

---

## What problems does it solve?

Common pain points at any scale:

- **Implementation-order numbering** (`01`, `02`…)—unclear which doc to read later
- **One feature split across files** with no index
- **Same capability** duplicated in plans, features, and CHANGELOG
- **Business details** mixed with **app-wide mechanics** in one file

With multiple apps or packages, specs for the **same capability** often fail to line up.

This skill answers: **where to write, how much to write, when to edit instead of creating a new file**.

---

## What projects fit?

**All of these (use only the half you need):**

| Shape | Typical layout |
|-------|----------------|
| Sites, SPAs, admin consoles, mobile H5 | `pages/` + `cross-cutting/` |
| REST/GraphQL APIs, BFFs, microservices, worker services | `modules/` + `foundation/` |
| Full-stack or multi-package repos | Each package owns its `docs/` per row above |
| Libraries / SDKs (API surface) | Mostly Backend half; add Frontend half if you ship example UI |

**Skip when:**

- Tiny demo (one root README is enough)
- You already have a doc system that works
- One-off scripts with no ongoing maintenance

---

## Single-end vs multi-end

- **Single-end** (most common): create only the half you need—don’t fill out a “full template”
- **Multi-end / multi-package** (optional): each subproject follows single-end rules; link specs with relative paths when the same capability spans packages
- Repo-root `docs/` may hold deploy guides, cross-package FAQ, archived plans—**does not replace** spec bodies inside each subproject

---

## What Agent does

- Detect project type (single-end Frontend / single-end Backend / multi-package)—**do not assume** monorepo or multi-end
- Read existing `docs/` and `DOCS-GUIDE.md`, or bootstrap a minimal set for that type
- Use [templates.md](./templates.md) to **update** primary specs—avoid duplicates
- **Archive** implementation plans after delivery; don’t maintain them as live specs

---

## Files in this folder

| File | Purpose |
|------|---------|
| [SKILL.md](./SKILL.md) | Agent instructions (full rules and decision tree) |
| [templates.md](./templates.md) | Copy-paste doc templates |
| README.md | This file (for humans) |
| [../README.md](../README.md) | Chinese version |

---

## Using in Cursor

1. Add this directory to Agent’s skills path (Chinese: repo root; English: `en/`)
2. When the task is docs structure or module specs, Agent reads **SKILL.md**
3. Optionally paste a short decision tree into the project’s `docs/DOCS-GUIDE.md`

---

## Quick reference

**Surface with pages / UI / routes**

```text
Page or feature entry     →  pages/xxx.md
App-wide UI / client rules →  cross-cutting/xxx.md
Each delivery             →  CHANGELOG + link to the doc above
```

**Surface with APIs / service domains**

```text
Business domain or API group  →  modules/xxx.md
Layers, DB, auth, infra       →  foundation/xxx.md
Each delivery                 →  CHANGELOG + link to the doc above
```

**Multi-package / multi-end**: each package follows its table; link specs when the same capability spans packages.
