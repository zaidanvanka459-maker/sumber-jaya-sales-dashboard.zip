# Sumber Jaya Car Dealership – Sales Data Model & Interactive Dashboard

An end-to-end Excel business-intelligence project: cleaning raw sales data, building a relational data model in Power Pivot, and presenting the results in an interactive dashboard. Completed as a group project (2 members) for the **Data Modelling** course at BINUS University.

## Dataset

Public Kaggle dataset: [Raw Car Sales Data Set](https://www.kaggle.com/datasets/yukeshgk/raw-car-sales-data-set) (cars, customers, sales). All names and contact details in it are synthetic.

| Table | Rows | Content |
|---|---|---|
| Cars | 500 | brand, model, year, colour, engine type, transmission, price, stock, status |
| Customers | 2,000 | demographics, occupation, city, state |
| Sales | 10,000 | customer, car, date, quantity, sale price, payment method, salesperson |

The sales cover **Oct 2022 to Oct 2025**: 10,000 transactions and **19,979 cars sold**.

## What I did

- **Data cleaning & preparation:** standardized text with `PROPER` and `TRIM`, and combined customer name fields
- **Excel Tables & Named Ranges:** converted the master data to an Excel Table and created named ranges for use in formulas and pivots
- **Logical & lookup functions:** `XLOOKUP` to pull car prices, `SUMIFS` for conditional totals, and `IF` / `AND` to label each sale as High / Low Profit and Premium / Regular
- **What-If analysis:** a One-Variable Data Table and Goal Seek to test how price, quantity and cost affect profit
- **Power Pivot data model:** related Sales, Cars and Customers by ID, then defined *Total Profit* and *Total Car Sold* measures
- **Cube functions:** `CUBEVALUE` to pull KPIs straight from the data model
- **Charts & dashboard:** 4 chart types (bar, line, doughnut, combo) on one dashboard with slicers for **Brand** and **Payment Method**

## Findings

| Question | Result |
|---|---|
| Total profit in the model | 51,499,640,460 (matches the Cube Function KPI) |
| Best-selling brands (cars sold) | Tesla 3,134 and Mercedes 3,123 (about 15.8% each) |
| Highest-profit brand | Mercedes (about 15.9% of total profit) |
| Weakest brand | Hyundai, 2,280 cars (11.5%) |
| Payment methods | Almost even: Installment 34.0%, Cash 33.5%, Credit 32.5% of transactions |
| Peak month | July 2024, 627 cars sold |
| High vs Low profit transactions | 5,214 High vs 4,786 Low |

Shares are calculated from the workbook's `Master_data(2)` sheet. 2022 and 2025 are partial years, so compare full-year trends with care.

## Repository structure

```
data/sumber_jaya_version_1.xlsx   full workbook (data, data model, measures, charts, dashboard)
screenshots/                      dashboard, data model and charts
```

Open the workbook in desktop Excel (Windows) to use the Power Pivot data model, cube functions and slicers.

## Screenshots

![Dashboard](screenshots/01_dashboard.png)
![Data model](screenshots/02_data_model.png)

## Tools

Microsoft Excel, Power Pivot, Pivot Tables, Cube Functions, What-If Analysis (Data Tables, Goal Seek)

## Authors

Muhammad Zaidan Vanka and Muhammad Hendaru Jati – Information Systems and Management, BINUS University
