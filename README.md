# 🚢 Horizon Supply Chain: Cost & Demurrage Audit Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-5E9624?style=for-the-badge&logo=microsoft&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

<br>

[![View Dashboard](https://img.shields.io/badge/View_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://github.com/kedarjadhav365-cell/Horizon-Supply-Chain-Analytics/blob/main/Images/Screenshot%202026-07-10%20135633.png)

<br>

## 📌 Executive Summary
Horizon Supply Chain (fictional) required an enterprise-grade analytics solution to audit logistics expenditures, track budget variance, and identify root causes for demurrage penalties. This project processes 1.6 million shipment records to provide actionable insights for the COO and Finance teams, transforming raw logistics data into a strategic decision-making tool.

## 🎯 Business Problem & Objectives
The logistics department was experiencing undocumented budget overruns due to seasonal freight spikes and port congestion. The objective of this dashboard is to:
1. Reconcile **Budget vs. Actual Freight Spend** across 25 major transit hubs in India.
2. Isolate the root causes of **Demurrage Costs** (weather, carrier delays, port congestion).
3. Evaluate **Carrier OTIF (On-Time In-Full)** reliability metrics to optimize future carrier selection.

## 🏗️ Data Architecture & Modeling
* **Dataset:** 1.6 Million rows of raw logistics, budget, and sales data.
* **Data Model:** Architected a robust Star Schema optimized for Power BI performance.
* **Fact Tables:** `Fact_Logistics`, `Fact_Sales`, `Fact_Budget`
* **Dimension Tables:** `Dim_Carrier`, `Dim_Location`, `Dim_Product`, `Dim_Customer`
* **Relationships:** Maintained 1-to-Many, unidirectional filtering to ensure DAX calculation efficiency.

## 🛠️ ETL & Power Query
Extensive data cleaning and transformation were performed in Power Query to prepare the data for modeling:
* Standardized Date/Time columns to enable advanced time-intelligence functions.
* Addressed data type conversion errors and handled blank/null primary keys to ensure referential integrity.
* Used the **Unpivot** function to transform wide forecasted budget tables into a strict columnar format for variance analysis.

## 📈 DAX & Advanced Analytics
Developed dynamic DAX measures to track KPIs, SLA compliance, and financial variance.

> **Sample Measure: Net Demurrage Variance**
> ```dax
> Net_Demurrage_Variance = 
> VAR ActualDemurrage = SUM(Fact_Logistics[DemurrageCost])
> VAR BudgetedDemurrage = SUM(Fact_Budget[TargetDemurrage])
> RETURN ActualDemurrage - BudgetedDemurrage
> ```

## 📊 Key Insights & Business Recommendations
1. **Ocean Freight Bottlenecks:** Sea carriers accounted for only 15% of total volume but generated 72% of all demurrage costs, specifically spiking during the Q2 monsoon season in West Coast ports.
   * *Recommendation:* Shift 20% of critical Q2 bulk volume to Rail transport to mitigate seasonal port congestion.
2. **Carrier Reliability vs. Cost:** 'Global Air Express' maintained a 98% SLA compliance but operated 15% above target cost. 'National Freight Co' was cost-effective but dropped to 85% compliance during winter months in the North Zone due to fog delays.
3. **Budget Utilization:** The Pune distribution center successfully operated 4% under budget year-over-year, while the Delhi Air Hub consistently exceeded budget by 12% due to premium expediting fees.

## 📂 Repository Structure
* `/data`: Contains a 5,000-row sample of the operational dataset.
* `/src`: Contains the interactive `.pbix` file.
* `/images`: Dashboard screenshots and visual assets.

## 📬 Contact
* **LinkedIn:** (https://www.linkedin.com/in/kedar-jadhav-801026305/)
* **Email:** kedarjadhav365@gmail.com
