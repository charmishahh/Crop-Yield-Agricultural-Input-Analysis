# 🌾 Crop Yield & Agricultural Input Analysis

An interactive Tableau project analyzing global crop yield, fertilizer usage, and pesticide trends across 203 countries over 13 years using open data from FAOSTAT.

---

## 📌 Project Overview

This project explores how agricultural inputs like fertilizers and pesticides relate to crop yield outcomes across different regions and countries. The goal was to find patterns in the data and present them in a way that is easy to understand for both technical and non-technical audiences.

---

## 📊 Dashboards Built

### Dashboard 1 — Crop Yield Analysis
Focuses on crop production and yield performance across countries and regions.

- Yield, Area Harvested & Production by country and crop
- Year-on-Year (YOY) growth trends
- Regional yield share comparison
- Top 10 crops by region

### Dashboard 2 — Fertilizer & Pesticide Inputs
Focuses on how much countries are spending on agricultural inputs and whether it translates to better yield.

- Fertilizer usage by country (Treemap — China & India dominate)
- Pesticide intensity heatmap by country and year
- Fertilizer vs Yield scatter plot
- Pesticide trend by region (2010–2022)
- Stacked area chart — Herbicides, Fungicides & Insecticides over time

---

## 💡 Key Insights

- **Asia dominates input usage** — China and India together account for over 50% of global fertilizer consumption
- **More fertilizer ≠ better yield** — the scatter chart shows heavy users don't always get the highest yields; soil quality and crop type matter
- **Europe is cutting pesticides** — a visible decline from 2015 onwards, driven by EU regulations
- **Asia pesticides are rising fast** — the only region with a consistently steep upward trend from 2010 to 2022
- **Nitrogen dominates the mix** — makes up 50–60% of total fertilizer usage across all regions
- **Tomatoes lead global yield** — highest yield crop across all regions due to high-intensity farming

---

## 🗂️ Data Sources

| Dataset | Source | Rows | Key Fields |
|---|---|---|---|
| Crop Yield (2010–2022) | FAOSTAT – Crops & Livestock | 394,433 | Country, Crop, Year, Yield, Area Harvested, Production |
| Fertilizer Usage | FAOSTAT – Fertilizers by Nutrient | 7,831 | Country, Region, Year, Type (N/P/K), Tonnes |
| Pesticide Usage | FAOSTAT – Pesticides Use | 10,855 | Country, Region, Year, Type, Tonnes |

Data Source: [Food and Agriculture Organization of the United Nations (FAOSTAT)](https://www.fao.org/faostat/)

---

## 🛠️ Tools Used

- **Tableau Desktop** — dashboard design and interactive visualizations
- **Microsoft Excel / CSV** — data cleaning and preparation
- **FAOSTAT** — open agricultural data

---

## 📁 Repository Structure

```
crop-yield-analysis/
│
├── data/
│   ├── crop_yield.csv
│   ├── fertilizer_usage.csv
│   └── pesticide_usage.csv
│
├── dashboard/
│   └── Crop_Yield_Analysis.twbx     # Tableau packaged workbook
│
├── presentation/
│   └── Crop_Yield_Analysis_Presentation.pptx
│
└── README.md
```

---

## 🚀 How to Open

1. Download the `.twbx` file from the `dashboard/` folder
2. Open it in **Tableau Desktop** (version 2025.3 or later recommended)
3. All data is embedded inside the packaged workbook — no extra setup needed

---

## 👩‍💻 Author

**Charmi Shah**  
Master of Science — Data Mining & Optimization Architecture, CY Tech, France  
[LinkedIn](https://linkedin.com/in/charmi2303) · charmishah481@gmail.com
