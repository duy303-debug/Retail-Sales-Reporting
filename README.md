# Sales Performance Dashboard (Excel)

## Project Overview

An interactive Excel dashboard that summarizes one year of retail sales (2024). It tracks revenue, profit, quantity, orders, and profit margin, and lets users filter the results by month, city, store, and product category.

## Business Objectives

- Monitor overall sales performance with key KPIs.
- Track monthly revenue, profit, and order trends.
- Identify top-performing products.
- Compare revenue across categories, sales channels, stores, and cities.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data storage, analysis, and dashboard |
| Excel Table | Structured source data (`Data`) |
| PivotTables & PivotCharts | Aggregation and visualization |
| Slicers | Interactive filtering |
| GETPIVOTDATA | Linking KPI cards to PivotTables |

## Dataset

Source: *[ghi nguồn dataset hoặc link tại đây]*

The `Sales` sheet contains **3,000 orders** (2024-01-01 to 2024-12-30) in an Excel Table named `Data`.

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| order_date | Order date |
| product | Product name (16 products) |
| category | Accessories, Electronics, Furniture, Stationery |
| quantity | Units sold |
| price | Unit price |
| total_sales | Order revenue after discount |
| city | Abuja, Ibadan, Kano, Lagos, Port Harcourt |
| store | Store A, B, C, D |
| sales_channel | Online or Offline |
| payment_method | Card, Cash, Mobile Money, Transfer |
| discount | Discount rate on the order |
| profit | Order profit |
| profit_margin | `profit / total_sales` |
| year, month, month_name, weekday | Date attributes used for grouping |

Data checks: no missing values, 3,000 unique order IDs, and `total_sales = quantity × price × (1 − discount)` holds for every row.

## Project Workflow

1. **Prepare data** – Stored the data as an Excel Table and added date attributes (`year`, `month`, `month_name`, `weekday`) and `profit_margin`.
2. **Aggregate with PivotTables** – Built one PivotTable per view: monthly trend, product, category, store and city, sales channel, and KPI totals.
3. **Build KPI cards** – Linked the KPI cards to `GETPIVOTDATA` cells so they update with the slicers.
4. **Build charts** – Created PivotCharts for each view and arranged them on the Dashboard sheet.
5. **Add interactivity** – Connected four slicers (Month, City, Store, Category) to all PivotTables.

## Dashboard Preview

The dashboard has five KPI cards (Total Sale, Profit, Quantity, Orders, Profit Margin) and these charts:

- Monthly Revenue & Profit Trends
- Monthly Orders Trend
- Top 5 Products by Revenue
- Revenue by Category
- Revenue by Sales Channel
- Revenue by Store
- Revenue by City

<img width="1547" height="947" alt="image" src="https://github.com/user-attachments/assets/15f7a690-ce7d-4d7a-ba96-19fbc9d29bf2" />

![Sales Performance Dashboard](images/dashboard.png)

## Key Findings

### 1. Overall Performance
- Total revenue of **$1,178,750** and profit of **$267,273**, a profit margin of **22.67%**.
- **3,000 orders** and **8,903 units** sold, with an average order value of about **$393**.

### 2. Monthly Trends
- **August is the peak month**: $120,961 in revenue (+24.8% vs July), 292 orders, and the highest profit ($27,031).
- **April is the weakest month** at $86,508.
- Revenue falls 14.9% from October to November ($105,741 to $90,019), an unexpected drop in the run-up to year end.
- Q3 is the strongest quarter ($327K, about 28% of annual revenue), and H2 revenue is about 10% higher than H1.
- Profit margin is stable across months, between 21.6% (February) and 23.3% (May).

### 3. Products and Categories
- The top 5 products are **Phone Case** ($102,998), **Backpack** ($100,581), **Laptop Sleeve** ($96,296), **Bookshelf** ($84,019), and **Drawer Cabinet** ($83,688), together about **40%** of revenue.
- Revenue is spread almost evenly across categories: Furniture 25.9%, Accessories 25.4%, Electronics 24.5%, Stationery 24.2%.

### 4. Channels, Stores, and Cities
- **Online** accounts for 51.4% of revenue and **Offline** for 48.6%.
- The four stores are very close (24.7% to 25.2% of revenue each); Store D leads slightly.
- **Port Harcourt** leads cities with $250,335 (21.2%), about 13% above **Abuja** ($220,806, 18.7%), the lowest.

## Business Recommendations

- **Plan for the Q3 peak.** Prepare inventory and staffing before August, when demand is highest.
- **Investigate the November drop.** Review promotions and campaign timing for the October to November decline.
- **Protect top sellers.** Keep the top 5 products in stock and consider bundling them with slower items.
- **Look at lower-performing cities.** Check local drivers behind the gap between Abuja/Lagos and Port Harcourt/Kano.
- **Keep both channels.** Online and offline revenue and margins are nearly equal, so there is no clear case to favor one.


## Repository Structure

```text
Retail-Sales-Dashboard/
│
├── retail_sales.xlsx
│
├── images/
│   └── dashboard.png
│
└── README.md
```

## How to Use

1. Open `retail_sales.xlsx` in desktop Excel (slicers and PivotCharts work best there).
2. Go to the **Dashboard** sheet and use the slicers (Month, City, Store, Category) to filter every chart and KPI card.
3. If you edit the `Sales` data, use **Data → Refresh All** to update the PivotTables.
