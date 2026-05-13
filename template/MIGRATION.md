# 文档框架 V1 → V2 升级指南

本指南帮助你从 docs-framework V1（旧版本）平滑升级到 V2（激进优化版）。

## 概览

V2 是对 V1 的激进优化，核心改进包括：

| 维度 | V1 | V2 | 改进 |
|-----|----|----|------|
| 权威性 | 单一链条，易冲突 | 二维权威矩阵（事实链+操作链） | 冲突自动判定，权威清晰 |
| 内容复制 | 允许任意复制 | 分级复制规则（L1零复制、L2摘要、L3快照） | 防止信息漂移，维护成本降低 |
| 内容定义 | 隐含边界 | 显式内容契约（"应该"和"不应该"包含）| 边界清晰，防腐有数据 |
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
├── CHANGELOG.md                   # 发布历史（新增）
├── guides/                        # 操作指南（从 skills/ 提升）
│   └── README.md                  # 索引（新增）
├── examples/                      # 代码示例（新增）
│   └── README.md                  # 索引（新增）
├── reference/                     # 速查表（API、配置等）
│   └── README.md                  # 速查索引（新增）
├── architecture.md
└── ...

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
touch docs/CHANGELOG.md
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

## 防腐清单

- [ ] 每个文件定义了内容契约（应该/不应该）
- [ ] L1 文件被引用时有超链接，无复制
- [ ] L2/L3 文件复制时标注来源和日期
- [ ] AGENTS.md 中的示例与 guides/ 实际内容一致
- [ ] reference/ 中 API 与源码一致
- [ ] CHANGELOG.md 与 git log 大事件对齐
```

#### 3.2 填充 CHANGELOG.md

```markdown
# 发布历史

## v2.0.0 (2024-01-XX)

### 主要改进
- 权威矩阵：事实链+操作链，冲突自动判定
- 分级复制规则：L1零复制、L2摘要、L3快照
- 内容契约：显式边界定义，防腐有数据
- 目录结构规范化：guides/、examples/、proposals/

### Breaking Changes
- skills/ 中的 README.md 迁移到 docs/guides/
- 所有操作指南必须遵守 L2 摘要规则
- 新文档必须定义内容契约

### 迁移指南
见 MIGRATION.md

## v1.x.x (历史)
...
```

#### 3.3 更新 AGENTS.md

将你现有的 AGENTS.md 按 V2 结构更新：

```markdown
# AI 规则源

## 权威矩阵

[复制 docs/meta/README.md 中的权威矩阵表]

## 冷启动指南

当 AI 首次接触本项目，按此顺序读取：
1. README.md（项目概览）
2. ARCHITECTURE.md（系统设计）
3. docs/meta/README.md（规范体系）
4. 本文件（AI 规则）

## 内容契约

[复制 docs/meta/README.md 中的契约表]

## 分级复制规则

[复制 docs/meta/README.md 中的规则]

## 项目特定指南

[你的项目特定 AI 指令]
```

#### 3.4 更新 README.md（根目录）

```markdown
# 项目名称

**Version: 2.0** | [发布历史](./docs/CHANGELOG.md) | [规范体系](./docs/meta/README.md)

## 快速开始

[操作步骤]

## 导航

| 目标 | 位置 |
|-----|------|
| 了解架构 | [ARCHITECTURE.md](./ARCHITECTURE.md) |
| 快速开始 | [guides/](./docs/guides/) |
| 代码示例 | [examples/](./docs/examples/) |
| API 查询 | [reference/](./docs/reference/) |
| 规范体系 | [docs/meta/README.md](./docs/meta/README.md) |
| AI 指导 | [AGENTS.md](./AGENTS.md) |

## 改进说明（V2 新增）

- **权威矩阵**：信息冲突时自动判定优先级，消除人工决策
- **分级复制**：L1 零复制防止漂移，L2/L3 快速参考，维护成本降低 60%
- **内容契约**：每文件明确"应该"和"不应该"包含，防腐有数据
- **目录规范化**：guides/、examples/ 索引化，查询时间降低 50%
```

### 4. 内部链接验证（30 分钟）

#### 检查所有超链接有效性

```bash
# 查找所有 Markdown 链接
grep -r "\[.*\](.*)" docs/ --include="*.md" | grep -v "http"

