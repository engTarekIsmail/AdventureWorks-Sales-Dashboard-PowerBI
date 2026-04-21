# 📊 AdventureWorks Sales Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Source](https://img.shields.io/badge/Data-AdventureWorks-0078D4?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Connectivity](https://img.shields.io/badge/Mode-Import-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📌 Overview

An interactive **Sales Analytics Dashboard** built with **Power BI Desktop**, powered by the **AdventureWorks** sample database. The dashboard provides a comprehensive view of sales performance across regions, salespeople, shipping methods, and time periods — enabling quick, data-driven business decisions.

---

## 🖼️ Dashboard Preview

![AdventureWorks Sales Dashboard]<img width="1165" height="649" alt="image" src="https://github.com/user-attachments/assets/7a403f50-a75b-4616-9b2b-181a911cdc5a" />


---

## 📁 Project Structure

```
AdventureWorks-PowerBI/
│
├── AdventureWorks_Dashboard.pbix   # Main Power BI report file
├── README.md                       # Project documentation
└── images/
    └── Dashboard.png               # Dashboard screenshot
```

---

## 📊 Key Metrics (KPIs)

| Metric | Value |
|---|---|
| 🛒 Total Orders | **121K** |
| 📦 Total Items | **275K** |
| 💰 Total Sales | **$404.5M** |
| 🚚 Total Freight | **$3.18M** |
| 🧾 Total Tax | **$10.19M** |

---

## 📈 Dashboard Visuals

| Visual | Description |
|---|---|
| **Total Sales by Country** | Bar chart showing revenue breakdown across regions (Southwest, Canada, Northwest, etc.) |
| **# Orders by OnlineOrderFlag** | Treemap comparing online vs. offline orders (~61K vs ~60K) |
| **Total Sales by FullName** | Horizontal bar chart ranking top salespeople by revenue |
| **Sales by Order Date, Ship Date & Due Date** | Multi-line trend chart tracking sales from 2011–2014 |
| **Total Sales by ShipMethod** | Bar chart comparing revenue across different shipping methods |
| **Territory Filter** | Slicer allowing dynamic filtering by sales territory |

---

## 🗃️ Data Source

- **Database:** [AdventureWorks2022](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms) — Microsoft SQL Server Sample Database
- **Data Layer:** Custom SQL **Views** built on top of AdventureWorks2022 schema
- **Connectivity Mode:** `Import`

> The data is sourced from custom SQL Views that form a clean **Star Schema** — one Fact table joined with multiple Dimension tables — optimized for Power BI reporting.

---

## 🗂️ Data Model — Star Schema

### ⚡ Fact Table

| View | Source Tables | Description |
|---|---|---|
| `vw_FactOrderDetails` | `Sales.SalesOrderDetail` + `Sales.SalesOrderHeader` | Order line-level data including quantities, prices, tax, freight, and dates |

**Key columns:** `OrderID`, `OrderDetailID`, `ProductID`, `CustomerID`, `SalesPersonID`, `TerritoryID`, `ShipMethodID`, `StatusID`, `OrderQty`, `UnitPrice`, `LineTotal`, `TaxAmt`, `Freight`, `TotalDue`, `OrderDate`, `DueDate`, `ShipDate`, `OnlineOrderFlag`

> 💡 Tax & Freight are **proportionally allocated** per order line based on `LineTotal / SubTotal` ratio.

---

### 📐 Dimension Tables

| View | Source Table(s) | Description |
|---|---|---|
| `vw_DimProducts` | `Production.Product` + `ProductSubcategory` + `ProductCategory` | Product hierarchy: Category → Subcategory → Product |
| `vw_DimSalesPersons` | `Sales.vSalesPerson` | Salesperson details including name, title, contact info, and territory |
| `vw_DimShipMethods` | `Purchasing.ShipMethod` | Shipping method lookup |
| `vw_DimTerritories` | `Sales.SalesTerritory` | Territory name, country code, and regional group |
| `vw_DimStatuses` | *(Static Values)* | Order status labels (In process, Approved, Shipped, Cancelled, etc.) |

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — Report design and data modeling
- **Microsoft SQL Server 2022** — Backend data source (AdventureWorks2022)
- **SQL Views** — Pre-built views used as the data layer for the report
- **DAX (Data Analysis Expressions)** — Calculated measures and KPIs
- **Power Query (M Language)** — Data transformation and loading

---

## 🚀 Getting Started

### Prerequisites

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (latest version recommended)
- Access to the [AdventureWorks database](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms) or the `.bak` restore file

### Steps to Run

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/adventureworks-powerbi-dashboard.git
   cd adventureworks-powerbi-dashboard
   ```

2. **Restore the AdventureWorks2022 Database**
   - Download `AdventureWorks2022.bak` from the Microsoft link above
   - Restore it to your local SQL Server instance via SSMS
   - Make sure the **Sales Views** are available under the restored database

3. **Open the Report**
   - Launch **Power BI Desktop**
   - Open `AdventureWorks_Dashboard.pbix`

4. **Update the Data Source Connection**
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the server name to match your local SQL Server instance
   - Click **Refresh** to load the data

---

## 💡 Insights Highlighted

- **Southwest** leads all territories with **$93M** in total sales
- **Linda C. Mitchell** is the top-performing salesperson with **$53M** in sales
- Sales peaked in **2013** at **$174M** and declined in 2014
- **Offline orders** (False flag) slightly outnumber online orders
- The **top 5 salespeople** collectively account for a significant portion of total revenue

---

## 🤝 Contributing

Contributions and feedback are welcome! Feel free to:
- 🐛 Open an issue for bugs or suggestions
- 🍴 Fork the repo and submit a pull request
- ⭐ Star the project if you found it useful

---

## 📄 License

This project is for educational and portfolio purposes. The AdventureWorks dataset is owned by **Microsoft** and is freely available for learning use.

---

## 👤 Author

**Your Name**  
[![GitHub](https://img.shields.io/badge/GitHub-your--username-181717?style=flat&logo=github)](https://github.com/your-username)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/your-profile)

---

> *Built with ❤️ using Power BI and AdventureWorks data*
