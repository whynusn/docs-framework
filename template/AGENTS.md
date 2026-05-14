# <!-- FILL: 项目名称 --> 开发指南

本文档面向 **AI 开发者和人类维护者**，记录编码规范、架构约束和已知陷阱。

---

## 🎯 快速导航

### 如果你是第一次接触此项目的 AI Agent

**按这个顺序读（15-20 分钟快速上手）**：

1. **本文 § 权威矩阵** — 理解冲突时信息来源的优先级
2. **本文 § 代码风格 + § 已知陷阱** — 了解编码约束和常见坑位
3. **本文 § AI 读取顺序** — 知道接下来该读什么

然后按需查阅：
- [ARCHITECTURE.md](./docs/ARCHITECTURE.md) — 架构分层、数据流、依赖规则
- [docs/reference/](./docs/reference/) — 配置、API、组件速查
- `docs/guides/` — 特定任务的操作手册

### 如果你已熟悉项目

只需查阅 **§ 代码风格 + § 已知陷阱** 即可。

---

## 📚 文档维护指南

### 文档类型速查

| 文档 | 位置 | 角色 | 何时查阅 |
|:---|:---|:---|:---|
| 人类入口 | `README.md` | 项目概述、快速开始 | 了解项目基础 |
| **本文** | `AGENTS.md` | AI 规则源（唯一）、权威矩阵、内容契约 | 所有 AI 操作 |
| 架构宪法 | `ARCHITECTURE.md` | 架构分层、数据流、依赖规则、设计陷阱 | 理解项目结构 |
| 速查表 | `docs/reference/` | 配置、API、CLI 等纯规范内容 | 查找具体数值 |
| 操作手册 | `docs/guides/` | 常见任务的步骤指导 | 执行特定工作流 |
| 示例代码 | `docs/examples/` | 独立可运行的示例 | 学习最佳实践 |
| ADR | `docs/decisions/` | 重要架构决策及背景 | 理解"为什么" |
| 发布历史 | `CHANGELOG.md` | 版本变更记录 | 追踪功能演进 |
| 框架规范 | `docs/meta/README.md` | 本文档体系的规范（项目无关） | 维护文档结构 |

**核心原则**：每类信息只有一处存放。指向不复制。

---

## ⚖️ 权威矩阵

当文档内容冲突时，按此矩阵判断信息来源的优先级。

### 维度 A：事实可靠性链（信息准确度）

**当技术性内容冲突时，使用此链。**

```
源码 > ARCHITECTURE.md > reference > decisions/ADR > AGENTS.md > guides > history/
```

**含义**：
- 源码是终极真相（不可伪造）
- ARCHITECTURE.md 是架构设计意图的最权威描述
- reference 是具体数值（API 签名、配置项、CLI 参数）
- decisions 记录"为什么"做这个决定
- AGENTS.md 中的"已知陷阱"较 ARCHITECTURE.md 的"设计陷阱"优先级低
- guides 中的示例可能过时，需验证
- history/ 中的内容已归档，仅作参考

**实例**：
- reference 中说函数签名是 `func(a, b)`，源码中是 `func(a, b, c)` → 信源码（源码是真相）
- ARCHITECTURE.md 说某模块职责是 X，源码结构明显不同 → 信源码（可能架构文档过期）

### 维度 B：操作优先级链（行为合规性）

**当行为指令冲突时，使用此链。当你需要决定"做什么"时。**

```
AGENTS.md > guides > ARCHITECTURE.md > decisions > reference > history/
```

**含义**：
- AGENTS.md 中的编码规范和禁忌是你必须遵守的
- guides 中的工作流步骤是推荐的做法
- ARCHITECTURE.md 中的依赖规则约束了你的设计空间
- decisions 中的决策是背景信息
- reference 中的技术细节是执行手段
- history/ 中已归档的内容不应当效仿

**实例**：
- AGENTS.md 说"不要修改 Config 基类的接口"，reference 中有一个修改方案 → 遵守 AGENTS.md（行为规则优先）
- guides 中的部署步骤与 ARCHITECTURE.md 中的架构约束有矛盾 → 遵守 AGENTS.md 中关于修改流程的规则（如果有）

### 维度 C：冲突处理流程

**如果上述两个维度都无法解决冲突**：

1. **同一维度内的冲突** → 使用相应的链
2. **跨维度冲突**（例：事实链和操作链给出相反建议）→ **询问人类，不要猜测**
3. **缺少足够信息** → 询问人类，不要创作规则

---

## 📖 AI 读取顺序与上下文预算

### 首次阅读（冷启动）

按以下顺序快速理解项目（目标：15-20 分钟内，消耗 < 50% 上下文预算）：