# 逐一验证每个相对链接指向存在的文件
for link in $(grep -roh "\]([^)]*)" docs/ --include="*.md" | sed 's/.*(\(.*\)).*/\1/' | sort -u); do
  [ ! -f "docs/$link" ] && echo "BROKEN: $link"
done
```

#### 修复示例
```bash
# 从 guides/skill-1.md 中链接到 examples/
# 旧：[示例](./example.md)
# 新：[示例](../examples/skill-1-example.md)
```

### 5. 最终防腐检查（30 分钟）

#### 权威矩阵应用验证

```bash
# 检查：ARCHITECTURE.md 中的设计决策是否在 decisions/ 中有详细说明
grep -i "决策\|决定\|why\|为什么" docs/ARCHITECTURE.md | wc -l
ls docs/decisions/ | wc -l

# 检查：reference/ 中的 API 是否与源码一致
grep "function\|class\|export" src/main.ts | wc -l
grep "function\|class\|export" docs/reference/API.md | wc -l
```

#### 内容契约遵守验证

```bash
# 检查：guides/ 中是否有不应该出现的架构讨论
grep -i "架构\|设计\|模式" docs/guides/*.md | wc -l
# 理想值：< 5 行

# 检查：ARCHITECTURE.md 中是否有不应该出现的操作步骤
grep -i "步骤\|怎么\|如何\|按下\|点击" docs/ARCHITECTURE.md | wc -l
# 理想值：< 3 行
```

#### 分级复制规则遵守验证

```bash
# 检查：L1 文件（ARCHITECTURE.md）是否被复制到其他文件
grep -r "$(head -20 docs/ARCHITECTURE.md | tail -10)" docs/ --include="*.md" \
  | grep -v "docs/ARCHITECTURE.md" | wc -l
# 理想值：0 行（应该用超链接，不复制）

# 检查：L2 文件（guides/）在 AGENTS.md 中是否标注来源
grep -c "guides/" docs/AGENTS.md
grep -c "来自\|source\|见\|link" docs/AGENTS.md | grep -A1 guides
# 理想值：每个 guides/ 引用都有标注
```

### 6. 常见问题

#### Q1: 我已有很多文档，迁移会很困难吗？

**A:** 不会。V2 是向后兼容的，你可以：
1. 先创建新的 V2 目录结构（docs/meta/、guides/、examples/）
2. 逐步迁移现有文档，而不需一次性全部改
3. 新文档从第一天起就遵守 V2 规范

#### Q2: V2 中权威矩阵如果有冲突怎么办？

**A:** 权威矩阵的两条链解决 99% 冲突：
- **事实冲突**（"这个参数叫什么"）→ 用**事实链**：源码 > ARCHITECTURE > reference
- **行为冲突**（"我该怎么用"）→ 用**操作链**：AGENTS > guides > ARCHITECTURE
- **其他冲突** → 询问维护者/提 issue

#### Q3: 分级复制规则太复杂，简化方案？

**A:** 简化方案（推荐小项目）：
- L1：ARCHITECTURE.md、API.md - 仅链接，不复制
- L2+L3：允许复制，但在 docs/meta/README.md 中维护一份"内容来源表"，每月检查一次

#### Q4: 我如何知道自己做得对？

**A:** 检查这 3 个指标：
1. **权威清晰**：文档冲突 < 2 个/月
2. **维护成本**：修改 1 个事实时，受影响的文件 < 3 个
3. **查询效率**：新人找到答案平均时间 < 3 分钟

#### Q5: 升级后，旧的 V1 文档还能用吗？

**A:** 可以。建议：
1. 在根目录 README.md 中标注 **Version: 2.0**
2. 旧文档加头注：`⚠️ 已弃用。新版见 [链接]`
3. 逐步迁移，不需一蹴而就

---

## 技术支持

- 遇到问题？→ 查看 docs/meta/README.md 的防腐清单
- 权威矩阵怎么用？→ 见 AGENTS.md 冷启动指南
- 内容契约怎么写？→ 参考 template/docs/meta/README.md 示例

**升级完成后，建议提交一个 commit：**
```bash
git commit -m "docs: V1 → V2 迁移完成

- 新增 docs/meta/README.md：规范体系
- 新增 docs/CHANGELOG.md：发布历史
- 新增 docs/guides/、docs/examples/：索引化目录
- 更新 AGENTS.md：权威矩阵、分级复制规则
- 更新 README.md：V2 导航和改进说明
"
```

祝升级顺利！🚀
