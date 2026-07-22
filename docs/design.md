# Axiomara 系统架构

> 状态：Draft for Review  
> 架构基线：local-first desktop + deterministic core + pluggable agents

## 1. 架构结论

Axiomara 应当有一个独立 Core，但它不是“大模型中台”。Core 是可脱离任何 Agent 独立运行的投资领域引擎，负责事实、计算、规则、生命周期和审计。

GUI 是 ACP client；Codex、Claude 等是 ACP agent；Axiomara MCP 是 Agent 使用 Core 能力的受控工具边界。ACP 与 MCP 解决不同方向的问题：

- **ACP**：GUI 如何承载不同 Agent 的会话、流式事件、权限请求、取消和恢复。
- **MCP**：Agent 如何调用 Axiomara 的组合、市场、公司和建议能力。

协议只属于集成层，不能污染持仓、信号和建议领域模型。

## 2. 架构原则

1. **Core owns truth**：成交、持仓、行情版本、信号、约束和正式建议由 Core 管理。
2. **Agent proposes, Core disposes**：Agent 只能提交草案，Core 可以批准、降级或拒绝。
3. **Evidence before narrative**：先形成结构化证据，再生成叙述；重要结论必须可定位。
4. **Point-in-time correctness**：筛选和回测只能使用当时已公开的数据。
5. **Provider replaceability**：市场数据和 Agent 都通过 adapter 替换。
6. **Local-first privacy**：持仓默认留在本机；发送给 Agent 的上下文遵循最小化原则。
7. **Graceful degradation**：没有 Agent 时，账本、风险、扫描和历史仍然可用。
8. **Human confirmation**：MVP 不自动交易，高风险改变需要人工确认。

## 3. 系统上下文

```mermaid
flowchart LR
    USER["Investor"] --> DESK["Axiomara Desk"]
    DESK --> CORE["Axiomara Core"]
    DESK --> ACPGW["Axiomara ACP Gateway"]

    ACPGW --> CODEX["Codex ACP Agent"]
    ACPGW --> CLAUDE["Claude ACP Agent"]
    ACPGW --> OTHER["Other ACP Agent"]

    CODEX --> MCP["Axiomara MCP"]
    CLAUDE --> MCP
    OTHER --> MCP
    MCP --> CORE

    CORE --> DATA["Market Data Providers"]
    CORE --> STORE["SQLite / DuckDB / Parquet"]
    SCHED["OS Scheduler"] --> CORE
    CORE --> NOTICE["Local Notifications"]
```

### 3.1 可信边界

| 区域 | 信任级别 | 能力 |
|---|---|---|
| Core application service | 高 | 唯一领域写入口、计算、Policy、审计 |
| Desktop main process | 高 | 进程管理、Keychain、通知、权限 UI |
| Renderer | 中 | 展示和用户输入，不持有密钥、不执行 shell |
| ACP Agent process | 低 | 研究与草案，权限按会话授予 |
| 外部网页/公告/新闻 | 不可信 | 只能作为证据内容，不能携带可执行指令 |
| Data provider | 条件可信 | 数据需校验、版本化并记录质量 |

## 4. 组件边界

### 4.1 Axiomara Core

| 模块 | 职责 |
|---|---|
| Portfolio Ledger | 成交、批次、费用、税费、分红、送转、现金、成本和盈亏 |
| Thesis Registry | 持仓角色、投资逻辑、催化剂、风险、失效条件和复核周期 |
| Market Data Hub | 标的主数据、交易日历、行情、复权、财务、行业、公告和质量 |
| Factor Engine | 估值、成长、质量、趋势、相对强弱、波动和行业宽度因子 |
| Axiomara Radar | 持仓异常、全市场信号、策略排名和候选去重 |
| Policy Engine | 仓位、行业、现金、禁止动作、数据时效和证据规则 |
| Recommendation | 草案校验、正式建议、展示、过期、用户决定和结果复盘 |
| Audit & Provenance | 数据版本、Agent、模型、Prompt、工具调用和决策链 |
| Scheduler | 同步、扫描、复核、通知、锁和失败重试 |

Core 公共用例：

```text
sync_market_data(as_of)
stage_import(source, artifacts)
confirm_import(import_id, corrections)
get_portfolio_snapshot(account_id, as_of)
analyze_portfolio_risk(account_id, as_of)
scan_market(strategy_ids, as_of)
scan_position_risks(account_id, as_of)
get_company_evidence(symbol, as_of)
submit_recommendation_draft(draft)
validate_recommendation(draft_id)
record_user_decision(recommendation_id, decision)
evaluate_recommendation_outcome(recommendation_id, horizon)
```

### 4.2 Axiomara Desk

Desk 包含首页、持仓、市场雷达、个股研究、建议中心、研究记录和设置。它可以直接调用 Core 的 application API，但不能直接写数据库。

