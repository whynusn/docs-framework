# 文档维护规范

> 面向 AI Agent 和开发者。描述本文档体系的文档结构、权威约定和同步规则。

---

## 文档结构

```text
project/
├── README.md                    ← [人类入口] 项目概述、快速开始
├── AGENTS.md                    ← [AI 入口] 编码规范、已知陷阱（唯一规则源）
├── CLAUDE.md                    ← [Claude 指令] 纯指针→AGENTS.md（零重复内容）
├── docs/
│   ├── ARCHITECTURE.md          ← [宪法] 架构分层、数据流、依赖规则
│   ├── reference/               ← [速查表] 纯表格（配置/API/组件/指标）
│   ├── guides/                  ← [操作手册] 任务驱动的步骤指导
│   ├── examples/                ← [代码示例] 独立可运行的示例
│   ├── decisions/               ← [ADR] 架构决策记录（按编号索引）
│   ├── history/                 ← [归档] 历史文档（冻结，不新增）
│   └── meta/                    ← [元规则] 本文（文档体系规范）
├── CHANGELOG.md                 ← [发布历史] 版本变更记录
└── proposals/                   ← [RFC/提案] （可选）架构提案和征求意见
```

---

## ⚖️ 权威矩阵（冲突解决）

当不同文档给出相反信息时，使用这两个链来判断优先级。

### 维度 A：事实可靠性链（信息准确度优先）

**用于：代码/架构/配置等技术事实冲突**

```
源码 > ARCHITECTURE.md > reference > decisions/ADR > AGENTS.md > guides > history/
```

**含义**：
- **源码** — 终极真相，不可伪造
- **ARCHITECTURE.md** — 架构设计意图的权威描述
- **reference** — 具体数值（配置项、API 签名）
- **decisions** — 决策的"为什么"
- **AGENTS.md** — 编码陷阱（编码层面，非事实）
- **guides** — 示例（可能过时）
- **history** — 已归档内容

**应用**：
- 源码与 ARCHITECTURE.md 不一致 → 信源码（docs 过期）
- reference 与源码不一致 → 信源码（参考表过期）
- guides 与 ARCHITECTURE.md 矛盾 → 信 ARCHITECTURE.md

### 维度 B：操作优先级链（行为合规性优先）

**用于：规范/禁忌/工作流指令冲突**

```
AGENTS.md > guides > ARCHITECTURE.md > decisions > reference > history/
```

**含义**：
- **AGENTS.md** — 编码规范和禁忌（必须遵守）
- **guides** — 推荐的工作流
- **ARCHITECTURE.md** — 架构约束条件
- **decisions** — 背景信息
- **reference** — 执行手段
- **history** — 已过期的做法

**应用**：
- AGENTS.md 禁止某操作，guide 建议这样做 → 遵守 AGENTS.md
- 架构规则与 guide 冲突 → 查 AGENTS.md 是否有明确规则；没有则遵守架构规则

### 维度 C：跨维度冲突处理

**事实链和操作链给出相反建议时**：

1. 同一维度内冲突 → 使用对应的链
2. 跨维度冲突（罕见）→ **询问人类，不要自行判断**
3. 信息不足 → **询问人类，不要创作规则**

---

## 📋 内容契约

每个文档类型有明确的"应该包含"和"不应该包含"。遵守这些契约防止信息重复和冲突。

### README.md — 人类入口

**应该包含** ✅：
- 项目是什么（一句话 + 详细描述）
- 快速开始（安装、运行、最小示例）
- 技术栈一览（仅列举，无需深度）
- 文档导航表（链接到其他文档）
- 贡献指南指针
- 许可、致谢

**不应该包含** ❌：
- 架构说明 → 参见 ARCHITECTURE.md
- 编码规范 → 参见 AGENTS.md
- 完整 API 文档 → 参见 reference/
- 操作步骤 → 参见 guides/

### AGENTS.md — AI 规则源（唯一）

**应该包含** ✅：
- 权威矩阵声明（本文档体系的规则）
- AI 读取顺序指导
- 编码风格约定（命名、导入、类型注解）
- 已知陷阱和反模式（编码层面）
- 分级复制规则说明
- 内容契约说明

**不应该包含** ❌：
- 完整的技术描述 → 指向 ARCHITECTURE.md 或 reference
- 具体的操作步骤 → 指向 guides
- 代码示例 → 指向 examples
- 项目概述 → 指向 README.md

### ARCHITECTURE.md — 宪法

**应该包含** ✅：
- 一句话理解（项目的高层目标）
- 目录结构（源码如何组织）
- 分层架构（模块/服务的分层）
- 数据流（信息如何流动）
- 依赖规则（模块间的依赖约束）
- 设计陷阱（架构层面的已知问题）
- 技术栈（核心技术选型）

**不应该包含** ❌：
- 具体的编码陷阱 → 指向 AGENTS.md
- 配置字段详细列表 → 指向 reference/config
- API 签名详细列表 → 指向 reference/api
- 操作步骤 → 指向 guides

### docs/reference/ — 速查表

**应该包含** ✅：
- 配置项完整列表（reference/config.md）
- API 端点完整列表（reference/api.md）
- CLI 命令参考（reference/cli.md）
- 组件清单（reference/components.md）
- 纯表格或列表，不写解释段落

**不应该包含** ❌：
- 教程或使用说明 → 指向 guides/
- 架构背景 → 指向 ARCHITECTURE.md
- 设计决策 → 指向 decisions/

### docs/guides/ — 操作手册

**应该包含** ✅：
- 常见任务的步骤指导（如何开发、如何部署、如何测试）
- 命令示例和输出
- 链接到具体的 reference/ 和 examples/

**不应该包含** ❌：
- 架构说明 → 指向 ARCHITECTURE.md
- 完整规范 → 指向 reference/
- 运行示例的完整代码 → 指向 examples/

