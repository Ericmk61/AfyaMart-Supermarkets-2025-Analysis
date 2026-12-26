# AfyaMart Supermarkets — 2025 Business Performance Analysis

An Excel-based data analytics portfolio project analysing the 2025 performance of **AfyaMart Supermarkets**, a fictional Kenyan supermarket chain with five branches: Nairobi, Mombasa, Thika, Nakuru and Kisumu.

> **Dataset note:** AfyaMart and the dataset used in this project are fictional/synthetic. The results are for portfolio and learning purposes, not claims about a real company.

## Project objectives

- Prepare and structure retail data for analysis.
- Build a relational Excel Data Model across sales, transactions, products, branches, dates, expenses, promotions and inventory.
- Calculate revenue, cost of goods sold, gross profit, operating profit and related KPIs.
- Analyse branch, category, payment method and monthly performance.
- Build an interactive Excel dashboard using PivotTables and PivotCharts.
- Examine inventory stockout records and demonstrate Excel lookup and aggregation formulas.

## Tools and techniques

- Microsoft Excel
- Power Query
- Excel Data Model / Power Pivot
- DAX measures
- PivotTables and PivotCharts
- Excel formulas: XLOOKUP, SUMIF, SUMIFS, COUNTIF, COUNTIFS, AVERAGEIF, AVERAGEIFS, SORTBY and IFERROR

## Repository contents

```text
AfyaMart_GitHub_Project/
├── README.md
├── .gitignore
├── data/
│   └── AfyaMart_Supermarkets_2025_Analysis.xlsx
├── docs/
│   ├── DATA_DICTIONARY.md
│   └── METHODOLOGY_AND_FINDINGS.md
├── images/
│   ├── dashboard.png
│   ├── pivot_tables.png
│   ├── dax_measure_outputs.png
│   ├── product_lookup.png
│   ├── sales_analysis.png
│   └── inventory_analysis.png
└── report/
    ├── AfyaMart_Supermarkets_2025_Project_Report.pdf
    └── AfyaMart_Supermarkets_2025_Project_Report.docx
```

## Key results

| KPI | 2025 result |
|---|---:|
| Total revenue | KSh 62,393,656.49 |
| Cost of goods sold | KSh 45,026,834.61 |
| Gross profit | KSh 17,366,821.88 |
| Gross profit margin | 27.83% |
| Operating expenses | KSh 13,089,773.87 |
| Operating profit | KSh 4,277,048.01 |
| Operating profit margin | 6.85% |
| Units sold | 218,334 |
| Transactions | 50,000 |
| Average transaction value | KSh 1,247.87 |

### Selected findings

- Nairobi recorded the highest branch revenue, approximately **KSh 21.27 million**.
- Grains & Cereals generated the highest category revenue, approximately **KSh 16.98 million**.
- M-Pesa was the leading payment method, generating approximately **KSh 38.91 million**.
- December had the highest monthly revenue (approximately **KSh 5.69 million**); February had the lowest (approximately **KSh 4.40 million**).
- Nairobi recorded the highest operating profit margin, approximately **9.18%**.
- The inventory worksheet recorded **4,296 stockout days** across the five branches.

## Dashboard preview

![AfyaMart 2025 Excel dashboard](images/dashboard.png)

The dashboard presents monthly revenue trend, revenue by branch, revenue by product category, payment method analysis, gross profit by branch and operating profit margin by branch.

## How to explore the project

1. Download or clone this repository.
2. Open `data/AfyaMart_Supermarkets_2025_Analysis.xlsx` in Microsoft Excel.
3. Explore the `Dashboard`, `Pivot Table` and `Dax Measures` worksheets.
4. Review `Inventory Analysis`, `Product Lookup` and `Sales Analysis` for the formula-based work.
5. Refer to the PDF report for the full project narrative, findings, recommendations and limitations.

For best compatibility with the workbook's Data Model, DAX measures, PivotTables and interactive controls, use a desktop version of Microsoft Excel that supports Power Pivot and the workbook features.

## Important analytical limitations

- The dataset is synthetic and covers one calendar year.
- Customer-level, supplier/procurement and detailed returns/refunds information is not available.
- Inventory is represented by weekly snapshots; the workbook does not include a reorder-level field or complete daily stock movements.
- Promotion association does not prove that a promotion caused a sales increase.
- Branch-level sales analysis uses the relationship through the `Transactions` table; `Sales` does not contain a `BranchID` column.
- Findings describe the data and should not be interpreted as causal explanations.

## Author

**Eric M Kamau**

This repository is intended as a portfolio demonstration of Excel-based data preparation, data modelling, business analysis and dashboard development.
