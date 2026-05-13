# Docs Framework

**一套同时亲和 AI Agent 和人类开发者的项目文档体系。**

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
│
├── template/                 ← 📦 核心产出：要复制到目标项目的内容
│   ├── README.md             → 变成你的项目 README
│   ├── AGENTS.md             → 变成你的项目 AI 规则
│   └── docs/                 → 变成你的项目文档体系
│       └── meta/README.md    → 文档体系规范（框架核心，不需修改）
│
└── skills/                   ← 操作手册
    └── apply/SKILL.md        → 指导 AI 应用这个框架
```

- 这个仓库的文档本身也遵循自己的规范（**吃自己的狗粮**）
- `template/` 不是"框架的副本"，是**框架的产出**——就像建筑设计图不是房子的副本，是盖房子的蓝图
- 你只需说 **"应用此框架"**，AI Agent 会按 `skills/apply/SKILL.md` 自动完成

---

## 快速开始

### 新项目

```bash
# 1. 将模板复制到你的项目根目录
cp -r template/* /path/to/your-project/

# 2. 填充项目特定内容
#    详见 skills/apply/SKILL.md
```

### 已有项目

```bash
# 1. 同样复制模板
cp -r template/* /path/to/your-project/

# 2. AI Agent 会自动识别现有项目结构并填充
#    在对话中说：应用此框架
```

---

## 框架原则

| 原则 | 说明 |
|:---|:---|
| 每类信息只有一个家 | 架构→ARCHITECTURE.md，规则→AGENTS.md，速查→reference/ |
| 指向不复制 | 需要引用时用链接，不要复制内容 |
| 两个入口交汇 | 人类从 README.md 进，AI 从 AGENTS.md 进，在 docs/ 交汇 |
| 工具配置薄如蝉翼 | CLAUDE.md 等工具专属文件只做指针，零项目内容 |

---

## 文档结构速查

| 文件/目录 | 角色 |
|:---|:---|
| `README.md` | 人类入口 |
| `AGENTS.md` | AI 规则源 |
| `CLAUDE.md` | Claude 指令（薄指针） |
| `docs/ARCHITECTURE.md` | 架构宪法 |
| `docs/reference/` | 速查表 |
| `docs/decisions/` | ADR |
| `docs/history/` | 归档（冻结） |
| `docs/meta/README.md` | 文档体系规范本身 |
| `skills/` | AI 操作手册 |
