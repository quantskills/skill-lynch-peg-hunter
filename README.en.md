[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **王哲** · Program: Cohort 2 (Legacy 2026-02) (`JUL-31`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Peter Lynch PEG Growth Stock Hunter Skill

An investor-model quantitative screening skill implementing Peter Lynch's GARP/PEG philosophy for A-share equities. Evaluates PE valuation relative to earnings growth (PEG), cash-flow quality, optional analyst consensus, and financial risk gates, shipping both build/backtest code (root `SKILL.md`, `scripts/`, `backtest-output/`) and read-only production Parquet outputs (`production/`).

## Key Highlights

- Combines PEG valuation, multi-period earnings growth, cash-flow quality, and financial red-flag blockers (`references/formulas.md`).
- Provides full historical backtest outputs (`backtest-output/strategy_report.html`, `summary.md`) and pre-generated Parquet signals (`production/`).
- Decouples build/re-computation from zero-API read-only signal lookup (`production/SKILL.md`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Sub-module Entrypoints

- [`production/SKILL.md`](production/SKILL.md)

### Top-Level Files & Directories

- `backtest-output/`
- `production/`
- `references/`
- `scripts/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `skill.json`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: A-share daily valuation, financial statements, and optional analyst consensus tables from PandaData (`references/api_guide.md`); pre-computed outputs in `production/`.
- **Assumptions**: Historical and consensus earnings growth rates reasonably approximate medium-term fundamental compounding and PEG thresholds separate GARP from overvalued growth.
- **Parameters**: PEG upper/lower bounds, minimum ROE/cash-flow ratios, debt/risk-gate cutoffs, and monthly rebalance parameters.
- **Limitations**: PEG screening can misclassify cyclical earnings peaks as cheap growth and depends on financial reporting timeliness.
- **Risk Boundary**: Fundamental research and educational screening framework only; historical backtest curves do not guarantee future equity returns.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **王哲** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
