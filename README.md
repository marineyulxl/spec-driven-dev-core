# spec-driven-dev-core

规定项目 `docs/` 的目录结构、每篇 spec 写什么，以及改代码后该更新哪一篇。

把**业务能力**与**全项目机制**分开维护；一个能力一篇主 spec；变更记在 `CHANGELOG`。适用于任意技术栈，单体、多包、Monorepo 按需取半套结构即可。

---

## 这是什么？

一套**可复用的文档分层与维护规则**，不是某个项目的文档内容。

| 原则 | 含义 |
|------|------|
| **业务 vs 机制** | 业务能力写一处；全项目共用的约定（鉴权、响应格式、i18n 等）另写一处 |
| **一个能力一篇 spec** | 迭代改原文 + CHANGELOG，不为同一件事再开 `v2`、补充说明 |
| **Hub 索引** | 条目多了用 `architecture.md` 或主入口页串联，不靠编号猜顺序 |
| **按需取半套** | 只有 UI/页面侧 → 用 Frontend 半套；只有服务/接口侧 → 用 Backend 半套 |

目录名（`pages/`、`modules/` 等）是**约定俗成的占位符**，可按项目习惯微调，但职责分离不变。

---

## 它做什么

- 划分 `docs/` 目录：业务 spec（`pages/` 或 `modules/`）+ 机制 spec（`cross-cutting/` 或 `foundation/`）
- 提供每类文档写什么、写多少的模板
- 规定改代码后更新哪一篇、如何在 `CHANGELOG` 里记录
- 多包 / 多端时，各子项目各管各的 spec，需要则互链

---

## 适用哪些项目？

**都适用（取需要的半套即可）：**

| 项目形态 | 通常用 |
|----------|--------|
| 网站、SPA、管理后台、移动端 H5 | `pages/` + `cross-cutting/` |
| REST/GraphQL API、BFF、微服务、后台任务服务 | `modules/` + `foundation/` |
| 全栈或多包仓库 | 每个包按上表**各管各的** `docs/` |
| 库/SDK（对外是 API） | 偏 Backend 半套；若有示例 UI 再补 Frontend 半套 |

**不必强行使用：**

- 极小 demo（根目录一个 README 够用）
- 已有文档体系且运转良好
- 纯一次性脚本、无持续维护需求

---

## 单端 vs 多端

- **单端**（最常见）：只建自己需要的那一半目录，不必凑齐「完整模板」
- **多端 / 多包**（可选）：各子项目仍按单端规则维护；需要时用相对路径互链同一业务能力
- 仓库根 `docs/` 可放部署、跨包 FAQ、归档计划——**不替代**各子项目内的 spec 正文

---

## 对 Agent 做什么？

- 先判断项目类型（单端 Frontend / 单端 Backend / 多包），**不默认** Monorepo 或多端
- 读现有 `docs/` 与 `DOCS-GUIDE.md`，无则按类型创建最小集
- 用 [templates.md](./templates.md) **更新**主 spec，避免 duplicate
- 实施计划交付后**归档**，不当长期 spec 维护

---

## 本目录文件

| 文件 | 用途 |
|------|------|
| [SKILL.md](./SKILL.md) | Agent 主指令（完整规则与决策树） |
| [templates.md](./templates.md) | 可复制文档模板 |
| README.md | 本文件 |
| [en/](./en/) | 英文版（SKILL / templates / README） |

## 快速对照

**有页面 / UI / 路由的一侧**

```text
改某个页面或功能入口  →  pages/xxx.md
改全项目 UI/客户端机制  →  cross-cutting/xxx.md
每次交付               →  CHANGELOG + 链到上面一篇
```

**有接口 / 服务域的一侧**

```text
改某个业务域或接口组    →  modules/xxx.md
改分层、DB、鉴权等基建  →  foundation/xxx.md
每次交付               →  CHANGELOG + 链到上面一篇
```

**多包 / 多端**：各包按上表维护；同一能力需要对照时，在 spec 里互链即可。
