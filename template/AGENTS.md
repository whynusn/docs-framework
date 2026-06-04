# <!-- FILL: 项目名称 --> 开发指南
<!-- 状态: active | 最后验证: 2026-05-14 -->

<!-- AI 元数据（自动解析区，勿删勿改） -->
<!--
  schema_version: "2.0"
  document_role: "ai_rules"
  project_type: "application"
  has_architecture: true
  has_reference: true
  has_guides: true
  has_examples: true
  has_decisions: true
  has_changelog: true
-->

本文件面向 **AI 开发者和人类维护者**，记录编码规范、架构约束和已知陷阱。

---

## 🗺️ 文档地图（AI 入口索引）

| 优先级 | 文件 | 用途 | 预计阅读时间 |
|:---:|:---|:---|:---:|
| 🔴 必读 | [本文](./AGENTS.md) | 编码规范、权威矩阵、文档规则 | 5 min |
| 🔴 必读 | [架构宪法](./docs/ARCHITECTURE.md) | 系统分层、数据流、依赖规则 | 5 min |
| 🟡 按需 | [速查表](./docs/reference/) | API/配置/CLI 规范 | 按需 |
| 🟡 按需 | [操作手册](./docs/guides/) | 任务驱动的步骤指导 | 按需 |
| 🟢 选读 | [代码示例](./docs/examples/) | 最佳实践 | 按需 |
| 🟢 选读 | [架构决策](./docs/decisions/) | 重大决策背景 | 按需 |
| ⚪ 跳过 | [发布历史](./CHANGELOG.md) | 版本变更 | 需要时 |

---

## ⚖️ 权威矩阵（冲突解决）

### 事实可靠性链（技术问题）
```
源码 > ARCHITECTURE.md > reference > decisions/ > AGENTS.md > guides > history/
```

### 操作优先级链（行为指令）
```
AGENTS.md > guides > ARCHITECTURE.md > decisions > reference > history/
```

### 跨维度冲突处理
1. 同一维度冲突 → 使用对应链
2. 跨维度冲突 → **询问人类**，不猜测
3. 信息不足 → **询问人类**，不自行创建规则

---

## 📋 内容契约

> **每类信息只有一个存放点。**

