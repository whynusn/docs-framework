# 应用 Docs Framework V2 到目标项目
<!-- 状态: active | 最后验证: 2026-05-14 -->

本 Skill 指导 AI Agent 将 docs-framework 框架应用到单个项目。

---

## 触发词

> "应用此框架"、"应用框架"、"apply framework"、"套用此框架"、"应用 docs-framework"

---

## 前置条件

- 目标项目根目录已存在且可访问
- 了解项目的技术栈、结构、现有文档（如有）

---

## 快速概览

整个流程约 15-30 分钟，分三步：

```
理解项目 → 复制模板 → 填充验证
   (3 min)    (1 min)    (10 min)
```

---

## 步骤

### 第 1 步：理解目标项目（3 分钟）

在复制模板前，快速了解：

- **技术栈**：语言、框架、关键库、数据库
- **项目结构**：源文件目录、测试目录、配置位置
- **现有文档**：是否有 README、docs/ 等（方便迁移）
- **项目大小**：代码行数、模块数（评估文档复杂度）

> 💡 如果项目已有分散文档，标记下来，后续统一迁移到新框架中。

### 第 2 步：复制框架模板（1 分钟）

```bash
# 将 template/ 下的所有文件复制到目标项目根目录
cp -r /path/to/docs-framework/template/* /path/to/target-project/

# 确认复制结果
ls /path/to/target-project/
# 应看到: README.md  AGENTS.md  CLAUDE.md  CHANGELOG.md  scripts/  docs/
```

> ⚠️ **注意**：`skills/` 目录已被 `docs/guides/` 替代（V2 改进）。如果目标项目已有旧版 `skills/` 操作手册，应迁移到 `docs/guides/`；不要在新模板中创建 `skills/`。

### 第 3 步：填充项目特定内容（10 分钟）

按**优先级从高到低**填充：

| 优先级 | 文件 | 操作 | 预计耗时 |
|:---:|:---|:---|:---:|
| 🔴 必须 | `README.md` | 填充项目名称、一句话描述、快速开始、技术栈 | 2 min |
| 🔴 必须 | `AGENTS.md` | 填充"代码风格"和"已知陷阱"章节 | 3 min |
| 🔴 必须 | `docs/ARCHITECTURE.md` | 填充架构信息（一句话理解、目录结构、技术栈、分层、依赖） | 3 min |
| 🟡 推荐 | `docs/reference/*` | 创建 `config.md`、`api.md` 等，填充具体规范表格 | 按需 |
| 🟢 可选 | `docs/guides/` | 新增操作手册（如 `setup.md`、`deployment.md`） | 按需 |
| 🟢 可选 | `docs/examples/` | 新增代码示例 | 按需 |
| ⚪ 跳过 | `docs/decisions/` | 后续添加重大架构决策记录 | — |
| ⚪ 跳过 | `CHANGELOG.md` | 初始为空，首次发布时填充 | — |
| 🔒 勿动 | `docs/meta/README.md` | **保持不变**（框架核心规范，项目无关） | — |

**填充要点**：
- 搜索所有 `<!-- FILL: -->` 注释标记，替换为实际内容
- 替换完成后**删除** `<!-- FILL: -->` 注释标记本身
- 如无某类内容（如决策记录），保留目录但不填内容即可

### 第 4 步：迁移现有文档（如适用）

如果目标项目有现有文档，按此表迁移：

| 现有文档 | 迁移目标 | 处理方式 |
|:---|:---|:---|
| 架构文档 | `ARCHITECTURE.md` | 合并核心内容，避免重复 |
| API 文档 | `docs/reference/api.md` | 转换为表格格式 |
| 配置说明 | `docs/reference/config.md` | 转换为表格格式 |
| 部署指南 | `docs/guides/deployment.md` | 直接迁移，调整格式 |
| 教程/示例 | `docs/examples/` | 提取为独立可运行示例 |
| 设计决策 | `docs/decisions/` | 转换为架构决策记录格式 |
| 过期文档 | `docs/history/` | 移至历史目录（冻结） |

