# Docs Framework V2
<!-- 状态: active | 最后验证: 2026-05-14 -->

**一套同时亲和 AI Agent 和人类开发者的企业级项目文档体系。**

> 现已升级到 V2，支持权威矩阵、分级复制、内容契约等生产级特性。参见 [V2 优化设计文档](docs/OPTIMIZATION-DESIGN-V2.md)。

---

## 🚀 V2 快速入门（10 分钟上手）

### 第一步：理解核心概念（2 分钟）

这个框架提供的是**文档组织规则**，而不是文档内容。它包含三个关键机制：

| 机制 | 解决什么问题 | 一句话理解 |
|:---|:---|:---|
| **权威矩阵** | 文档冲突时听谁的 | 事实→源码优先，行为→AGENTS.md 优先 |
| **内容契约** | 信息重复和腐化 | 每种信息只放在一个地方 |
| **分级复制** | AI 读太多文件效率低 | L1链接/L2摘要/L3快照，按需选择 |

### 第二步：复制模板到你的项目（1 分钟）

```bash
# 将 template/ 下所有文件复制到你的项目根目录
cp -r /path/to/docs-framework/template/* /path/to/your-project/
```

### 第三步：填充内容（5 分钟）

按优先级填写 `<!-- FILL: -->` 标记处：

1. `README.md` — 项目名称、一句话描述、快速开始命令
2. `AGENTS.md` — 代码风格 + 已知陷阱
3. `docs/ARCHITECTURE.md` — 项目架构信息
4. `docs/reference/` — API 和配置参考表

### 第四步：验证（2 分钟）

```bash
# 运行验证脚本
bash scripts/verify-framework.sh /path/to/your-project

# 或使用 Python 详细验证
python3 skills/apply/verify_framework.py /path/to/your-project
```

### 学习资源

| 资源 | 链接 | 适合谁 |
|:---|:---|:---|
| V2 优化设计文档 | [docs/OPTIMIZATION-DESIGN-V2.md](docs/OPTIMIZATION-DESIGN-V2.md) | 审阅者、想了解设计决策的人 |
| V1→V2 迁移指南 | [MIGRATION.md](MIGRATION.md) | 从 V1 升级的现有用户 |
| 应用指南 (SKILL) | [skills/apply/SKILL.md](skills/apply/SKILL.md) | AI Agent / 要应用框架的人 |
| 详细操作步骤 | [template/docs/guides/README.md](template/docs/guides/README.md) | 动手实践的用户 |

---

## 这是什么

这是一个**文档体系框架**——它不提供"项目文档的内容"，而是提供"组织项目文档的规则和结构"。

这个仓库本身有两层：

```
docs-framework/               ← 框架本体（这就是咱俩现在在的仓库）
│
├── README.md                 ← 框架的说明书（你在看这个）
├── AGENTS.md                 ← 改框架的 AI 规则
├── CLAUDE.md                 ← 给 Claude 的入口指针
├── MIGRATION.md              ← V1 → V2 升级指南
│
├── template/                 ← 📦 核心产出：要复制到目标项目的内容
│   ├── README.md             → 变成你的项目 README
│   ├── AGENTS.md             → 变成你的项目 AI 规则
│   ├── CHANGELOG.md          → 项目发布历史
│   └── docs/
│       ├── ARCHITECTURE.md   → 架构设计手册
│       ├── reference/        → 配置/API/CLI 速查
│       ├── guides/           → 操作手册和工作流
│       ├── examples/         → 代码示例
│       ├── decisions/        → 架构决策记录 (ADR)
│       ├── history/          → 归档文档（冻结）
│       └── meta/README.md    → 文档体系规范（框架核心）
│
├── docs/
│   └── OPTIMIZATION-DESIGN-V2.md  ← V2 优化设计文档
│
└── skills/
    ├── apply/SKILL.md        → 指导 AI 应用此框架
    └── apply/verify_framework.py → 验证框架是否正确应用
```

**关键点**：
- 这个仓库的文档本身也遵循自己的规范（**吃自己的狗粮**）
- `template/` 不是"框架的副本"，是**框架的产出**——就像建筑设计图不是房子的副本，是盖房子的蓝图
- 你只需说 **"应用此框架"**，AI Agent 会按 `skills/apply/SKILL.md` 自动完成

---

## V2 主要改进

### 1. 权威矩阵（P0）

定义了冲突时如何判断信息优先级：

**事实可靠性链**（技术事实冲突）：
```
源码 > ARCHITECTURE.md > reference > decisions > AGENTS.md > guides > history/
```

**操作优先级链**（行为规则冲突）：
```
AGENTS.md > guides > ARCHITECTURE.md > decisions > reference > history/
```

**效果**：AI 代理不再困惑，明确知道冲突时听谁的。

### 2. 内容契约（P0）

每个文档类型有明确的"应该包含"和"不应该包含"，防止信息重复和冲突：

- README 只负责用户入口，不写架构
- AGENTS.md 是 AI 规则的唯一来源
- ARCHITECTURE.md 是架构事实的权威
- reference/ 是配置/API 参考
- guides/ 是操作流程
- examples/ 是代码示例

参见 `template/docs/meta/README.md` § 内容契约。

### 3. 分级复制策略（P1）

在 SSOT（单一真相来源）和 AI 效率之间达到平衡：

| 级别 | 使用场景 | 标注 |
|:---|:---|:---|
| **L1** 零复制 | 默认，所有跨文件引用 | `@see path/to/file` |
| **L2** 摘要复制 | 快速参考的 1-3 行摘要 | `@summary from:path` |
| **L3** 快照复制 | 稳定规范，标注验证日期 | `@snapshot from:path verified:YYYY-MM-DD` |

参见 `template/docs/meta/README.md` § 分级复制规则。

