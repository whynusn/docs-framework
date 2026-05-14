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
# 应看到: README.md  AGENTS.md  CLAUDE.md  CHANGELOG.md  docs/
```

> **注意**：`skills/` 目录已被 `docs/guides/` 替代（V2 改进）。如果目标项目已有旧版 `skills/` 操作手册，应迁移到 `docs/guides/`；不要在新模板中创建 `skills/`。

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
- [ ] 不存在由框架创建的根级 `skills/` 目录；旧文档已迁移到 `docs/guides/`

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

## V2 新增功能说明

### 权威矩阵（自动冲突判定）

应用框架时，项目开发者可使用权威矩阵自动判定文档冲突：

**事实链**（信息准确度）：`源码 > ARCHITECTURE > reference > decisions > AGENTS > guides > history`
- 用途：当有人问"这个参数叫什么"时
- 示例：源码和 reference 表格不一致 → 信源码（参考表过期）

**操作链**（行为合规性）：`AGENTS > guides > ARCHITECTURE > decisions > reference > history`
- 用途：当有人问"我该怎么做"时
- 示例：AGENTS.md 禁止某操作，guide 建议这样做 → 遵守 AGENTS.md

详见 `template/docs/meta/README.md` § 权威矩阵。

### 分级复制规则（防止信息漂移）

文档间引用时，遵守分级复制规则：

| 级 | 规则 | 标注 | 场景 |
|----|------|------|------|
| L1 | 仅链接，不复制 | `@see docs/reference/config.md` | **默认**，所有引用 |
| L2 | 复制 1-3 行摘要 | `@summary from:docs/reference/config.md` | 快速查询 |
| L3 | 完整复制+日期 | `@snapshot from:docs/reference/config.md verified:2025-01-15` | 稳定规范 |

好处：修改一处，影响范围自动受限（无需全文搜索）。

### 内容契约（显式职责边界）

应用框架后，每个文件的内容范围已明确定义（见 `template/docs/meta/README.md` § 内容契约）：

- `README.md` — 只写快速开始，不写架构
- `AGENTS.md` — 只写编码规范，不写用户指南
- `ARCHITECTURE.md` — 只写设计意图，不写操作步骤
- 等等

好处：维护者知道每个事实应该放在哪，避免重复和冲突。

---

## 常见问题

**Q: 如果项目已有 docs/ 目录，怎么办？**

A: 在复制前做备份。新框架的 `docs/` 会覆盖旧的。根据上面"第 4 步"迁移现有内容。

**Q: AGENTS.md 中的"已知陷阱"应该写多详细？**

A: 简洁即可，格式为：问题 → 原因 → 正确做法 → 历史。每个陷阱 2-3 句话。

**Q: 什么时候应该创建 ADR？**

A: 重大架构决策时（选技术栈、改分层、重构模块等）。日常 bug 修复不需要。

**Q: guides/ 和 skills/ 有什么区别？**

A: V2 中根级 `skills/` 操作手册被迁移到 `docs/guides/`（解决与 AI Agent skills 的名称冲突）。它们是同一概念：任务驱动的操作手册。

**Q: 应用后多久需要重新验证？**

A: 建议每月验证一次。使用下面的验证脚本快速检查。

**Q: 我的项目很小，需要 docs/decisions/ 吗？**

A: 不需要。保留目录但不填内容即可。当有重大决策时再添加 ADR。

---

## 验证脚本

应用框架后，可运行以下 Python 脚本验证完整性和一致性：

```python
#!/usr/bin/env python3
"""验证 Docs Framework V2 应用情况"""

import os
import re
from pathlib import Path

