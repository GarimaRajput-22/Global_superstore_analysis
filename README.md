# 🛒 Global Superstore Sales Dashboard

An interactive **Power BI** dashboard that analyzes sales, profit, and customer segment performance for a global retail store
![Dashboard](Superstore_dashboard.png)
## 📖 Project Overview

This project analyzes the **Global Superstore** dataset (orders from 2011 to 2014) to understand how sales and profit vary across product categories, customer segments, regions, countries, and days of the week.

The dashboard gives decision-makers a single view of overall performance, with filters to drill into specific regions, categories, and years.

---

## ❓ Business Questions

- What are the total sales, and how are they split across Furniture, Office Supplies, and Technology?
- Which customer segments (Consumer, Corporate, Home Office) drive the most orders?
- Which regions generate the highest and lowest sales?
- Which days of the week perform best for sales and profit?
- Which countries order the highest quantities?
- How has performance changed across 2011-2014?

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Data import, transformation (Power Query), modeling, DAX measures, and dashboard design |
| **GitHub** | Version control and documentation |

---

## 📂 Dataset

- **Source:** *(add source, e.g., Kaggle – Global Superstore dataset)*
- **Records:** *(add number of rows)*
- **Time period:** 2011 to 2014
- **Key fields:** Order Date, Segment, Category, Region, Country, Sales, Quantity, Profit, *(add others)*

---

## 🔄 Project Workflow

1. **Import data:** Loaded the dataset into Power BI Desktop.
2. **Clean and transform (Power Query):** Checked data types, handled any missing or inconsistent values, and prepared date fields (e.g., Year and Day Name).
3. **Create measures:** Built measures for Total Sales, Sales by Category, Profit, and Quantity.
4. **Build visuals:** Designed KPI cards, a pie chart, funnel chart, combo chart, map, and column chart.
5. **Add interactivity:** Added slicers for Region, Category, and Year so users can filter the whole dashboard.
6. **Style the report:** Applied a warm gradient theme with a card-style layout.

---

## 📊 Dashboard Features

**KPI Cards**
- 💰 Total Sales
- 🪑 Furniture Sales
- 🖇️ Office Supplies Sales
- 💻 Technology Sales

**Visuals**
- 🥧 Sum of Sales by Segment (pie chart)
- 🔻 Count of Profit by Segment (funnel chart)
- 📈 Sum of Profit and Total Sales by Day Name (combo chart: columns + line)
- 🗺️ Sum of Quantity by Country (map)
- 📊 Total Sales by Region (column chart)

**Interactive Filters (Slicers)**
- Region
- Category
- Year (2011 to 2014)

---

## 💡 Key Insights

- **Total sales reach about 13M**, split roughly as **Technology 5M**, **Furniture 4M**, and **Office Supplies 4M**. Technology is the top-selling category.
- **Consumer is the largest segment** (about 51.7%), followed by **Corporate** (about 30%) and **Home Office** (about 18%).
- **Central region leads in sales (about 2.8M)**, well ahead of South, North, and Oceania.
- **Canada and the Caribbean have the lowest sales**, which suggests untapped potential or limited market presence.
- **Weekdays outperform weekends:** sales trend downward through the week, and **Sunday is the weakest day** for both profit and sales.

---

## ✅ Recommendations

1. **Invest in Technology:** It is the top category, so prioritize inventory, promotions, and bundles.
2. **Protect and grow the Consumer segment**, while building targeted offers for Corporate and Home Office customers.
3. **Replicate Central region success** in lower-performing regions through localized marketing and logistics.
4. **Evaluate low-sales markets** (Canada, Caribbean) to decide whether to expand, optimize, or scale back.
5. **Boost weekend sales** with weekend-only discounts or campaigns.

---

## 📁 Repository Structure

```
├── data/
│   └── Global_Superstore.xlsx
├── powerbi/
│   └── Global_Superstore_Dashboard.pbix
├── images/
│   └── superstore_dashboard.png
└── README.md


⭐ If you found this project useful, consider giving it a star!
