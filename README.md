# Retail Sales — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Business Problem
A retail business operating across multiple channels and 
product categories needed clarity on where revenue was 
concentrated, which categories were underperforming, and 
what seasonal patterns should drive inventory decisions.

This analysis answers three core business questions:
- Where and when is revenue being generated?
- Which categories have the highest loss risk (returns)?
- Which sales channels are underperforming relative to potential?

---

## Dataset
- **Rows:** 52,000+ transactions (Jan 2022 – Dec 2024)
- **Source:** [Kaggle / synthetic / specify yours]
- **Cleaning:** Resolved 1,200+ missing values, 340 
  duplicate rows, 3 schema inconsistencies

---

## Key Findings

| Finding | Detail | Business Impact |
|---|---|---|
| Q4 seasonal peak | Nov–Dec drives ~35% of annual revenue | Inventory must be front-loaded by October |
| Electronics return rate | ~5% return rate — highest across all categories | Estimated revenue leakage of ₹X per quarter |
| Mobile App underperformance | Only 20% revenue share despite high traffic potential | Channel gap represents significant untapped revenue |

---

## Business Recommendations

**1. Front-load Q4 inventory from October**
Electronics and Clothing show consistent demand spikes 
in Nov–Dec. Stocking delays in these categories directly 
cost revenue. Recommended action: increase procurement 
orders by 30% for these categories starting October.

**2. Reduce Electronics return rate via product content**
At ~5%, Electronics returns are 2x the dataset average. 
Root cause analysis points to expectation mismatch. 
Recommended action: improve product descriptions, 
add comparison guides, implement pre-purchase checklists.

**3. Invest in Mobile App channel growth**
Mobile App drives only 20% of revenue despite growing 
mobile commerce trends. Recommended action: exclusive 
app offers, UX improvement sprint, push notification 
re-engagement for cart abandonment.

---

## Visualizations (10+)

| # | Chart | Insight |
|---|---|---|
| 1 | Monthly revenue trend by year | YoY growth pattern |
| 2 | Top categories by revenue | Revenue concentration |
| 3 | Return rate by category | Risk identification |
| 4 | Revenue heatmap (category × month) | Seasonal demand mapping |
| 5 | YoY revenue comparison | Growth rate analysis |
| 6 | Basket size distribution | Customer spend behaviour |
| 7 | Revenue by channel | Channel performance gap |
| 8 | Revenue distribution | Outlier detection |
| 9 | Quarterly trend | Seasonal decomposition |
| 10 | Revenue by region | Geographic performance |

---

## Tech Stack

| Layer | Tools |
|---|---|
| Data Processing | Python, Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

---

## Project Structure

```
retail-eda/
│
├── retail_eda.ipynb        # Main analysis notebook
├── retail_sales_raw.csv    # Raw dataset (52,000 rows)
├── README.md
└── visuals/                # Exported charts (add this folder)
    ├── monthly_trend.png
    ├── return_rates.png
    └── ...
```

---

## How to Run

```bash
git clone https://github.com/iamarjun23/retail-eda
cd retail-eda
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook retail_eda.ipynb
```

---

## Dashboard Preview

[Add a screenshot of your best visualization here]
<!-- drag and drop any chart image into GitHub when editing -->

---

*Part of my Data Analyst portfolio → [github.com/iamarjun23](https://github.com/iamarjun23)*
