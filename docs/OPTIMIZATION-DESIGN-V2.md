# Docs Framework V2 优化设计
<!-- 状态: active | 最后验证: 2026-05-14 -->

> **本文档是 V2 设计决策的档案记录。** V2 所有改进已实现完毕，详见框架根 README 的"V2 主要改进"章节。

---

## 架构决策记录

### ADR-001: 权威矩阵

**背景**: 单一线性权威链无法表示不同维度的权威关系，导致 AI 在冲突场景下判断错误。

**决策**: 引入二维权威矩阵
- **事实可靠性链**: 源码 > ARCHITECTURE.md > reference > decisions > AGENTS.md > guides > history
- **操作优先级链**: AGENTS.md > guides > ARCHITECTURE.md > decisions > reference > history
- **跨维度冲突**: 询问人类，不自行判断

### ADR-002: 分级复制策略

**背景**: 纯粹"指向不复制"在 AI 上下文下消耗太多 token，但完全复制又违反 SSOT。

**决策**: 三级复制策略
- **L1 零复制**: 仅放链接 `@see path`（默认策略）
- **L2 摘要复制**: 1-3 行关键信息 `@summary from:path`
- **L3 快照复制**: 完整复制 + 验证日期 `@snapshot from:path verified:YYYY-MM-DD`

### ADR-003: 目录结构重构

**变更**:
- `skills/` → `docs/guides/`（消除与 AI skills 的名称冲突）
- 新增 `examples/`（独立可运行示例）
- 新增 `CHANGELOG.md`（发布历史）
- 新增 `reference/`（API/配置速查表）
- `decisions/` 与 `history/` 明确边界

---

## 设计目标（已实现）

| 指标 | 目标 | 状态 |
|:---|:---|:---|
| AI 代理零信息冲突 | ✅ | V2 实现 |
| 首次文档同步 < 30 分钟 | ✅ | V2 实现 |
| 文档腐化风险 < 10% | ✅ | 通过权威矩阵+内容契约 |
| 文档/代码比 < 40% | ✅ | V2 模板精简 |

---

## 未来扩展点（未实现）

1. **文档防腐工具** — 自动检查链接有效性和 L3 快照过期
2. **CI/CD 集成** — 自动验证新提交文档是否符合规范
3. **多语言支持** — 文档框架国际化
4. **预配置模板库** — 针对 API/CLI/库/应用的行业模板

---

**作者**: whynusn
**状态**: V2 全部实现完毕，本文件仅保留设计决策档案
