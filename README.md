# Sales & Profitability Dashboard | Power BI

An interactive business intelligence project analyzing the sales performance and profitability of a fictional industrial company across 2024–2025. The report is designed to support management decisions in sales, controlling and financial planning.

## Dashboard Preview

![Sales and Profitability Dashboard](Dashboard_Preview.png)

## Business Objectives

- Monitor revenue, product costs, gross profit and profitability.
- Compare actual revenue against monthly sales targets.
- Evaluate year-over-year revenue growth.
- Identify high-performing regions, products and sales channels.

## Dataset

The project uses synthetic data; no real company or customer information is included.

| Table | Description |
|---|---|
| Sales | Transaction dates, products, regions, channels, quantities, prices, costs and discounts |
| Products | Product names, categories and reference prices and costs |
| Regions | Regional identifiers and names |
| Targets | Monthly revenue and unit targets by product and region |
| Calendar | DAX-generated date dimension covering 2024–2025 |

## Tools and Methodology

- **Power BI Desktop:** interactive reporting and visualization.
- **Power Query:** data type conversion, currency and date handling, and data quality checks.
- **Data modeling:** two fact tables and three shared dimensions (fact constellation schema), connected through six active, single-direction, one-to-many relationships.
- **DAX:** ten measures for financial KPIs, target comparisons and time intelligence.

### Data Model

```mermaid
erDiagram
    PRODUCTS ||--o{ SALES : ProductID
    PRODUCTS ||--o{ TARGETS : ProductID
    REGIONS ||--o{ SALES : RegionID
    REGIONS ||--o{ TARGETS : RegionID
    CALENDAR ||--o{ SALES : OrderDate
    CALENDAR ||--o{ TARGETS : MonthStart
```

### DAX Measures

| Measure | Calculation |
|---|---|
| Total Revenue | Quantity × unit price × (1 − discount rate), summed across sales |
| Total Cost | Quantity × unit cost, summed across sales |
| Gross Profit | Total Revenue − Total Cost |
| Profit Margin | Gross Profit / Total Revenue |
| Total Units | Sum of quantities sold |
| Target Revenue | Sum of planned revenue |
| Target Achievement | Total Revenue / Target Revenue |
| Revenue Variance | Total Revenue − Target Revenue |
| Revenue LY | Revenue for the corresponding period in the previous year |
| Revenue YoY Growth | (Total Revenue − Revenue LY) / Revenue LY |

Example DAX measures:

```dax
Total Revenue =
SUMX(
    Sales,
    Sales[Quantity] * Sales[UnitPriceEUR] * (1 - Sales[DiscountRate])
)
```

```dax
Revenue LY =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

```dax
Revenue YoY Growth =
DIVIDE([Total Revenue] - [Revenue LY], [Revenue LY])
```

## Dashboard Features

- Six executive KPI cards and an interactive year selector.
- Monthly revenue versus target combination chart.
- Revenue by region and gross profit by product bar charts.
- Revenue distribution by sales channel using a donut chart.

## Key Business Insights — 2025

| KPI | Result |
|---|---:|
| Total Revenue | €4.27 million |
| Gross Profit | €1.30 million |
| Gross Profit Margin | 30.42% |
| Target Achievement | 90.38% |
| Revenue YoY Growth | +1.92% |
| Total Units Sold | 16,197 |

- Revenue increased by 1.92% compared with 2024, but fell 9.62% below the annual target.
- East was the highest-revenue region (€1.28 million), while West was the lowest (€0.92 million).
- Servo Drive was the largest contributor to gross profit (approximately €373,750).
- Distributor was the largest sales channel, accounting for approximately 36.59% of revenue.

### Management Recommendations

- Investigate the drivers of the revenue shortfall, particularly in months with larger gaps against targets.
- Assess opportunities to improve performance in lower-revenue regions, using additional market and regional target data before allocating resources.
- Evaluate product-level margins alongside gross profit before making product portfolio decisions.

## Repository Contents

| File | Description |
|---|---|
| `Sales_Profitability_Dashboard.pbix` | Power BI report and data model |
| `Sales_Data.xlsx` | Synthetic source dataset |
| `Dashboard_Preview.png` | Dashboard screenshot |
| `README.md` | Project documentation |

## How to Use

1. Download the PBIX and Excel files from this repository.
2. Open the PBIX file in Microsoft Power BI Desktop.
3. Select 2024 or 2025 using the year slicer to explore the report.
4. To refresh the data, update the Excel source path in **Transform data → Data source settings** if necessary, then refresh.

## Scope and Limitations

- All data is synthetic and intended for educational and portfolio purposes.
- Gross profit excludes operating expenses, taxes and other non-product costs; it is not net profit.
- Sales targets are monthly and are intended for full-month or annual comparisons. Targets are not allocated by sales channel.
- YoY growth should be interpreted for a single selected year. The 2024 comparison is unavailable because the dataset contains no 2023 sales.
- Published KPI values are rounded for presentation.

## Author

Mert Uzunyusufoğlu — Industrial Engineering Student, RWTH Aachen University

**Project focus:** Business Intelligence · Controlling · Financial Analytics · Data Visualization
