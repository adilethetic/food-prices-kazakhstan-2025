# Food Prices in Kazakhstan, 2025: From Raw Data to Data Story

CSS 330 Data Wrangling and Visualization, final project.

**Question:** How did prices of socially important food products change in 2025, which cities are the most expensive, and is food inflation linked to the tenge exchange rate?

**Audience:** the Ministry of Trade and Integration of Kazakhstan, which sets the official list of 19 socially important food products, and households planning their food budget.

## Data sources

| Source | What | Format | Licence / terms |
|---|---|---|---|
| Bureau of National Statistics, [stat.gov.kz](https://stat.gov.kz/ru/industries/economy/prices/spreadsheets/?name=19060&year=2025) | 52 weekly tables "Price index and average prices of socially important food products", 2025, 19 products × 20 cities | `.xls` (raw, report-style) | Open official statistics |
| National Bank of Kazakhstan, nationalbank.kz | Official daily exchange rates USD/KZT and RUB/KZT, Dec 2024 – Dec 2025 | XML | Open official data |

No personal data is collected.

## Repository contents

| File | Description |
|---|---|
| `css330_food_prices_kazakhstan.ipynb` | The whole project: collection, cleaning, analysis, statistical tests, regression |
| `raw_prices.zip` | Copy of the 52 raw Excel files (offline mode) |
| `nbk_rates_daily.csv` | Copy of the downloaded exchange rates (offline mode) |
| `outputs/` | Charts (PNG) and tables for the dashboard (CSV) |
| `dashboard/` | Dashboard file |
| `report/`, `slides/` | Report and presentation |

## How to run

1. Open `css330_food_prices_kazakhstan.ipynb` in Google Colab or Jupyter (Python 3, pandas, numpy, matplotlib, scipy, statsmodels, requests, xlrd).
2. **Offline mode (recommended):** put `raw_prices.zip` and `nbk_rates_daily.csv` next to the notebook. The notebook uses them instead of downloading from government websites, which are sometimes slow.
3. Run all cells. The notebook takes about 1 minute in offline mode, or about 5 minutes when it downloads everything.

## Main wrangling problems solved

- The average-price table is on sheet `4` in 2 files and on sheet `5` in 50 files. In most files, sheet `4` is a price index (~100), not prices. The notebook finds the sheet by its title.
- The date appears only inside the title text. There are footnote markers in city and product names (`Атырау1)`), units inside product names, and five different symbols for missing values.
- Wide report layout is converted to a long table, and Russian labels are translated to English.
- Daily exchange rates are aggregated to the weekly price dates (7-day average). Two days with failed downloads are forward-filled.
- Every step is logged in `clean/cleaning_log.csv`.

## Key findings

1. The basket of 19 products rose by **+7.4%** in 2025, and by **+8.5%** without fresh vegetables. Beef (+25.8%) and buckwheat (+23.0%) rose the most. Rice fell (−13.5%).
2. Fresh vegetables follow a strong seasonal cycle. The basket peaked at **+13.9%** in mid-July.
3. City gap: Zhezkazgan **+15%** vs Petropavlovsk **−10%** relative to the national average. After the Holm correction, Almaty and Astana are **not** significantly more expensive.
4. A weaker tenge against the US dollar is linked to higher core food prices with a **1–2 month delay**: a 10% devaluation is associated with about 1.6% higher prices. The ruble shows no effect. The out-of-sample gain is small, so this result is evidence, not proof.

## Team

- Aibar Amangeldi
- Adilet Nursoltan
- Aidos Zholdybay
