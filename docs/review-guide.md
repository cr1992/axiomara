# Axiomara Review 指引

## 1. Review 目标

请把这次 review 当作“是否值得进入 Phase 0 PoC”的架构闸门，不是文字润色，也不要直接开始编码。

Reviewer 应优先发现：

- 会导致账本或建议不可信的模型错误；
- ACP、MCP、Core 和 GUI 之间的错误边界；
- 数据源稳定性、授权和 point-in-time 缺口；
- Agent 越权、prompt injection 和隐私泄漏路径；
- 无法在个人桌面应用中落地的复杂度；
- 被遗漏的产品或合规风险。

## 2. 建议阅读顺序

1. `README.md`：产品判断和文档地图。
2. `docs/product.md`：用户、范围和成功标准。
3. `docs/design.md`：Core、进程、存储和建议闭环。
4. `docs/data-sources.md`：数据可得性和授权。
5. `docs/agent-protocols.md`：ACP/MCP 边界。
6. `docs/screenshot-import.md`：截图录入的安全语义。
7. `docs/security-and-compliance.md`：威胁与发布边界。
8. `docs/roadmap.md`：验证顺序和 MVP 范围。

## 3. 必答问题

### 3.1 产品和范围

1. “持续分析持仓”和“主动发现机会”是否应共享同一 Core，还是应拆成两个产品？
2. 条件化建议语义是否对用户足够清楚，还是依然容易被理解为直接荐股？
3. 日频、收盘后分析能否满足产品承诺？哪些文案暗示了实时能力？
4. MVP 哪三项应该删除，哪三项不能再延后？

### 3.2 Core 和数据模型

1. Portfolio Ledger 能否处理分批成交、费用、税费、分红、送转、拆并股和券商摊薄成本？
2. `Transaction`、`OpeningPosition`、`PositionLot` 和 `broker_display_cost` 的语义是否完备？
3. SQLite + Parquet 起步、按需引入 DuckDB 是否合理？
4. `published_at`、`available_at`、revision 和 manifest 是否足以避免未来函数？
5. 是否存在双写、不可恢复状态或后台任务并发写问题？

### 3.3 数据源

1. Tushare 个人 adapter 是否足够支撑本地 PoC，哪些 P0 数据需要第二来源？
2. 公告索引、原文下载、缓存和展示的授权边界是否正确？
3. AKShare 应只用于开发补充，还是可以承担某些生产数据集？请逐数据集判断。
4. Provider entitlement 是否能阻止个人授权被误用于商业/多用户模式？
5. 商业化前最现实的数据供应商迁移路线是什么？

### 3.4 ACP、MCP 和 Agent

1. 以 Zed ACP v1 为兼容基线是否合理？有哪些金融产品需要但 ACP 不保证的能力？
2. `AgentRuntime` 是否遗漏 capability negotiation、事件顺序、重连或权限语义？
3. MCP 工具是否过宽、过窄或泄露了账户和数据源实现细节？
4. “Agent 提草案、Core 校验”能否防住模型错误？还有哪些必须由 Core 重算？
5. 单 Agent 分阶段 + 可选第二 Agent review 是否优于默认多 Agent？

### 3.5 截图、隐私和安全

1. 截图只能生成 `ImportDraft` 且必须确认，是否足以避免错误入账？
2. 本地 OCR、远程视觉模型和脱敏流程的默认值是否正确？
3. 哪些 prompt injection 场景仍能穿透工具和 Core 边界？
4. Electron Renderer、sidecar token、Keychain 和日志模型有哪些缺口？
5. 删除、备份、迁移和崩溃报告是否遗漏敏感数据路径？

### 3.6 实施可行性

1. Phase 0 的 PoC 是否能尽早推翻错误假设？
2. Python sidecar 的打包和升级成本是否值得，是否应换成单语言 Core？
3. macOS-first 是否是合理减法？
4. 哪些 contract 和 golden tests 必须先于 GUI？
5. 给出最高优先级的五个风险，并分别说明概率、影响和缓解措施。

## 4. Review 纪律

- 区分 **blocking**、**should-fix** 和 **question**。
- 每个问题引用具体文件和章节。
- 不仅指出问题，还要给出最小可行修改方案。
- 若建议更换技术，说明它解决的具体风险及新增成本。
- 对数据和协议的时效性判断应引用一手资料。
- 不以“LLM 能理解”代替 schema、校验、权限或测试。
- 不以 disclaimer 代替数据授权和产品行为设计。

## 5. 推荐输出模板

```markdown
# Axiomara Architecture Review

## 总体结论
通过 / 有条件通过 / 不通过

## Blocking
1. [标题]
   - 位置：docs/xxx.md §x
   - 问题：
   - 用户/工程影响：
   - 最小修改建议：

## Should-fix
1. ...

## Open questions
1. ...

## 最高风险 Top 5
| 风险 | 概率 | 影响 | 缓解 |
|---|---|---|---|

## 建议 MVP 删减
- 删除：
- 保留：
- 延后：

## 最终建议
是否进入 Phase 0，以及进入前必须修改什么。
```

## 6. 可直接交给 Review Agent 的 Prompt

```text
你是一名同时熟悉个人投资产品、金融数据工程、桌面应用安全和 Agent 协议的 Staff+ 架构师。

请审阅 Axiomara 仓库的全部设计文档。不要修改文件，不要写实现代码。你的目标是判断方案是否值得进入 Phase 0 PoC。

重点检查：
1. Core / GUI / ACP / MCP / Agent 的边界和调用方向；
2. 账本、数据版本、point-in-time 和建议生命周期的正确性；
3. A 股数据源的可得性、稳定性、授权与商业化迁移；
4. 截图导入、prompt injection、隐私和本地进程安全；
5. MVP 是否过大，以及哪些 PoC 能最早推翻错误假设。

要求：
- 按 blocking / should-fix / question 分类；
- 每项引用文件和章节；
- 给出最小修改建议，不要只说“需要进一步考虑”；
- 列出最高风险 Top 5；
- 明确结论：通过、有条件通过或不通过；
- 对会变化的协议、数据授权和法律事实优先引用官方来源。
```
