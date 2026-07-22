# Axiomara Agent、ACP 与 MCP 设计

> 基准：遵循 Zed 推动的 Agent Client Protocol，不 fork 私有协议。

## 1. 为什么 ACP 合理

ACP 适合 GUI 与多个 Agent 之间的 client-agent 通信。协议以 JSON-RPC 为基础，支持流式通知、双向请求、权限请求和多个并发 session；标准运行方式是 client 按需启动 agent subprocess，通过 stdin/stdout 通信。[ACP Architecture](https://agentclientprotocol.com/get-started/architecture)

Zed 已把 Codex、Claude 等作为外部 Agent 接入，并明确外部 Agent 通常自行管理认证、模型、工具和配置。[Zed External Agents](https://zed.dev/docs/ai/external-agents)

这与 Axiomara 的需要吻合，但需要记住：ACP 解决的是 Agent UX，不是投资领域协议，也不替代 Core。

## 2. 协议分层

```text
Axiomara Desk
  └─ ACP client / Agent Runtime Gateway
       ├─ Codex ACP agent
       ├─ Claude ACP agent
       └─ other ACP agents
            └─ Axiomara MCP
                 └─ Core application service
```

- Northbound ACP：会话、prompt、stream、permission、cancel、resume。
- Southbound MCP：组合、行情、证据、筛选和草案提交工具。
- Domain API：Core 自己的类型化 application API，是 GUI 和 MCP 的共同真源。

## 3. Zed 可借鉴与不可照搬之处

### 可借鉴

- 外部 Agent 是独立进程，自己拥有认证和配置。
- 统一 thread/session UI，不按模型厂商复制页面。
- 能力协商，不假设每个 Agent 支持相同功能。
- 工具调用展示、用户授权、取消和日志。
- MCP server 可以作为能力注入给外部 Agent。
- Agent 崩溃不影响主应用和用户数据。

### 不应照搬

- Axiomara 不是代码编辑器，不给 Agent 默认文件系统或 shell 能力。
- 持仓与建议不是“Agent thread 内容”，不能只存在对话历史里。
- 不把 Agent 自己的 Skills 当作安全边界；安全必须由 Core/MCP enforcement 实现。
- 不假设 project working directory 是必要上下文。
- 不暴露完整账户，除非当前任务确实需要组合适配。

## 4. Agent Runtime Gateway

统一事件模型至少包含：

```text
session.created
session.restored
message.delta
status.update
tool.requested
tool.permission_required
tool.started
tool.completed
artifact.produced
recommendation.draft_submitted
session.completed
session.failed
session.cancelled
```

每个 event 包含 `session_id`、`run_id`、单调递增 `seq` 和时间戳。Gateway 负责将不同 adapter 的差异映射到统一事件，但不得伪造不支持的 capability。

### 必须支持的能力

- 初始化和 capability negotiation；
- 创建、取消和关闭 session；
- 流式文本与工具状态；
- 权限请求与用户响应；
- 进程退出、超时和重连错误；
- 原始 ACP 日志的可选诊断记录，默认脱敏。

### 可以延后的能力

- 跨设备 session 同步；
- 多 Agent 同时编辑同一研究稿；
- 自动 session import；
- 自定义 ACP 扩展。

## 5. Axiomara MCP 工具面

### Portfolio

```text
portfolio_get_snapshot
portfolio_get_theses
portfolio_get_constraints
portfolio_analyze_risk
```

### Market and Radar

```text
market_get_state
market_get_bars
market_rank_industries
radar_scan
radar_get_candidate
```

### Company and Evidence

```text
company_get_fundamentals
company_get_disclosures
company_compare_peers
evidence_get
evidence_search
```

### Research and Recommendation

```text
research_get_thesis
research_submit_thesis_update_draft
recommendation_submit_draft
recommendation_get_validation
recommendation_track_outcome
```

每个工具响应必须包含：

```json
{
  "data": {},
  "as_of": "2026-07-22T15:30:00+08:00",
  "sources": [],
  "data_quality": "GOOD",
  "warnings": [],
  "trace_id": "..."
}
```

## 6. 权限模型

| 能力 | 默认 | 是否每次确认 |
|---|---|---|
| 读取公开市场数据 | 允许 | 否 |
| 读取当前任务相关持仓摘要 | 允许 | 首次说明范围 |
| 读取完整成交历史 | 拒绝 | 是 |
| 调用联网研究 | 受限 | 按 Agent 和任务策略 |
| 提交建议草案 | 允许 | 否，Core 仍校验 |
| 修改 thesis 草案 | 允许 | 保存正式版本前确认 |
| 修改约束或成交 | 拒绝 | 不向 Agent 暴露 |
| 启动后台 Agent | 拒绝 | 必须显式 opt-in |
| 自动交易 | 不存在 | MVP 不提供 |

权限判断由 Desk 展示、Core/MCP enforcement；不能只依赖 Agent 自报。

## 7. Prompt 与 Skills 体系

建议以版本化 methodology package 存放：

```text
methodologies/
├── evidence-policy/
├── portfolio-review/
├── market-screening/
├── company-deep-research/
├── industry-cycle-analysis/
├── bull-bear-debate/
└── recommendation-review/
```

每个方法包定义：

- 适用任务和停止条件；
- 必须调用的 Core 工具；
- 证据层级和时效要求；
- 不得由 LLM 计算的字段；
- 结构化输出 schema；
- 失败和 `INSUFFICIENT_DATA` 路径；
- 版本与回归样例。

方法包可以映射为不同 Agent 的原生 Skill，但 Axiomara 仍以自身 schema 和 Core 校验为准。

## 8. 多 Agent 策略

MVP 不默认建立“Agent 委员会”。推荐顺序：

1. 单 Agent 按阶段完成事实收集、正方、反方和草案。
2. Core 执行确定性校验。
3. 只有高影响、证据冲突或用户主动要求时，再调用第二 Agent 做独立 review。

原因是多 Agent 一致不等于事实正确，还会放大成本、延迟和相同模型偏差。

## 9. 兼容性测试

- 用 Mock ACP Agent 覆盖事件乱序、断流、取消、权限拒绝和非法 schema。
- 对 Codex 和 Claude 分别做 capability contract test。
- 固定 MCP fixtures，确保换 Agent 不改变数值结果。
- 对 ACP 版本升级建立兼容矩阵；adapter 内消化差异。
- 未实现 capability 必须显式返回 unsupported，不能静默降级。
