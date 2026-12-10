# ShopSphere | E-commerce Sales & Customer Intelligence

An end-to-end Power BI portfolio project using synthetic e-commerce data (January 2024–November 2026).

![Executive Overview — 2025 filter, initial design](Screenshots/Executive_Overview.png)

## Business objectives
Analyze sales, gross profitability, customer behavior, returns, delivery reliability and regional sales targets.

## Results (all-period dashboard)
| KPI | Result |
|---|---:|
| Revenue | ₹48,52,007.50 |
| Gross profit | ₹12,24,931.51 |
| Gross margin | 25.25% |
| Delivered orders | 1,738 |
| Purchasing customers | 806 |
| Repeat purchase rate | 62.78% |
| Return rate | 10.99% |
| On-time delivery rate | 65.33% |

## Technical implementation
- Excel: five analytical datasets with deliberately injected data-quality issues.
- Power Query: deduplication, normalization, validation, joins and rejected-record quarantine.
- Dimensional model: three fact tables, four shared dimensions and disconnected audit tables.
- DAX: 40 measures in seven display folders, including time intelligence and rankings.
- PBIP/PBIR: six interactive report pages with version-control-friendly definitions.

## Report pages
1. Executive Overview
2. Sales & Profitability
3. Customer Intelligence
4. Returns & Delivery
5. Targets & Business Insights
6. Data Quality Audit

## Data quality
2,759 raw order lines reconcile to 2,389 accepted, 250 rejected and 120 duplicates removed. Of 219 returns, 197 were accepted and 22 rejected.

## Recommendations
Review loss-making order lines and discount controls, improve delivery reliability, investigate return reasons and test repeat-purchase campaigns.

## Repository structure
- `ShopSphere.pbip` — project entry point
- `ShopSphere.Report/` — report definitions
- `ShopSphere.SemanticModel/` — model and Power Query definitions
- `Data/` — synthetic Excel workbook
- `Documentation/` — business case study
- `Screenshots/` — initial dashboard captures

## Run locally
Download or clone the repository and open `ShopSphere.pbip` in a compatible Power BI Desktop version. In Transform Data > Data source settings, update the workbook path from `D:\ShopSphere\Data\Ecommerce_Raw_Data.xlsx` to your local `Data/Ecommerce_Raw_Data.xlsx`, then refresh and save. Local cache folders are intentionally excluded. If prompted, configure local file permissions. GitHub hosts the source files, not a live interactive Power BI report.

## Case study
[Download the business case study](Documentation/ShopSphere_Case_Study.docx).

## Limitations
All data is simulated. Gross profit excludes refunds and operating expenses. Delivery metrics are order-line based; repeat purchase rate is not cohort retention. Screenshots show the initial rendered design, and the overview is filtered to 2025. No verified target-achievement result is claimed.
