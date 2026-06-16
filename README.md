# 🏠 Real Estate Market Analytics Dashboard (2021–2025)

> An interactive Power BI dashboard suite analyzing agent productivity, market pricing trends, and property performance across 8 major U.S. cities from 2021 to 2025.

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Dashboard Pages](#dashboard-pages)
- [Dataset Description](#dataset-description)
- [Key Metrics & Insights](#key-metrics--insights)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How to Use](#how-to-use)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

---

## 📖 Project Overview

This project delivers a **multi-page Power BI dashboard** built on a real estate transaction dataset of **560 properties** across 8 U.S. cities. It helps stakeholders — brokers, investors, and analysts — make data-driven decisions by tracking sales volume, agent commissions, pricing per square foot, and market-tier performance over a 5-year window.

**Goals:**
- Analyze agent productivity and commission earnings
- Explore historical pricing trends by property type and market tier
- Monitor listing status breakdowns and Days-on-Market (DOM) by city
- Identify renovation impact on asking price and market behavior

---

## 📊 Dashboard Pages

### 1. 🗂️ Overview
High-level market summary across all cities and years.

| KPI | Value |
|---|---|
| Total Properties | 560 |
| Total Sales Volume | $151M |
| Average Price | $1.25M |
| Average Days on Market (DOM) | 89.57 |

**Visuals included:**
- Sales Volume by City (horizontal bar chart)
- Property Type Breakdown (donut chart — 7 types)
- Listing Status Breakdown (pie chart — Expired, Sold, Under Contract, Listed, Withdrawn)
- City Market Summary table (Avg Price & Avg DOM by city per year)

---

### 2. 👤 Agent & Market Performance
Deep-dive into agent-level commission and market efficiency.

| KPI | Value |
|---|---|
| Total Commissions | $28.51M |
| Top Agent | Agent_A |
| Avg Price Per Square Foot | $501.57 |
| Sale-to-Asking Ratio (SAR%) | 96.25% |

**Visuals included:**
- Total Sales & Commission % by Year (dual-axis line + bar chart)
- Average DOM by City (heat-map matrix — Chicago highest at 95.12)
- Total Commission by Agent (bar chart — Agent_A leads at $4.1M)

**Filters:** City · Property Type · Agent · Listing Status

---

### 3. 📈 Price & Trend Analysis
Historical pricing trends across property types, renovation status, and market tiers.

**Visuals included:**
- Sales Volume by Year (line chart — peak in 2024 at ~$35M)
- Avg PPSF by Property Type (horizontal bar — Apartments highest at $654)
- Sum of Asking Price by Renovation (Yes: $0.38bn vs No: $0.35bn)
- Sum of Sold Price by Market Tier (Luxury dominates, Affordable is minimal)

**Filters:** Renovation (Yes/No) · Market Tier (Affordable / Mid-Range / Luxury) · Year Range Slider (2021–2025)

---

## 📁 Dataset Description

**File:** `Real_Estate_Data.csv`  
**Records:** 560 transactions (Property IDs: 6001–6560)  
**Time Period:** 2021–2025

### Column Reference

| Column | Type | Description |
|---|---|---|
| `Property_ID` | Integer | Unique property identifier |
| `Year` | Integer | Transaction year (2021–2025) |
| `Month` | Integer | Transaction month (1–12) |
| `City` | String | One of 8 cities (see below) |
| `Property_Type` | String | House, Apartment, Villa, Studio, Townhouse, Commercial, Condo |
| `Bedrooms` | Integer | Number of bedrooms |
| `Bathrooms` | Integer | Number of bathrooms |
| `Area_SqFt` | Integer | Property area in square feet |
| `Asking_Price` | Float | Listed price in USD |
| `Sold_Price` | Float | Final sold price in USD |
| `Price_Per_SqFt` | Float | Sold price divided by area |
| `Days_On_Market` | Integer | Number of days listed before outcome |
| `Agent` | String | Agent ID (Agent_A through Agent_J) |
| `Status` | String | Sold, Listed, Under Contract, Expired, Withdrawn |
| `Commission_Percent` | Float | Agent commission percentage |
| `Commission_Amount` | Float | Calculated commission in USD |
| `Year_Built` | Integer | Year the property was built |
| `Renovation` | String | Whether the property was renovated (Yes/No) |
| `Mortgage_Rate_Percent` | Float | Prevailing mortgage rate at time of transaction |

### Cities Covered

`Chicago` · `Dallas` · `Houston` · `Los Angeles` · `New York` · `Philadelphia` · `Phoenix` · `San Antonio`

### Property Types

`House` · `Apartment` · `Villa` · `Studio` · `Townhouse` · `Commercial` · `Condo`

---

## 💡 Key Metrics & Insights

### 🏙️ Market Insights
- **Philadelphia** leads in total sales volume at **$34M**, followed by **Los Angeles ($29M)**
- **Chicago** has the highest average DOM at **95.12 days**, indicating a slower market
- **Philadelphia** has the lowest average DOM at **83.15 days** — fastest-moving market

### 💰 Pricing Insights
- **Apartments** command the highest average PPSF at **$654**, followed by Villas at **$558**
- **Townhouses** have the lowest PPSF at **$438**
- Renovated properties have a higher total asking price (**$0.38bn**) vs non-renovated (**$0.35bn**)
- **Luxury tier** dominates sold price volume significantly over Mid-Range and Affordable tiers

### 🧑‍💼 Agent Insights
- **Agent_A** is the top performer with **$4.1M** in total commissions
- **Agent_C** has the lowest commission earnings at **$2.0M**
- The overall Sale-to-Asking Ratio of **96.25%** reflects strong negotiation outcomes

### 📅 Year-over-Year Trends
- Sales volume dipped in **2022–2023**, recovered strongly in **2024**, then slightly declined in **2025**
- Commission percentage trended upward from 2021 to 2025

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Dashboard development & visualization |
| **Microsoft Excel / CSV** | Raw data storage and pre-processing |
| **DAX** | KPI calculations (SAR%, Avg PPSF, Commission totals) |
| **Power Query** | Data transformation and cleaning |

---

## 📂 Project Structure

```
real-estate-dashboard/
│
├── data/
│   └── Real_Estate_Data.csv          # Raw transaction dataset (560 rows)
│
├── dashboard/
│   └── RealEstate_Dashboard.pbix     # Power BI report file
│
├── screenshots/
│   ├── OVERVIEW.png                  # Overview page screenshot
│   ├── Agent_Market_Performance.png  # Agent & Market page screenshot
│   └── Price_Trend_Analysis.png      # Price & Trend page screenshot
│
└── README.md                         # Project documentation
```
## 📸 Screenshots

### Overview
![Overview](screenshots/OVERVIEW.png)

### Agent & Market Performance
![Agent & Market Performance](screenshots/Agent_Market_Performance.png)

### Price & Trend Analysis
![Price & Trend Analysis](screenshots/Price_Trend_Analysis.png)

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add: your feature description"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please ensure any new visuals or data transformations are documented clearly.

---
---

## 📬 Contact

For questions or feedback, feel free to open an [issue](https://github.com/rohan44455/real-estate-dashboard/issues) or reach out via GitHub.

---

*Built with ❤️ using Power BI | Data covers 2021–2025 across 8 U.S. cities*
