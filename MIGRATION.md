# V1 → V2 升级指南

> 从 docs-framework V1（旧版）升级到 V2。核心变更：`skills/`→`docs/guides/`、新增权威矩阵/内容契约/分级复制。

---

## 变更摘要

| V1 | V2 | 说明 |
|:---|:---|:---|
| 单一线性权威链 | 二维权威矩阵 | 事实链+操作链 |
| 任意复制 | 分级复制（L1/L2/L3） | 防止信息漂移 |
| 隐含边界 | 显式内容契约 | 每个文件职责明确 |
| 目录混乱 | 规范化 guides/examples/reference/decisions/ | 统一导航 |

---

## 升级步骤

### 1. 备份（5 分钟）

```bash
git branch backup/v1-$(date +%Y%m%d)
git checkout -b docs/v2-upgrade
```

### 2. 复制 V2 模板

```bash
cp -r template/* /path/to/your-project/docs/
cp template/CHANGELOG.md /path/to/your-project/
```

### 3. 目录迁移

| V1 位置 | V2 位置 | 操作 |
|:---|:---|:---|
| `skills/skill-1/README.md` | `docs/guides/skill-1-guide.md` | `mv` |
| `skills/skill-1/SKILL.md` | 保留 | 不移动（AI skills 保留） |
| 旧版 `docs/api/` | `docs/reference/api.md` | 转换表格格式 |
| 旧版 `docs/architecture.md` | `docs/ARCHITECTURE.md` | 大写到小写 |
| 过期文档 | `docs/history/` | `mv` 归档 |

### 4. 更新项目文档

1. 在 `AGENTS.md` 中补充权威矩阵引用
2. 在 `README.md` 中更新文档导航
3. 填充 `CHANGELOG.md`
4. 运行验证脚本确认

### 5. 提交

```bash
git commit -m "docs: V1 → V2 迁移完成

- 新增 docs/meta/README.md：规范体系
- 新增 CHANGELOG.md：发布历史
- skills/ → docs/guides/ 迁移
- 应用框架版本：V2"
```

---

**遇到技术问题？** 参见 `template/docs/meta/README.md` 的健康检查清单。
