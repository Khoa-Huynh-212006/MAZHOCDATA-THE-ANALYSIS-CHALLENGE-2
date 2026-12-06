# Marketing Campaign Performance & ROI Analytics — MazHocData Challenge #2

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data_Modeling-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-217346?style=for-the-badge)
![Achievement](https://img.shields.io/badge/Top_15_Finalist-MazHocData_2025-brightgreen?style=for-the-badge)

## Project Overview
This project analyzes **8,009 digital marketing campaigns** across 5 US cities, 4 social media channels, 3 languages, and 6 demographic segments to diagnose budget inefficiencies and maximize marketing ROI. Built for **MazHocData: The Analysis Challenge #2 (Jun 2025 – Jul 2025)**, the solution earned **Top 15 Finalist** recognition by translating raw campaign telemetry into a 4-page interactive Power BI executive report and concrete budget reallocation rules.

---

## Executive KPI Scorecard (Full Dataset)

| Metric | Value | MoM Trend | Business Context |
| :--- | :---: | :---: | :--- |
| **Total Campaigns** | **8,009** | +6.57% | Full-year campaign volume across all channels |
| **Total Campaign Cost** | **$62.33M** | +7.68% | Total ad spend across 5 target cities |
| **Total Revenue** | **$212.92M** | +2.72% | Gross revenue generated from campaign conversions |
| **Net Profit** | **$142.12M** | +0.42% | Overall profit margin of **47.26%** (-0.09% MoM) |
| **Conversion Rate (CR)** | **7.99%** | +2.01% | Click Rate (CTR) at **31.41%**; CPC **$0.46**; CPL **$9.00** |
| **Average ROI** | **3.16** | -1.98% | Return on investment across all active campaigns |
| **Unprofitable Campaigns** | **2,188 (27.32%)** | +7.87% | Campaigns operating at a net financial loss |
| **Total Campaign Loss** | **$8.47M** | -2.42% | Capital burned by underperforming campaigns |

---

## Interactive Power BI Dashboard (4 Pages)

The Power BI solution leverages **Power Query** for data preparation, custom **DAX measures** (MoM variance, profit margin, conversion rate, campaign burn rate), and **Field Parameters** enabling stakeholders to dynamically toggle visuals across 6 core metrics (`# Campaigns`, `Conversion Rate`, `Loss`, `Profit`, `ROI`, `Spend`):

1. **Campaign Performance Overview (`Customer performance.png`):** Tracks top-level KPI cards, monthly performance trends, top 10 companies, and loss breakdown by language, channel, and location.
2. **Target Audience & Customer Segment (`Target Audience & Customer Segment.png`):** Evaluates revenue, CPC (`$0.46`), CPL (`$9.00`), and CTR (`31.41%`) across age brackets (`18–24`, `25–34`, `35–44`), genders, verticals (`Fashion`, `Food`), and campaign goals.
3. **Channel & Location Efficiency (`Channel & Location Efficiency.png`):** Compares cost efficiency, profit margin, and lead generation across companies, channels, and cities using dynamic dimension switchers.
4. **Loss & Campaign Burn Diagnostics (`Loss % Campaign Burn.png`):** Isolates the **2,188 unprofitable campaigns (`$8.47M` total loss)** to pinpoint exact combinations of channels, cities, demographics, and companies driving budget waste.

<p align="center">
  <table>
    <tr>
      <td align="center">
        <img width="540" alt="Campaign Performance Overview" src="Assets/Customer%20performance.png" /><br/>
        <sub><b>1. Campaign Performance Overview</b></sub>
      </td>
      <td align="center">
        <img width="540" alt="Target Audience & Customer Segment" src="Assets/Target%20Audience%20&%20Customer%20Segment.png" /><br/>
        <sub><b>2. Target Audience & Customer Segment</b></sub>
      </td>
    </tr>
    <tr>
      <td align="center">
        <img width="540" alt="Channel & Location Efficiency" src="Assets/Channel%20&%20Location%20Efficiency.png" /><br/>
        <sub><b>3. Channel & Location Efficiency</b></sub>
      </td>
      <td align="center">
        <img width="540" alt="Loss & Campaign Burn Diagnostics" src="Assets/Loss%20%25%20Campaign%20Burn.png" /><br/>
        <sub><b>4. Loss & Campaign Burn Diagnostics</b></sub>
      </td>
    </tr>
  </table>
</p>

---

## Key Analytical Findings

* **Pinterest Is the Primary Budget Drain:** Out of **$8.47M** in total campaign losses, **Pinterest alone accounts for 64.85% (~$5.49M)** and **64.44% (~1,410)** of all burned campaigns—more than 5x the loss share of **Twitter (12.79%)**, **Facebook (11.32%)**, or **Instagram (11.04%)**.
* **Geographic Loss Concentration:** **Los Angeles** leads all cities in wasted spend with **$1.87M in losses** (492 burned campaigns), followed by **Las Vegas ($1.72M / 469 campaigns)** and **Austin ($1.69M / 405 campaigns)**, whereas **New York ($1.61M / 401 campaigns)** and **Miami ($1.58M / 421 campaigns)** demonstrate tighter cost containment.
* **Demographic & Campaign Goal Divergence:**
  * **High-Performing Segments:** **Women 25–44** deliver the strongest conversion efficiency and lowest campaign burn counts (**344** burned campaigns for Women 35–44; **340** for Women 18–24), particularly when targeted via **Facebook** and **Instagram**.
  * **High-Burn Segments:** **Men 25–34 (386 burned campaigns)** and **Men 18–24 (384 burned campaigns)** exhibit the highest failure rates, especially on **Product Launch** campaigns (low CR and 3.12 ROI) routed through Pinterest.
* **Uniform Loss Across Languages:** Total losses are distributed nearly evenly across **English (34.75%)**, **Spanish (33.11%)**, and **French (32.14%)**, indicating that channel-audience mismatch—rather than language alone—drives campaign burn.
* **Seasonality Patterns:** **Fashion** peaks in ROI during **Q3 (Jun–Sep)**, **Food** achieves peak conversion rates in **Q4 (Nov–Dec)**, while **Q1 (Feb–Apr)** sees softer direct-response ROI and is better suited for upper-funnel brand awareness.

---

## Actionable Recommendations

| Action Priority | Target Lever | Strategic Adjustment | Quantified Business Impact |
| :--- | :--- | :--- | :--- |
| **1. Cut & Reallocate** | **Pinterest & Los Angeles** | Cap Pinterest spend on direct-response goals; reallocate budget to **Instagram & Facebook** and audit LA audience targeting | Directly addresses **64.85%** of total campaign loss (`$8.47M` pool) |
| **2. Scale Winners** | **Women 25–44 (EN / ES)** | Increase budget allocation on Meta channels for **Increase Sales** (Women 25–34) and **Market Expansion** (Women 35–44) | Maximizes net profit margin (**47.26%**) and CR (**7.99%**) |
| **3. Restructure Goal** | **Product Launch Campaigns** | Move Product Launch campaigns off Pinterest onto Facebook/Instagram with awareness-focused creatives for Men 25–34 | Reduces the **27.32%** campaign burn rate and lifts ROI above **3.16** |
| **4. Seasonal Pacing** | **Fashion (Q3) & Food (Q4)** | Front-load conversion budgets for Fashion in Jun–Sep and Food in Nov–Dec; shift Q1 spend to low-CPC branding | Aligns spend spikes with peak seasonal conversion windows |

---

## Repository Structure

```text
MAZHOCDATA-THE-ANALYSIS-CHALLENGE-2/
├── Assets/
│   ├── Customer performance.png
│   ├── Target Audience & Customer Segment.png
│   ├── Channel & Location Efficiency.png
│   └── Loss % Campaign Burn.png
├── Campaign Performance Management.pbix
├── ad_campaign_dataset.xlsx
└── README.md
