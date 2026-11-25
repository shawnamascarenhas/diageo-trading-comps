# Diageo Trading Comparables Valuation Model

An independently built, source-backed Excel valuation model prepared as part of an MSc Finance application portfolio.

## Project summary

This project values Diageo using a public-company trading comparables framework based on information available as of 10 September 2026. The model screens potential peers, calculates fully diluted equity and enterprise values, standardizes financial metrics across reporting currencies, and applies peer quartiles and medians to Diageo.

## Key results

| Metric | Result |
|---|---:|
| Valuation-date share price | $21.72 |
| Selected midpoint | $27.90 |
| Implied upside | 28.5% |
| Implied valuation range | $16.28-$30.97 |

The selected midpoint averages the median EV/EBITDA and adjusted P/E implied share prices. The wider range reflects peer dispersion and differences between valuation methods.

## Included files

- [`Diageo_Trading_Comps_Application_Ready.xlsx`](Diageo_Trading_Comps_Application_Ready.xlsx) - complete Excel model, source register, audit trail, model guide and application materials.
- [`Diageo_Trading_Comps_Case_Study.pdf`](Diageo_Trading_Comps_Case_Study.pdf) - one-page summary of methodology, results and limitations.
- [`Diageo_Model_Interview_Prep.pdf`](Diageo_Model_Interview_Prep.pdf) - technical and judgment-based questions for explaining and defending the model.

## Suggested review order

1. Read the one-page PDF case study.
2. Open the workbook at `Valuation Summary`.
3. Review `Peer Selection`, `Enterprise Value` and `Standardized Financials` for the main modelling judgments.
4. Review `Sources` and `Audit Trail` for provenance and reconciliation detail.

## Methodology

- EV / Revenue
- EV / EBITDA
- EV / EBIT
- Adjusted P / E

The five core peers are Pernod Ricard, Brown-Forman, Davide Campari-Milano, Rémy Cointreau and Becle. Beer-focused companies are retained as secondary cross-checks.

The model also includes:

- A weighted peer-selection framework
- Fully diluted equity-value calculations
- Enterprise-value bridges covering debt, cash, leases, non-controlling interests, pensions and investments
- Standardized adjusted financials across multiple reporting currencies
- Core-peer and all-peer valuation statistics
- Implied equity-value and per-share valuation ranges
- A football-field chart, source register, controls and audit trail

## Principal limitation

The companies have different fiscal year-ends. A future version could replace the latest completed fiscal-year figures with a consistently dated LTM dataset and add forward estimates from a single consensus provider.

## Data provenance

The analysis uses public company filings and valuation-date market data. Detailed URLs and reporting periods are recorded inside the workbook.

## Disclaimer

This project is for educational and portfolio purposes only. It is not investment advice, and the valuation should not be treated as a current recommendation. Market data and conclusions are dated 10 September 2026.
