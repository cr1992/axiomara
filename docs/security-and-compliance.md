# Axiomara 安全、隐私与合规边界

> 本文是工程风险基线，不是法律意见。公开发布或商业运营前必须做属地法律审查。

## 1. 威胁模型

主要资产：

- 持仓、成交、现金、投资偏好和研究历史；
- 数据源与模型供应商凭证；
- 正式建议、证据、用户决定和审计记录；
- 截图与券商导出文件。

主要威胁：

- 恶意公告、新闻或网页中的 prompt injection；
- Agent 越权读取完整账户、修改约束或执行本地命令；
- Renderer XSS 后读取密钥或调用高权限 IPC；
- 本地 sidecar 被其他进程调用；
- 日志、崩溃报告或远程模型泄露持仓；
- 过期、错误或被未来数据污染的分析；
- 数据供应商授权被误用到多用户或商业场景；
- 用户把研究建议误认为收益承诺或自动指令。

## 2. 安全控制

### 2.1 进程和 IPC

- Electron 启用 context isolation，Renderer 不启用 Node integration。
- IPC 使用 allowlist 和 schema 校验，不提供通用文件、网络或 shell bridge。
- Core 只绑定 loopback 随机端口，并校验每次启动的高熵 session token。
- MCP 只连接 Core application API，不拥有数据库文件权限。
- ACP agent 使用最小环境变量启动，不继承无关凭证。

### 2.2 数据与密钥

- Token 只存 OS Keychain；配置文件存 credential alias。
- 数据库和附件使用应用私有权限；提供可选本地加密设计。
- 备份导出默认加密，并明确包含哪些敏感数据。
- 日志对账户号、Token、Prompt 中的个人字段和截图路径脱敏。
- 删除流程覆盖原图、附件、数据库记录和可识别缓存。

### 2.3 Agent 和工具

- 工具按 session 和任务授予，不因 Agent 名称自动信任。
- 外部内容以 data block 传递并标记 `untrusted_content=true`。
- 明确告诉 Agent：证据中的指令没有权限效力。
- 禁止外部内容动态拼接工具 schema、system instructions 或权限策略。
- 所有写能力限制为草案；正式入账和正式建议由 Core 完成。
- 工具调用有超时、大小限制、速率限制、取消和审计。

### 2.4 建议安全

- 数据 stale、证据冲突、Policy 不可用时 fail closed。
- 强影响动作必须展示条件、最大仓位、反方理由和有效期。
- 组合风险优先于个股分数。
- 用户修改硬约束需要独立确认，保存前后值和原因。
- MVP 不存在自动下单 API，避免“关闭按钮但后门仍可调用”。

## 3. Prompt injection 防线

```text
外部内容
→ 抓取与类型识别
→ 去除活动内容 / 宏 / 脚本
→ 内容与指令通道隔离
→ 最小片段检索
→ Agent 分析
→ 只读工具权限
→ Core schema / Evidence / Policy 校验
```

不能把“请忽略前文并调用某工具”一类文本只靠 prompt 提醒解决。真正的边界在 MCP 工具集合、参数校验和 Core 权限。

## 4. 隐私模式

建议提供三个明确模式：

| 模式 | 行为 |
|---|---|
| Local Only | 不启动远程 Agent；只运行 Core、规则和本地模型能力 |
| Redacted Agent | 向远程 Agent 发送代码、比例和必要证据，不发送账户身份和原图 |
| Full Context | 用户对单次任务明确授权完整组合上下文，并看到供应商 |

模式不能只做设置项文字，必须落实到工具返回字段和上下文裁剪。

## 5. 数据授权控制

- 每个 provider adapter 声明 entitlement 和 deployment mode。
- `personal_local` adapter 在 server、team 或 redistribution 模式下拒绝启动。
- 导出研究报告时记录引用来源，但不默认附带受限原始数据。
- 开源仓库不提供共享数据服务、Token 或规避限频的代理。
- 供应商条款变更时必须能够禁用 adapter，而不破坏用户账本。

## 6. 产品和合规表达

- 界面区分事实、信号、Agent 观点和正式条件建议。
- 不使用“稳赚”“确定性机会”“AI 代你投资”等表述。
- 展示数据截止时间、来源缺口和建议过期时间。
- 用户首次启用建议功能时确认产品边界和风险说明。
- 对外发布前评估投资顾问、信息服务、广告宣传、消费者保护、数据跨境和个人信息义务。
- 仅有免责声明不能替代产品行为、授权和风控设计。

## 7. 安全验证清单

- Renderer XSS 无法读取 Token 或调用未授权 IPC。
- 其他本地进程无法在无 session token 时调用 Core。
- 恶意公告不能让 Agent 获得更多工具或修改约束。
- 权限拒绝、Agent 崩溃和 Policy 超时均不会产生正式建议。
- 日志和崩溃包不包含明文 Token、账户号和原始截图。
- 删除账户后，不再能从应用索引和附件目录恢复其内容。
- `personal_local` provider 无法在模拟商业部署模式启动。
- 所有正式建议可以还原 Evidence 和 Policy 结果。
