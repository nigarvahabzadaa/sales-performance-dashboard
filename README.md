# Sales Performance Dashboard

An interactive Power BI dashboard that tracks sales performance against targets across products, cities and customer segments.

## Dashboard Preview

![Dashboard 1](Images/Dashboard-1.png)

![Dashboard 2](Images/Dashboard-2.png)

![Dashboard 3](Images/Dashboard-3.png)

## Business Questions
- Are we hitting our sales target?
- Which product categories and products drive revenue?
- Which cities generate the most sales?
- Which customer segment buys the most?
- How do monthly sales compare to target?

## Key Insights
- Total sales reached **$1.77M** against a **$1.73M** target (**102.43%** achievement, +$42K above target)
- **Laptops** and **Phones** are the top-selling categories
- **Baku** generates the largest share of sales
- **Retail** is the biggest customer segment (51.36%)

## Dashboard Features
- KPI cards: Total Sales, Total Target, Target Gap, Achievement % (conditional coloring)
- Year slicer for interactive filtering
- Monthly Sales vs Target line chart
- Top 10 products, sales by category, city and segment

## Data Model
Star schema with two fact tables:
- **Fact tables:** `Sales`, `Targets`
- **Dimension tables:** `Customers`, `Products`, `Calendar`
- **Bridge table:** `Months` (connects daily sales to monthly targets)
- **Measures table:** `Measures_`

## Key DAX Measures
```dax
Total Sales = SUMX(Sales, Sales[Quantity] * Sales[UnitPrice] * (1 - Sales[Discount]))
Total Target = SUM(Targets[Target])
Target Gap = [Total Sales] - [Total Target]
Achievement % = DIVIDE([Total Sales], [Total Target])
```

## Tools
Power BI Desktop, DAX, Power Query, Excel

## Repository Structure
- `Sales_Performance_Report.pbix` – Power BI report file (open with Power BI Desktop)
- `Data/` – raw Excel data
- `Images/` – dashboard screenshots