**第 1 步（必读，5 分钟）**：
- 本文 § 权威矩阵 — 理解信息优先级
- 本文 § 代码风格 — 了解编码约束
- 本文 § 已知陷阱 — 了解常见问题

**第 2 步（理解架构，5 分钟）**：
- [ARCHITECTURE.md](./docs/ARCHITECTURE.md) § 一句话理解 — 项目的高层目标
- [ARCHITECTURE.md](./docs/ARCHITECTURE.md) § 目录结构 — 源码如何组织
- [ARCHITECTURE.md](./docs/ARCHITECTURE.md) § 技术栈 — 核心技术

**第 3 步（准备执行，按需）**：
- `docs/guides/` — 查找与你的任务相关的操作手册
- `docs/reference/` — 查找具体的技术细节

### 跳过（除非任务明确需要）

- ❌ `README.md` — 仅当需要了解用户视角时
- ❌ `docs/history/` — 仅当需要理解已过期的设计
- ❌ `docs/decisions/` — 仅当需要理解"为什么做这个决策"
- ❌ `docs/examples/` — 仅当需要学习最佳实践
- ❌ `docs/meta/` — 仅当需要修改文档框架规范本身

### 上下文预算提示

| 文档 | 优先级 | 预计大小 | 阅读时机 |
|:---|:---|:---|:---|
| AGENTS.md (本文) | ⭐⭐⭐ | ≤ 10% | 必读（第一次） |
| ARCHITECTURE.md | ⭐⭐⭐ | ≤ 15% | 必读（第二次） |
| reference/ | ⭐⭐ | 按需 | 查询时加载 |
| docs/guides/ | ⭐⭐ | 按需 | 执行任务时加载 |
| decisions/ | ⭐ | 按需 | 仅理解背景时 |
| docs/examples/ | ⭐ | 按需 | 学习时加载 |
| README.md | ⭐ | 5-10% | 了解用户需求时 |
| history/ | ☆ | 不加载 | 考古用（极少） |

---

## 📋 文档内容契约

### README.md 的内容契约

**README 负责**（✅ 应该包含）：
- 项目是什么（一句话 + 详细描述）
- 如何快速开始（安装、最小示例、运行命令）
- 技术栈一览（无需深度，仅枚举）
- 贡献指南（链接到具体位置）
- 许可、致谢、联系方式

**README 不负责**（❌ 应该指向其他文件）：
- 架构说明 → 参见 `ARCHITECTURE.md`
- 深入的 API 文档 → 参见 `docs/reference/`
- 编码规范和禁忌 → 参见本文（AGENTS.md）
- 操作步骤和工作流 → 参见 `docs/guides/`

### AGENTS.md (本文) 的内容契约

**本文负责**（✅ 应该包含）：
- AI 行为规则（必须/禁止/推荐，使用 MUST/MUST NOT/SHOULD）
- 编码风格约定（命名、导入、类型注解等）
- 已知陷阱和反模式（编码层面）
- 权威矩阵声明（冲突解决规则）
- AI 读取顺序指导
- 分级复制规则说明

**本文不负责**（❌ 应该指向其他文件）：
- 任何完整的技术描述 → 指向 `@see ARCHITECTURE.md` 或 `@see docs/reference/`
- 具体的操作步骤 → 指向 `@see docs/guides/`
- 项目概述 → 指向 `@see README.md`

**关键规则**：如果同一信息需要在 README 和 AGENTS.md 中都出现 → 提取到 ARCHITECTURE.md 或 reference，然后两处都指向它。这强制执行了"一处存放"原则。

---

## 🔗 分级复制规则（制止文档重复）

为了在「单一真相来源 SSOT」和「AI 上下文效率」之间达到平衡，框架支持三级复制策略。

### 何时使用哪一级

| 级别 | 名称 | 规则 | 标注方式 | 典型场景 |
|------|------|------|----------|----------|
| **L1** | 零复制 | 仅存放指针链接 | `@see path/to/file` | **默认**，所有跨文件引用 |
| **L2** | 摘要复制 | 1-3 行关键签名或结论 | `@summary from:path/to/file` | AGENTS.md 中必需的快速参考；guides 中的关键接口 |
| **L3** | 快照复制 | 完整复制，但标记验证日期 | `@snapshot from:path verified:YYYY-MM-DD` | 稳定的规范源（如 config schema），需定期验证 |

### L2 摘要复制的例子

❌ **错误做法**（整个描述复制过来）：
```markdown
## 配置字段

本项目使用如下配置字段：
- LOG_LEVEL: 日志级别（DEBUG、INFO、WARN、ERROR）
- MAX_WORKERS: 最大工作进程数，默认值为 4
- ...
```

✅ **正确做法**（仅关键信息，标注来源）：
```markdown
## 配置快速参考

核心配置字段：LOG_LEVEL、MAX_WORKERS、TIMEOUT。

完整列表和默认值：`@summary from:docs/reference/config.md`
```