| 文件 | ✅ 负责 | ❌ 不负责 | 应该指向 |
|:---|:---|:---|:---|
| **README.md** | 项目概述、快速开始、技术栈、贡献指南 | 架构说明、API 细节、编码规范 | ARCHITECTURE.md / reference / AGENTS.md |
| **AGENTS.md** (本文) | 权威矩阵、编码规范、已知陷阱、AI 读取顺序 | 技术描述、操作步骤、代码示例 | ARCHITECTURE.md / guides / examples |
| **ARCHITECTURE.md** | 分层架构、数据流、依赖规则、设计陷阱 | 编码陷阱、操作步骤、API 列表 | AGENTS.md / reference / guides |
| **docs/reference/** | 配置项、API 签名、CLI 命令（纯表格） | 教程、使用说明、设计理由 | ARCHITECTURE.md / guides |
| **docs/guides/** | 任务步骤、命令示例、工作流 | 架构说明、完整规范、代码示例 | ARCHITECTURE.md / reference / examples |
| **docs/examples/** | 独立可运行示例、最佳实践 | 大型项目源码、参考文档 | reference / guides |
| **docs/decisions/** | 重大架构决策记录 | 日常代码改动记录 | git log |
| **CHANGELOG.md** | 版本变更、发布历史 | 操作指南、架构决策 | guides / decisions |

---

## 🔗 分级复制规则

| 级别 | 名称 | 做法 | 标注格式 | 何时使用 |
|:---:|:---|:---|:---|:---|
| **L1** | 零复制 | 仅放链接 | `@see path/to/file` | **默认**，所有跨文件引用 |
| **L2** | 摘要复制 | 1-3 行关键信息 | `@summary from:path` | 快速参考（AGENTS.md 中的关键接口） |
| **L3** | 快照复制 | 完整复制 + 验证日期 | `@snapshot from:path verified:YYYY-MM-DD` | 稳定规范（config schema），需定期验证 |

**维护规则**：
- 修改规范源时，搜索 `@summary from:` 和 `@snapshot from:`，评估是否需要更新
- L3 快照超过 **3 个月**未验证时，重新检查源文件
- **无关键字标注的复制视为文档错误**

---

## 📖 AI 读取顺序（冷启动优化）

### 首次接触项目（目标：15 分钟内）

**第一步（必读，5 分钟）** — 理解规则：
1. 权威矩阵（本文 § 权威矩阵）
2. 内容契约（本文 § 内容契约）

**第二步（理解架构，5 分钟）** — 理解结构：
3. ARCHITECTURE.md § 一句话理解
4. ARCHITECTURE.md § 目录结构
5. ARCHITECTURE.md § 分层架构

**第三步（执行任务，按需）** — 开始工作：
6. `docs/guides/` — 查找相关任务的操作手册
7. `docs/reference/` — 查找具体技术细节

### 跳过（除非任务明确需要）

| 可跳过 | 原因 |
|:---|:---|
| README.md | 仅当涉及用户文档时 |
| docs/history/ | 仅当考古已过期设计时 |
| docs/decisions/ | 仅当需要理解决策背景时 |
| docs/examples/ | 仅当学习最佳实践时 |
| docs/meta/README.md | 仅当修改文档框架规范时 |

---

## 📝 代码变更 → 文档更新映射

| 代码变更 | 更新哪个文档 | 原则 |
|:---|:---|:---|
| 新增/删除源文件 | ARCHITECTURE.md § 目录结构 | 事实→宪法 |
| 新增/修改配置字段 | docs/reference/config.md | 事实→速查表 |
| 新增/修改 API 端点 | docs/reference/api.md | 事实→速查表 |
| 发现编码实践陷阱 | 本文 § 已知陷阱 | 规则→AI 规则源 |
| 发现架构设计陷阱 | ARCHITECTURE.md § 已知陷阱 | 事实→宪法 |
| 架构分层变更 | ARCHITECTURE.md § 分层/依赖 | 事实→宪法 |
| 重大架构决策 | docs/decisions/ 新建架构决策记录 | 决策→决策记录 |
| 新增工作流 | docs/guides/ 新建指南 | 流程→guide |
| 发布版本 | CHANGELOG.md | 事件→历史 |

---

## ✅ 提交前检查清单

- [ ] `ARCHITECTURE.md` 目录结构与源码实际目录一致
- [ ] `docs/reference/` 表格与代码一致（若修改了 API 或配置）
- [ ] AGENTS.md § 已知陷阱 与 ARCHITECTURE.md § 已知陷阱 **无内容重叠**
- [ ] 所有内部链接有效（相对路径）
- [ ] 所有 `@see` / `@summary from:` / `@snapshot from:` 标记指向有效位置
- [ ] 未在多处重复描述同一事实（除 L2/L3 复制规则允许外）
- [ ] 新增架构决策记录已编号并添加到 docs/decisions/README.md 索引
- [ ] CHANGELOG.md 已更新（若涉及用户可见变更）

---

## 💬 用户快捷操作指令

| 用户说 | AI 执行 |
|:---|:---|
| **"项目概览"** | 阅读 README.md 摘要 + ARCHITECTURE.md 一句话理解，汇总输出 |
| **"同步文档"** | 按"代码变更 → 文档更新映射"表逐项检查，更新受影响文件 |
| **"检查文档"** | 运行 `scripts/verify-framework.sh`，汇总结果 |
| **"记录决策"** | 在 `docs/decisions/` 创建架构决策记录，模板：背景→选项→决策→影响 |
| **"更新 CHANGELOG"** | 检查最近 git 提交，在 CHANGELOG.md 追加版本条目 |

---

## 1. 代码风格

<!-- FILL: 项目特定的编码规范 -->

### <!-- FILL: 语言/框架 1（如 Python） -->

<!-- FILL: 导入顺序、命名规范、类型注解等 -->

### <!-- FILL: 语言/框架 2（如 TypeScript） -->

<!-- FILL: 命名、文件组织、状态管理等 -->

---

## 2. 已知陷阱

> **编码实践类陷阱**写在此处。架构设计类陷阱写在 ARCHITECTURE.md § 已知陷阱。

<!-- FILL: 项目特定的已知问题和解决方案。每条：问题 → 原因 → 正确做法 → 历史记录 -->

---

## 3. 其他 <!-- FILL: 按需添加章节，如测试策略、CI、部署等 -->
