# Flipkart Sales Performance Dashboard
 
An interactive, single-page Power BI dashboard that analyzes Flipkart order data. It covers sales vs. profit trends, product categories, payment preferences, and customer distribution across states and cities.
 
## Dashboard Preview
 
![Dashboard Preview](dashboard.png)
 
## Objective
 
To give business users a quick view of how sales and profit move over time, which categories and sub-categories perform best, how customers prefer to pay, and where customers are concentrated geographically.
 
## Dataset
 
The data model has two related tables:
 
| Table | Key fields |
|-------|-----------|
| **Orders** | Order ID, Order Date, CustomerName, State, City |
| **Details** | Category, Sub-Category, Amount (sales), Profit, PaymentMode |
 


## Dashboard Visuals
 
| Visual | What it shows |
|--------|---------------|
| Monthly Distribution of Profit v/s Sales (stacked area chart) | Monthly trend of total Profit and total Amount |
| Amount by Category (column chart) | Total sales for each product category |
| Profit by Sub-Category (bar chart) | Top 5 sub-categories ranked by profit |
| Orders by Payment Mode (donut chart) | Share of orders by payment method |
| Customer by Category (pie chart) | Share of customers across product categories |
| Top 10 States by Customers (treemap) | The 10 states with the most customers |
| Date slicer | Filter the whole page by order date range |
| City slicer | Filter the whole page by city |
 
All visuals are cross-filtered, so selecting a state, category, or payment mode updates the rest of the page.

## Tools & Skills Used
 
- Power BI Desktop
- Data modeling (Orders and Details tables with relationship)
- Interactive visuals, slicers, and Top N filters
- Custom theme (Innovate) with a dark gradient background and custom-styled visual containers
## How to Use
 
1. Download `flipkart_powerBI_dashboard.pbix` from this repository.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Use the **Date** and **City** slicers to filter the report.
4. Click any chart element (a category, state, or payment mode) to cross-filter the other visuals.
## Repository Structure
 
```
├── flipkart_powerBI_dashboard.pbix   # Power BI report
├── dashboard.png                     # Dashboard screenshot
└── README.md
```
 
## Author
 
**Maryam Barwahwala**
[LinkedIn link](https://www.linkedin.com/in/maryam-barwahwala-786768168/) | [Email](mailto:maryambarwahwala@gmail.com)
