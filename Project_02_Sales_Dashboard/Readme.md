 Sales Performance & Profitability Dashboard

 1. Project Overview

This project focuses on analysing sales performance and profitability using Microsoft Power BI. An interactive dashboard was developed to monitor key business metrics and understand sales performance across different countries, products, customer segments and time periods.

 2. Project Objectives

- Analyse overall sales and profit performance.
- Identify high-performing and low-performing countries.
- Compare sales across different products.
- Monitor monthly sales trends.
- Calculate and track profit margins.
- Enable interactive business analysis through filters.

 3. Tools and Technologies

- Microsoft Power BI Desktop – Dashboard development and visualization.
- Power Query – Data inspection, cleaning and transformation.
- DAX – Creation of calculated measures.
- Microsoft Excel – Source dataset.

 4. Dataset Information

Dataset: Microsoft Financial Sample

Source: https://learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download

- Total records: 700 rows.
- Reporting period: 2013–2014.
- Key fields: Country, Segment, Product, Units Sold, Sales, Profit, Gross Sales, Discounts and Date.

 5. Data Preparation

The following steps were performed using Power Query:

1. Imported the Financial Sample Excel workbook.
2. Inspected the dataset using Column Quality, Column Distribution and Column Profile.
3. Checked for missing values and data errors.
4. Checked for duplicate records; the row count remained 700 after the duplicate check.
5. Renamed the COGS column to Cost of Goods Sold.
6. Verified relevant column data types, including Date and Sales.
7. Applied the transformations and loaded the data into Power BI.

 6. DAX Measures

The following DAX measures were created:

Total Sales
dax
Total Sales = SUM('financials'[Sales])


Total Profit
dax
Total Profit = SUM('financials'[Profit])


Total Units Sold
dax
Total Units Sold = SUM('financials'[Units Sold])


Profit Margin
dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)


7. Dashboard Components

The dashboard includes four key performance indicators:

- Total Sales
- Total Profit
- Total Units Sold
- Profit Margin

It also includes three visualizations:

- Sales by Country – Compares sales across five countries.
- Sales by Product – Compares sales across six products.
- Monthly Sales Trend – Displays changes in sales over time.

Interactive slicers were added for:

- Year
- Segment
- Country

These filters allow users to explore different parts of the dataset.

 8. Key Business Insights

Based on the unfiltered dashboard:

- Total Sales: 118.73M
- Total Profit: 16.89M
- Total Units Sold: 1.13M
- Profit Margin: 14.23%

Additional observations:

- The United States recorded the highest country-level sales at approximately 25.0M.
- Mexico recorded the lowest country-level sales at approximately 20.9M.
- Paseo was the highest-selling product at approximately 33M.
- Carretera recorded the lowest product-level sales at approximately 14M.

 9. Business Recommendations

- Investigate regional differences in sales performance to identify opportunities for improvement.
- Study the factors contributing to Paseo's strong sales performance.
- Monitor product and country-level profitability to identify areas requiring attention.
- Track monthly sales trends to support business planning and decision-making.

 10. Learning Outcomes

Through this project, I gained practical experience in:

- Importing and preparing data using Power Query.
- Creating calculated measures using DAX.
- Designing interactive Power BI dashboards.
- Using KPI cards, bar charts, column charts and line charts.
- Applying slicers for interactive reporting.
- Interpreting business data and communicating insights.

 11. Project File

Sales_Performance_Profitability_Dashboard.pbix

Note: This project uses Microsoft's sample financial dataset for educational and portfolio purposes. The observations describe the available sample data and do not establish the causes of business performance differences.