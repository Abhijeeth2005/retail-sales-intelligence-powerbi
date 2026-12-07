# DAX Measure Reference

Selected core formulas used or established during report development. This is a reference, not an exhaustive export of the PBIX model.

```dax
Total Sales = SUM(Sales[Sales])
Total Profit = SUM(Sales[Profit])
Total Quantity = SUM(Sales[Quantity])
Total Orders = DISTINCTCOUNT(Sales[Order ID])
Total Customers = DISTINCTCOUNT(Sales[Customer ID])
Total Transactions = COUNTROWS(Sales)
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
Average Profit Per Order = DIVIDE([Total Profit], [Total Orders], 0)
Average Quantity Per Order = DIVIDE([Total Quantity], [Total Orders], 0)
Average Discount = AVERAGE(Sales[Discount])
```

## Filter context
```dax
Furniture Sales = CALCULATE([Total Sales], Dim_Product[Category] = "Furniture")
West Region Sales = CALCULATE([Total Sales], Dim_Geography[Region] = "West")
Consumer Sales = CALCULATE([Total Sales], Dim_Customer[Segment] = "Consumer")
```

## Time intelligence
```dax
Previous Year Sales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Dim_Date[Date]))
Previous Year Profit = CALCULATE([Total Profit], SAMEPERIODLASTYEAR(Dim_Date[Date]))
Sales YoY Growth = DIVIDE([Total Sales] - [Previous Year Sales], [Previous Year Sales])
Profit YoY Growth = DIVIDE([Total Profit] - [Previous Year Profit], [Previous Year Profit])
```
Interpret YoY in an appropriate year or month context; multi-year totals are not annual growth rates. Missing prior-period denominators return blank.

## Customer analysis
```dax
Repeat Customers = COUNTROWS(FILTER(VALUES(Sales[Customer ID]), [Total Orders] > 1))
Repeat Customer Rate = DIVIDE([Repeat Customers], [Total Customers], 0)
Average Revenue Per Customer = DIVIDE([Total Sales], [Total Customers], 0)
```
Repeat customers are customers with more than one distinct order in the current filter context. Average discount is order-line weighted, not sales weighted.

## Profitability — reference implementations
The following formulas express the intended business definitions; compare them with the saved PBIX measures before publication.
```dax
Total Loss = CALCULATE([Total Profit], Sales[Profit] < 0)
Loss-Making Transactions = CALCULATE([Total Transactions], Sales[Profit] < 0)
Total Product Variants = DISTINCTCOUNT(Sales[Product Key])
```
Transactions represent order lines rather than distinct orders. Product variants are counted using the composite key.
