---
name: spec-driven-dev-core
description: >-
  Spec-driven project docs: single frontend (pages+cross-cutting) or single
  backend (foundation+modules), optional multi-repo linking; one capability
  one doc, CHANGELOG, hub. Use when creating/updating docs/, DOCS-GUIDE,
  reorganizing documentation for any web app, admin UI, or API service.
---

# Spec-Driven Dev Core

以**规格文档（spec）**驱动开发与维护：**代码改完 → 更新对应 spec → `CHANGELOG` 记一条**。

**单端、多端都适用。** 先判断项目类型，再选用对应目录；不必同时具备 Frontend 与 Backend 两套文件夹。

---

## 0. 项目类型（先判断再用哪套目录）

| 类型 | 典型项目 | 使用的 `docs/` 目录 | 不用 |
|------|----------|---------------------|------|
| **单端 Frontend** | 官网、小程序 H5、Admin 控制台、SPA | `pages/` + `cross-cutting/` | `modules/`、`foundation/` |
| **单端 Backend** | REST API、BFF、微服务 | `modules/` + `foundation/` | `pages/`、`cross-cutting/` |
| **多端 / Monorepo** | Web + API + Admin 等同仓或多仓 | 各子项目按上两行 **各取所需** | 在单端项目里硬塞另一套目录 |

单端项目同样遵守：**业务 spec**（`pages/` 或 `modules/`）与 **机制 spec**（`cross-cutting/` 或 `foundation/`）分离，**一个能力一篇主文档**。

---

## 1. 两类 spec 职责（与是否多端无关）

```text
业务入口 spec          机制 / 基建 spec
─────────────────────────────────────────────
Frontend: pages/       Frontend: cross-cutting/
Backend:  modules/     Backend:  foundation/
```

| 业务 spec | 写什么 |
|-----------|--------|
| `pages/*` | 路由、页面结构、关键文件、数据流、联调要点 |
| `modules/*` | 路由/接口域、契约、数据模型、联调示例 |

| 机制 spec | 写什么 |
|-----------|--------|
| `cross-cutting/*` | 全站 UI 机制：i18n、客户端鉴权、表格模式、埋点客户端等 |
| `foundation/*` | 全站 API 机制：分层约定、统一响应、DB、服务端鉴权等 |

**Hub（索引，按需）：**

| 项目 | 推荐 hub |
|------|----------|
| 多页面 Frontend | `pages/<main>.md` |
| 单模块为主的 Frontend | `architecture.md` 或一篇 `pages/index.md` |
| Backend | `architecture.md`（路由表 + 分层索引） |

---

## 2. `docs/` 标准布局

### 单端 Frontend（最小集）

```text
docs/
├── README.md
├── DOCS-GUIDE.md
├── CHANGELOG.md
├── pages/
└── cross-cutting/
```

### 单端 Backend（最小集）

```text
docs/
├── README.md
├── DOCS-GUIDE.md
├── CHANGELOG.md
├── architecture.md      # 推荐
├── modules/
└── foundation/
```

### 多端（每个子项目各自一份，结构同上）

仓库根 `docs/` 可选：部署、跨端 FAQ（`*-knowledge.md`）、`plans/archive/`、summary/。  
**不替代**各子项目内的 spec 正文。

文档迁移期可临时保留 `features/README.md` 作重定向；**不要长期双写**。

---

## 3. 核心规则

### 3.1 一个业务能力 = 一篇主 spec

| 动作 | 做法 |
|------|------|
| 迭代同一能力 | **修订**已有 `pages/` 或 `modules/` 文件 |
| 全新能力 | 新建一篇 + 更新 hub + `README` 加一行 |
| 每次交付 | `CHANGELOG.md` 1～3 条，**只链主 spec** |

禁止：同能力新建 `xxx-v2.md`、`xxx-补充.md`。

### 3.2 写什么、不写什么

| 目录 | 写 | 不写 |
|------|-----|------|
| `pages/*` | 路由、文件、数据流、联调 | 全文复制 cross-cutting 内容 |
| `cross-cutting/*` | 全站 UI 约定 | 单页独有业务 |
| `modules/*` | 接口、契约、表结构 | 全文复制 foundation 内容 |
| `foundation/*` | 分层、响应、DB、鉴权 | 具体业务字段表 |
| 实施计划 | 实施**前** | 交付后归档，不当长期 spec |

### 3.3 复杂页面 / 大模块

- Frontend：**hub + 专题**（如 `pages/home.md` + `pages/home-<section>.md`）
- Backend：大模块仍**一篇** `modules/<name>.md`，文内分节；仅**新业务域**才新开文件

---

## 4. 跨仓库 / 跨子项目链接（**可选**，仅多端时）

存在独立 Frontend 与 Backend 仓库（或 monorepo 多子项目）时，**同一业务能力**可在各方各一篇 spec，用**相对路径**互链。

单端项目**无需**「三端映射表」，也无需为联调单独再写一套文档。

---

## 5. 改完代码后的工作流

```text
1. CHANGELOG（必做）
2. 确认单端 Frontend / 单端 Backend / 多端中的哪一个
3. 改 pages 或 modules（业务）还是 cross-cutting 或 foundation（机制）
4. 只改对应一篇；多端则各子项目各一篇并互链
5. hub 有变则更新
6. README 仅在新增 spec 文件时加一行
```

### 决策树

```text
改完了代码
  ├─ 单端 Frontend？
  │    ├─ 某页 / 某路由？  → pages/xxx.md
  │    └─ 全站 UI 机制？   → cross-cutting/xxx.md
  ├─ 单端 Backend？
  │    ├─ 某接口域？       → modules/xxx.md
  │    └─ 分层/DB/鉴权？   → foundation/xxx.md
  ├─ 多端同一能力？        → 各端各一篇 + 相对链接（可选）
  ├─ 新能力？              → 新建 spec + hub + README
  └─ 踩坑复盘？            → summary/（可选）
```

---

## 6. Agent 执行清单

1. 判断**单端 Frontend / 单端 Backend / 多端**，勿默认 monorepo
2. 读取现有 `docs/`、`DOCS-GUIDE.md`（无则按类型创建最小集）
3. 用 [templates.md](templates.md) **更新**主 spec，避免 duplicate
4. 同步 hub、`CHANGELOG`；多端时才补跨项目链接
5. 不维护「计划」与「现行 spec」两套正文

---

## 7. 参考

- 文档模板：[templates.md](templates.md)
