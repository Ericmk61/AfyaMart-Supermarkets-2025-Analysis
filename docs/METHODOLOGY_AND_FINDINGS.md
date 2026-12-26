# Methodology and Findings

## Analytical workflow

1. **Data preparation:** The project uses separate structured tables for sales, transactions, products, branches, calendar, branch expenses, promotions and inventory.
2. **Data modelling:** Sales lines link to transaction details and product attributes. Transactions link to branches and calendar dates. Supporting tables provide expense, promotion and inventory context.
3. **Measure development:** DAX measures summarize revenue, COGS, gross profit, gross margin, operating expenses, operating profit, operating margin, units sold, transactions, average transaction value and discounts.
4. **Analysis:** PivotTables and PivotCharts compare branch, product category, payment method and monthly performance.
5. **Dashboard:** Six chart views and six KPI cards provide a consolidated business performance view.
6. **Formula Lab:** Lookup, conditional aggregation, counting, averaging and ranking functions are demonstrated in dedicated worksheets.

## Reported performance

| Measure | Result |
|---|---:|
| Revenue | KSh 62,393,656.49 |
| COGS | KSh 45,026,834.61 |
| Gross profit | KSh 17,366,821.88 |
| Gross profit margin | 27.83% |
| Operating expenses | KSh 13,089,773.87 |
| Operating profit | KSh 4,277,048.01 |
| Operating profit margin | 6.85% |
| Units sold | 218,334 |
| Transactions | 50,000 |
| Average transaction value | KSh 1,247.87 |

## Selected observations

- Nairobi generated approximately KSh 21.27 million in revenue and had the highest operating profit margin (approximately 9.18%).
- Grains & Cereals generated approximately KSh 16.98 million in revenue.
- M-Pesa generated approximately KSh 38.91 million in revenue.
- December was the strongest month by revenue (approximately KSh 5.69 million); February was the lowest (approximately KSh 4.40 million).
- Inventory analysis recorded 4,296 stockout days across all five branches. Nakuru had 864 recorded stockout days; Thika had 358 weekly records with stockouts.

## Interpretation cautions

The dataset is synthetic. One year of data cannot establish long-term seasonality. Inventory is recorded as weekly snapshots, and no reorder-level field is available. Promotion association is not evidence of causal impact. Recorded operating expenses may not represent every possible business cost. These limitations are described in the full project report.
