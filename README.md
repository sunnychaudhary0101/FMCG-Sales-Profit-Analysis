# FMCG Sales & Profit Analysis (Excel Dashboard)

An end-to-end Excel project: raw, messy FMCG sales data is cleaned with **Power Query**, analysed with **PivotTables and Calculated Fields**, and presented in a **2-page interactive dashboard** (slicers + timeline).

![Dashboard Page 1](images/dashboard_page1.png)
![Dashboard Page 2](images/dashboard_page2.png)

---

## 1. Business Problem
An FMCG company sells 18 products across 6 categories, 4 regions and 4 sales channels. Management wants to know:
- Which categories, products, regions and channels drive sales and profit?
- Is higher sales also giving higher profit?
- How much do discounts hurt the margin?
- Where is there a risk of stock-outs?

## 2. Dataset
- **Source:** synthetic dataset generated for practice (not real company data).
- **Size:** 2,600 order rows (+ 60 duplicate rows added on purpose), Jan 2024 to Dec 2025.
- **Sheets:** `Sales_Raw`, `Product_Master` (18 SKUs), `Distributor_Master` (32 distributors).
- **Key columns:** Order_ID, Order_Date, Distributor_ID, SKU_Code, Region, Units_Sold, Discount_Pct, Closing_Stock, Net_sales, Cost_Price, Gross_Margin.

## 3. Tools Used
| Tool | Used for |
|---|---|
| Excel Power Query | Data cleaning, merging master tables |
| PivotTables and Calculated Fields | Analysis (Margin %, YoY, Pareto) |
| PivotCharts, Slicers, Timeline | Interactive dashboard |
| Excel formulas (SUMIFS, INDEX-MATCH, IF) | SKU summary, Pareto, stock groups |

## 4. Data Cleaning (Power Query)
The raw file had these problems, all fixed before analysis:
- Mixed date formats (text and date) and some blank dates
- Extra spaces and mixed case in `SKU_Code`
- Region written as "N", "north ", "Nrth" etc.
- `Units_Sold` with text, "NA", blanks and negative values
- `Discount_Pct` as both `5%` and `5`
- Missing `Net_sales` and `Closing_Stock`
- About 60 duplicate rows

**Steps:** Trim and Clean text, Replace Values, change data types, Remove Duplicates, Merge with Product_Master and Distributor_Master, add Gross_Margin, Year, Quarter, Month columns, and remove rows with blank `Order_Date`.

![Before vs After](images/before_after_cleaning.png)

## 5. Metrics Created
- **Gross Profit** = Net Sales - (Units Sold x Cost Price)
- **Profit Margin %** = Gross Profit / Net Sales
- **Stock Cover** = Closing Stock / Units Sold
- **YoY Growth %** = (2025 Sales - 2024 Sales) / 2024 Sales
- **Pareto (80/20)** on SKU sales

## 6. Key Insights
| # | Insight |
|---|---|
| 1 | Total sales were about Rs 2.98 crore with Gross Profit of Rs 64.3 lakh (**21.6% margin**) across 2,518 orders. |
| 2 | **2025 sales grew 12.97%** over 2024 (Rs 1.58 crore vs Rs 1.40 crore). |
| 3 | **Staples** brings the highest sales (about 31%) but has the lowest margin (**13%**). Home Care, Personal Care and Beverages earn about 26%. |
| 4 | **Discounts cut margin sharply:** overall margin falls from 26% (no discount) to 13% (15% discount). For Staples it drops from 18% to 4%. |
| 5 | **9 of 18 SKUs (50%) give about 80% of sales**, so the sales are not as concentrated as a typical 80/20 pattern. |
| 6 | **General Trade** is the largest channel (about 39% of sales). Margin is almost the same (21-22%) in all channels. |
| 7 | About **26% of orders** had a stock cover below 0.4 (stock-out risk). North had the highest share (27%). |
| 8 | Top 5 states have almost equal sales (2.0M to 2.1M), so sales are spread evenly across states. |

## 7. Recommendations
1. Limit discounts on **Staples** (for example, no more than 5%) because the margin is almost gone at 15%.
2. Review the discount policy for all categories, as a 15% discount halves the margin.
3. Plan stock for **North and West** first, where the stock-out risk is highest.
4. Push higher-margin categories (Home Care, Personal Care, Beverages) to improve overall profit.

## 8. Dashboard Features
- **Page 1 (Overview):** KPI cards (Sales, Profit, Profit %, Units, Orders), category sales and profit, region share, top 5 states, monthly trend.
- **Page 2 (Profit, Discount and Stock):** top 10 products, sales by category and channel, profit by region and month, margin by discount.
- **Slicers and Timeline:** Year, Channel, Region, Category. All cards and charts update together.

## 9. Project Structure
```
FMCG-Sales-Profit-Analysis/
├── README.md
├── data/
│   └── FMCG_Raw_Data.xlsx        (raw, messy data)
├── dashboard/
│   └── FMCG_Dashboard.xlsx       (cleaned data, pivots and dashboard)
├── images/
│   ├── dashboard_page1.png
│   ├── dashboard_page2.png
│   └── before_after_cleaning.png
└── docs/
    └── FMCG_Dashboard.pdf        (optional export)
```

## 10. How to Use
1. Download `dashboard/FMCG_Dashboard.xlsx` and open it in Excel (Microsoft 365 or Excel 2019+).
2. Use the slicers and the timeline on the left to filter the dashboard.
3. To refresh the data, go to **Data > Refresh All**.

## 11. Limitations
- The data is synthetic, so some patterns (for example, evenly spread states) are not realistic.
- Rows with a blank `Order_Date` were removed, so time-based and total figures use only dated orders.
- Gross Profit only subtracts product cost. It does not include salaries, rent, transport or other expenses.

## 12. About Me
**Sunny Chaudhary** | Aspiring Data Analyst
Skills: Advanced Excel, SQL, Power BI
LinkedIn: https://www.linkedin.com/in/sunny-chaudhary-3668a7353/
GitHub: https://github.com/sunnychaudhary0101
Email: sunnychaudharysahib83@gmail.com

---
*Other project: HR Attrition Analysis (SQL Server + Power BI).*
