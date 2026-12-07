# Retail Sales Intelligence | Power BI

## Project overview
An interactive retail analytics report examining US Superstore sales, profitability, geographic performance and customer purchasing behaviour from 2014 to 2017.

## Tools and methodology
- Power BI Desktop and Power Query: data profiling, type conversion, date cleaning and derived columns.
- Star schema: Sales fact table and customer, product, geography and date dimensions.
- DAX: aggregation, distinct counts, filter context, profitability and year-over-year comparisons.
- Interactive slicers, conditional formatting, tooltips and Top N analysis.

## Dataset
Sample Superstore: 9,994 order lines, 5,009 distinct orders, 793 customers and 1,894 distinct product attribute combinations. Product and geographic composite keys preserve distinct attribute combinations. The date dimension covers 2014–2017.

## Key performance indicators
| Metric | Value |
|---|---:|
| Sales | $2,297,200.86 |
| Net profit | $286,397.02 |
| Profit margin | 12.47% |
| Orders | 5,009 |
| Customers | 793 |
| Average order value | $458.61 |
| Repeat customers | 781 |
| Repeat customer rate | 98.49% |
| Loss-making order lines | 1,871 |

## Dashboard pages
### Executive Overview
Sales trends, headline KPIs, category and regional performance.

![Executive Overview](screenshots/executive_overview.png)

### Product & Profitability
Sub-category profits, discount-band margins and loss-making products.

![Product and Profitability](screenshots/product_profitability.png)

### Regional & Customer
State performance, customer segments, repeat purchases and top customers.

![Regional and Customer](screenshots/regional_customer.png)

## Data model
![Star schema](screenshots/data_model.png)

## Key findings
- Sales grew 20.36% in 2017 compared with 2016.
- Discount bands above 20% had negative aggregate margins.
- Texas generated substantial sales but negative net profit.
- The top-spending customer generated a net loss.

See [Business insights](business_insights.md) and [DAX measures](dax_measures.md).

## Usage
Open `Retail_Sales_Intelligence.pbix` in Power BI Desktop. Use the Year, Region and Category slicers to explore the report. Refresh may require updating the source path.

## Limitations
Historical sample data, not current business performance. Repeat purchasing is measured within the selected filter context, not cohort retention. Discount associations do not establish causality. Product variants represent distinct attribute combinations, not independently verified SKUs. Dataset redistribution rights should be verified before publication, including data embedded in the PBIX file.
