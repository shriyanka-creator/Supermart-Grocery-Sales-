# Supermart-Grocery-Sales-
Retail analytics project exploring sales, profit margins, discount impact, and regional/city performance on the Supermart Grocery Sales dataset using Excel and interactive visualizations.
## Dataset Overview
- **Source File:** `Supermart Grocery Sales - Retail Analytics Dataset.csv` (9,994 orders across 7 categories, 23 sub-categories, 5 regions, and 24 cities in Tamil Nadu)
- **Key Fields:** `Order ID`, `Customer Name`, `Category`, `Sub Category`, `City`, `Order Date`, `Region`, `Sales`, `Discount`, `Profit`, `State`

## Executive KPIs
- **Total Sales:** ₹1,49,56,982.00
- **Total Profit:** ₹37,47,121.20
- **Overall Profit Margin:** 25.05% (`Sum of Profit / Sum of Sales`)
- **Discount vs. Profit Relationship:** Virtually no linear relationship ($r \approx 0.000017$, $p = 0.9986$) across discount rates from `0.10` to `0.35`

## Key Findings
- **Top Categories & Sub-Categories:** **Eggs, Meat & Fish** (₹22,67,401.00) and **Snacks** (₹22,37,546.00) lead category sales, while **Health Drinks** (₹10,51,439.00 sales; ₹2,67,469.79 profit) and **Soft Drinks** (₹10,33,874.00 sales; ₹2,58,135.97 profit) lead sub-category performance.
- **High-Sales, Lower-Margin Sub-Categories:** **Spices** (23.82% margin on ₹6,72,876.00 sales), **Masalas** (24.23% margin on ₹6,97,480.00 sales), and **Cookies** (24.82% margin on ₹7,68,213.00 sales) combine strong sales volume with below-average profit margins.
- **Regional & City Performance:** Sales are concentrated in the **West** (₹47,98,743.00) and **East** (₹42,48,368.00) regions. Across Tamil Nadu cities, **Kanyakumari** posts the highest sales (₹7,06,764.00) at a 24.37% margin, while **Tenkasi** (24.27% on ₹6,43,652.00 sales) and **Salem** (24.49% on ₹6,57,093.00 sales) also pair above-average sales with below-average margins.

## Dashboard & Analysis Workflow
1. Format the raw CSV data as an Excel Table and build PivotTables by **Category**, **Sub-Category**, **Region**, and **City**.
2. Dashboard file uploaded <img width="4104" height="1786" alt="image" src="https://github.com/user-attachments/assets/13fa4dbc-5d74-4913-b206-e668bf988f8c" />

3. Add a **Profit Margin** calculated field (`= Profit / Sales`) formatted as a percentage.
4. Combine PivotCharts, KPI cards, and **Region** / **Category** slicers with report connections for interactive filtering.
