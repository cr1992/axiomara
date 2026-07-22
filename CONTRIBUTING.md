# Contributing to Axiomara

感谢你愿意帮助 Axiomara 变得更可信、更开放。

项目当前处于架构评审阶段。现阶段最有价值的贡献不是大量代码，而是针对以下问题提供可验证反馈：

- 金融账本和成本口径是否正确；
- point-in-time 数据和回测是否避免未来函数；
- A 股数据源授权与迁移边界；
- ACP、MCP 与 Core 的接口边界；
- Agent 权限、prompt injection 和本地隐私；
- MVP 范围与风险消除型 PoC。

## 参与方式

1. 先阅读 [README.md](README.md) 和 [Review 指引](docs/review-guide.md)。
2. Issue 应写清问题、影响、证据和建议的最小改动。
3. 架构变化先讨论并形成 ADR，再提交实现。
4. 不提交真实账户、持仓截图、API Token 或受限金融数据。
5. 不提交承诺收益、规避数据授权或绕过风控的功能。

## Pull Request 原则

- 一个 PR 解决一个边界清楚的问题。
- 说明用户影响、设计取舍和验证方式。
- 涉及契约时同步更新 schema、fixtures 和文档。
- 涉及外部数据时说明来源、许可范围、更新时间和失败行为。
- 涉及 Agent 时必须包含权限拒绝、非法输出和模型不可用路径。

代码目录和测试命令将在 Phase 0 脚手架确定后补充。
