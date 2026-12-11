# Corporate Financial Health & Creditworthiness Assessment

A credit analysis of **24 companies across 6 sectors (FY2018–FY2025)**, ranking them from financially strong to financially vulnerable.

> **Note:** The dataset is synthetic. Company names and results are illustrative only.

## What the project covers
- **Data validation:** completeness checks and accounting identity tests
- **Financial analysis:** three-statement views, growth, margins, liquidity, leverage, coverage, cash flow and working capital
- **Benchmarking:** sector medians, peer comparison and ratio dashboards
- **Credit risk:** scorecard, stress testing, refinancing risk and weight sensitivity
- **Decision output:** three individual credit assessments and a credit committee memo

## Scorecard
| Pillar | Weight | Main measures |
|---|---|---|
| Leverage | 20% | Net debt / EBITDA |
| Coverage | 20% | EBIT / interest |
| Cash flow | 20% | Operating cash flow / total debt |
| Profitability | 12% | Gross and operating margins |
| Liquidity | 10% | Current and quick ratios |
| Working capital | 10% | Cash conversion cycle and cash impact |
| Growth | 8% | Revenue and EBITDA CAGR |

The score is capped at 30 if EBITDA is negative, or if interest cover is below 1x while operating cash flow is negative.

## Key results
| Assessment | Count | Examples |
|---|---|---|
| Strong | 11 | Silvergrain, Westbridge, Harborline |
| Satisfactory | 4 | MarketSquare, Vertex, Cedarbrook |
| Watchlist | 6 | Granite, Lakeshore, Atlantic Air |
| Vulnerable | 3 | UrbanCart, ValueWay, Redstone |

- **Low leverage does not guarantee safety:** thin margins and high fixed costs can quickly erode interest cover.
- **Resilience is limited:** only 3 companies remain Strong in the mild downside, and none in the severe case.
- **Refinancing risk:** 17 companies are rated High, 4 Medium and 3 Low, based on assumed debt maturities.

## Limitations
- Cash balances do not reconcile with the cash flow statement across years.
- Debt maturities, fixed/variable cost split and stress shocks are assumptions.
- Scorecard weights and thresholds are judgemental, not a rating agency method or default model.
- Each sector has only four companies, so peer comparisons are indicative.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter
