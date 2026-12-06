# The Science of Retail Sales Projection and Stocking

SQL analytics and Tableau dashboards on multi-platform e-commerce sales (Amazon India fashion orders) to understand what drives demand across categories, sizes, regions, promotions and fulfillment methods, and to turn that into inventory and stocking recommendations.

**Course:** BA775 Business Analytics Toolbox, Boston University (Fall 2025)
**Team project** (Team 9): Parisha Patel, Ansh Gupta, Danish Azmi, Jingyao Wang, Pin-Chen Kuo, Keane Albright.
**My part:** I worked on the BigQuery SQL analysis with the team and published the project's two Tableau dashboards on my Tableau Public profile.

![Product performance and market intelligence dashboard (Tableau)](figures/tableau_product_performance_dashboard.jpg)

## Problem
Online retailers need dependable, granular demand insight so they neither run out of stock nor overstock, and so they don't miss sales. Which categories, sizes, regions, promotions and fulfillment options actually drive revenue, cancellations and repeat purchases?

## Data
*Amazon Sale Report* (order-level transactions: SKU, category, size, quantity, amount, fulfillment, shipping level, courier status, ship city/state, promotions, B2B flag) joined with the *Sale Report* (SKU-level stock, style, size, color). Source: [data.world: Sales data](https://data.world/anilsharma87/sales). See [data/README.md](data/README.md) and the ERD in `figures/erd.jpg`.

## Method
- Documented cleaning log for both tables (column standardization, types, missing values, category/size harmonization).
- About 25 business questions answered in **Google BigQuery SQL**, grouped into:
  1. Sales performance and product insights (category revenue concentration, size demand, price vs. cancellation)
  2. Customer behavior and segmentation (regional revenue, promotions and AOV, B2B vs. retail)
  3. Operational efficiency and fulfillment (shipped vs. cancelled, Amazon vs. merchant fulfillment, shipping-type cancellation risk)
  4. Time trends and seasonality (repeat purchases by category)
- Two interactive **Tableau** dashboards: [Product Performance & Market Intelligence](https://public.tableau.com/app/profile/parisha.patel1541/viz/ProductPerformanceandMarketIntelligence/ProductPerformanceMarketIntelligence) and [Operations & Customer Journey Analytics](https://public.tableau.com/app/profile/parisha.patel1541/viz/OperationsandCustomerJourneyAnalysis/OperationsCustomerJourneyAnalytics).

## Key findings (from the notebook)
- Demand is concentrated in a few metro areas: Bengaluru leads with 12,714 orders, followed by Mumbai (9,019), then Chennai and New Delhi.
- Revenue is concentrated in three categories. "Sets" alone brought in ₹39.2M from 45,289 units.
- Size demand centers on M and L, so those should be replenished first.
- Expedited shipping has a higher cancellation rate than standard shipping (8.86% vs. 5.36%, about 1.7× the risk), even though it carries a slightly higher average item price (₹656 vs. ₹632).
- Amazon fulfillment (FBA) takes most orders and revenue in nearly every category, often 60–75%+.

![Operations and customer journey dashboard (Tableau)](figures/tableau_operations_dashboard.jpg)

## Repository
```
notebooks/A09-The-Science-of-Retail-Sales-Projection-and-Stocking.ipynb   SQL analysis (BigQuery in Colab)
figures/                                                                 Tableau dashboards and ERD
data/README.md                                                           data source and setup
```

## Tools
Google BigQuery (SQL), Tableau, Python (Colab), pandas.

## How to run
Load the two CSVs into your own BigQuery project (see `data/README.md`), open the notebook in Google Colab, authenticate with Google Cloud, and replace `ba775-fall2025-a09` with your project ID.

---
Part of [Parisha Patel's portfolio](https://patelparisha.github.io) · [GitHub](https://github.com/patelparisha)