### L3 快照复制的例子

```markdown
## 当前的 Config Schema 快照

@snapshot from:src/config.py verified:2025-08-14

[核心字段快速参考]
- name: String (required)
- timeout: Integer = 30
- ...

如果超过 3 个月后还在使用此快照，请重新验证源文件是否有变更。
```

### 维护规则

**修改规范源时**：
- 搜索 `@summary from:path` 标记，检查是否需要更新摘要
- 搜索 `@snapshot from:path` 标记，考虑是否需要更新快照
- 对 L3 快照，更新 `verified:` 日期

**AI 验证流程**：
- 当发现 L3 快照的 `verified:` 日期超过 3 个月 → 阅读原始源，检查是否有变更
- 如无变更 → 更新 `verified:` 日期
- 如有变更 → 更新快照内容和日期
- 如无法验证 → 标记为"待审核"，通知人类

---

## 🏗️ 文档结构与位置速查

快速查找文档应该放在哪里：

| 内容类型 | 位置 | 格式 | 更新频率 |
|:---|:---|:---|:---|
| 项目概述、快速开始 | `README.md` | 自由 | 每次大版本 |
| 架构、分层、依赖、设计陷阱 | `ARCHITECTURE.md` | 自由 | 每次架构变更 |
| API/CLI/配置参考 | `docs/reference/` | 纯表格/列表 | 每次新增功能 |
| 操作指南、工作流 | `docs/guides/` | 步骤 + 命令 | 每次流程变更 |
| 代码示例 | `docs/examples/` | 可运行代码 | 每次 API 变更 |
| 重大决策记录 | `docs/decisions/` | ADR 模板 | 每次重大决策 |
| 发布变更 | `CHANGELOG.md` | 条目列表 | 每次发布 |
| 已归档的文档 | `docs/history/` | 只读 | 不更新 |
| 本框架的规范 | `docs/meta/README.md` | 规范 | 框架变更时 |

---

## 代码变更后的文档更新

当你进行代码变更时，判断是否需要同步文档：

| 代码变更类型 | 需要更新文档 | 更新位置 |
|:---|:---|:---|
| 新增/删除源文件 | ARCHITECTURE.md § 目录结构 | `ARCHITECTURE.md` |
| 新增编码陷阱（反复踩坑） | 本文 § 已知陷阱 | `AGENTS.md` |
| 新增/修改配置字段 | reference 中的配置参考 | `docs/reference/config.md` |
| 新增/修改 API 端点 | reference 中的 API 参考 | `docs/reference/api.md` |
| 架构分层变更 | ARCHITECTURE.md § 分层架构 + 依赖规则 | `ARCHITECTURE.md` |
| 重大架构决策 | 新建 ADR | `docs/decisions/NNN-title.md` |
| 新增工作流/操作流程 | 新建 guide | `docs/guides/topic.md` |
| 发布版本 | 更新 CHANGELOG | `CHANGELOG.md` |
| 完成复杂修复 | 考虑写入 ADR 或 history | `docs/decisions/` 或 `docs/history/` |

### 验证清单（提交前）

提交任何文档或代码变更前，检查清单：

- [ ] `ARCHITECTURE.md` 目录结构与源码目录一致（若修改了文件结构）
- [ ] `docs/reference/` 中的表格与代码一致（若修改了 API 或配置）
- [ ] 本文 § 已知陷阱 与 `ARCHITECTURE.md` § 已知陷阱 无内容重叠
- [ ] 所有内部链接有效（用相对路径）
- [ ] 所有 `@see`、`@summary from:`、`@snapshot from:` 标记指向有效位置
- [ ] 没有在多个地方重复描述同一个事实（除了 L2/L3 复制规则允许的情形）
- [ ] 新增 ADR 已编号并添加到 `docs/decisions/README.md` 索引
- [ ] `CHANGELOG.md` 已更新（若涉及用户可见的变更）

---

## 1. 代码风格

<!-- FILL: 项目特定的编码规范 -->

### <!-- FILL: 语言/框架 1（如 Python） -->

<!-- FILL: 导入顺序、命名规范、类型注解等 -->

### <!-- FILL: 语言/框架 2（如 TypeScript） -->

<!-- FILL: 命名、文件组织、状态管理等 -->

---

## 2. 已知陷阱

> **编码实践类陷阱**写在此处。架构设计类陷阱写在 `ARCHITECTURE.md` § 已知陷阱。

<!-- FILL: 项目特定的已知问题和解决方案。每条包含：问题、原因、正确做法、历史记录。 -->

---

## 3. 其他 <!-- FILL: 按需添加章节，如测试策略、CI、部署等 -->
