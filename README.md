# GeoPulse: Retail Performance Dashboard

An analysis of hourly retail performance across 10 store locations, summarised as a KPI dashboard with business recommendations on staffing, promotions and cross-selling.

**Data period:** 01 Jan 2025 – 30 Jan 2025 | **Locations:** 10 | **Records:** 7,200 hourly rows

---

## Headline results

| KPI | Value |
|---|---|
| Total revenue | ₹4.96 Cr |
| Total footfall | 143,911 visitors |
| Transactions | 43,042 |
| Conversion rate | 29.9% |
| Average transaction value | ₹1,153 |
| Revenue per visitor | ₹344.77 |

**Key takeaways**
- **Top location:** Gajuwaka Market Hub (₹1.25 Cr).
- **Peak revenue hour:** 19:00 (₹0.58 Cr).
- **Top category:** Electronics.

### Top 5 locations by revenue

| Rank | Location | Revenue |
|---|---|---|
| 1 | Gajuwaka Market Hub | ₹1.25 Cr |
| 2 | NAD Market Point | ₹1.09 Cr |
| 3 | Jagadamba Retail Point | ₹0.78 Cr |
| 4 | Dwaraka Retail Point | ₹0.51 Cr |
| 5 | RK Beach Retail Hub | ₹0.39 Cr |

## Recommended actions

1. Schedule staffing and promotions around the evening peak hours.
2. Study high-performing locations and replicate their effective practices.
3. At high-footfall locations, investigate conversion and basket value.
4. Use category transaction value to guide cross-selling.
5. Treat weather patterns as descriptive, not causal.

## Dashboard preview

![Dashboard](images/dashboard.png)

The full review deck is in [`reports/`](reports/).

---

## Dataset

Hourly records per location. See [`data/data_dictionary.md`](data/data_dictionary.md) for column definitions.

- 7,200 rows (10 locations × 30 days × 24 hours)
- 0 missing values
- 0 exact duplicate rows

## Methodology

**Data preparation:** Validated completeness and duplicates, then derived hour of day, conversion rate, average transaction value and revenue per visitor.

**Analysis:** Compared revenue by date, location, category and hour, then translated the patterns into operational recommendations.

### KPI definitions

| KPI | Formula | Note |
|---|---|---|
| Conversion rate | Total transactions ÷ total footfall | Uses aggregate totals, **not** the average of hourly rates |
| Average transaction value | Total revenue ÷ total transactions | |
| Revenue per visitor | Total revenue ÷ total footfall | |

## Limitations

- Only 30 days of data, so seasonality cannot be assessed.
- No product-level, customer-level or cost data, so profitability cannot be analysed.
- Currency is not specified in the source data; ₹ is a display assumption.
- Weather associations are correlational and do not prove causation.

## Project structure

```
geopulse/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/                # dataset (or sample) + data_dictionary.md
├── notebooks/           # cleaning, EDA, KPI calculation
├── src/                 # reusable analysis code
├── dashboard/           # dashboard source / exports
├── reports/             # review deck (.pptx / .pdf)
└── images/              # screenshots used in this README
```

## Getting started

```bash
git clone https://github.com/<your-username>/geopulse.git
cd geopulse
pip install -r requirements.txt
```

Then run the notebooks in `notebooks/` in order, or launch the dashboard from `dashboard/`.

## Tech stack

<!-- Replace with the tools you actually used -->
Python, pandas, matplotlib / plotly, Jupyter

## License

Released under the [MIT License](LICENSE).

## Author

**<Your Name>**: [LinkedIn](https://linkedin.com/in/<your-handle>) · [GitHub](https://github.com/<your-username>)
