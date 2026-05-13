# 应用 Docs Framework V2 到目标项目

本 Skill 指导 AI Agent 将 docs-framework 框架应用到单个项目。

---

## 触发词

> "应用此框架"、"应用框架"、"apply framework"、"套用此框架"、"应用 docs-framework"

---

## 前置条件

- 目标项目根目录已存在且可访问
- 了解项目的技术栈、结构、现有文档（如有）

---

## 步骤

### 第 1 步：理解目标项目

在复制模板前，先了解目标项目的：

- **技术栈**：语言、框架、关键库、数据库
- **项目结构**：源文件目录、测试目录、配置位置
- **现有文档**：是否有 README、docs/ 等（方便迁移内容）
- **项目大小**：代码行数、模块数（评估文档复杂度）

> **提示**：如果项目已有分散的文档，标记下来，后续需要合并到新框架中。

### 第 2 步：复制框架模板

```bash
# 将 template/ 下的所有文件复制到目标项目根目录
cp -r /path/to/docs-framework/template/* /path/to/target-project/

# 确认复制结果
ls /path/to/target-project/
# 应看到: README.md  AGENTS.md  CLAUDE.md  CHANGELOG.md  docs/  skills/ (deprecated, use guides/)
```

> **注意**：`skills/` 目录已被 `guides/` 替代（V2 改进）。删除旧的 `skills/` 目录。

### 第 3 步：填充项目特定内容

| 文件 | 优先级 | 操作 |
|:---|:---|:---|
| `README.md` | 必须 | 填充项目名称、一句话描述、快速开始、技术栈 |
| `AGENTS.md` | 必须 | 填充"代码风格"和"已知陷阱"章节（其他已由框架完成） |
| `CLAUDE.md` | 无需改 | 无需修改（纯指针，项目无关） |
| `CHANGELOG.md` | 可选 | 初始为空，项目首次发布时填充 |
| `docs/ARCHITECTURE.md` | 必须 | 填充"一句话理解""目录结构""技术栈""分层架构""依赖规则" |
| `docs/reference/*` | 必须 | 创建 `config.md`、`api.md` 等，填充具体规范表格 |
| `docs/guides/` | 推荐 | 新增操作手册（如 `setup.md`、`deployment.md`） |
| `docs/examples/` | 推荐 | 新增代码示例 |
| `docs/decisions/` | 可选 | 后续添加重大架构决策 (ADR) |
| `docs/meta/README.md` | **无需改** | **保持不变**（框架核心规范，项目无关） |
| `docs/history/` | 无需改 | 保持为空（归档目录，冻结） |

**填充要点**：
- 搜索所有 `<!-- FILL: -->` 注释标记，替换为实际内容
- 内容应简洁、准确、符合项目实际
- 替换完成后删除 `<!-- FILL: -->` 注释标记本身
- 如无某类内容（如决策记录），保留目录但不填内容即可

**架构优先级指导**：
1. `README.md` 和 `ARCHITECTURE.md` — 最关键，决定文档质量
2. `AGENTS.md` § 代码风格 — 编码规范，影响代码质量
3. `docs/reference/` — 配置/API 参考，供查询用
4. 其他（guides/examples/decisions）— 后续逐步补充

### 第 4 步：迁移现有文档

如目标项目有现有文档，按以下规则迁移：

| 现有文档类型 | 迁移目标 | 处理方式 |
|:---|:---|:---|
| 架构文档 | `ARCHITECTURE.md` | 合并核心内容，避免重复 |
| API 文档 | `docs/reference/api.md` | 转换为表格格式 |
| 配置说明 | `docs/reference/config.md` | 转换为表格格式 |
| 部署指南 | `docs/guides/deployment.md` | 直接迁移，按指南模板调整 |
| 教程/示例 | `docs/examples/` | 提取为独立可运行示例 |
| 设计决策 | `docs/decisions/` | 转换为 ADR 格式 |
| 过期文档 | `docs/history/` | 移至历史目录（冻结）|

> **原则**：使用权威矩阵判断去重。参见 `template/docs/meta/README.md` § 权威矩阵。

### 第 5 步：验证框架应用

运行以下检查，确保框架正确应用：

