# UK Online Retail — Power BI Portfolio Project

End-to-end **Business Intelligence & Data Analytics** project built in **Power BI**, covering data cleaning, data modeling, DAX measures, and analytical design using the *UK Online Retail II* dataset.

This project mirrors a realistic BI workflow:

**raw transactional data → curated analytical dataset → star schema → decision-ready KPIs**

---

## Dataset Overview 📦

| Item | Description |
|-----|------------|
| Source | [Kaggle — Online Retail II](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) |
| File | `online_retail_II.csv` |
| Integrity Check (SHA1) | `76010f5f08dbb8d9f41836927d7e360fd9df4d96` |
| Domain | E-commerce / Retail |
| Market | UK-based online retailer |

The dataset contains transactional sales data including invoices, products, quantities, prices, customers, dates, and countries.

---

## Business Objective 🎯

The objective of this project is to analyze the **commercial performance** of a UK online retailer, with a focus on:

- Revenue trends and seasonality  
- Product performance and long-tail dynamics  
- Customer purchasing behavior and concentration  
- Geographic distribution of sales  
- Order quality and return behavior  

The report is designed for **business stakeholders** (commercial, operations, and management) and prioritizes interpretability, comparability, and analytical reliability over raw transactional completeness.

---

## Analytical Approach 🧠

This project prioritizes **analytical signal over raw completeness**.

Key principles:
- Metrics must be comparable across time
- KPIs should be robust to imperfect real-world data
- Mathematically valid but analytically misleading results are intentionally filtered out
- Blanks indicate *non-comparable or insufficient data*, not missing data

Where necessary, filters and thresholds are applied to improve interpretability without altering the underlying transactional data.

---

## Data Cleaning & Preparation (Power Query) 🧹

All transformations were performed in **Power Query (M)** using a layered approach.

### Layered Transformation Design

- **StagingSales**
  - Raw data ingestion with business validation
  - Locale correction (UK decimal separator)
  - Deduplication and return identification
  - Price validation and capping
  - Removal of non-commercial rows
  - Creation of analytical fields (`LineTotal`, `IsReturn`)

- **FactSales**
  - Lightweight analytical table derived from StagingSales
  - Contains only fields required for reporting
  - No additional business logic applied

This design centralizes transformation logic while keeping the data model lean and performant.

---

### Key Business Rules

- **Returns** are identified via negative quantities  
- All revenue KPIs are **net of returns by design**
- `LineTotal = Quantity × Price`
- Non-commercial rows are excluded (POSTAGE, MANUAL, BANK CHARGES, etc.)
- Product descriptions are standardized for visual consistency

To restrict the dataset to **genuine retail transactions**, quantity and price bounds are applied to remove administrative artifacts and accounting adjustments.  
The goal is analytical accuracy rather than raw completeness.

---

## Data Model (Star Schema) 🧱

### Fact Table
**FactSales**
- Invoice  
- StockCode  
- CustomerID  
- InvoiceDate  
- Quantity  
- Price  
- LineTotal  
- IsReturn  

### Dimension Tables

| Dimension | Description |
|---------|-------------|
| DimDate | Calendar table generated in DAX |
| DimProduct | One row per product with resolved description |
| DimCustomer | Cleaned customer identifiers |

All relationships are many-to-one, single-direction, following modeling best practices.

---

## KPIs & Metrics 📊

All metrics are implemented using **DAX**, including:

- Total Sales (net of returns)  
- Total Quantity Sold  
- Total Orders  
- Total Customers  
- Average Order Value  
- Sales per Customer  
- Orders per Customer  
- Return Rate and Returned Revenue  
- Year-over-Year comparisons  

Time intelligence measures use calendar-aligned comparisons and exclude partial months where appropriate to preserve comparability.

---

## Report Pages Overview 🧭

### Executive Summary
High-level snapshot of commercial performance with core KPIs and YoY trends.  
Designed as an entry point for stakeholders.

### Sales Overview
Diagnostic view focused on growth drivers, seasonality, and volume validation.  
This page explains *why* performance changes, not just *what* changed.

### Product Performance
Product-level revenue contribution and long-tail analysis.  
Reveals a highly fragmented product mix with limited SKU concentration.

### Customer Analysis
Customer concentration, repeat purchasing behavior, and geographic distribution.  
Shows broad revenue distribution with strong repeat behavior and low dependency on individual customers.

### Order Quality: Returns Overview
Analysis of product return behavior over time, focusing on return **quality** rather than raw volume.

---

## Order Quality — Key Design Decisions

- **Return Rate** is calculated as:  
  Returned Quantity ÷ Sold Quantity (excluding returns)

- Return Rate metrics are shown **only for products with sufficient sales volume** to avoid low-denominator distortion and cross-period return timing effects (e.g. items sold in one year and returned in another).

- YoY metrics are expressed in **percentage points (pp)** for clarity and are derived from base measures to ensure consistent filtering.

- Blanks are intentional and indicate insufficient or non-comparable data.

This approach surfaces actionable patterns while preventing false alarms caused by mathematically valid but misleading ratios.

---

## Key Insights 🧠

- Revenue is highly fragmented at both product and customer levels, indicating low dependency on individual SKUs or clients.
- The customer base shows strong repeat purchasing behavior, suggesting retention is not the primary risk.
- Sales are geographically concentrated, with the UK accounting for the majority of revenue, representing a potential concentration risk.
- Once low-volume noise is removed, high return rates are concentrated in a limited set of products.
- Year-over-year return behavior is generally stable, indicating no systemic deterioration in order quality.

---

## Tools & Technologies ⚙️

| Tool | Usage |
|----|------|
| Power BI | Data modeling and visualization |
| Power Query (M) | Data cleaning and transformation |
| DAX | Measures and time intelligence |
| GitHub | Documentation and versioning |

---

## Screenshots 📸

Representative screenshots of each report page are included below for quick review.

### Executive Summary
![Executive Summary](screenshots/01_executive_summary.png)

### Sales Overview
![Sales Overview](screenshots/02_sales_overview.png)

### Product Performance
![Product Performance](screenshots/03_product_performance.png)

### Customer Analysis
![Customer Analysis](screenshots/04_customer_analysis.png)

### Order Quality — Returns Overview
![Order Quality — Returns](screenshots/05_order_quality.png)

---

## Notes

This project reflects **real-world BI constraints and trade-offs**, prioritizing decision relevance, interpretability, and analytical robustness over raw transactional completeness.

---

**Author:** Ignacio Severiens  
**Focus:** Business Intelligence / Data Analytics