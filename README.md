# 🛒 Ecom Express Sales Performance Analysis
## Microsoft Excel| Power BI | DAX | Data Modelling

---

## 📌 Project Overview
An interactive Power BI dashboard analysing 
sales performance, revenue drivers and 
cancellation impact for Ecom Express — 
one of India's leading e-commerce logistics 
and delivery companies.

The analysis focuses on identifying which 
products, categories and cities drive revenue, 
how cancellations impact overall performance, 
and where operational improvements can be made.



## 📂 Dataset Overview
- **Domain:** E-commerce Sales Performance
- **Company:** Ecom Express
- **Pages:** 2 interactive dashboard pages

### Key Metrics Tracked:
| KPI | Value |
|-----|-------|
| Total Revenue | ₹389.99M |
| Average Order Value (AOV) | ₹142.38K |
| Revenue Lost to Cancellations | ₹167.87M |

---

## Tools Used
- **Microsoft Excel** — Data cleaning and 
  initial data preparation
- **Power BI Desktop** — Dashboard development
  and visualisation
- **DAX** — Custom KPI measure creation
- **Data Modelling** — Table relationships 
  and schema design
- **Power Query** — Data transformation 
  inside Power BI
---

## Data Cleaning (Microsoft Excel)
- Removed duplicate order records
- Handled blank and null value rows 
  across key columns
- Standardised product category naming 
  conventions for consistency
- Corrected date formats to ensure 
  compatibility with Power BI 
  time intelligence
- Cleaned and validated city names 
  for accurate geographic grouping
- Removed invalid and test entries 
  from order records
- Standardised column headers before 
  importing into Power BI
---

## 📈 Dashboard Features

### Page 1 — Sales Overview:
- KPI cards: Total Revenue, AOV, 
  Revenue Lost to Cancellations
- Revenue by Product Name (bar chart)
- Revenue by Category (bar chart)
- Revenue by City (bar chart)
- Revenue by Year and Quarter (line chart)
- Dynamic date and time slicer

### Page 2 — Product Level Drill Down:
- Product-level slicer for filtered analysis
- KPIs update dynamically based on 
  selected product
- Category and city performance 
  filtered by selection
- Time-based revenue trend per product

---

##  Key Business Insights

### 1. Revenue Concentration Risk
Laptops and Mobiles are dominant revenue 
contributors — indicating over-dependence 
on two product lines for majority of income. 
Portfolio diversification across categories 
is recommended.

### 2. Cancellation Revenue Leakage
₹167.87M lost to cancellations represents 
significant revenue leakage. With total 
revenue at ₹389.99M, cancellations are 
eroding nearly 43% of potential revenue — 
an urgent operational priority.

### 3. City-Level Performance Gap
Clear divide between top-performing and 
underperforming cities visible in revenue 
distribution. Targeted regional sales 
strategies and localised campaigns could 
address underperforming markets.

### 4. Category Performance Disparity
Visible revenue gap across product categories 
highlights uneven portfolio performance — 
suggesting opportunity for category-specific 
promotions or inventory rebalancing.

### 5. Quarterly Revenue Trends
Revenue fluctuations across quarters reveal 
seasonal demand patterns — useful for 
inventory planning, staffing decisions and 
campaign timing.

### 6. AOV Insight
Average Order Value of ₹142.38K suggests 
high-ticket purchases dominate — Laptops 
and electronics likely driving this figure. 
Lower AOV categories may benefit from 
bundling strategies.

---

## ✅ Business Recommendations

- 🎯 Diversify revenue beyond Laptops 
  and Mobiles to reduce concentration risk
- 📦 Investigate root causes of cancellations 
  — logistics delays, payment issues or 
  product quality — to recover ₹167.87M 
  revenue leakage
- 🏙️ Deploy targeted campaigns in 
  consistently underperforming cities
- 📅 Align inventory and staffing with 
  quarterly demand patterns
- 💰 Introduce bundling strategies for 
  lower AOV product categories
- 📊 Monitor product-level cancellation 
  rates separately to identify 
  highest-risk SKUs

---

## 🖼️ Dashboard Screenshots

### Page 1 — Sales Overview
![Page 1]<img width="744" height="318" alt="Dashboard_SS" src="https://github.com/user-attachments/assets/14f77ee0-37fe-4378-8f60-8553c1f44d16" />


### Page 2 — Product Drill Down
![Page 2]<img width="739" height="322" alt="revenue_by_laptop" src="https://github.com/user-attachments/assets/3cdc2c6d-1f61-4cd9-ab9f-6f4a4038e2e8" />

---
## 🗂️ Project Structure
ecom-express-sales-analysis/
│
├── data/
│   └── ecom_express_cleaned.xlsx
├── dashboard/
│   └── EcomExpress_Sales_Analysis.pbix
├── screenshots/
│   ├── page1.png
│   └── page2.png
└── README.md
