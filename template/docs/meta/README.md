# 文档维护规范
<!-- 状态: active | 最后验证: 2026-05-14 -->

> 面向 AI Agent 和开发者。本文档体系规范跨项目通用，应用框架后不应修改。

---

## 文档结构

```text
project/
├── README.md                    ← [人类入口] 项目概述、快速开始
├── AGENTS.md                    ← [AI 入口] 编码规范、已知陷阱
├── CLAUDE.md                    ← [Claude 指针] 纯指针→AGENTS.md
├── docs/
│   ├── ARCHITECTURE.md          ← [宪法] 架构分层、数据流、依赖规则
│   ├── reference/               ← [速查表] 纯表格（配置/API/CLI）
│   │   └── README.md            ← 索引
│   ├── guides/                  ← [操作手册] 任务驱动步骤
│   │   └── README.md            ← 索引
│   ├── examples/                ← [代码示例] 独立可运行
│   │   └── README.md            ← 索引
│   ├── decisions/               ← [决策] 架构决策记录
│   │   └── README.md            ← 索引
│   ├── history/                 ← [归档] 冻结内容
│   │   └── .gitkeep
│   └── meta/                    ← [元规则] 本文
│       └── README.md            ← 你在这里
└── CHANGELOG.md                 ← [发布历史] 版本变更记录
```

## 文档状态标记

所有文档 H1 标题后必须包含状态标记：

```markdown
# 文档标题
<!-- 状态: active | draft | deprecated | archived -->
<!-- 最后验证: YYYY-MM-DD -->
```

**状态说明**:
| 状态 | 含义 | 操作 |
|:---|:---|:---|
| `active` | 当前有效 | 正常维护 |
| `draft` | 草稿，未审核 | 完成后设 active |
| `deprecated` | 已弃用，保留参考 | 添加指向替代文档的链接 |
| `archived` | 已归档，不可编辑 | 冻结 |

---

## ⚖️ 权威矩阵（冲突解决）

当不同文档信息冲突时：

### 事实可靠性链（技术问题："这个参数叫什么"）
```
源码 > ARCHITECTURE.md > reference > decisions > AGENTS.md > guides > history/
```

### 操作优先级链（行为指令："我该怎么做"）
```
AGENTS.md > guides > ARCHITECTURE.md > decisions > reference > history/
```

### 冲突处理
1. 同一维度冲突 → 用对应链
2. 跨维度冲突 → **询问人类**，不猜测
3. 信息不足 → **询问人类**，不自行创建规则

---

## 📋 内容契约

> 核心原则：**每类信息只有一个存放点。**

| 文档 | ✅ 负责 | ❌ 不负责 | 指向 |
|:---|:---|:---|:---|
| `README.md` | 项目概述、快速开始、技术栈枚举 | 架构说明、API 细节、编码规范 | ARCHITECTURE.md / reference / AGENTS.md |
| `AGENTS.md` | 权威矩阵、编码规范、已知陷阱 | 技术描述、操作步骤、代码示例 | ARCHITECTURE.md / guides / examples |
| `ARCHITECTURE.md` | 分层架构、数据流、依赖规则、设计陷阱 | 编码陷阱、操作步骤、API 列表 | AGENTS.md / reference / guides |
| `docs/reference/` | 配置项、API 签名、CLI 命令（纯表格） | 教程、使用说明、设计理由 | ARCHITECTURE.md / guides |
| `docs/guides/` | 任务步骤、命令示例、工作流 | 架构说明、完整规范、代码示例 | ARCHITECTURE.md / reference / examples |
| `docs/examples/` | 独立可运行示例、最佳实践 | 大型项目源码、参考文档 | reference / guides |
| `docs/decisions/` | 重大架构决策记录 | 日常代码改动记录 | git log |
| `CHANGELOG.md` | 版本变更、发布历史 | 操作指南、架构决策 | guides / decisions |

**关键规则**：同一信息出现在多处 → 提取到权威源，其余位置用 `@see` 引用。

---

## 🔗 分级复制规则

| 级别 | 名称 | 标注格式 | 用途 | 维护要求 |
|:---:|:---|:---|:---|:---|
| **L1** | 零复制 | `@see path/to/file` | 默认策略 | 链接失效时更新 |
| **L2** | 摘要复制 | `@summary from:path` + 1-3 行关键信息 | 快速参考 | 源变更时更新摘要 |
| **L3** | 快照复制 | `@snapshot from:path verified:YYYY-MM-DD` + 完整内容 | 稳定规范 | 每 3 个月验证一次 |

**禁止行为**：
- ❌ L1 文件中复制其他文件内容
- ❌ 未标注来源的复制内容
- ❌ L3 快照超过 3 个月未验证

---

## 📝 文档变更追踪

### 代码变更 → 文档更新映射

| 代码变更类型 | 更新位置 | 优先级 |
|:---|:---|:---:|
| 新增/删除源文件 | `ARCHITECTURE.md` § 目录结构 | 🔴 高 |
| 新增/修改配置字段 | `reference/config.md` | 🔴 高 |
| 新增/修改 API 端点 | `reference/api.md` | 🔴 高 |
| 编码实践陷阱 | `AGENTS.md` § 已知陷阱 | 🟡 中 |
| 架构设计陷阱 | `ARCHITECTURE.md` § 已知陷阱 | 🟡 中 |
| 架构分层变更 | `ARCHITECTURE.md` § 分层/依赖 | 🔴 高 |
| 重大架构决策 | `decisions/` 新建记录 | 🟡 中 |
| 新增工作流 | `guides/` 新建指南 | 🟡 中 |
| 发布版本 | `CHANGELOG.md` | 🟡 中 |

### 提交前检查清单

- [ ] `ARCHITECTURE.md` 目录结构与源码实际目录一致
- [ ] `reference/` 表格与代码一致（若修改了 API 或配置）
- [ ] `AGENTS.md` § 已知陷阱 与 `ARCHITECTURE.md` § 已知陷阱 无重叠
- [ ] 所有内部链接有效（相对路径）
- [ ] 所有 `@see` / `@summary from:` / `@snapshot from:` 指向有效位置
- [ ] 未在多处重复描述同一事实（除 L2/L3 允许外）
- [ ] 新增架构决策记录已编号并添加到 `decisions/README.md` 索引
- [ ] `CHANGELOG.md` 已更新（若涉及用户可见变更）

---

## 🛡️ 健康检查清单（每季度运行）

- [ ] 所有 `@see` 链接是否仍然有效？
- [ ] 所有 L3 快照的 `verified` 日期是否 ≤ 3 个月？
- [ ] `ARCHITECTURE.md` 目录结构与源码实际目录是否一致？
- [ ] `README.md` 中的文档导航表是否仍然完整？
- [ ] `AGENTS.md` 与 `ARCHITECTURE.md` 之间是否有内容重复？
- [ ] `CHANGELOG.md` 最后更新日期是否 ≤ 30 天？

---

**最后更新**: <!-- FILL: YYYY-MM-DD -->
