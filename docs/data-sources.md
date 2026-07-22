# Axiomara 数据源策略

> 状态：Research Baseline，正式实现前必须完成真实账号 PoC 和授权复核。  
> 核验日期：2026-07-22

## 1. 结论先行

Axiomara 不应该把某个免费数据接口写死在 Core 中，也不能承诺“开源软件自带完整 A 股数据”。正确形态是：

1. 开源仓库提供 **Data Provider SPI、缓存、质量校验和 BYO credentials**。
2. 个人本地版可优先提供 Tushare adapter，由用户自行配置个人 Token。
3. AKShare 等社区聚合源只作为开发、补充或 best-effort adapter，不作为唯一生产真源。
4. 公告以交易所和巨潮资讯的一手披露做核验，但抓取、缓存和再分发需要单独确认条款。
5. 商业发行必须接入有明确终端展示、加工和再分发授权的供应商；不能沿用个人 Tushare 权限。
6. 首版做收盘后日频，不做实时行情，从根本上降低授权、成本和工程复杂度。

## 2. 数据需求分级

| 优先级 | 数据 | MVP 用途 |
|---|---|---|
| P0 | 标的主数据、交易日历、日线、复权因子 | 账本估值、技术因子、扫描 |
| P0 | 三大财务报表、关键财务指标、披露时间 | 基本面因子和 point-in-time 分析 |
| P0 | 公告索引、标题、发布时间、原文 URL | 事件发现和一手证据 |
| P0 | 指数和行业分类 | 基准、相对强弱和组合暴露 |
| P1 | 业绩预告、快报、回购、增减持 | 事件信号 |
| P1 | 估值、股本、市值和交易状态 | 横截面过滤和排名 |
| P2 | 一致预期、研报、产业链数据 | 更强的预期差分析，通常需商业授权 |
| P3 | 分钟、Tick、Level-2 | 不属于当前产品定位 |

## 3. 候选来源矩阵

| 来源 | 适合阶段 | 优点 | 主要风险 | 建议角色 |
|---|---|---|---|---|
| Tushare Pro | 个人本地 MVP | A 股覆盖较整齐、Python 接入简单 | 个人、不可转让、非商业许可；接口积分和独立权限变化 | 首选个人 adapter |
| AKShare | 开发/补充 | 开源、来源多、快速验证 | 上游页面变化、接口稳定性和原始数据授权不一致 | best-effort adapter，不作唯一真源 |
| 交易所 / 巨潮 | 公告核验 | 一手披露、权威 | 不是默认面向批量产品调用的稳定 API；缓存与再分发需核验 | Evidence verifier |
| 券商导出文件 | 账户事实 | 接近用户实际成交和费用 | 格式多、字段缺失、券商成本口径不同 | Portfolio import source |
| 商业金融数据商 | 商业版 | SLA、覆盖、字段和授权可谈 | 成本高、合同限制和供应商锁定 | 发布前必选 |

