🛍️ Myntra Sales & Product Analysis Dashboard

A complete Power BI reporting solution covering Data Modeling, DAX Measures & Calculated Columns, Time Intelligence, and a 3-page interactive dashboard featuring a custom purple-themed Home Page, Sales Overview, and Product Analysis (as of 31-May-2025).

📁 Project Overview

This project presents an end-to-end Power BI analytics dashboard for Myntra's sales, order status, brand performance, SKU revenue, and inventory operations. Users start on a dedicated Home Page with key report highlights and navigate seamlessly to Sales Overview and Product Analysis.

Project Files

File Name

Description

PR-2.pbix

Main Power BI report file with Home Page, Sales Overview, and Product Analysis pages

README.md

Project documentation (this file)

"C:\Users\user\Downloads\PR-2.pbix"

Custom purple-themed Home Page background screenshot


![Uploading WhatsApp Image 2026-12-11 at 4.36.16 AM.jpeg…]()


Page 2 — Sales Overview dashboard screenshot


<img width="421" height="239" alt="Screenshot 2026-12-11 153916" src="https://github.com/user-attachments/assets/fedd9c57-5e97-4954-90fe-b3e7b895b3dc" />


Page 3 — Product Analysis dashboard screenshot


<img width="424" height="239" alt="Screenshot 2026-12-11 154346" src="https://github.com/user-attachments/assets/235938fa-ff55-476c-8673-e3a9b269cec0" />


Interactive walkthrough GIF of page navigation and filtering

📊 Data Sources & Tables

Table

Type

Key Columns

Sales_Fact

Fact

OrderID, ProductID, Brand_Name, Category, City_Tier, Net_Revenue, Total_Quantity, Order_Count

Product_Dim

Dimension

ProductID, SKU, Product_Name, Category, Brand_Name, Size_Inventory

Order_Status_Fact

Fact

OrderID, ProductID, Order_Status, Order_Volume, Gender

Date_Dim

Dimension

Date, Day, Month, Quarter, Year

City_Tier_Dim

Dimension

City_Tier, Tier_Name

🛠️ Task Breakdown

🔹 Task 1 — Data Modeling

Built a structured relational data model connecting fact and dimension tables for smooth filtering across all three report pages:

Relationships created:

From Table

To Table

Join Key

Cardinality

Sales_Fact

Product_Dim

ProductID

Many $\rightarrow$ 1

Sales_Fact

Date_Dim

Date

Many $\rightarrow$ 1

Sales_Fact

City_Tier_Dim

City_Tier

Many $\rightarrow$ 1

Order_Status_Fact

Product_Dim

ProductID

Many $\rightarrow$ 1

Additional steps:

Configured slicers for City Tier, Category, and Brand_Name on the Sales Overview page.

Standardized City Tier (Tier 1, Tier 2, Tier 3), SKU, and Order_Status fields for accurate reporting.

Hidden redundant keys in Report View where appropriate to keep visuals clean.

🔹 Task 2 — DAX Measures & Calculated Columns

Measures

Total Revenue (1.19bn) — Total net revenue generated across categories and brands:

Total Revenue = SUM(Sales_Fact[Net_Revenue])


Total Orders (45K) — Total order count across city tiers and customer segments:

Total Orders = SUM(Sales_Fact[Order_Count])


Total Products (3K) — Total active product count across the catalog:

Total Products = SUM(Product_Dim[Product_Count])


Order Volume (180K) — Total volume tracked across product distribution and order status:

Order Volume = SUM(Order_Status_Fact[Order_Volume])


Top Category Revenue — Dynamically identify top-performing product category:

Top Category Revenue =
CALCULATE(
    [Total Revenue],
    TOPN(1, ALL(Product_Dim[Category]), [Total Revenue], DESC)
)


Calculated Columns

City Tier Label — Clean display label for city tiers in charts and slicers:

City Tier Label = "Tier " & Sales_Fact[City_Tier]


Revenue Tier — Classify products or categories into performance buckets:

Revenue Tier =
SWITCH(
    TRUE(),
    Sales_Fact[Net_Revenue] >= 30000000, "High Revenue",
    Sales_Fact[Net_Revenue] >= 15000000, "Medium Revenue",
    "Low Revenue"
)


🔹 Task 3 — Time Intelligence

Prior Year Revenue:

Revenue PY =
CALCULATE(
    [Total Revenue],
    DATEADD('Date_Dim'[Date], -1, YEAR)
)


