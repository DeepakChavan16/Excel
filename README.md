DC Executive Summary & Profitability Dashboard
An interactive Microsoft Excel dashboard for analyzing sales
performance, revenue, and profitability across products, sales channels,
regions, and countries.
Dashboard Preview

<img width="1683" height="860" alt="Excel Sales Dashboard" src="https://github.com/user-attachments/assets/3683bc8f-da7d-4c4a-ade4-329d3f058e22" />

 
Add the dashboard screenshot to the repository and name it
dashboard-preview.png so the preview appears on GitHub.

Project Overview
This project transforms sales transaction data into an executive-level
dashboard. It provides a consolidated view of key business performance
indicators and interactive breakdowns to help users understand sales
trends and profitability.
Key Performance Indicators
The dashboard highlights the following KPIs:
- Total Revenue -- revenue generated from sales.
- Total Gross Profit -- revenue remaining after deducting cost of
  goods sold.
- Gross Profit Margin -- gross profit as a percentage of revenue.
- Total Units Sold -- total quantity of products sold.
- Total Orders -- number of recorded orders.
- COGS -- total cost of goods sold.
Dashboard Features
- Monthly Revenue and Profit Trend: Compares total revenue and
  gross profit across the months.
- Top 5 Countries by Revenue: Identifies the leading countries
  based on revenue.
- Revenue Share by Channel: Shows the contribution of Corporate,
  Marketplace, Online Store, and Retail Partners channels.
- Region-wise Comparison: Compares performance across Central,
  Northern, Southern, and Western Europe.
- Country-wise Map: Provides a geographical view of revenue
  distribution.
- Interactive Slicers: Filter the dashboard by product category,
  country, and quarter.
Dataset
The workbook contains a sales dataset with 2,707 transaction records
and fields covering:
- Order ID and order date
- Year, quarter, and month
- Region and country
- Sales channel and customer type
- Product category and product
- Units sold, unit price, and discount
- Unit cost, revenue, COGS, gross profit, and gross margin
Tools and Excel Features
- Microsoft Excel
- Excel Tables
- Pivot Tables
- Pivot Charts
- Slicers
- Excel formulas
- Dashboard layout and data visualization
Key Calculations
The dataset uses calculated fields for sales and profitability analysis:

  Metric                Calculation
  Revenue               Units Sold × Unit Price × (1 − Discount)
COGS                  Units Sold × Unit Cost
Gross Profit          Revenue − COGS
Gross Profit Margin   Gross Profit ÷ Revenue
Year                  Extracted from Order Date
Quarter               Derived from the Order Date
Month Number          Extracted from Order Date
Month                 Formatted from Order Date
How to Use
1. Download or clone this repository.
2. Open the Excel workbook in Microsoft Excel.
3. Go to the Dashboard sheet.
4. Use the slicers on the right side to filter by product category,
   country, or quarter.
5. Use the Sales Data and All Pivot Tables navigation buttons
   in the workbook to explore the supporting data and pivot tables.
6. If you modify or replace the source data, check the table range and
   refresh the Pivot Tables so the dashboard reflects the updated data.
Repository Contents
- Excel Sales Dashboard.xlsx -- Excel dashboard workbook.
- dashboard-preview.png -- dashboard screenshot used in this README.
Project Objective
The objective of this project is to demonstrate practical Excel data
analysis and dashboard-building skills by converting raw sales data into
an interactive business performance report.
Author
Deepak Chavan