### 第 5 步：验证（2 分钟）

运行自动化验证脚本：

```bash
bash scripts/verify-framework.sh /path/to/target-project
```

或手动检查核心项：

- [ ] `README.md` 存在且填充完成（无 `<!-- FILL: -->`）
- [ ] `AGENTS.md` 存在且填充完成
- [ ] `CLAUDE.md` 简洁明了，仅做指针
- [ ] `CHANGELOG.md` 存在
- [ ] `docs/ARCHITECTURE.md` 存在且填充完成
- [ ] `docs/meta/README.md` **未修改**
- [ ] 不存在根级 `skills/` 目录
- [ ] 所有内部链接有效

### 第 6 步：提交

```bash
cd /path/to/target-project/
git add README.md AGENTS.md CLAUDE.md CHANGELOG.md docs/
git commit -m "docs: 初始化 docs-framework V2 文档体系

- 添加项目 README、AGENTS.md、ARCHITECTURE.md
- 创建 docs/reference/、docs/guides/ 等标准目录
- 应用框架版本：V2"
```

### 第 7 步：告知使用者

框架应用完成后，告知使用者以下快捷操作（AI 会自动响应）：

| 你说 | AI 会做什么 |
|:---|:---|
| **"项目概览"** | 汇总 README + ARCHITECTURE 的核心内容 |
| **"同步文档"** | 检查代码变更，同步更新受影响的文档 |
| **"检查文档"** | 运行 `scripts/verify-framework.sh` 验证完整性 |
| **"记录决策"** | 引导创建新的架构决策记录 |
| **"更新 CHANGELOG"** | 根据近期变更补充发布历史 |

---

## 常见问题

**Q: 应用后多久需要重新验证？**
A: 建议每月运行一次 `scripts/verify-framework.sh`，或使用 CI 自动化。

**Q: 如果项目已有 docs/ 目录，怎么办？**
A: 在复制前做备份。新框架的 `docs/` 会覆盖旧的。根据第 4 步迁移现有内容。

**Q: AGENTS.md 中的"已知陷阱"应该写多详细？**
A: 简洁即可，格式为：问题 → 原因 → 正确做法 → 历史。每个陷阱 2-3 句话。

**Q: guides/ 和 skills/ 有什么区别？**
A: V2 中根级 `skills/` 操作手册被迁移到 `docs/guides/`（解决与 AI Agent skills 的名称冲突）。

**Q: 我的项目很小，需要 docs/decisions/ 吗？**
A: 不需要。保留目录但不填内容即可。

---

## 日常维护

### 周期性维护任务

| 任务 | 频率 | 执行方式 |
|:---|:---|:---|
| 链接有效性检查 | 月 | `scripts/verify-framework.sh` |
| 内容契约遵守检查 | 月 | 各文件是否在自己的职责范围内？ |
| L3 快照验证 | 季 | `verified:YYYY-MM-DD` 是否过期？ |
| CHANGELOG.md 更新 | 每次发布 | 记录版本变更 |

### 常见维护场景

**场景 1：发现新坑位**
```bash
→ 更新 AGENTS.md § 已知陷阱
→ 提交：git commit -m "docs: 添加已知陷阱 - [问题名称]"
```

**场景 2：API 或配置改变**
```bash
→ 更新 docs/reference/ 中的表格
→ 运行验证脚本确保链接仍有效
→ 提交：git commit -m "docs: 更新 API/配置参考"
```

**场景 3：架构变更**
```bash
→ 更新 ARCHITECTURE.md（事实链最高优先级）
→ 在 docs/decisions/ 创建新架构决策记录
→ 检查是否需要更新 AGENTS.md 或 docs/guides/
→ 提交：git commit -m "docs: 架构变更 - [变更说明]"
```

---

**相关文档**：
- `template/docs/meta/README.md` — 框架规范（权威矩阵、内容契约、分级复制）
- `template/AGENTS.md` — 目标项目的 AI 规则
- `/README.md` — 框架概述
