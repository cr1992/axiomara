# Axiomara

> **From evidence to conviction.**  
> 从证据，到确信。

Axiomara 是一个开源、local-first、agent-native 的投资组合智能工作台。它记录真实持仓和投资逻辑，持续监控组合风险，扫描市场信号，并通过 ACP 接入 Codex、Claude 等 Agent，在可验证、可审计的 Core 之上生成条件化投资建议。

当前仓库处于 **Design Review** 阶段，只有设计文档，不包含交易代码。

## 产品判断

Axiomara 不是聊天机器人，也不是“AI 猜涨跌”工具。

- **Axiomara Core** 掌握账户事实、市场数据、数值计算、风控规则和审计记录。
- **Axiomara Radar** 用确定性方法扫描持仓风险和全市场候选。
- **Axiomara ACP** 参照 Zed 的 Agent Client Protocol 模式连接不同 Agent。
- **Axiomara MCP** 向 Agent 暴露受控、类型化、可审计的研究工具。
- Agent 只提交建议草案；Core 校验证据、时效、组合约束和权限后才形成正式建议。
- MVP 不连接券商下单，所有真实操作由用户确认并自行执行。

## 首个版本解决什么

1. 通过成交文件或券商截图录入持仓，人工确认后入账。
2. 每日更新日频行情、财务和公告，持续检查持仓逻辑与组合风险。
3. 从全市场信号中筛出少量值得研究的候选，而不是让 LLM 浏览所有股票。
4. 让 Codex、Claude 等 Agent 调用统一工具完成研究、正反论证和建议草案。
5. 保存每次建议的数据时间、证据、模型、方法版本、用户决定和后续表现。

## 推荐技术形态

| 层 | MVP 选择 | 说明 |
|---|---|---|
| Desktop | Electron + React + TypeScript | ACP 客户端、权限 UI、图表、进程管理 |
| Core | Python 3.12 sidecar + CLI | 账本、因子、扫描、Policy、数据适配器 |
| Transaction Store | SQLite | 用户、账户、成交、约束、建议、审计索引 |
| Analytical Store | Parquet；DuckDB 按性能证据启用 | 历史行情、财务快照、因子和横截面扫描 |
| Agent Northbound | ACP v1 adapter | 会话、流式事件、权限请求、取消和恢复 |
| Tool Southbound | MCP | Core 面向 Agent 的最小能力集合 |
| Secrets | OS Keychain | 数据源 Token 和 Agent 凭证 |

这只是待验证的 MVP 基线，不是不可更改的技术承诺。

## 文档地图

建议 reviewer 按以下顺序阅读：

1. [产品范围与成功标准](docs/product.md)
2. [系统架构](docs/design.md)
3. [数据源策略](docs/data-sources.md)
4. [ACP、MCP 与 Agent 集成](docs/agent-protocols.md)
5. [持仓截图导入](docs/screenshot-import.md)
6. [安全、隐私与合规边界](docs/security-and-compliance.md)
7. [实施路线图](docs/roadmap.md)
8. [Reviewer 指引](docs/review-guide.md)

## 不可突破的边界

- 不保证收益，不输出“必涨”“稳赚”等承诺。
- 不让 LLM 计算持仓成本、收益率、技术指标、排名或回测结果。
- 不把信号直接等同于买卖建议。
- 不让 Agent 修改成交事实、风险约束或绕过人工确认。
- 不接受没有来源、时间和可定位引用的关键证据。
- 不把个人数据授权用于商业再分发；商业发布前必须更换或取得适当授权。

## 当前需要 review 的结论

- Core / GUI / ACP / MCP / Agent 的边界是否成立。
- 本地版的数据源组合是否现实，商业化迁移边界是否清楚。
- SQLite + DuckDB + Parquet 是否值得，还是应该进一步简化。
- 截图导入的“识别草稿 → 校验 → 用户确认 → 入账”是否足够安全。
- 全市场扫描是否具有可回测、可解释、无未来函数的闭环。
- MVP 是否仍然过大，哪些部分必须砍掉。

请不要直接开始编码。先完成架构 review，并将结论写入 ADR 或修订本文档。