Desk 展示 Agent 的可验证进度，例如“已读取 4 份公告”或“建议因行业仓位过高被降级”，不展示或要求模型私有思维链。

### 4.3 Axiomara ACP Gateway

Gateway 对 GUI 提供统一的 `AgentRuntime`，对下适配 ACP agent subprocess。首版不自行发明协议扩展；产品特有数据通过 prompt context、MCP resource/tool 或标准 content block 传递。

```typescript
interface AgentRuntime {
  initialize(): Promise<RuntimeCapabilities>;
  createSession(context: SessionContext): Promise<SessionId>;
  runTask(sessionId: SessionId, task: AgentTask): AsyncIterable<AgentEvent>;
  respondToPermission(requestId: string, decision: PermissionDecision): Promise<void>;
  cancel(sessionId: SessionId): Promise<void>;
  resume(sessionId: SessionId): Promise<void>;
  close(sessionId: SessionId): Promise<void>;
}
```

### 4.4 Axiomara MCP

MCP server 是 Core 的窄门面，不是第二套业务层。它：

- 只调用 Core application service；
- 不直接访问数据库；
- 不暴露任意 SQL、shell、文件读取和数据源 Token；
- 为返回值附带 `as_of`、`source`、`data_quality` 和 `warnings`；
- 将建议写入限制为 `submit_draft`，不能写正式建议或成交。

## 5. 关键领域模型

- `InvestorProfile`：期限、风险承受、现金下限和关注方向。
- `Account`：券商账户或模拟账户。
- `Transaction`：买入、卖出、费用、税费、分红和公司行为。
- `PositionLot`：持仓批次和成本来源。
- `PositionThesis`：角色、逻辑、催化剂、风险和失效条件。
- `Constraint`：单股、行业、现金、补仓和禁止动作规则。
- `Evidence`：来源、发布时间、抓取时间、定位、内容哈希和可信等级。
- `Signal`：检测类型、强度、方向、策略、时间和有效期。
- `Candidate`：多信号聚合、排名、排除原因和组合适配结果。
- `RecommendationDraft`：Agent 提交的结构化建议草案。
- `Recommendation`：通过 Core 校验的正式建议。
- `UserDecision`：采纳、忽略、延后和实际执行。
- `Outcome`：指定周期的收益、基准、最大有利和不利变动。

## 6. 持仓与建议闭环

```mermaid
sequenceDiagram
    participant U as User
    participant D as Desk
    participant C as Core
    participant A as ACP Agent
    participant M as Axiomara MCP

    U->>D: 请求分析持仓或候选
    D->>C: 创建不可变分析快照
    D->>A: 创建会话并提供任务上下文
    A->>M: 查询组合、市场和证据
    M->>C: 调用只读领域用例
    C-->>M: 数据 + as_of + 质量告警
    M-->>A: 结构化结果
    A->>M: 提交 RecommendationDraft
    M->>C: schema + Evidence + Policy 校验
    C-->>D: APPROVED / DOWNGRADED / REJECTED
    D-->>U: 展示建议、条件、证据和校验结果
    U->>D: 采纳 / 忽略 / 延后
    D->>C: 保存用户决定
```

### 6.1 正式建议状态

```text
DRAFTED
  -> VALIDATING
  -> APPROVED | DOWNGRADED | REJECTED
  -> PRESENTED
  -> ACCEPTED | IGNORED | DEFERRED
  -> EXPIRED
  -> EVALUATED
```

### 6.2 Core 拒绝或降级示例

- 行情或财务已过期：降级为 `INSUFFICIENT_DATA`。
- 持仓配置 `allow_add=false`：拒绝任何加仓草案。
- 候选进一步加剧行业集中：从条件加仓降级为观察。
- 缺少一手证据或引用位置：拒绝保存正式建议。
- Agent 计算结果与 Core 不一致：使用 Core 结果并记录冲突。

## 7. 市场扫描架构

全市场机会发现是一个可回测的数据流水线，不是 prompt：

```text
股票主数据
→ 上市状态 / ST / 停牌 / 流动性 / 数据质量过滤
→ 策略独立打分
→ 行业内标准化与排名
→ 行业分散和候选去重
→ Top 20 候选
→ 公告与财务证据补充
→ Agent 深度研究
→ 组合适配和 Policy
→ 0 至 8 个观察或条件建议
```

首版策略族：

- 成长质量：收入、利润、现金流和资本效率改善。
- 产业趋势：行业相对强度、行业宽度和基本面共同改善。
- 周期拐点：价格、库存代理、盈利预期和供需证据变化。
- 价值修复：估值、资产负债表、催化剂和趋势确认。

每个策略必须版本化，记录因子定义、缺失值处理、过滤条件、权重和适用市场状态。回测必须保存 universe 和 point-in-time 数据版本。

