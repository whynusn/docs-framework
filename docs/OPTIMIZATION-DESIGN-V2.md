# Docs Framework V2 优化设计文档
<!-- 状态: active | 最后验证: 2026-05-14 -->

**版本**: V2 (激进优化)  
**日期**: 2026-05-14  
**状态**: 设计阶段

---

## 1. 优化目标

将 docs-framework 从"可用的文档体系模板"升级为"生产就绪的企业级文档框架"。

**关键指标**：
- ✅ AI 代理能正确理解和执行文档维护任务（零信息冲突）
- ✅ 单个项目从接受框架到首次文档同步的时间 < 30 分钟
- ✅ 文档腐化风险从"高"降低到"低"（通过清晰的权威链和防腐机制）
- ✅ 中等到大型项目的文档体系从"复杂且混乱"变成"分层清晰且可维护"

---

## 2. 核心改进方向

### 2.1 权威矩阵重构（P0）

**问题**: 单一线性权威链无法表示不同维度的权威关系，导致 AI 代理在冲突情景下判断错误。

**解决方案**: 引入二维权威矩阵 — 事实可靠性链 + 操作优先级链

```
维度一：事实可靠性链（信息准确度优先）
源码 > ARCHITECTURE.md > reference > decisions/ADR > AGENTS.md > guides > history

维度二：操作优先级链（行为合规优先）
AGENTS.md > guides > ARCHITECTURE.md > decisions > reference > history

冲突处理：
- 技术性信息冲突 → 使用事实可靠性链
- 行为指令冲突 → 使用操作优先级链
- 跨维度冲突 → 询问人类（AI 不自行判断）
```

**影响**: 消除 AI 的指令歧义，直接关系框架的正确性

---

### 2.2 内容契约明确化（P0）

**问题**: README 和 AGENTS.md 的边界模糊，两个入口容易双向发散。

**解决方案**: 为每个入点明确定义"负责什么"和"不负责什么"

**README 内容契约**：
- ✅ 项目是什么（一句话 + 详细描述）
- ✅ 快速开始（安装、最小示例）
- ✅ 贡献指南指针
- ✅ 许可、致谢、致信
- ❌ 架构说明 → 指向 ARCHITECTURE.md
- ❌ API 细节 → 指向 reference/
- ❌ 编码规则 → 指向 AGENTS.md

**AGENTS.md 内容契约**：
- ✅ AI 行为规则（必须/禁止/推荐）
- ✅ 项目关键约定（命名、文件结构、设计陷阱）
- ✅ 权威矩阵声明
- ✅ AI 读取顺序推荐
- ✅ 分级复制规则说明
- ❌ 完整的技术描述 → 指向 reference/ / ARCHITECTURE.md
- ❌ 操作步骤 → 指向 guides/

**关键规则**: 如果信息需要同时在 README 和 AGENTS.md 出现 → 提取到 ARCHITECTURE.md 或 reference，两处都指向它（强制执行 SSOT）

**影响**: 防止双入口发散，这是文档腐化的最大风险源

---

### 2.3 分级复制策略（P1）

**问题**: 纯粹"指向不复制"在 AI 上下文下成本太高（多文件读取消耗 token），但完全复制又违反 SSOT。

**解决方案**: 三级复制策略，根据场景灵活应用

| 级别 | 名称 | 规则 | 标注 | 用途 |
|------|------|------|------|------|
| **L1** | 零复制 | 仅存放指针 | `@see path/to/canonical` | 默认策略，大多数情况 |
| **L2** | 摘要复制 | 1-3 行摘要/关键签名 | `@summary from:path/to/canonical` | AI 快速参考（AGENTS.md、guides 中的关键接口） |
| **L3** | 快照复制 | 完整复制但加验证 | `@snapshot from:path verified:YYYY-MM-DD` | 稳定的规范源（如 config schema），需定期验证 |

**维护规则**：
- 修改规范源时，搜索 `@summary from:` 和 `@snapshot from:` 标记，评估是否需要更新
- L3 快照超过 3 个月未验证时，AI 应发出警告
- 无关键字标注的复制视为"文档错误"

**影响**: 在 SSOT 和 AI 效率之间达到实用的平衡

---

### 2.4 AI 读取顺序优化（P1）

