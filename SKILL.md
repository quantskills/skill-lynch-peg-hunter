---
name: skill-lynch-peg-hunter
description: Screen and score A-share growth equities using Peter Lynch PEG valuation, earnings growth, cash-flow quality, optional analyst consensus, risk gates, and lightweight backtests. Use when running PEG growth stock screening or querying pre-built scores.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-lynch-peg-hunter
  repository_url: https://github.com/quantskills/skill-lynch-peg-hunter
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / 王哲
  catalog:
    category: "06"
    subcategory: 06.investor-research-models
  workflow:
    primary_stage: factor-screening
    workflow_stages:
    - data-ingestion
    - factor-screening
    - backtesting
    - evaluation
  tags:
  - peter-lynch
  - peg-ratio
  - growth-investing
  - a-share
  - fundamental-screening
  requires: []
  summary_zh: 基于彼得·林奇 PEG 估值、盈利成长、现金流质量与风险阻断规则进行 A 股成长股筛选、评分与轻量回测。
  summary_en: Screens and scores A-share growth stocks using Peter Lynch PEG valuation, earnings growth, cash-flow quality, and risk gates.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# Peter Lynch PEG 成长股 Hunter

## 工具定位

- 工具类型：监控预警型 / 评估体系型 BUILD
- 解决问题：把 PE、盈利增长、PEG、财务质量和可选买方一致预期合成为稳定的成长股候选信号。
- 使用对象：agent / Alpha / 人工分析

## 适用场景

- 当用户需要按 Peter Lynch PEG 思路筛选成长股候选池时。
- 当 Alpha 需要复用 PEG、成长质量、可选分析师一致性和阻断原因字段时。
- 当交易 agent 需要把股票池分为 `buy`、`watch`、`avoid` 并读取可解释评分时。

## 输入

BUILD 输入必须来自 PandaAI data 数据拉取库、调用方传入的标准 Python 结构化数据，或项目指定数据源；如数据源、字段含义、接口权限或生产路径不明确，先咨询项目工作人员。

| 字段 | 类型 | 说明 |
|---|---|---|
| `as_of_date` | string | 可选，评估日期；存在时财务报告公告日不得晚于该日期。 |
| `recommendation` | DataFrame/list[dict] | 可选买卖建议一致预期。 |
| `market_finance` | DataFrame/list[dict] | 市场财务指标，需包含 PE/PEG 或可由调用方预处理为同口径字段。 |
| `fina_reports` | DataFrame/list[dict] | 财务季度报告，来自 `get_fina_reports`。 |
| `load_from_panda` | bool | 可选，True 时由 BUILD 主脚本按配置拉取 PandaAI data。 |
| `market` | string | `cn` / `a` / `ashare`。 |
| `symbols` | list/string | 可选，股票代码列表；不传时使用接口默认股票池。 |

接口字段口径见 [`references/api_guide.md`](references/api_guide.md)，PEG 与评分公式见 [`references/formulas.md`](references/formulas.md)。

## 输出

`run()` 返回 dict：

| 字段 | 类型 | 说明 |
|---|---|---|
| `signals` | pandas.DataFrame | 一行对应一只股票的评分与信号。 |
| `summary` | dict | 行数、buy/watch/avoid 数量和数据版本。 |
| `config` | dict | 本次运行参数。 |

`signals` 主要字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `trade_date` | string | 评估日期。 |
| `build_id` | string | 固定为 `lynch-peg-hunter`。 |
| `symbol` | string | 股票代码。 |
| `signal` | string | `buy` / `watch` / `avoid`。 |
| `lynch_score` | float | 0-100 总分。 |
| `peg` | float | PEG，优先取接口字段，缺失时用 PE / 增长率计算。 |
| `pe_ttm` | float | TTM PE。 |
| `profit_growth_pct` | float | 利润增长率，百分数口径。 |
| `ocf_to_net_profit` | float | 经营现金流 / 净利润。 |
| `buy_ratio` | float | 强买+买入占覆盖数比例。 |
| `risk_level` | string | `low` / `medium` / `high`。 |
| `block_reason` | string | 非 buy 或风险样本的阻断/降级原因。 |
| `data_quality_score` | float | 输入完整性和口径质量评分。 |
| `data_version` | string | 当前为 `lynch-peg-v1`。 |

## 调用方式

```python
from scripts.build import run

result = run(input_data, config=config)
signals = result["signals"]
```

离线样例：

```bash
python scripts/build.py
python scripts/test.py
python scripts/backtest.py --sample
```

轻量回测框架只消费已准备好的评分表和价格表：

```bash
python scripts/backtest.py --signals path/to/signals.parquet --prices path/to/prices.parquet --start-date 20240101 --end-date 20260716 --top-n 20
python scripts/generate_html_report.py --output-dir backtest-output
```

## 可被 Alpha 调用

- 是。
- 调用限制：Alpha 应只依赖 `run(input_data, config=None)` 和稳定输出字段，不复制 BUILD 内部评分逻辑。
- 依赖数据：PandaAI data 的财务季度报告、A 股市值因子、价格、日历和股票列表数据；推荐一致预期和市场财务指标可由调用方传入同口径结构化数据。

## 是否需要生产结果

- 是否生成 `数据库.parquet`：可选，推荐混合型。
- 即时调用：直接 import `scripts.build.run`。
- 生产落地：运行 `scripts/export_production.py`，写出 `lynch_peg_signals.parquet` 和符合 BUILD 结果字段标准的 `lynch_peg_build_results.parquet`。
- 回测落地：运行简版 `scripts/backtest.py`，写出 `holdings.parquet`、`monthly_returns.parquet`、`nav.parquet`、`summary.json`、`summary.md`；运行 `scripts/generate_html_report.py` 生成 `strategy_report.html`。
- 推荐更新频率：交易日收盘后或财务/推荐数据刷新后。

## 依赖

- PandaAI data
- pandas
- pyarrow
- python-dotenv 可选
- 轻量回测额外使用 pandas 和 pyarrow；不在回测脚本内拉取接口数据。

## 验收要求

- `python scripts/build.py` 可用离线样例跑通。
- `python scripts/test.py` 必须通过正常输入、缺字段、空数据、未来函数防护、PEG 回退和输出契约检查。
- live 模式运行前必须配置 `PANDA_DATA_USERNAME` 和 `PANDA_DATA_PASSWORD`。
- 正式验收仍需补充 3-5 分钟 `demo.mp4` 跑通视频。

## 风险边界、社区声明与开源协议

- **数据来源**：A-share daily valuation, financial statements, and optional analyst consensus tables from PandaData (`references/api_guide.md`); pre-computed outputs in `production/`.
- **核心假设**：Historical and consensus earnings growth rates reasonably approximate medium-term fundamental compounding and PEG thresholds separate GARP from overvalued growth.
- **关键参数**：PEG upper/lower bounds, minimum ROE/cash-flow ratios, debt/risk-gate cutoffs, and monthly rebalance parameters.
- **适用限制**：PEG screening can misclassify cyclical earnings peaks as cheap growth and depends on financial reporting timeliness.
- **风险边界**：Fundamental research and educational screening framework only; historical backtest curves do not guarantee future equity returns.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **王哲** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
