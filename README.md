# 🛍️ Meesho Business Analysis Dashboard (Power BI)

An interactive 6-page Business Intelligence dashboard analyzing Meesho e-commerce sales, profitability, product performance, customer demographics, delivery operations, and seller performance.

## 📊 Dashboard Pages
1. **Executive Overview** – Overall KPIs, Monthly Sales Trend, Payment Modes, and Dynamic Filters.
2. **Sales & Profit Analysis** – Sales vs. Profit trends, Category Profit Margins, and India State-wise Filled Map.
3. **Product Performance** – Top Products, Product Ratings Distribution, and Category Breakdown.
4. **Customer & Geographic Analysis** – Customer Segments, Age Groups, Gender Split, and Top Cities.
5. **Order & Delivery Analysis** – Delivery Speed, Cancellation Rates, and Order Status.
6. **Seller Performance** – Seller Ratings and Revenue Contribution.

## ⚡ Key Power BI Features Implemented
- **DAX Measures:** Total Sales, Total Profit, Profit Margin %, Average Order Value, Total Products, Avg Rating.
- **Data Modeling:** Star Schema (`Fact_Orders` connected to `Dim_Customers`, `Dim_Products`, `Dim_Geography`, `Dim_Date`, `Dim_Sellers`).
- **Row-Level Security (RLS):** Role-based regional filtering (`North_Manager`).
- **Drill-Down Hierarchy:** Category → Sub-Category → Product Name.
- **Bookmarks & Navigation:** 1-click "Clear Filters" reset button and custom page navigation sidebar.

## 📸 Dashboard Preview
![Executive Overview](screenshots/page1_overview.png)
![Sales & Profit Analysis](screenshots/page2_sales.png)
