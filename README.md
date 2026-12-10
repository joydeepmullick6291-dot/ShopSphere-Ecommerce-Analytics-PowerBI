# 🛍️ ShopSphere | E-Commerce Sales & Customer Intelligence

**An end-to-end Power BI business intelligence project** analysing synthetic Indian e-commerce transactions from **January 2024 to November 2026**, with a reproducible Power Query ETL workflow, dimensional data model, 40 DAX measures, six interactive report pages, and a business case study.

![ShopSphere Executive Overview — filtered to 2026](Screenshots/Executive_Overview.png)

> **Preview note:** The Executive Overview screenshot above has the **Year = 2026** filter applied. The project KPIs below are based on the **full dataset (all periods)**. Data is fictional/synthetic and does not represent a real company's live results.

## 🎯 Business objectives

Investigate revenue trends, product-level gross profitability, customer segments and repeat purchases, return reasons, delivery performance, and progress against regional sales targets. Recommend practical actions for merchandising, pricing, customer experience, and logistics.

## 📊 All-period business results

| KPI | Result |
|---|---:|
| Total revenue | ₹48,52,007.50 |
| Gross profit (before returns and operating expenses) | ₹12,24,931.51 |
| Gross margin | 25.25% |
| Delivered orders | 1,738 |
| Purchasing customers | 806 |
| Repeat purchase rate | 62.78% |
| Returned order rate | 10.99% |
| On-time delivery rate | 65.33% |
| Sales target | ₹53,95,000 |
| Target achievement | 89.94% |
| Revenue shortfall | ₹5,42,992.50 |

These values are recorded from the Power BI report screenshots; they are descriptive results for synthetic data rather than operational claims about an actual retailer.

## 🖥️ Six Power BI report pages

### 1. Executive Overview
Revenue, gross profit, margin, orders, regional and category performance, sales channels and time trends.

![Executive Overview](Screenshots/Executive_Overview.png)

### 2. Sales & Profitability
Gross sales, discounts, product costs, profit, loss-making order lines and product rankings.

![Sales and Profitability](Screenshots/Sales_Profitability.png)

### 3. Customer Intelligence
Customer segments, purchasing customers, repeat purchasers, age groups and customer performance.

![Customer Intelligence](Screenshots/Customer_Intelligence.png)

### 4. Returns & Delivery
Refund values, returns by reason, return rates, average delivery duration and on-time performance.

![Returns and Delivery](Screenshots/Returns_Delivery.png)

### 5. Targets & Business Insights
Monthly and regional actual-versus-target comparisons, target attainment and revenue variance.

![Targets and Business Insights](Screenshots/Target_Business_Insights.png)

### 6. Data Quality Audit
Records accepted and rejected across orders, returns and supporting data tables.

![Data Quality Audit](Screenshots/Data_Quality_Audit.png)

## 🧹 Data cleaning and transformation

The raw workbook intentionally contains data issues for ETL practice. In Power Query, the project applies header promotion, type correction, trimming and standardization, duplicate detection, validation of prices, quantities and discounts, table merges, and separation of invalid records.

- **Orders:** 2,759 raw rows = 2,389 accepted + 250 rejected + 120 duplicates removed.
- **Returns:** 219 raw rows = 197 accepted + 22 rejected.
- **Reference data:** 1,000 customers, 250 products and 140 regional monthly target records.

## 🧠 Data model and DAX

- Four shared dimensions: customers, products, region and calendar.
- Three fact tables: sales, returns and monthly sales targets.
- Separate disconnected quality-audit queries.
- **40 DAX measures**, organised into seven display folders, covering revenue, gross profitability, customers, time intelligence, returns/delivery, sales targets and rankings.
- **PBIP/PBIR project structure** for source control and collaborative versioning.

## 💡 Key findings and recommendations

- **Target gap:** Revenue achieved 89.94% of the all-period target, approximately ₹5.43 lakh short. Review region-level gaps and prioritise underperforming territories.
- **Logistics:** The 65.33% on-time delivery rate suggests substantial scope to improve fulfilment reliability; examine delays by region and delivery period.
- **Returns:** Investigate products and return reasons contributing to the ₹4.24 lakh in refunds, including expectations set by product descriptions.
- **Profitability:** Review the 157 loss-making order lines and discount practices before expanding promotions.
- **Customers:** Develop retention-focused experiments for repeat buyers, while distinguishing the report's repeat-purchase rate from formal cohort retention.

## 📁 Repository structure

```text
ShopSphere-Ecommerce-Analytics-PowerBI/
├── Data/
│   └── Ecommerce_Raw_Data.xlsx
├── Documentation/
│   └── ShopSphere_Final_Business.docx
├── Screenshots/
│   ├── Executive_Overview.png
│   ├── Sales_Profitability.png
│   ├── Customer_Intelligence.png
│   ├── Returns_Delivery.png
│   ├── Target_Business_Insights.png
│   └── Data_Quality_Audit.png
├── ShopSphere.Report/
├── ShopSphere.SemanticModel/
├── ShopSphere.pbip
├── .gitignore
└── README.md
```

## 🚀 Run the report locally

1. Clone or download this repository.
2. Open [`ShopSphere.pbip`](ShopSphere.pbip) with a compatible version of **Power BI Desktop**.
3. In Power Query **Data source settings**, update the original source reference (`D:\ShopSphere\Data\Ecommerce_Raw_Data.xlsx`) to your local [dataset](Data/Ecommerce_Raw_Data.xlsx).
4. Refresh the data, apply changes, and explore all six dashboard pages using the year, month and region slicers.

Local Power BI cache folders and PBIX files are excluded from version control. **GitHub hosts project files; it does not provide a live interactive Power BI report.**

## 📄 Case study

**[Download the complete ShopSphere Business Case Study (Word)](Documentation/ShopSphere_Final_Business.docx)** — business objectives, ETL methodology, dashboard screenshots, results, recommendations and conclusion.

## ⚠️ Limitations

This is a **portfolio simulation**, not live commercial data. Gross profit excludes refunds and operating expenses. Return-rate interpretations depend on the observation window; on-time delivery is assessed at order-line level. Repeated purchasing within the selected interval is not equivalent to cohort retention. Dashboard figures have not been independently recomputed from the raw workbook.

## 👨‍💻 Author

**Joydeep Mullick** · [GitHub profile](https://github.com/joydeepmullick6291-dot)