**问题**: AI 首次进入项目时不知道先读什么，导致冷启动效率低。

**解决方案**: 在 AGENTS.md 中明确定义 AI 的读取顺序和上下文预算提示

```markdown
## AI 第一次接触项目？按这个顺序读：

第一步（必读，5 分钟）
- AGENTS.md § 代码风格 + § 已知陷阱
- AGENTS.md § 权威矩阵

第二步（快速理解架构，10 分钟）
- ARCHITECTURE.md § 一句话理解项目 + § 目录结构

第三步（执行任务，按需）
- guides/ - 了解工作流
- reference/ - 查找技术细节

跳过（不需要立即读）
- README.md - 除非任务涉及用户文档
- history/ - 除非需要理解历史决策
- decisions/ - 除非需要理解"为什么"
```

**影响**: 每次对话节省 3-5 分钟的"找方向"时间，对大项目尤为显著

---

### 2.5 文档类型重构（P2）

**问题**: 现有分类有边界模糊（skills 名称冲突）、类型缺失（examples、changelog）、管理混乱的问题。

**解决方案**: 重构为清晰的分层分类体系

```
docs/
│
├─ README.md              # 人类入口
├─ AGENTS.md              # AI 入口 + 规则源
├─ ARCHITECTURE.md        # 架构宪法
│
├─ guides/                # 📘 任务导向操作手册（新名称，原 skills）
│  ├─ setup.md            # 开发环境配置
│  ├─ deployment.md       # 部署流程
│  └─ troubleshooting.md  # 常见问题排查
│
├─ reference/             # 📗 规范细节（按领域分组）
│  ├─ api.md              # API 参考
│  ├─ config.md           # 配置项参考
│  ├─ cli.md              # CLI 命令参考
│  └─ README.md           # 索引
│
├─ examples/              # 💡 独立可运行示例（新增）
│  ├─ basic/              # 基础示例
│  └─ advanced/           # 高级示例
│
├─ decisions/             # 📋 架构决策记录
│  ├─ 001-db-choice.md
│  └─ README.md           # 索引
│
├─ proposals/             # 🔄 RFC/提案（新增，可选）
│  └─ README.md
│
├─ history/               # 📂 已归档内容（冻结）
│  ├─ superseded-decisions/  # 被推翻的 ADR
│  └─ old-versions/          # 旧版本文档
│
├─ CHANGELOG.md           # 📅 发布历史（新增）
│
└─ meta/                  # 🔧 框架规范自身（项目无关）
   └─ docs-framework.md   # 文档体系规范
```

**关键变更**：

| 变更 | 原因 |
|------|------|
| `skills/` → `guides/` | 消除与 AI agent「skills」的名称冲突，更符合人类理解 |
| 新增 `examples/` | 示例是独立类型，应有专属位置，不混入 guides 或 reference |
| 新增 `CHANGELOG.md` | 发布历史是每个项目的刚需，应该明确位置 |
| 新增 `proposals/` | RFC/提案与已决策的 ADR 需要分离（生命周期不同） |
| `reference/` 子目录化 | 防止 reference 退化为垃圾桶目录，明确各类参考的位置 |
| `decisions/` 与 `history/` 明确边界 | 被 superseded 的 ADR 移到 history/superseded-decisions/ |

**影响**: 项目规模增加时文档体系能够线性扩展，不会变成"大杂烩"

---

## 3. 实现方案

### Phase 1: 核心改进（P0）

**文件修改**：

1. **template/AGENTS.md** - 完全重写
   - 加入权威矩阵声明
   - 明确内容契约
   - 加入 AI 读取顺序

2. **template/README.md** - 优化结构
   - 明确说明"只有项目概述，架构见 ARCHITECTURE.md"
   - 规范化内容

3. **template/CLAUDE.md** - 精简（保持指针性质，不写文档内容）

4. **template/docs/meta/README.md** - 升级为完整规范
   - 加入权威矩阵定义
   - 明确分级复制规则
   - 更新验证清单

### Phase 2: 效率优化（P1）

**文件修改**：

5. **template/docs/meta/README.md** - 补充分级复制细节
   - 标注规则（@see, @summary, @snapshot）
   - AI 验证规程

### Phase 3: 结构重构（P2）

