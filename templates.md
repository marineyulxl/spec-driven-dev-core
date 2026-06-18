# Spec-Driven Dev Core — 模板

## Frontend — `pages/xxx.md`

```markdown
# 页面名

> **路由** `...` · 一句话说明

## 关键文件
| 文件 | 职责 |

## 数据流
（一句话 + 路径）

## 依赖的横切能力
- [../cross-cutting/yyy.md](../cross-cutting/yyy.md)

## Backend / 联调
- [../../<api-service>/docs/modules/xxx.md](../../<api-service>/docs/modules/xxx.md)

## 变更记录
见 [CHANGELOG.md](../CHANGELOG.md)
```

## Backend — `modules/xxx.md`

```markdown
# Xxx API

> **业务模块** · 一句话说明

## 路由表
## 关键文件
## 数据模型
## 请求契约
## 本地联调
## 相关文档
- Frontend：[../../<web-app>/docs/pages/...](...)
- Admin：[../../<admin-app>/docs/pages/...](...)
- Foundation：[../foundation/...](...)
```

## Frontend — `cross-cutting/xxx.md`

```markdown
# 机制名

> **横切能力** · 影响范围

（约定、关键文件、示例；不写单页业务。链到 pages hub。）
```

## Backend — `foundation/xxx.md`

```markdown
# 机制名

> **基础设施** · 业务示例见 [modules/xxx.md](../modules/xxx.md)

（分层职责、约定；不写具体业务字段表。）
```

## Hub — `architecture.md`

```markdown
# 架构总览

## 路由 / 菜单索引
## 分层与横切索引
## 跨子项目 spec 映射（若有）
## 新增模块检查清单
```

## Hub — `pages/<main>.md`（Web 类 Frontend）

```markdown
# 主页面 / 工作台

## 区块或功能清单
## 数据流
## 依赖横切（链接）
## 专题 spec（链接）
```

## CHANGELOG 条目

```markdown
## YYYY-MM-DD

- **做了什么**：一句话。详见 [`pages/xxx.md`](pages/xxx.md) / [`modules/xxx.md`](modules/xxx.md)。
```

## `DOCS-GUIDE.md` 最小骨架

```markdown
# 文档维护指南

本子项目类型：Frontend | Backend

- 改完代码 → CHANGELOG + 对应 spec 一篇
- Frontend：`pages/` + `cross-cutting/`
- Backend：`modules/` + `foundation/`
- 新能力 → 新建 spec + hub；同能力 → 只修订，不新建
```

## 子项目类型速查

| 类型 | 使用目录 | Hub | 业务 spec | 机制 spec |
|------|----------|-----|-----------|-----------|
| **单端 Frontend** | 仅 Frontend 半套 | `pages/<main>.md` 或 `architecture.md` | `pages/` | `cross-cutting/` |
| **单端 Backend** | 仅 Backend 半套 | `architecture.md` | `modules/` | `foundation/` |
| 访客 Web（多端之一） | Frontend 半套 | `pages/<main>.md` | `pages/` | `cross-cutting/` |
| Admin（多端之一） | Frontend 半套 | `architecture.md` | `pages/` | `cross-cutting/` |
| API（多端之一） | Backend 半套 | `architecture.md` | `modules/` | `foundation/` |

单端项目**只创建本行对应的两列目录**，不必凑齐整表。
