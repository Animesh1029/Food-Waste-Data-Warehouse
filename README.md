# Food-Waste-Data-Warehouse
A data warehouse project built to analyse food waste patterns  across sales, inventory, and operations data.



# 🗄️ Food Waste Data Warehouse

A data warehouse project designed to analyse food waste patterns across sales, inventory, and operations data — enabling insights for waste reduction and inventory optimisation.

---

## 📌 Project Overview

Food waste is a major operational and financial problem in the food industry. This project models and implements a data warehouse to centralise data from multiple sources and support analytical queries that help identify where and why waste occurs.

Raw data was cleaned and transformed before loading — handling missing values, duplicates, and inconsistent formats across source files. An interactive Power BI dashboard was then built on top of the warehouse to visualise key metrics and support faster decision-making.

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

## 🧹 Data Cleaning

Before loading into the warehouse, raw data was cleaned and prepared:

- Removed duplicate records across source files
- Handled missing values in product and location fields
- Standardised date formats and category labels
- Validated referential integrity between fact and dimension tables

---

## 📊 Power BI Dashboard

An interactive Power BI dashboard was built on top of the warehouse providing:

- Waste by product category and reason (expired / overstock / damaged)
- Monthly and seasonal waste trend analysis
- Department-level waste comparison
- Inventory turnover vs waste correlation view

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| SQL (MySQL) | Data modelling, ETL queries, analytical queries |
| Excel | Raw data preparation and validation |
| Power BI | Interactive dashboard and data visualisation |

---

## 📁 Project Structure

```
food-waste-dw/
├── schema/
│   └── star_schema.sql        # Table definitions
├── etl/
│   └── load_data.sql          # Data loading scripts
├── queries/
│   └── analytical_queries.sql # Business insight queries
├── data/
│   └── sample_data.csv        # Sample dataset
├── dashboard/
│   └── food_waste.pbix        # Power BI dashboard file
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
