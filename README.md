# Food-Waste-Data-Warehouse
A data warehouse project built to analyse food waste patterns  across sales, inventory, and operations data.
README.md — copy everything below into GitHub

# 🗄️ Food Waste Data Warehouse

A data warehouse project designed to analyse food waste patterns across sales, inventory, and operations data — enabling insights for waste reduction and inventory optimisation.

---

## 📌 Project Overview

Food waste is a major operational and financial problem in the food industry. This project models and implements a data warehouse to centralise data from multiple sources and support analytical queries that help identify where and why waste occurs.

---

## 🏗️ Architecture

The warehouse follows a **Star Schema** design:

- **Fact Table**: `fact_waste` — records waste events with quantity, cost, and date
- **Dimension Tables**:
  - `dim_product` — product category, shelf life, supplier
  - `dim_location` — store, warehouse, or department
  - `dim_date` — day, week, month, season
  - `dim_reason` — waste reason (expired, overstock, damaged)

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| SQL (MySQL) | Data modelling, ETL queries, analytical queries |
| Excel | Raw data preparation and validation |
| Draw.io / dbdiagram.io | Schema diagram |

---

## 📊 Key Analytical Queries

- Top 5 products with highest waste by month
- Waste by reason category (expired vs overstock vs damaged)
- Department-level waste trend over time
- Inventory turnover vs waste correlation

---

## 📁 Project Structure

```
food-waste-dw/
├── schema/
│   └── star_schema.sql       # Table definitions
├── etl/
│   └── load_data.sql         # Data loading scripts
├── queries/
│   └── analytical_queries.sql # Business insight queries
├── data/
│   └── sample_data.csv       # Sample dataset
└── README.md
```

---

## 💡 Key Insights Enabled

- Identified peak waste periods by season and product category
- Highlighted top waste-contributing departments for targeted action
- Supported inventory reorder point optimisation to reduce overstock waste

---

## 👤 Author

**Animesh Vyavahare** — MSc Business Intelligence, HWR Berlin
📧 animeshvyavahare88@gmail.com
