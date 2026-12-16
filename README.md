# TradingAgents for China’s A-share market

**English** · [简体中文](README.zh-CN.md)

An independent research project by [F1ashUwU](https://github.com/F1ashUwU) based on [TauricResearch/TradingAgents v0.7.1](https://github.com/TauricResearch/TradingAgents/releases/tag/v0.7.1).

**Can a reader trace a claim in an AI-generated equity report back to the figures that support it?** I study this question using Chinese company filings and market data. A number can appear in the right document and still describe the wrong quarter.

## A sample report review

The company and figures below are fictional. All amounts are in millions of yuan.

> **Draft** · Second-quarter revenue grew 20% year over year.

| Revenue | Prior year | Current year | Year-over-year change |
| --- | ---: | ---: | ---: |
| First quarter | 40 | 60 | +50% |
| First half | 100 | 120 | +20% |
| **Second quarter** | **60** | **60** | **0%** |

Subtracting first-quarter revenue from the half-year total gives 100 − 40 = 60 last year and 120 − 60 = 60 this year. The draft applied the half-year growth rate to the second quarter.

> **Revised** · First-half revenue grew 20% year over year. Second-quarter revenue was unchanged at 60 million yuan.

## My work

- **Chinese disclosures.** I adapted the data collection and reporting tools to handle mainland stock identifiers, financial statements, and reporting periods.
- **Report review.** I compare selected claims in draft and revised reports with the underlying evidence, including cases where a revision introduces a new error.
- **Bilingual reporting.** I added Chinese translations alongside the original text so readers can check figures, dates, and company names across languages.

## Scope

This work examines the factual accuracy of research reports. Predictive accuracy and trading performance remain untested. The example illustrates a review task and provides no performance estimate.

This public portfolio contains the overview and fictional example in two languages. The implementation, research journal, and source data remain private. I use AI assistance for coding and documentation.
