# E-Commerce Sales Analytics Dashboard (Power BI)

An end-to-end Power BI project analysing ~100,000 e-commerce orders across India (Jan 2023 – Aug 2026). It covers sales, profitability, customer behaviour, product performance, delivery operations, returns, and regional performance against monthly targets.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Questions](#business-questions)
3. [Dataset](#dataset)
4. [Data Model](#data-model)
5. [Data Dictionary](#data-dictionary)
6. [Key Measures (DAX)](#key-measures-dax)
7. [Dashboard Pages](#dashboard-pages)
8. [Data Quality Notes](#data-quality-notes)
9. [How to Open the Project](#how-to-open-the-project)
10. [Repository Structure](#repository-structure)
11. [Tools & Skills Used](#tools--skills-used)
12. [Author](#author)

---

## Project Overview

| Item | Detail |
|---|---|
| Domain | E-commerce / Retail |
| Period covered | 1 Jan 2023 – 31 Aug 2026 (1,339 days) |
| Orders | 100,000 |
| Customers | 12,000 (15 states, 39 cities, 5 regions) |
| Products | 500 across 7 categories, 38 brands |
| Channels | Mobile App, Website, Marketplace |
| Tool | Microsoft Power BI Desktop |

The goal is to give business stakeholders a single place to track revenue and profit, understand who buys what and through which channel, monitor fulfilment and returns, and measure regions against their sales targets.

---

## Business Questions

- How are Net Sales, Profit and Profit Margin trending month over month and year over year?
- Which regions and states hit (or miss) their monthly sales targets?
- Which categories, sub-categories and brands drive the most revenue and profit?
- How do customer segments, age groups and gender differ in spending?
- Which sales channels and payment methods are most used and most profitable?
- How effective is delivery: shipping days by courier, delivery status?
- What share of orders are cancelled or returned, and why?
- How much does discounting affect margin?

---

## Dataset

Five CSV files form the source data.

| File | Rows | Columns | Description |
|---|---:|---:|---|
| `Orders.csv` | 100,000 | 24 | Fact table: one row per order (sales, cost, tax, payment, shipping, status) |
| `Customers.csv` | 12,000 | 9 | Customer demographics, location and segment |
| `Products.csv` | 500 | 7 | Product catalogue with category, brand and price segment |
| `Date.csv` | 1,339 | 9 | Calendar table for time intelligence |
| `Targets.csv` | 220 | 3 | Monthly sales target per region |

---

## Data Model

Star schema with `Orders` as the central fact table.

```
                 Date ─────────┐
              (Date)           │ 1
                               ▼ *
Customers ──1──▶*──────────  Orders  ──*──▶1────────── Products
(CustomerID)               (OrderID)                  (ProductID)

Targets  (MonthStart + Region)  ──▶ related via Region and month
                                     (Region from Customers, MonthStart from Date)
```

**Relationships**

| From (one side) | To (many side) | Key | Cardinality |
|---|---|---|---|
| `Customers[CustomerID]` | `Orders[CustomerID]` | CustomerID | 1 : * |
| `Products[ProductID]` | `Orders[ProductID]` | ProductID | 1 : * |
| `Date[Date]` | `Orders[OrderDate]` | Date | 1 : * |
| `Targets` | `Date` / region | MonthStart + Region | Linked through a month key and a Region dimension, or compared via DAX |

> All `CustomerID` and `ProductID` values in `Orders` match a record in the dimension tables (100% referential integrity). `Targets` is at month × region grain, so it cannot join directly to `Orders`; use a month key plus a shared Region dimension, or compare using measures.

---

## Data Dictionary

### Orders (fact)

| Column | Type | Description |
|---|---|---|
| OrderID | Text | Unique order identifier (e.g. `O0000001`) |
| OrderDate | Date | Date the order was placed |
| CustomerID | Text | FK to Customers |
| ProductID | Text | FK to Products |
| Quantity | Integer | Units ordered (1–6) |
| UnitPrice | Decimal | Price per unit (matches Products) |
| DiscountPct | Decimal | Discount percentage applied |
| GrossSales | Decimal | Quantity × UnitPrice |
| DiscountAmount | Decimal | Discount value in currency |
| NetSales | Decimal | GrossSales − DiscountAmount |
| COGS | Decimal | Cost of goods sold |
| Profit | Decimal | NetSales − COGS |
| GSTPct | Integer | GST rate: 5, 12 or 18 |
| GSTAmount | Decimal | Tax charged on NetSales |
| OrderValue | Decimal | NetSales + GSTAmount (amount paid by customer) |
| PaymentMethod | Text | UPI, Credit Card, Debit Card, Cash on Delivery, Net Banking, Wallet |
| Channel | Text | Mobile App, Website, Marketplace |
| OrderStatus | Text | Delivered, Returned, Cancelled, Pending |
| ShipDate | Date | Date shipped |
| DeliveryDate | Date | Date delivered / expected |
| ShippingDays | Integer | Days from order to delivery |
| DeliveryStatus | Text | On Time, In Transit, Not Delivered |
| Courier | Text | DTDC, Blue Dart, Ecom Express, Delhivery, Ekart, XpressBees |
| ReturnReason | Text | Changed Mind, Quality Issue, Wrong Product, Late Delivery, Damaged (blank when not returned) |

### Customers (dimension)

| Column | Description |
|---|---|
| CustomerID | Unique customer key |
| CustomerName | Customer name |
| Gender | Male, Female, Other |
| Age | Customer age |
| State / City | Location (15 states, 39 cities) |
| Segment | Consumer, Small Business, Corporate, Student |
| SignupDate | Account creation date |
| Region | North, South, East, West, Central |

### Products (dimension)

| Column | Description |
|---|---|
| ProductID | Unique product key |
| ProductName | Product name |
| Category | Beauty, Home & Kitchen, Sports, Fashion, Grocery, Electronics, Books |
| SubCategory | 38 sub-categories |
| Brand | 38 brands |
| UnitPrice | List price |
| PriceSegment | Budget, Mid-Range, Premium |

### Date (dimension)

`Date`, `Year`, `Quarter`, `MonthNumber`, `Month`, `YearMonth`, `WeekNumber`, `DayName`, `IsWeekend`

### Targets

| Column | Description |
|---|---|
| MonthStart | First day of the month (Jan 2023 – Aug 2026) |
| Region | North, South, East, West, Central |
| SalesTarget | Monthly sales target for the region |

---

## Key Measures (DAX)

> Starter measures. Adjust the status filters to match how your business defines "valid" sales.

```DAX
-- Core
Total Orders      = DISTINCTCOUNT ( Orders[OrderID] )
Total Quantity    = SUM ( Orders[Quantity] )
Gross Sales       = SUM ( Orders[GrossSales] )
Total Discount    = SUM ( Orders[DiscountAmount] )
Net Sales         = SUM ( Orders[NetSales] )
Total COGS        = SUM ( Orders[COGS] )
Total Profit      = SUM ( Orders[Profit] )
Profit Margin %   = DIVIDE ( [Total Profit], [Net Sales] )
Avg Order Value   = DIVIDE ( [Net Sales], [Total Orders] )
Discount %        = DIVIDE ( [Total Discount], [Gross Sales] )
Active Customers  = DISTINCTCOUNT ( Orders[CustomerID] )

-- Order status
Returned Orders   = CALCULATE ( [Total Orders], Orders[OrderStatus] = "Returned" )
Cancelled Orders  = CALCULATE ( [Total Orders], Orders[OrderStatus] = "Cancelled" )
Return Rate %     = DIVIDE ( [Returned Orders], [Total Orders] )
Cancellation %    = DIVIDE ( [Cancelled Orders], [Total Orders] )

-- Delivery
Avg Shipping Days = AVERAGE ( Orders[ShippingDays] )

-- Time intelligence (requires Date marked as date table)
Net Sales LY      = CALCULATE ( [Net Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
Net Sales YoY %   = DIVIDE ( [Net Sales] - [Net Sales LY], [Net Sales LY] )
Net Sales YTD     = TOTALYTD ( [Net Sales], 'Date'[Date] )

-- Target vs actual
Sales Target      = SUM ( Targets[SalesTarget] )
Target Achieved % = DIVIDE ( [Net Sales], [Sales Target] )
Target Variance   = [Net Sales] - [Sales Target]
```

---

## Dashboard Pages

> Replace the screenshot placeholders with images from your report (e.g. in `/images`).

| Page | Focus | Suggested visuals |
|---|---|---|
| **1. Executive Summary** | Overall health of the business | KPI cards (Net Sales, Profit, Margin %, Orders, AOV), monthly trend line, YoY comparison |
| **2. Sales & Target Performance** | Region vs target | Target vs actual by region/month, variance bars, gauge for % achieved |
| **3. Product Analysis** | What sells and what earns | Category / sub-category / brand treemap, top 10 products, price-segment split |
| **4. Customer Insights** | Who buys | Segment, age band, gender, state/city map, new vs returning customers |
| **5. Channel & Payments** | How customers buy and pay | Channel share, payment-method mix, profit by channel |
| **6. Operations & Returns** | Fulfilment quality | Shipping days by courier, order status funnel, return reasons, cancellation rate |

```
![Executive Summary](images/01_executive_summary.png)
![Sales vs Target](images/02_sales_vs_target.png)
```

---

## Data Quality Notes

Observations from profiling the data, worth keeping in mind when building or interpreting visuals:

- **Clean financials.** `GrossSales − DiscountAmount = NetSales`, `NetSales − COGS = Profit` and `NetSales + GSTAmount = OrderValue` all reconcile on every row. `UnitPrice` in Orders matches Products.
- **Only `ReturnReason` has blanks** (93,008 rows), which is expected, as it applies only to returned orders. Note that 6,992 orders are marked Returned, but 6,992 rows carry a reason, so the field lines up with return status.
- **Cancelled, Returned and Pending orders still carry sales values.** Decide whether headline Net Sales should include them (see the status split below); about 14% of total Net Sales comes from non-delivered orders.
- **`DeliveryStatus`** has no "Late" value: every delivered order is labelled `On Time`, and the rest are `In Transit` (Pending) or `Not Delivered` (Cancelled/Returned). On-time % is therefore not a useful KPI on this data.
- **Region vs State.** `Region` in Customers does not always follow geography (for example, some Tamil Nadu and Uttar Pradesh customers are tagged Central). Use `Region` for target comparison, since Targets are defined on the same field, and treat State/City as separate geographic views.
- **Targets grain.** `Targets` is month × region (220 rows), so it needs a shared month key / Region dimension, or measure-based comparison.

**Order status split**

| Status | Orders | Net Sales (₹) |
|---|---:|---:|
| Delivered | 85,888 | ~811.8M |
| Returned | 6,992 | ~64.6M |
| Cancelled | 5,082 | ~49.7M |
| Pending | 2,038 | ~18.8M |

---

## How to Open the Project

1. Install **Power BI Desktop** (latest version).
2. Clone or download this repository.
3. Open the `.pbix` file in Power BI Desktop.
4. If prompted about data sources: **Home → Transform data → Data source settings → Change Source**, then point each query to the CSV files in the `data/` folder.
5. Click **Refresh** to reload the data.

**Building from scratch**

1. **Get Data → Text/CSV** and load all five files.
2. In Power Query, confirm data types (dates as *Date*, currency as *Decimal*, IDs as *Text*).
3. Mark `Date` as a date table (**Table tools → Mark as date table**).
4. Create relationships as listed in the [Data Model](#data-model) section.
5. Add the DAX measures and build the report pages.

---

## Repository Structure

```
├── data/
│   ├── Orders.csv
│   ├── Customers.csv
│   ├── Products.csv
│   ├── Date.csv
│   └── Targets.csv
├── images/                 # dashboard screenshots
├── PowerBI_Project.pbix    # Power BI report (rename to match your file)
└── README.md
```

---

## Tools & Skills Used

- **Power BI Desktop**: report design and interactivity
- **Power Query (M)**: data loading, type conversion, cleaning
- **Data Modelling**: star schema, relationships, date table
- **DAX**: KPIs, time intelligence, target tracking
- **Data Visualisation**: KPI cards, trends, maps, treemaps, drill-throughs

---

## Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-profile](https://linkedin.com/in/your-profile)

---

*Dataset is synthetic and intended for learning and portfolio purposes.*
