# Docs Framework — AI 开发指南
<!-- 状态: active | 最后验证: 2026-05-14 -->

本文档面向修改此框架本身的 AI Agent。如果你是被要求**应用此框架到目标项目**，请阅读 `skills/apply/SKILL.md` 而非本文。

---

## 仓库结构

```
docs-framework/
├── README.md           ← 框架入口（面向人类使用者）
├── AGENTS.md           ← 此文（面向改框架的 AI）
├── CLAUDE.md           ← 薄指针
├── template/           ← 📦 框架产出：要复制到目标项目的内容
│   └── ...             ← 见下方
└── skills/             ← 操作手册
    └── apply/SKILL.md  ← 指导 AI 应用框架
```

### 两层结构说明

这里有两层文档，容易混淆，务必区分：

| 层 | 位置 | 读者 | 用途 |
|:---|:---|:---|:---|
| **框架层** | 仓库根目录的 `README.md`、`AGENTS.md`、`CLAUDE.md` | 使用/修改此框架的人 | 介绍此框架是什么、AI 怎么改它 |
| **产出层** | `template/` 下的所有文件 | 目标项目的开发者/AI | 要复制到目标项目的文档体系模板 |

**关键区分**：`template/` 不是本仓库的"副本"，是框架的「模具」。就像建筑设计图不是房子本身，制作建筑模具的图纸也不是模具本身。

修改框架时：
- 改 `template/AGENTS.md` → 影响所有使用此框架的项目
- 改 `template/docs/meta/README.md` → 影响所有项目的文档体系规范
- 改仓库根目录的文件 → 只影响本仓库的文档

---

## 修改模板文件的规范

- `template/docs/meta/README.md` 是框架核心，应保持**项目无关**。它定义的规则应适用于任何技术栈
- `template/AGENTS.md` 中的"已知陷阱"章节应为空（由项目自行填充）
- `template/ARCHITECTURE.md` 应为壳结构（章节标题 + 空内容指引）
- 所有模板文件应包含 `<!-- FILL: -->` 注释标记需填充的位置
- 所有模板文件应包含 `<!-- 状态: active -->` 文档状态标记（新增文件类型时）
- `template/scripts/` 是复制到项目根目录的自动化脚本目录。新增脚本时更新 `skills/apply/SKILL.md` 中的文件清单

---

## 修改后验证

- [ ] `template/` 下的文件是否仍保持项目无关？
- [ ] `skills/apply/SKILL.md` 是否仍能正确指导应用流程？（如模板结构变更，需同步更新）
- [ ] 所有交叉引用链接有效？（特别注意 `../docs/` vs `./docs/` 的区别）
- [ ] 框架根目录的文档是否与 `template/` 中的规则一致？（吃自己的狗粮）
- [ ] 新引入的规则/规范是否已在 `template/docs/meta/README.md` 中定义？
- [ ] `scripts/` 目录中有无需要同步到 `template/scripts/` 的变更？