### 4. AI 读取顺序（P1）

AGENTS.md 中明确指导 AI 首次进入项目的阅读路径，节省冷启动时间：

1. 权威矩阵 + 代码风格（5 分钟）
2. ARCHITECTURE.md 架构概览（5 分钟）
3. 按需查阅 guides / reference（按任务）

### 5. 文档类型重构（P2）

- `guides/` — 操作手册（取代原来分散的 "skills"，解决名称冲突）
- `examples/` — 独立可运行的代码示例
- `CHANGELOG.md` — 发布历史（每个项目的刚需）
- `proposals/` — RFC/提案（可选）

### 🆕 6. 新增优化（持续迭代）

- **AI 元数据 schema** — 在关键文件中嵌入结构化注释，帮助 AI Agent 快速解析项目结构
- **文档状态标记** — 所有文档支持 `active/draft/deprecated/archived` 状态追踪
- **自动化验证脚本** — `scripts/verify-framework.sh` 快速检查框架完整性
- **CLAUDE.md 增强** — 添加上下文链接标记和行为约束，提升 Claude 的代码理解质量

---

## 框架核心原则

| 原则 | V1 | V2 | 说明 |
|:---|:---|:---|:---|
| 每类信息只有一个家 | ✅ | ✅ 增强 | 架构→ARCHITECTURE.md，规则→AGENTS.md，速查→reference/ |
| 指向不复制 | ✅ | ✅ 灵活化 | 支持 L1/L2/L3 分级复制，在 SSOT 和效率间平衡 |
| 两个入口交汇 | ✅ | ✅ 明确化 | 定义了权威矩阵和内容契约防止发散 |
| 工具配置薄如蝉翼 | ✅ | ✅ 维持 | CLAUDE.md 等工具文件只做指针 |
| **状态可追踪** | ❌ | ✅ 新增 | 文档状态标记 + 验证日期追踪 |
| **AI 可解析** | ❌ | ✅ 新增 | 结构化 schema 注释 + 上下文链接标记 |

---

## 文档结构速查

### 框架层（这个仓库）

| 文件/目录 | 用途 | 读者 |
|:---|:---|:---|
| `README.md` | 框架说明书（含快速入门） | 使用/改进框架的人 |
| `AGENTS.md` | 改框架的 AI 规则 | 改进框架的 AI |
| `MIGRATION.md` | V1 → V2 升级指南 | 从旧版迁移的使用者 |
| `docs/OPTIMIZATION-DESIGN-V2.md` | 详细的优化设计 | 审阅者 |
| `template/` | 框架产出（模具） | 应用框架的项目 |
| `skills/apply/SKILL.md` | 应用框架的操作指南 | AI Agent |
| `scripts/verify-framework.sh` | 框架完整性验证脚本 | 开发者和 CI |

### 产出层（template/）

| 文件/目录 | 角色 | 填充说明 |
|:---|:---|:---|
| `README.md` | 人类入口 | <!-- FILL --> 处填项目概述 |
| `AGENTS.md` | AI 规则源 | 已完成通用框架，项目仅填"代码风格"和"已知陷阱" |
| `CLAUDE.md` | Claude 指针 | 含上下文链接标记和行为约束 |
| `CHANGELOG.md` | 发布历史 | 项目新增版本记录 |
| `docs/ARCHITECTURE.md` | 架构宪法 | 项目填充架构信息 |
| `docs/reference/*` | 速查表 | 项目填充 API/配置/CLI 参考 |
| `docs/guides/` | 操作手册 | 项目新增工作流指南 |
| `docs/examples/` | 代码示例 | 项目新增示例代码 |
| `docs/decisions/` | ADR | 项目新增重大决策 |
| `docs/meta/README.md` | 文档规范 | 无需修改（通用框架） |

---

## 应用本框架

详见 `skills/apply/SKILL.md`。

简要步骤：
1. 复制 `template/` 下所有文件到你的项目根目录
2. 填充 `<!-- FILL: -->` 注释处的项目特定内容
3. 运行 `scripts/verify-framework.sh` 验证完整性
4. 完成！

或者直接问 AI Agent：**"应用 docs-framework 到本项目"**

---

## 常见问题

### 为什么叫"V2"？

因为这是框架的第二代优化版本。主要改进：

1. 引入权威矩阵，解决信息冲突问题
2. 定义内容契约，防止跨文件重复
3. 引入分级复制策略，平衡 SSOT 和 AI 效率
4. 新增 AI 读取顺序指导
5. 重构文档类型，新增 guides/examples/CHANGELOG.md

### V1 的项目怎么升级到 V2？

参见根目录的 `MIGRATION.md`。简要：
1. 更新 `AGENTS.md` 和 `docs/meta/README.md`
2. 将 `skills/` 重命名为 `guides/`
3. 新增 `examples/` 目录
4. 新增 `CHANGELOG.md`
5. 测试文档链接

### 这个框架适用于什么项目？

- ✅ 单个项目，单一技术栈
- ✅ 中等到大型项目（100-1000 个源文件）
- ✅ 需要 AI 代理协作开发的项目
- ✅ 需要清晰文档体系的项目

- ❌ 不适用：多仓库、多团队的超大型组织（需要企业版）

### 新增的验证工具有什么用？

`scripts/verify-framework.sh` 是一个快速检查脚本，可以：
- 检查所有必需文件是否存在
- 验证内部链接是否有效
- 检查 CLAUDE.md 是否符合行数限制
- 检查是否还有未填充的 FILL 标记

适合在 CI 流程中集成，确保文档质量。

---

## 许可

<!-- FILL: 许可类型 -->

## 致谢

<!-- FILL: 贡献者 -->

---

**最后更新**: 2026-05-14
**版本**: V2.1
