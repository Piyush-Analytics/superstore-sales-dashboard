# US Superstore Sales Dashboard 📊

An interactive Power BI dashboard built to analyse sales performance, 
profitability, and customer behaviour across the US Superstore dataset 
(2014–2017).

---

## Dashboard Preview
![Dashboard Preview](dashboard-preview.png)

---

## Project Overview
This project was built as a data analytics portfolio project to demonstrate 
skills in data cleaning, DAX calculations, and business intelligence 
dashboard design using Power BI Desktop.

**Dataset:** Sample Superstore Sales (Kaggle)  
**Tool:** Microsoft Power BI Desktop  
**Rows:** 9,994 orders  
**Period:** 2014 – 2017  

---

## Key Business Insights
- West region drives the highest revenue but has the lowest profit margin
- Orders with discounts above 20% consistently generate negative profit
- Technology is the top revenue category at ~$836K total sales
- Tables sub-category is the only product line with consistent losses
- Consumer segment accounts for the largest share of total orders

---

## Dashboard Features
- 6 interactive charts — line, bar, treemap, scatter, horizontal bar
- 3 slicers — filter by Year, Region, and Customer Segment
- 4 KPI cards — Total Sales, Total Profit, Profit Margin %, Total Orders
- 7 custom DAX measures including YoY Growth and Profit Margin %
- Cross-filtering — clicking any chart filters all other visuals

---

## DAX Measures Created
| Measure | Formula |
|---|---|
| Total Sales | SUM(Sales) |
| Total Profit | SUM(Profit) |
| Profit Margin % | DIVIDE(Total Profit, Total Sales) |
| Total Orders | DISTINCTCOUNT(Order ID) |
| Avg Order Value | DIVIDE(Total Sales, Total Orders) |
| Loss Orders | CALCULATE(Total Orders, Profit < 0) |
| YoY Growth % | SAMEPERIODLASTYEAR comparison |

---

## Tools & Skills Used
- **Power BI Desktop** — dashboard design and publishing
- **Power Query** — data cleaning and transformation
- **DAX** — custom measure creation
- **Data cleaning** — type fixing, custom columns, null checks

---

## Files in this Repository
| File | Description |
|---|---|
| `Superstore_Dashboard.pbix` | Main Power BI dashboard file |
| `Superstore_Dashboard.pdf` | PDF export of the dashboard |
| `dashboard-preview.png` | Screenshot preview of dashboard |
| `Sample-Superstore.csv` | Cleaned dataset used |

---

## How to Open
1. Download and install Power BI Desktop (free)
2. Clone or download this repository
3. Open `Superstore_Dashboard.pbix` in Power BI Desktop
4. All data is embedded — no additional setup needed

---

## Contact
If you have any feedback or questions feel free to connect with me on 
LinkedIn!
