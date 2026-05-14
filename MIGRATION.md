# 文档框架 V1 → V2 升级指南

本指南帮助你从 docs-framework V1（旧版本）平滑升级到 V2（激进优化版）。

## 概览

V2 是对 V1 的激进优化，核心改进包括：

| 维度 | V1 | V2 | 改进 |
|-----|----|----|------|
| 权威性 | 单一链条，易冲突 | 二维权威矩阵（事实链+操作链） | 冲突自动判定，权威清晰 |
| 内容复制 | 允许任意复制 | 分级复制规则（L1零复制、L2摘要、L3快照） | 防止信息漂移，维护成本降低 |
| 内容定义 | 隐含边界 | 显式内容契约（"应该"和"不应该"包含）| 边界清晰，健康可量化 |
| 目录结构 | skills/、docs/ 无统一规范 | 规范化：guides/、examples/、proposals/、CHANGELOG.md | 统一导航，查询一致性 |
| 冷启动 | 文档分散，查询困难 | 权威矩阵作冷启动地图 | AI 读取顺序明确，加速理解 |
| 框架说明 | 基础说明 | 完整 V2 说明书（版本号、改进详解、常见问题） | 框架自身易于维护 |

## 升级步骤

### 1. 准备阶段（15 分钟）

#### 检查当前版本
```bash
# 查看框架根目录 README.md 的版本号
grep -i "version\|v1\|v2" README.md | head -5
```

#### 备份现有文档
```bash
git branch backup/v1-$(date +%Y%m%d)
git checkout -b docs/v2-upgrade
```

### 2. 目录结构迁移（30 分钟）

#### V1 结构 → V2 结构

**V1 典型结构：**
```
docs/
├── README.md
├── guides/
│   ├── getting-started.md
│   └── ...
├── api/
├── architecture.md
└── ...

skills/
├── skill-1/
├── skill-2/
└── ...
```

**V2 规范结构：**
```
docs/
├── README.md                      # 顶层导航
├── meta/
│   └── README.md                  # 规范体系（新增）
├── guides/                        # 操作指南（从 skills/ 提升）
│   └── README.md                  # 索引（新增）
├── examples/                      # 代码示例（新增）
│   └── README.md                  # 索引（新增）
├── reference/                     # 速查表（API、配置等）
│   └── README.md                  # 速查索引（新增）
├── architecture.md
└── ...

CHANGELOG.md                       # 根目录发布历史（新增）

skills/                           # 仅保留 Skills 本身
├── skill-1/SKILL.md
├── skill-2/SKILL.md
└── ...
```

#### 迁移操作

**第一步：新增目录和模板**
```bash
# 复制 V2 模板
cp -r template/docs/* docs/

# 或手动创建关键文件
touch docs/meta/README.md
touch CHANGELOG.md
touch docs/guides/README.md
touch docs/examples/README.md
touch docs/reference/README.md
```

**第二步：迁移 skills/ 中的操作指南**
```bash
# 将 skills/skill-1/README.md 迁移到 docs/guides/
# 保留 skills/skill-1/SKILL.md（Skills 本身）

# 示例：
mv skills/skill-1/README.md docs/guides/skill-1-guide.md
mv skills/skill-2/README.md docs/guides/skill-2-guide.md
```

**第三步：迁移代码示例**
```bash
# 创建 docs/examples/，组织代码示例
mkdir -p docs/examples/{basic,advanced,patterns}
# 将示例代码移入相应目录
```

### 3. 文档更新（1-2 小时）

#### 3.1 创建 docs/meta/README.md

在 `docs/meta/README.md` 中定义你的规范体系：

```markdown
# 文档规范体系

## 权威矩阵

### 事实链（优先级从高到低）
1. 源码（真相最终源头）
2. ARCHITECTURE.md（架构设计决策）
3. reference/（API、配置、速查表）
4. decisions/（为什么这样设计）
5. AGENTS.md（AI 理解指南）
6. guides/（操作步骤）
7. CHANGELOG.md（历史）

### 操作链（优先级从高到低）
1. AGENTS.md（怎么用框架和工具）
2. guides/（具体操作步骤）
3. ARCHITECTURE.md（设计背景）
4. decisions/（为什么）
5. reference/（查询）
6. CHANGELOG.md（历史参考）

## 内容契约

| 文件 | 应该包含 | 不应该包含 |
|-----|--------|---------|
| ARCHITECTURE.md | 系统设计、模块职责、数据流 | 操作步骤、API 细节 |
| reference/API.md | API 签名、参数、返回值 | 使用示例、设计理由 |
| guides/getting-started.md | 快速开始步骤、常见问题 | 架构说明、完整 API |
| examples/ | 完整可运行代码、最佳实践 | 架构讨论、规范定义 |
| CHANGELOG.md | 版本历史、breaking changes | 操作指南、架构决策 |

## 分级复制规则

### L1（零复制）
- 源文件：ARCHITECTURE.md、decisions/、reference/API.md
- 规则：只在其他文档中**引用+超链接**，不复制内容
- 示例：`关于设计原因，见 [架构文档](../ARCHITECTURE.md#section)`

### L2（1-3 行摘要）
- 源文件：guides/、examples/
- 规则：在 AGENTS.md 中可复制 1-3 行摘要，注明来源
- 示例：`关于快速开始，见 guides/getting-started.md`

### L3（快照+验证日期）
- 源文件：reference/、CHANGELOG.md
- 规则：在其他文档引用时可复制，但**标注验证日期**
- 示例：`配置参数（验证于 2024-01-15）：...`

## 健康检查清单
...
- 内容契约：显式边界定义，健康可量化
...
- **内容契约**：每文件明确"应该"和"不应该"包含，健康可量化
...
### 5. 最终检查（30 分钟）
...
- 遇到问题？→ 查看 docs/meta/README.md 的健康检查清单
- 权威矩阵怎么用？→ 见 AGENTS.md 冷启动指南
- 内容契约怎么写？→ 参考 template/docs/meta/README.md 示例

**升级完成后，建议提交一个 commit：**
```bash
git commit -m "docs: V1 → V2 迁移完成

- 新增 docs/meta/README.md：规范体系
- 新增 CHANGELOG.md：发布历史
- 新增 docs/guides/、docs/examples/：索引化目录
- 更新 AGENTS.md：权威矩阵、分级复制规则
- 更新 README.md：V2 导航和改进说明
"
```

祝升级顺利！🚀