**文件完整性**：
- [ ] `README.md` 存在且填充完成（无 `<!-- FILL: -->`）
- [ ] `AGENTS.md` 存在且填充完成（无 `<!-- FILL: -->`）
- [ ] `CLAUDE.md` ≤ 15 行（纯指针）
- [ ] `CHANGELOG.md` 存在（可为空）
- [ ] `docs/ARCHITECTURE.md` 存在且填充完成
- [ ] `docs/meta/README.md` 存在且**未修改**（校验内容完整性）

**内容验证**：
- [ ] `README.md` 中的安装/运行命令实际可执行
- [ ] 所有内部链接有效（用相对路径，如 `@see docs/reference/config.md`）
- [ ] `AGENTS.md` 中没有指向无效文件的 `@see` 标记
- [ ] `ARCHITECTURE.md` § 目录结构与源码实际目录一致
- [ ] `docs/reference/` 中的表格与代码参数一致
- [ ] 没有在多个文件中重复描述同一事实（除 L2/L3 复制规则允许外）

**框架一致性**：
- [ ] 按照 `AGENTS.md` § 权威矩阵规则，信息分布合理
- [ ] 按照 `docs/meta/README.md` § 内容契约，每文件职责明确
- [ ] 所有 `@summary from:` 和 `@snapshot from:` 标记标注了来源

**工具兼容性**：
- [ ] 所有 Markdown 文件格式正确（标题、表格、链接）
- [ ] 代码块标注了语言（如 \`\`\`python, \`\`\`bash）
- [ ] 没有孤立的 `TODO` 或占位文本

### 第 6 步：提交到版本控制

```bash
cd /path/to/target-project/

# 确认框架文件已添加
git add README.md AGENTS.md CLAUDE.md CHANGELOG.md docs/

# 提交
git commit -m "初始化：应用 docs-framework V2 文档体系

- 添加项目 README、AGENTS.md、ARCHITECTURE.md
- 创建 docs/reference/、docs/guides/ 等标准目录
- 应用框架版本：V2"
```

### 第 7 步：告知使用者（给用户的建议）

> ✅ **文档框架已应用！**
>
> 框架特性：
> - **权威矩阵** — 文档冲突时自动判断优先级
> - **内容契约** — 清晰的文档职责边界
> - **AI 友好** — 使用 `AGENTS.md` 指导 AI 开发
> - **防腐机制** — 定期检查链接有效性和一致性
>
> **日常维护**：
> - 代码变更后 → 同步 `ARCHITECTURE.md` 和 `docs/reference/`
> - 发现坑位 → 更新 `AGENTS.md` § 已知陷阱
> - 重大决策 → 在 `docs/decisions/` 新增 ADR
> - 新版本发布 → 更新 `CHANGELOG.md`
>
> **需要帮助**？在对话中说：
> - "同步文档" → AI 执行文档维护
> - "检查文档" → AI 验证链接/一致性
> - "生成 ADR" → AI 创建架构决策记录

---

## 常见问题

**Q: 如果项目已有 docs/ 目录，怎么办？**

A: 在复制前做备份。新框架的 `docs/` 会覆盖旧的。根据上面"第 4 步"迁移现有内容。

**Q: AGENTS.md 中的"已知陷阱"应该写多详细？**

A: 简洁即可，格式为：问题 → 原因 → 正确做法 → 历史。每个陷阱 2-3 句话。

**Q: 什么时候应该创建 ADR？**

A: 重大架构决策时（选技术栈、改分层、重构模块等）。日常 bug 修复不需要。

**Q: guides/ 和 skills/ 有什么区别？**

A: V2 中 `skills/` 被重命名为 `guides/`（解决名称冲突）。它们是同一概念：任务驱动的操作手册。

---

## 验证清单

应用完成后，可用这份清单定期检查框架健康度：

- [ ] 所有 `@see` 链接有效
- [ ] L3 快照的 `verified` 日期 ≤ 3 个月
- [ ] 权威矩阵被正确应用（无冲突文档）
- [ ] 内容契约被遵守（各文件职责清晰）
- [ ] CHANGELOG.md 最后更新 ≤ 1 个月
- [ ] README.md 中命令仍可运行

---

**相关文档**：
- `template/docs/meta/README.md` — 框架规范（权威矩阵、内容契约、分级复制）
- `template/AGENTS.md` — 目标项目的 AI 规则
- `/README.md` — 框架概述