def check_framework_v2(project_root):
    """检查项目是否正确应用了 docs-framework V2"""
    
    os.chdir(project_root)
    issues = []
    
    # 1. 文件完整性检查
    required_files = [
        'README.md', 'AGENTS.md', 'CLAUDE.md', 'CHANGELOG.md',
        'docs/ARCHITECTURE.md', 'docs/meta/README.md',
        'docs/reference/README.md', 'docs/guides/README.md', 'docs/examples/README.md'
    ]
    
    for f in required_files:
        if not Path(f).exists():
            issues.append(f"❌ 缺失文件: {f}")

    if Path('skills').exists():
        issues.append("⚠️  发现根级 skills/ 目录；V2 操作手册应迁移到 docs/guides/")
    
    # 2. 检查 FILL 注释（应已删除）
    for md_file in Path('.').rglob('*.md'):
        if 'docs/history' in str(md_file):
            continue
        with open(md_file, 'r', encoding='utf-8', errors='ignore') as file:
            content = file.read()
        if '<!-- FILL:' in content:
            count = content.count('<!-- FILL:')
            issues.append(f"⚠️  {md_file} 中仍有 {count} 个 FILL 注释")
    
    # 3. 权威矩阵引用检查
    with open('AGENTS.md', 'r', encoding='utf-8', errors='ignore') as f:
        agents = f.read()
    
    if '权威矩阵' not in agents:
        issues.append("⚠️  AGENTS.md 中缺少权威矩阵说明")
    
    # 4. 链接有效性检查
    broken_links = []
    for md_file in Path('.').rglob('*.md'):
        if '.git' in str(md_file):
            continue
        with open(md_file, 'r', encoding='utf-8', errors='ignore') as f:
            content = f.read()
        
        links = re.findall(r'\[([^\]]+)\]\(([^)]+)\)', content)
        for text, link in links:
            if link.startswith('http') or link.startswith('#'):
                continue
            
            target_parts = link.split('#')[0]
            target_path = (md_file.parent / target_parts).resolve()
            
            if target_parts and not target_path.exists():
                broken_links.append(f"  {md_file} → {link}")
    
    if broken_links:
        issues.append(f"❌ 发现 {len(broken_links)} 个断链:")
        issues.extend(broken_links[:5])
        if len(broken_links) > 5:
            issues.append(f"  ... 还有 {len(broken_links)-5} 个")
    
    # 5. 框架一致性检查
    with open('docs/meta/README.md', 'r', encoding='utf-8', errors='ignore') as f:
        meta = f.read()
    
    if '内容契约' not in meta or '分级复制' not in meta:
        issues.append("❌ docs/meta/README.md 内容不完整")
    
    # 6. CLAUDE.md 行数检查
    with open('CLAUDE.md', 'r', encoding='utf-8', errors='ignore') as f:
        claude_lines = len(f.readlines())
    
    if claude_lines > 15:
        issues.append(f"⚠️  CLAUDE.md 过长 ({claude_lines} 行，应 ≤ 15 行)")
    
    # 输出结果
    print("=" * 60)
    print("Docs Framework V2 验证报告")
    print("=" * 60)
    
    if not issues:
        print("✅ 所有检查通过！框架应用正确。")
        return True
    else:
        print(f"\n⚠️  发现 {len(issues)} 个问题:\n")
        for issue in issues:
            print(issue)
        return False

if __name__ == '__main__':
    import sys
    project_root = sys.argv[1] if len(sys.argv) > 1 else '.'
    success = check_framework_v2(project_root)
    sys.exit(0 if success else 1)
```

**使用方法**：

```bash
# 将脚本保存为 verify_framework.py
python3 verify_framework.py /path/to/project

# 或在项目目录下运行
python3 verify_framework.py .
```

---

## 应用后的日常维护

### 周期性维护任务

| 任务 | 频率 | 检查清单 |
|-----|------|--------|
| 链接有效性 | 月 | 运行验证脚本，检查 `@see` 链接是否仍有效 |
| 权威矩阵应用 | 月 | 是否有新的文档冲突？是否遵循了权威矩阵规则？ |
| 内容契约遵守 | 月 | 各文件是否在自己的职责范围内？有无冲突内容重复？ |
| L3 快照验证 | 季 | `verified:YYYY-MM-DD` 的日期是否超过 3 个月？需要更新吗？ |
| CHANGELOG.md | 每次发布 | 记录版本变更 |

### 常见维护场景

**场景 1：发现新坑位**
```
→ 更新 AGENTS.md § 已知陷阱
→ 标注来源和解决方案
→ 提交：git commit -m "docs: 添加已知陷阱 - [问题名称]"
```

**场景 2：API 或配置改变**
```
→ 更新 docs/reference/ 中的表格
→ 检查是否有 L2/L3 复制需要同步更新
→ 运行验证脚本确保链接仍有效
→ 提交：git commit -m "docs: 更新 API/配置参考"
```

**场景 3：架构变更**
```
→ 更新 ARCHITECTURE.md（事实链最高优先级）
→ 在 docs/decisions/ 创建新 ADR 记录决策
→ 检查是否需要更新 AGENTS.md 或 docs/guides/
→ 提交：git commit -m "docs: 架构变更 - [变更说明]"
```

---

**相关文档**：
- `template/docs/meta/README.md` — 框架规范（权威矩阵、内容契约、分级复制）
- `template/AGENTS.md` — 目标项目的 AI 规则
- `/README.md` — 框架概述
