# 持仓截图导入设计

## 1. 定位

截图导入是“辅助录入”，不是账户事实真源。OCR 或视觉模型只能生成 `ImportDraft`；用户逐项确认后，Core 才能生成账本记录。

优先级始终是：

```text
券商成交 CSV/XLSX > 券商持仓导出 > 用户确认的截图草稿 > 未确认 OCR
```

截图通常只有当前持仓摘要，无法重建历史成交、费用、分红和真实已实现盈亏。因此截图导入默认创建“期初持仓”，并清楚标记成本来源。

## 2. 导入流程

```mermaid
flowchart LR
    IMG["Screenshot"] --> PRE["Local preprocessing"]
    PRE --> OCR["OCR / vision extraction"]
    OCR --> DRAFT["ImportDraft"]
    DRAFT --> VALIDATE["Symbol and arithmetic validation"]
    VALIDATE --> REVIEW["User review and correction"]
    REVIEW --> CONFIRM["Explicit confirmation"]
    CONFIRM --> LEDGER["Opening positions / transactions"]
    LEDGER --> RECON["Reconciliation report"]
```

## 3. ImportDraft

```json
{
  "broker_hint": "unknown",
  "account_alias": "A股账户",
  "captured_at": null,
  "currency": "CNY",
  "positions": [
    {
      "raw_name": "紫金矿业",
      "symbol": "601899.SH",
      "quantity": 1000,
      "displayed_cost": 29.175,
      "market_value": 31700,
      "last_price": 31.70,
      "unrealized_pnl": null,
      "confidence": {
        "symbol": 0.99,
        "quantity": 0.96,
        "displayed_cost": 0.82
      },
      "evidence_boxes": []
    }
  ],
  "warnings": []
}
```

每个字段保留识别置信度和图片定位框，方便用户点击回看原图位置。

## 4. 校验规则

- 股票名称和代码必须匹配证券主数据。
- 数量必须满足市场数量规则，异常零股需提示但不能擅自修正。
- `quantity × last_price` 与市值差异超过阈值时标红。
- 成本、现价、盈亏之间做一致性检查。
- 同一截图重复上传通过感知哈希和内容哈希识别。
- 截图时间未知时不得冒充当前持仓。
- 模糊、遮挡或低置信字段必须人工输入。
- 不从截图猜测未显示的费用、税费和已实现盈亏。

## 5. 隐私和模型选择

- 默认本地预处理：裁剪应用外区域、检测姓名/账号/身份证/手机号并遮罩。
- 原图默认不发送给远程 Agent；优先本地 OCR。
- 若用户选择远程视觉模型，先展示将发送的裁剪预览、供应商和数据范围。
- 原始截图使用应用私有目录和受限文件权限；支持导入后删除原图，仅保留字段和哈希。
- 不把截图放入通用 Agent 工作目录，避免被无关任务读取。

## 6. 入账语义

截图确认后可以生成：

- `OpeningPosition`：截至某日的数量和券商展示成本；或
- 用户补充日期、成交价、费用后的 `Transaction`。

不得把券商因历史卖出摊薄后的“显示成本”自动解释为实际买入成本。账本同时保留：

- `book_cost`：按导入成交重建的成本；
- `broker_display_cost`：截图或导出中展示的券商口径；
- `cost_basis_quality`：`EXACT` / `PARTIAL` / `DISPLAY_ONLY`。

## 7. 验收样本

测试集至少覆盖：

- 深色和浅色券商界面；
- 千位分隔、负号、百分号和不同小数位；
- A 股、ETF、可转债和退市/更名标的；
- 多页滚动、重复行和总计行；
- 图片压缩、模糊、遮挡和水印；
- 同名证券、代码缺失和错误识别；
- 券商显示成本被卖出收益摊薄的案例。

安全目标是“错误不能静默入账”，而不是只追求 OCR 字段准确率。
