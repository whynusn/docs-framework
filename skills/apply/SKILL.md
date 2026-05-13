# 应用此框架到目标项目

## 触发词

> "应用此框架"、"应用框架"、"apply framework"、"套用此框架"

## 步骤

### 第 1 步：理解目标项目

在复制模板前，先了解目标项目：

- 技术栈（语言、框架、数据库）
- 项目结构（源文件目录、测试目录）
- 现有文档（如有）

### 第 2 步：复制模板

```bash
# 将 template/ 下的所有文件复制到目标项目根目录
cp -r /path/to/docs-framework/template/* /path/to/target-project/

# 确认复制结果
ls /path/to/target-project/
# 应看到: README.md  AGENTS.md  CLAUDE.md  docs/  skills/
```

### 第 3 步：填充目标项目内容

| 文件 | 操作 |
|:---|:---|
| `README.md` | 填充项目名称、描述、技术栈、命令 |
| `AGENTS.md` | 填充代码风格、已知陷阱、其他章节 |
| `ARCHITECTURE.md` | 填充项目结构、技术栈、数据流 |
| `docs/reference/README.md` | 填充实际速查表索引 |
| `CLAUDE.md` | 不需修改（纯指针，项目无关） |
| `docs/meta/README.md` | **不需修改**（框架核心，项目无关） |
| `docs/decisions/README.md` | 不需修改（索引，实际 ADR 后续添加） |

填充要点：
- 搜索 `<!-- FILL: -->` 注释标记，替换为实际内容
- 内容应简洁，符合项目实际
- 删除 `<!-- FILL: -->` 注释标记本身

### 第 4 步：验证

- [ ] `README.md` 中的命令可运行
- [ ] 所有交叉引用链接有效
- [ ] `CLAUDE.md` ≤ 15 行
- [ ] `docs/meta/README.md` 未经修改
- [ ] `git add` 后提交到目标项目

### 第 5 步：告知使用者

告知用户：

> 文档框架已应用。日常维护只需说"同步文档"，AI 会自动执行文档同步流程。
