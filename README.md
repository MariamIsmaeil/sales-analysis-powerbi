# 📊 Sales Performance Dashboard | Power BI

An interactive Power BI dashboard analyzing the sales performance of a sports equipment store across Egyptian cities and product categories from 2016 to 2018.

![Dashboard Preview](images/dashboard_preview.png)

## 🎯 Business Objective

Help management understand revenue drivers, discount impact, and seasonal and geographic performance to support better sales decisions.

## 📌 Key Metrics

| Metric | Value |
|--------|-------|
| Gross Sales | $217.6M |
| Discount Value | $27.2M |
| Net Sales | $190.4M |
| Quantity Sold | 6M units |

## 🔍 Key Insights

- **Bikes** generate ~78% of net sales ($148.1M), far ahead of Clothing ($22.6M), Accessories ($12.1M), and Components ($7.5M).
- Discounts represent ~12.5% of gross sales.
- **February** is the weakest month ($14.84M), while the other months are stable at around $15.5M–$16.2M.
- (Add 2–3 insights from your own analysis: best-performing city, yearly trend, ...)

## 🛠️ Tools & Skills

- **Power BI Desktop**: interactive dashboard, slicers, map and ribbon charts
- **DAX**: calculated measures (Gross Sales, Discount Value, Net Sales)
- **Power Query**: data cleaning and transformation
- **Microsoft Access**: source database
- **Data Modeling**: table relationships

## 📂 Project Structure

```
sales-analysis-powerbi/
├── dashboard/
│   └── SalesDashboard.pbix
├── data/
│   ├── SalesDB.accdb
│   └── (CSV files)
├── images/
│   ├── dashboard_preview.png
│   └── data_model.png
├── README.md
└── LICENSE
```

## 🧩 Data Model

![Data Model](images/data_model.png)

## ⚙️ How to Use

1. Download `dashboard/SalesDashboard.pbix`
2. Open it with **Power BI Desktop** (free from Microsoft Store)
3. If prompted, update the data source path to point to `data/SalesDB.accdb` (or the CSV files)

> **Note:** The data used in this project is sample data for practice purposes.

## 👩‍💻 Author

**Mariam Osama Ismaeil**
[LinkedIn](www.linkedin.com/in/mariam-ismaeil-071417266) | [Email](ismaeilmariam@gmail.com)
