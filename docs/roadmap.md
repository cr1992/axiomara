# Axiomara 实施路线图

## 原则

先证明事实和信号可信，再接 Agent，最后做 GUI。漂亮界面不能弥补错误账本、未来函数或数据授权问题。

## Phase 0：风险消除型 PoC

目标：验证最可能推翻架构的假设。

- 用真实 Tushare 账号验证 P0 数据、公告权限、限频和缺口。
- 用至少两个券商样本定义成交和持仓导入契约。
- 实现最小账本原型，验证买卖、费用、分红、送转和成本口径。
- 定义 `Evidence`、`Signal`、`RecommendationDraft` JSON Schema。
- 用历史截面验证 `published_at` / `available_at`，消除未来函数。
- 用 Mock ACP Agent 验证 session、stream、permission、cancel 和失败恢复。

退出标准：数据、账本、协议和授权不存在会迫使整体重构的未知项。

## Phase 1：无 Agent Core

- Portfolio Ledger、Thesis Registry 和 Constraint。
- Data Provider SPI、原始缓存、标准化和 manifest。
- 日频因子、组合风险和首个 market scanner。
- CLI 日报和可复现 scan report。
- SQLite + Parquet 起步；只有性能证据充分才启用 DuckDB。
- 单元、属性、golden dataset 和 point-in-time 测试。

退出标准：不调用任何 LLM 也能可靠回答“我持有什么、风险是什么、今天哪些信号变化了”。

## Phase 2：Agent 研究闭环

- Axiomara MCP 的只读工具和草案提交。
- 版本化 methodology packages。
- Mock adapter + 一个真实 ACP adapter。
- Recommendation Policy、批准/降级/拒绝和审计。
- Prompt injection fixtures、schema fuzzing 和 provider failure 测试。

退出标准：Agent 可以被替换，数值不变；非法或越权草案无法成为正式建议。

## Phase 3：Axiomara Desk

- 首页、持仓、市场雷达、个股研究和建议中心。
- 成交文件导入和截图草稿确认。
- ACP thread UI、工具权限、取消和错误恢复。
- 数据质量、证据定位、过期和 Policy 结果展示。
- macOS-first 打包、自动更新策略和本地数据迁移。

退出标准：一个真实用户可以连续使用四周，数据不丢、状态可恢复、每日流程可完成。

## Phase 4：主动运行与复盘

- OS scheduler 的 one-shot background scan。
- pending signal、本地通知、锁和失败重试。
- 用户决定记录和 20/60/120 日评价。
- 可选第二 Agent review。
- opt-in background Agent 仅在成本、安全和认证问题验证后进入实验。

## Phase 5：开源发布准备

- provider plugin SDK、mock dataset 和 adapter 合规说明。
- 贡献指南、威胁模型、隐私说明和安全报告渠道。
- 可复现 demo，不要求付费 Token 即可体验主流程。
- macOS 安装包；Windows 支持以真实需求和打包验证决定。
- 品牌、域名、商标和软件许可证复核。

## 商业化另行立项

商业数据授权、多用户云同步、订阅、组织账户、服务端 Agent 和任何交易连接都不属于上述路线图。它们会改变数据授权、隐私、安全和监管边界，必须重新设计。

## 首批建议任务

1. 建立 `contracts/`，只提交领域 schema 和 fixtures。
2. 完成数据源 PoC 报告，不写通用采集平台。
3. 完成账本 golden cases 和成本口径 ADR。
4. 完成 Mock ACP compatibility harness。
5. 实现一个无 GUI 的 end-to-end：导入成交 → 同步 fixture → 扫描 → 生成 Core 报告。

前五项通过 review 后，再决定 Electron/Tauri 和完整目录脚手架。