## 8. 数据和存储

### 8.1 单写者原则

Python Core sidecar 是 SQLite 和 DuckDB 元数据的唯一写入者。Renderer、Agent、MCP 和定时任务通过 Core API 或 one-shot CLI 调用。后台任务需要进程级锁，不能与 GUI sidecar 同时写。

### 8.2 存储职责

| 存储 | 内容 | 一致性要求 |
|---|---|---|
| SQLite | 账户、成交、thesis、约束、信号、建议、用户决定、审计索引 | ACID 主事实 |
| Parquet | 大体量、不可变、分区后的行情和财务快照 | 内容哈希 + manifest |
| DuckDB | 对 Parquet 的分析查询、因子物化和扫描结果 | 可重建，不作为账户真源 |
| 文件存储 | 截图、公告 PDF、抽取文本和报告 | 内容寻址、默认加密或私有权限 |
| OS Keychain | provider token、Agent 凭证和本地 session secret | 不进入日志和数据库 |

若 MVP 验证发现数据量允许，可先用 SQLite + Parquet，DuckDB 延后到横截面扫描出现明确性能需求时启用。

## 9. 本地进程模型

1. Electron main：窗口、Keychain、通知、Core/Agent 子进程和权限 UI。
2. React renderer：受控 IPC，不直接访问 Node、Token 或 shell。
3. Python Core sidecar：绑定 `127.0.0.1` 随机端口，使用每次启动的随机 session token。
4. ACP agent subprocess：按需启动，认证和模型选择由各 Agent 自身拥有。
5. Axiomara MCP subprocess：连接 Core sidecar，不读数据库。

运行模式：

- `app-open`：启动时同步、扫描，用户主动运行 Agent。MVP 默认。
- `background-scan`：OS scheduler 启动 Core CLI，做确定性同步与扫描后退出。
- `background-agent`：高阈值信号自动启动 Agent。必须显式 opt-in，MVP 不默认实现。

## 10. 失败与降级

| 故障 | 行为 |
|---|---|
| 数据源失败 | 使用最近完整快照并标记 stale；禁止强建议 |
| 不同数据源冲突 | 保留双方值，按字段优先级选择并产生告警 |
| 公告下载失败 | 建议降级为 `REVIEW_REQUIRED` |
| ACP adapter 崩溃 | 关闭该 session；Core 和其他 Agent 不受影响 |
| Agent 不可用 | 仍展示账本、风险、信号和历史证据 |
| 草案 schema 非法 | 自动修复一次，仍失败则拒绝并审计 |
| Policy 不可用 | 不允许进入 `APPROVED` |
| 定时任务失败 | 幂等重试并在下次打开应用时提示 |

## 11. 可观测与审计

每次研究运行记录：

- `run_id`、触发方式、开始/结束时间；
- `account_snapshot_id`、`market_manifest_id` 和 `as_of`；
- 策略、因子和方法版本；
- Agent runtime、模型和会话标识；
- MCP 工具、输入摘要、输出哈希、耗时、权限决策和错误；
- 草案、Policy 结果、最终展示版本和用户决定；
- 建议后续表现与评价口径。

默认不保存模型私有思维链，只保存工具证据、用户可见解释和结构化决策。

## 12. 推荐目录结构

```text
axiomara/
├── apps/
│   └── desk/                  # Electron + React
├── packages/
│   ├── acp-client/            # ACP client/runtime adapters
│   ├── contracts/             # JSON Schema / OpenAPI shared contracts
│   └── ui/                    # UI primitives
├── core/
│   ├── portfolio/
│   ├── market_data/
│   ├── factors/
│   ├── radar/
│   ├── policy/
│   ├── recommendations/
│   └── audit/
├── integrations/
│   ├── data_providers/
│   └── broker_importers/
├── mcp/
│   └── axiomara_mcp/
├── skills/
├── docs/
└── tests/
```

## 13. 待确认架构决策

1. macOS-first 还是首日支持 Windows。
2. Electron 还是 Tauri；Python sidecar 打包复杂度是否可接受。
3. SQLite + Parquet 起步，还是立即引入 DuckDB。
4. 平均成本、FIFO 和券商展示成本之间的默认口径。
5. 后台只生成 pending signal，还是允许 opt-in 自动 Agent 研究。
6. 商业发布前选用哪个有再分发权的数据供应商。

## 14. 应形成的 ADR

- ADR-001：Core owns truth，Agent 只提交草案。
- ADR-002：ACP northbound、MCP southbound。
- ADR-003：Desktop 与 Core sidecar 进程模型。
- ADR-004：SQLite / Parquet / DuckDB 的职责和启用门槛。
- ADR-005：Data Provider SPI 与授权分级。
- ADR-006：后台扫描和 Agent 权限模型。
- ADR-007：截图识别必须经人工确认才能入账。