Year-over-Year % Growth:

Revenue YoY % =
DIVIDE(
    [Total Revenue] - [Revenue PY],
    [Revenue PY]
)


Year-to-Date Revenue:

Revenue YTD =
TOTALYTD(
    [Total Revenue],
    'Date_Dim'[Date]
)


🔹 Task 4 — Dashboard Layout

Page 1 of 3 — Home Page

Custom purple-themed landing page introducing the report and key highlights:

Key Report Highlights: Total Revenue (1.19bn), Total Orders (45K), Total Products (3K), Orders Volume (180K).

Navigation: EXPLORE DASHBOARD button configured to navigate directly into the report pages.

Page 2 of 3 — Sales Overview (Date as of: 31-May-2025)

Executive sales view tracking category performance, city tiers, and gender orders:

KPI Cards: Total Orders (45K), Total Revenue (1.19bn).

Visuals:

Horizontal Bar Chart — Revenue by Category (Kids Wear, School Shoes, Face Wash, Lipstick, Jeans, Perfume, Sneakers, T-Shirts, Heels, Tops, Dresses, Shirts, Handbags)

Bar Chart — Orders by City Tier (Tier 2 with 23K, Tier 1 with 17K, Tier 3 with 6K)

Donut Chart — Orders by Gender (45K across Men, Kids, Beauty, Women)

Slicers (Left Panel):

City Tier (Tier 1, Tier 2, Tier 3)

Category (Dresses, Face Wash, Handbags, Heels, Jeans, etc.)

Brand_Name (Adidas, Campus, H&M, HRX, Levis, etc.)

Page 3 of 3 — Product Analysis (Date as of: 31-May-2025)

Detailed SKU, brand, inventory, and order fulfillment view:

KPI & Distribution: Total Product (3K) and Product Distribution (180K).

Visuals:

Donut Chart — Product Distribution (180K across categories)

Clustered Bar Chart — Size-Wise Inventory (Men, Kids, Women, Beauty across sizes)

Horizontal Bar Chart — Brand Performance (Revenue) (Nike, Puma, HRX, US Polo, H&M, Zara, etc.)

Column Chart — Sum of Net_Revenue by City_Tier (Tier 2, Tier 1, Tier 3)

Table — TOP 10 PRODUCTS BY REVENUE (Brand_Name, Category, Product_Name, Sum of Revenue, Sum of Total Quantity, SKU)

Donut Chart — Order Status Distribution (180K across Cancelled, Returned, Shipped, Delivered)

💡 Key Insights from the Dashboard

Kids Wear leads category revenue (40M), followed by School Shoes and Face Wash.

Tier 2 drives the highest order volume (23K orders) and net revenue compared to Tier 1 (17K orders) and Tier 3 (6K orders).

Nike leads brand performance in revenue, alongside top-performing SKUs across T-Shirts, Jeans, Sneakers, School Shoes, Heels, Face Wash, and Tops.

Order Status Distribution tracks fulfillment across 180K total volume (Delivered, Shipped, Returned, Cancelled).

⚠️ Challenges & Solutions

Challenge

Solution

Making the Home Page EXPLORE DASHBOARD button interactive

Placed a transparent Blank Button over the button area with Page Navigation action enabled

Keeping dense category & brand charts readable

Applied clean axis scaling, clear titles, and 16:9 widescreen layout proportions

Handling blank/unassigned values in raw dimensions

Added filter clarity and clean slicer selection across City Tier, Category, and Brand_Name

🧰 Tools & Features Used

Tool / Feature

Usage

Power BI Desktop

Report design, multi-page navigation, interactive slicers, DAX authoring

Power Query

Data cleansing, column formatting, category & SKU preparation

DAX

Measures, calculated columns, time intelligence

Custom Canvas Background

Purple-themed Home Page background (16:9)

🚀 How to Use

Open the .pbix file in Power BI Desktop.

Start on Home Page and click EXPLORE DASHBOARD (using Ctrl + Click in Desktop) or select Sales Overview / Product Analysis tabs.

Filter by City Tier, Category, and Brand_Name on Sales Overview to inspect dynamic changes.

Review top SKUs, size-wise inventory, brand revenue, and order status on Product Analysis.

🔮 Future Enhancements

Add Row-Level Security (RLS) by City Tier or Category.

Publish to Power BI Service and configure scheduled refresh.

Add Drillthrough views for individual SKUs (SKU / Product_Name) and brands.