Tushare 当前服务协议明确描述为个人、不可转让、非商业用途的许可，因此只能作为用户自行配置的本地个人 adapter，而不是 Axiomara 云服务的数据后端。[Tushare 数据服务协议](https://tushare.pro/document/1?doc_id=405)

上交所把 Level-1、Level-2 等行情作为带授权许可和办理流程的信息服务，这说明“网页能看”不等于“软件可以批量获取并再分发”。[上交所行情服务说明](https://star.sse.com.cn/transparency/services/)

AKShare 提供大量金融数据接口，适合快速验证，但它是对多个上游来源的聚合；每个 adapter 仍需记录上游来源和可用性，不能把 Python 包的开源许可误认为所有数据的再分发许可。[AKShare 文档](https://akshare-hh.readthedocs.io/en/stable/)

## 4. Data Provider SPI

领域层只依赖标准能力：

```python
class MarketDataProvider(Protocol):
    def capabilities(self) -> ProviderCapabilities: ...
    def instruments(self, as_of: date) -> Dataset: ...
    def calendar(self, exchange: str, start: date, end: date) -> Dataset: ...
    def daily_bars(self, symbols: list[str], start: date, end: date) -> Dataset: ...
    def adjustment_factors(self, symbols: list[str], start: date, end: date) -> Dataset: ...
    def fundamentals(self, symbols: list[str], as_of: date) -> Dataset: ...
    def disclosures(self, symbols: list[str], since: datetime) -> Dataset: ...
```

`ProviderCapabilities` 至少声明：

- 市场与数据集覆盖；
- earliest/latest available；
- 更新频率和预期延迟；
- 是否包含历史修订；
- entitlement：`personal_local`、`internal`、`display`、`redistribution`；
- 频率限制和批量上限；
- attribution 要求。

Core 启动时做 capability negotiation，缺少必要数据就关闭对应策略，而不是静默用空值运行。

## 5. 统一数据契约

任何外部记录进入标准层后至少包含：

```text
provider
dataset
instrument_id
market_date
published_at
available_at
fetched_at
revision
raw_record_hash
normalization_version
quality_flags[]
license_scope
```

关键区别：

- `market_date`：数据所属交易日或报告期。
- `published_at`：外部正式发布的时间。
- `available_at`：Axiomara 实际可用于策略的最早时间。
- `fetched_at`：本机抓取时间。

回测只能使用 `available_at <= simulation_time` 的记录。

## 6. 数据质量和冲突

### 6.1 导入门槛

- Schema 和类型校验。
- 主键重复与日期连续性检查。
- OHLC 合法性、成交量非负和复权跳变检查。
- 财务勾稽和量纲检查。
- 公告发布时间、证券代码和原文哈希检查。
- 与上一完整 manifest 的覆盖率和异常变化比较。

### 6.2 多源优先级

优先级按字段配置，而不是按供应商全局配置。例如公告发布时间优先一手披露，日线可优先授权行情源。发生冲突时：

1. 保存所有原始值和哈希；
2. 选择配置中的 canonical value；
3. 产生 `DATA_CONFLICT` 告警；
4. 影响关键结论时将建议降级。

## 7. 缓存与更新

- 原始响应落到 content-addressed raw zone，禁止原地覆盖。
- 标准化数据按 `provider/dataset/market/year/month` 分区为 Parquet。
- 每次成功同步产生 manifest，只有完整校验通过才切换 current pointer。
- 同步操作幂等；失败不能破坏上一个完整快照。
- Provider Token 存 OS Keychain，日志只记录 provider 和 credential alias。

## 8. MVP 推荐组合

### 个人开发版

- Tushare：主数据、日线、复权、财务、指数和基础行业数据。
- 公告 adapter：先验证 Tushare 公告权限；一手网站仅用于链接和人工核验。
- 券商 CSV/XLSX：成交真源。
- 截图：只生成待确认录入草稿。
- 不承诺实时，不抓取需要登录或绕过限制的页面。

### 开源发行版

- 不附带共享 Token 和集中数据代理。
- 提供 provider plugin interface、mock dataset 和示例 adapter。
- 用户明确启用各 provider，并看到其授权范围和数据质量状态。
- 测试不能依赖外部实时接口，使用固定 fixtures。

### 商业版前置条件

- 由律师和数据供应商书面确认终端展示、派生指标、缓存、用户数、地域和再分发权限。
- 建立 entitlement enforcement，不让个人 adapter 在 server/multi-user 模式启动。
- 准备双供应商或可迁移方案，避免核心 schema 依赖厂商字段。

## 9. 实现前必须完成的 PoC

1. 用真实个人账号拉取 5 年日线、复权和财务样本，记录耗时、限频和缺口。
2. 选择 20 家含上市、退市、停牌、ST 和公司行为的公司做正确性样本。
3. 验证公告索引和 PDF 原文的获取方式、权限与稳定性。
4. 比较至少两个来源在复权、财务披露时间和行业分类上的差异。
5. 将授权条款、接口版本和核验日期写入 adapter manifest。

在这些 PoC 通过前，文档中的“Tushare 首选”只是待验证假设。