**文件操作**：

6. **重构 template/docs/** 目录结构
   - 删除旧版 `skills/.gitkeep`，统一改用 `docs/guides/`
   - 新增 `guides/`、`examples/`、`proposals/` 目录
   - 新增根级 `CHANGELOG.md`
   - 更新 `decisions/README.md`
   - 更新 `reference/README.md`

7. **创建各目录的 README.md**
   - guides/README.md
   - examples/README.md
   - proposals/README.md（可选）

### Phase 4: 应用指导（P1）

8. **重写 skills/apply/SKILL.md**
   - 支持新的目录结构
   - 简化填充流程
   - 提供检查清单

### Phase 5: 文档更新

9. **更新框架本身的文档**
   - 更新 AGENTS.md（框架层）
   - 更新 README.md（框架说明）
   - 编写 MIGRATION.md（旧版本升级指南）

---

## 4. 验证标准

所有改进完成后，需要验证：

### 4.1 框架本身的验证

- [ ] `template/` 中的所有文件是否仍然完全"项目无关"？
- [ ] 所有 `<!-- FILL: -->` 标记是否有效且无遗漏？
- [ ] `AGENTS.md`、`README.md`、`ARCHITECTURE.md` 的内容是否严格遵循新的契约？
- [ ] `docs/meta/README.md` 是否准确描述了新的文档规范？
- [ ] 所有内部链接是否有效？
- [ ] `CLAUDE.md` 是否保持指针性质（仅指向 AGENTS.md，不写文档内容）？

### 4.2 框架的"吃自己的狗粮"验证

- [ ] 框架仓库本身的文档是否遵循新规范？
- [ ] 框架根目录的 README.md、AGENTS.md、ARCHITECTURE.md 是否内容一致？
- [ ] skills/apply/SKILL.md 是否能正确指导应用新框架？

### 4.3 新框架的实用性验证

- [ ] 模拟应用：选择 1-2 个虚拟项目场景，确认按 skills/apply/SKILL.md 能快速生成符合规范的文档结构
- [ ] AI 可读性验证：让 AI Agent 阅读新的 template/AGENTS.md，检查是否能正确理解所有规则
- [ ] 文档维护验证：模拟"代码变更后的文档同步"场景，确认权威矩阵和内容契约是否能指导正确的更新行为

---

## 5. 风险与缓解

| 风险 | 影响 | 缓解策略 |
|------|------|----------|
| 目录结构变更影响已有用户 | 中 | 提供 MIGRATION.md 迁移指南；保留旧版本分支 |
| 新规范理解成本 | 低 | 提供具体示例和反例；在 AGENTS.md 中详细说明 |
| AI 代理需要适配新规则 | 低 | 新规则设计更明确，实际上会降低适配难度 |
| 模板更复杂化 | 低 | 虽然规范更详细，但 template/ 的文件数量不增加，仅内容更充分 |

---

## 6. 时间线

- **V2 Alpha** (当前): 设计文档编写 + Phase 1-3 代码改进
- **V2 Beta**: 应用指导改进 + 框架自身文档更新 + 验证
- **V2 Release**: 发布 + MIGRATION 指南

---

## 7. 后续扩展点（未来考虑）

1. **文档防腐工具** (6 个月后)
   - 自动检查链接有效性
   - 检查 @summary/@snapshot 的验证日期

2. **CI/CD 集成** (12 个月后)
   - 自动验证新提交的文档是否符合规范
   - 自动生成文档变更报告

3. **多语言支持** (18 个月后)
   - 文档框架国际化
   - 翻译工作流指导

4. **模板库**
   - 针对常见项目类型（API、CLI、库、应用）的预配置模板
   - 行业最佳实践集合

---

## 8. 成功指标

V2 上线 3 个月后验证：

- ✅ 使用新框架的项目文档腐化率 < 10%（对比旧框架的 30%+）
- ✅ AI 代理首次进入项目的平均处理时间 < 3 分钟
- ✅ 文档更新时 AI 的错误决策事件 = 0（权威矩阵有效性）
- ✅ 用户反馈：框架理解难度下降 40%
- ✅ 框架应用于 10+ 真实项目，无关键 bug

---

**作者**: Sisyphus Agent  
**审批**: (待 user feedback)