### docs/examples/ — 代码示例

**应该包含** ✅：
- 独立可运行的示例代码
- 展示最佳实践的模式
- 每个示例 ≤ 200 行，聚焦单一概念

**不应该包含** ❌：
- 大型项目的完整源码
- 作为 examples 的 reference

### docs/decisions/ — 架构决策记录 (ADR)

**应该包含** ✅：
- 决策编号（001, 002, ...）
- 背景/问题描述
- 考虑的选项
- 最终决策
- 影响分析

**不应该包含** ❌：
- 日常代码改动记录 → 指向 git log
- 已推翻的决策（除非作为历史记录）

---

## 🔗 分级复制规则（SSOT vs 效率平衡）

为在"单一真相来源"和"AI 上下文效率"之间达到实用平衡，支持三级复制策略：

| 级别 | 名称 | 规则 | 标注 | 典型场景 |
|:---|:---|:---|:---|:---|
| **L1** | 零复制 | 仅链接，无重复 | `@see path/to/file` | **默认**，所有跨文件引用 |
| **L2** | 摘要复制 | 1-3 行关键信息 | `@summary from:path` | AGENTS.md 的快速参考；guides 的关键 API |
| **L3** | 快照复制 | 完整复制 + 验证日期 | `@snapshot from:path verified:YYYY-MM-DD` | 稳定规范（如 config schema），定期验证 |

### 使用规则

**L1 零复制** — 默认选择
```markdown
完整的配置项列表：@see docs/reference/config.md
```

**L2 摘要复制** — 关键信息需要立即可见时
```markdown
## 核心配置字段快速参考

@summary from:docs/reference/config.md

- LOG_LEVEL: 日志级别（DEBUG/INFO/WARN/ERROR）
- MAX_WORKERS: 最大工作进程数，默认 4
```

**L3 快照复制** — 稳定且不常变的规范
```markdown
## Config Schema（当前状态）

@snapshot from:src/config.py verified:2025-08-14

|字段|类型|默认值|
|---|---|---|
|name|String|-|
|timeout|Integer|30|
```

### 维护规则

**修改规范源时**：
- 搜索 `@summary from:path`，检查摘要是否需更新
- 搜索 `@snapshot from:path`，考虑是否需更新快照
- 对 L3 快照，至少每 3 个月验证一次

**AI 验证流程**：
- 发现 L3 快照的 `verified` 日期 > 3 个月 → 重新验证源文件
- 源无变更 → 更新 `verified` 日期
- 源有变更 → 更新快照内容和日期
- 无法验证 → 标记"待审核"，通知人类

---

## 同步规则

### 代码变更后的文档更新

| 变更类型 | 需要更新 | 原则 |
|:--- |:---|:---|
| 新增/删除/重命名源文件 | `ARCHITECTURE.md` § 目录结构 | 事实→宪法 |
| 新增/修改配置字段 | `docs/reference/config.md` | 事实→速查表 |
| 新增/修改 API 端点 | `docs/reference/api.md` | 事实→速查表 |
| 发现编码实践类陷阱 | `AGENTS.md` § 已知陷阱 | 规则→AI 规则源 |
| 发现架构设计类陷阱 | `ARCHITECTURE.md` § 已知陷阱 | 事实→宪法 |
| 架构分层变更 | `ARCHITECTURE.md` § 分层架构/依赖规则 | 事实→宪法 |
| 重大架构决策 | `docs/decisions/` 新建 ADR | 决策→ADR |
| 新增工作流/流程 | `docs/guides/` 新建指南 | 流程→guide |
| 发布版本 | `CHANGELOG.md` | 事件→历史 |
| 完成复杂修复 | 考虑 `docs/decisions/` 或 `docs/history/` | 记录→ADR 或归档 |

### 验证清单（提交前）

提交任何代码或文档改动前，检查：

- [ ] `ARCHITECTURE.md` 目录结构与源码实际目录一致（若修改了文件结构）
- [ ] `docs/reference/` 中的表格与代码一致（若修改了 API 或配置）
- [ ] `AGENTS.md` § 已知陷阱 与 `ARCHITECTURE.md` § 已知陷阱 无内容重叠
- [ ] 所有内部链接有效（用相对路径，检查是否断链）
- [ ] 所有 `@see`、`@summary from:`、`@snapshot from:` 标记指向有效位置
- [ ] 没有在多个地方重复描述同一个事实（除 L2/L3 复制规则允许的情形）
- [ ] 新增 ADR 已编号并添加到 `docs/decisions/README.md` 索引
- [ ] `CHANGELOG.md` 已更新（若涉及用户可见的变更）
- [ ] `CLAUDE.md` ≤ 15 行，无项目文档内容（只有指针）

---

## 写作风格

- **速查表**：H1 标题 + `>` 摘要行 + 表格/列表。不写段落说明。
- **事实文档**：直接、简洁。先给结论，再给解释。所有代码块标注语言。
- **禁止**：TODO 占位文本、大段源码复制、一文件混合多不相关主题、`@see` 不指向有效文件

---

## 防腐检查清单（定期运行）

每个季度检查一次：

- [ ] 所有 `@see` 链接是否仍然有效？
- [ ] 所有 L3 快照的 `verified` 日期是否 ≤ 3 个月？
- [ ] `ARCHITECTURE.md` 目录结构与源码实际目录是否一致？
- [ ] README.md 中的文档导航表是否仍然完整？
- [ ] `AGENTS.md` 与 `ARCHITECTURE.md` 之间是否有无意的内容重复？
- [ ] `CHANGELOG.md` 最后更新日期是否 ≤ 1 个月？

---

**最后更新**: <!-- FILL: YYYY-MM-DD -->

