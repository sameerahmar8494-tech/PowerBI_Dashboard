# Indian E-Commerce Analytics — Power BI Project Report

**Period covered:** 1 Jan 2023 – 31 Aug 2026 (44 months; 2026 is a partial year)
**Currency:** INR (₹)
**Source files:** `Orders.csv`, `Customers.csv`, `Products.csv`, `Date.csv`, `Targets.csv`

---

## 1. Executive Summary

The business processed **100,000 orders** from **12,000 customers** across **15 states, 39 cities and 7 product categories**, generating **₹94.5 Cr net sales** (₹109.4 Cr including GST) at a steady **28.5% profit margin**.

Key takeaways:

- **Revenue is flat, not growing.** Delivered net sales were ₹21.8 Cr (2023), ₹22.2 Cr (2024) and ₹21.9 Cr (2025). On a like-for-like Jan–Aug basis, growth was +2.8% (2024), −0.6% (2025) and +4.6% (2026).
- **Electronics drives almost half of sales.** It contributes 47% of net sales and 47% of profit from only 11% of orders and 57 of 500 products.
- **About 14% of orders never turn into revenue.** 7.0% are returned, 5.1% cancelled and 2.0% are still pending.
- **Discounts do not seem to buy anything in this data.** Profit margin is about 28–29% at every discount level (0% through 35%), so deeper discounts are not eroding margin, and the data also shows no clear lift from them.
- **Targets are far too low.** Actual sales are roughly 2x the target in every year and every region, and all 220 region-months beat target. The target file needs review before it is used for performance tracking.

---

## 2. Data Model

### 2.1 Tables

| Table | Type | Rows | Grain | Key columns |
|---|---|---:|---|---|
| Orders | Fact | 100,000 | One row per order (single product per order) | OrderID, OrderDate, CustomerID, ProductID |
| Customers | Dimension | 12,000 | One row per customer | CustomerID |
| Products | Dimension | 500 | One row per product | ProductID |
| Date | Dimension | 1,339 | One row per day, no gaps | Date |
| Targets | Fact (budget) | 220 | Region × month (5 regions × 44 months) | MonthStart, Region |

### 2.2 Relationships

```
Customers (1) ──► (*) Orders (*) ◄── (1) Products
                       ▲
                       │ (*)
                  Date (1)

Targets ── joins on Region + MonthStart (needs a bridge, see below)
```

- `Orders[CustomerID]` → `Customers[CustomerID]` (many-to-one)
- `Orders[ProductID]` → `Products[ProductID]` (many-to-one)
- `Orders[OrderDate]` → `Date[Date]` (many-to-one; mark `Date` as the date table)
- `Targets` has no direct key to the fact table. Create two small dimension tables, **Region** (5 rows) and **Month** (first day of each month), and relate both `Targets` and the fact table to them. Customers connects to Region through `Customers[Region]`.

### 2.3 Orders columns

| Group | Columns |
|---|---|
| Sales | Quantity, UnitPrice, DiscountPct, GrossSales, DiscountAmount, NetSales |
| Profit | COGS, Profit |
| Tax | GSTPct (5 / 12 / 18), GSTAmount, OrderValue |
| Order | PaymentMethod, Channel, OrderStatus |
| Fulfilment | ShipDate, DeliveryDate, ShippingDays, DeliveryStatus, Courier, ReturnReason |

Calculation logic (verified on all 100,000 rows with no exceptions):

```
GrossSales     = Quantity × UnitPrice
NetSales       = GrossSales − DiscountAmount
Profit         = NetSales − COGS
GSTAmount      = NetSales × GSTPct
OrderValue     = NetSales + GSTAmount
```

---

## 3. Data Quality Review

### 3.1 What checks out

| Check | Result |
|---|---|
| Duplicate OrderIDs | 0 |
| Orders with no matching customer or product | 0 |
| Order dates missing from the Date table | 0 |
| Unit price vs product master | 0 mismatches |
| Ship date before order date, or delivery before ship | 0 |
| Gaps in Date table | None (continuous, daily) |
| Nulls | Only `ReturnReason` (expected: filled only for returned orders) |

### 3.2 Issues to fix or be aware of

| # | Issue | Impact | Suggested handling |
|---|---|---|---|
| 1 | **`Customers[Region]` does not follow `State`.** Every state appears under all 5 regions (e.g. Noida customers are split North 67 / South 63 / East 62 / West 60 / Central 53). | Region-level reports and target comparison are not geographically meaningful. | Rebuild Region from State with a mapping table (North/South/East/West/Central), and confirm which definition `Targets` uses. |
| 2 | **30% of orders (30,003) are dated before the customer's `SignupDate`.** | Cohort, new-vs-repeat and tenure analysis would be wrong. | Avoid signup-based analysis, or regenerate/correct SignupDate. |
| 3 | **Targets are about half of actual sales** (see section 6). | Attainment shows ~200%+ everywhere, which is not informative. | Confirm the target basis (e.g. delivered net sales vs. all) and re-baseline. |
| 4 | **`DeliveryStatus` has no late deliveries.** Every delivered order is "On Time", even though `ShippingDays` ranges 2–15. | On-time delivery KPI is always 100%. | Define lateness as ShippingDays above a threshold (e.g. > 10 days) if SLA analysis is wanted. |
| 5 | **Cancelled and pending orders carry ship/delivery dates and shipping days.** | Delivery metrics can be polluted. | Filter fulfilment metrics to `OrderStatus = "Delivered"`. |
| 6 | **Pending orders date back to Jan 2023** (575 from 2023, 483 from 2024, 599 from 2025, 381 from 2026). | Old orders still "pending" look like a stuck-order backlog or a status-feed problem. | Flag as a data or operations issue. |
| 7 | **2026 is partial (Jan–Aug).** | Year totals are not comparable. | Use Jan–Aug like-for-like or monthly averages for YoY. |

---

## 4. Metric Definitions

Choose one revenue definition and use it everywhere. Recommended:

| Metric | Definition |
|---|---|
| **Net Sales (Realised)** | `NetSales` where `OrderStatus = "Delivered"` |
| **Net Sales (Booked)** | `NetSales` for all orders |
| **Profit** / **Profit Margin %** | `Profit` / `NetSales` |
| **AOV** | Net Sales ÷ Orders |
| **Return Rate %** | Returned orders ÷ all orders |
| **Cancellation Rate %** | Cancelled orders ÷ all orders |
| **Avg Discount %** | Average of `DiscountPct` (8.4% overall) |
| **Target Attainment %** | Net Sales ÷ Sales Target |

### Starter DAX

```DAX
Booked Net Sales = SUM ( Orders[NetSales] )

Net Sales (Realised) =
CALCULATE ( SUM ( Orders[NetSales] ), Orders[OrderStatus] = "Delivered" )

Profit = SUM ( Orders[Profit] )
Profit Margin % = DIVIDE ( [Profit], [Booked Net Sales] )

Orders Count = DISTINCTCOUNT ( Orders[OrderID] )
AOV = DIVIDE ( [Booked Net Sales], [Orders Count] )

Return Rate % =
DIVIDE (
    CALCULATE ( [Orders Count], Orders[OrderStatus] = "Returned" ),
    [Orders Count]
)

Cancellation Rate % =
DIVIDE (
    CALCULATE ( [Orders Count], Orders[OrderStatus] = "Cancelled" ),
    [Orders Count]
)

Sales Target = SUM ( Targets[SalesTarget] )
Target Attainment % = DIVIDE ( [Net Sales (Realised)], [Sales Target] )

Net Sales PY = CALCULATE ( [Net Sales (Realised)], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
YoY Growth % = DIVIDE ( [Net Sales (Realised)] - [Net Sales PY], [Net Sales PY] )
```

---

## 5. Headline KPIs

### 5.1 All orders (booked)

| KPI | Value |
|---|---:|
| Orders | 100,000 |
| Units sold | 219,812 |
| Gross sales | ₹103.2 Cr |
| Discounts given | ₹8.7 Cr (8.5% of gross) |
| **Net sales** | **₹94.5 Cr** |
| COGS | ₹67.6 Cr |
| **Profit** | **₹26.9 Cr** |
| **Profit margin** | **28.5%** |
| GST | ₹14.9 Cr |
| Order value (incl. GST) | ₹109.4 Cr |
| Average order value (net) | ₹9,448 |
| Avg units per order | 2.2 |

### 5.2 Order outcomes

| Status | Orders | Share | Net sales (₹ Cr) |
|---|---:|---:|---:|
| Delivered | 85,888 | 85.9% | 81.2 |
| Returned | 6,992 | 7.0% | 6.5 |
| Cancelled | 5,082 | 5.1% | 5.0 |
| Pending | 2,038 | 2.0% | 1.9 |

**Realised (delivered) net sales: ₹81.2 Cr, profit ₹23.1 Cr, margin 28.5%.**
About ₹13.3 Cr of booked net sales (14%) did not convert into delivered revenue.

### 5.3 Return reasons

Returns are spread almost evenly across five reasons, with no single dominant cause:

| Reason | Returns |
|---|---:|
| Changed Mind | 1,429 |
| Quality Issue | 1,413 |
| Wrong Product | 1,404 |
| Late Delivery | 1,375 |
| Damaged | 1,371 |

Roughly 60% (Quality Issue, Wrong Product, Late Delivery, Damaged) are operational failures the business can influence.

---

## 6. Performance Analysis

### 6.1 Trend over time

Delivered net sales by year:

| Year | Orders | Net sales (₹ Cr) | Profit (₹ Cr) | Margin | AOV |
|---|---:|---:|---:|---:|---:|
| 2023 | 23,259 | 21.8 | 6.2 | 28.7% | ₹9,360 |
| 2024 | 23,503 | 22.2 | 6.3 | 28.2% | ₹9,453 |
| 2025 | 23,505 | 21.9 | 6.2 | 28.4% | ₹9,298 |
| 2026 (Jan–Aug) | 15,621 | 15.3 | 4.4 | 28.6% | ₹9,816 |

- Quarterly booked net sales sit in a tight ₹6.0–6.6 Cr band for the whole period, so there is no visible growth trend.
- Like-for-like Jan–Aug delivered sales: ₹14.3 Cr → ₹14.7 Cr → ₹14.7 Cr → ₹15.3 Cr (**+2.8%, −0.6%, +4.6%**).
- 2026 AOV is the highest so far (₹9,816), which is where the recent uptick comes from rather than order volume.
- **Seasonality:** monthly sales are higher in Jan–Aug (about ₹8–9 Cr booked per month, peaking in July) than in Sep–Dec (about ₹6.1–6.9 Cr). Note that Sep–Dec has only 3 years of data while Jan–Aug has 4, so these month totals are not like-for-like; compare monthly averages per year before drawing conclusions.

### 6.2 Product categories (booked net sales)

| Category | Net sales (₹ Cr) | Share | Orders | Margin |
|---|---:|---:|---:|---:|
| **Electronics** | 44.4 | 47.0% | 11,431 | 28.4% |
| Home & Kitchen | 16.5 | 17.5% | 15,242 | 28.8% |
| Sports | 12.3 | 13.0% | 14,789 | 28.2% |
| Fashion | 11.3 | 12.0% | 15,103 | 28.7% |
| Beauty | 5.1 | 5.4% | 18,685 | 28.6% |
| Books | 3.2 | 3.4% | 10,966 | 28.4% |
| Grocery | 1.8 | 1.9% | 13,784 | 28.5% |

- Electronics is highly concentrated: ~47% of sales from ~11% of orders.
- Beauty has the most orders of any category (18,685) but only 5.4% of sales; with Grocery it contributes just 7.2% of sales. These categories are volume-heavy and low-value.
- Margins are almost identical across categories (28.2–28.8%), so category mix changes sales but not profitability.
- Top brands: Dell (₹13.8 Cr), boAt (₹7.4 Cr), Samsung (₹6.9 Cr), Acer (₹6.7 Cr), OnePlus (₹5.2 Cr).
- Top profit sub-categories: Tablet, Laptop, Mobile, Monitor, Headphones.
- Mid-Range products make 44% of sales, Budget 38%, Premium 18%.

### 6.3 Geography (booked net sales)

| Rank | State | Net sales (₹ Cr) |
|---:|---|---:|
| 1 | Uttar Pradesh | 11.9 |
| 2 | Maharashtra | 10.3 |
| 3 | Madhya Pradesh | 7.8 |
| 4 | Gujarat | 7.6 |
| 5 | Tamil Nadu | 7.4 |
| … | … | … |
| 15 | Delhi | 2.5 |

- The top 5 states generate ~48% of net sales.
- Top cities are closely bunched: Vadodara, Mumbai, Gwalior, Chennai, Varanasi (₹2.7–2.8 Cr each), so no single city dominates.
- State size reflects how many customers the state has in the data, so state totals mostly track customer count rather than spend per customer.
- **Regional split (see data issue #1):** East 20.6%, North 20.1%, South 20.1%, West 20.0%, Central 19.3%. This near-perfect evenness is a sign that Region was assigned independently of State.

### 6.4 Channels and payments

| Channel | Net sales share | Margin |
|---|---:|---:|
| Mobile App | 48.4% | 28.4% |
| Website | 31.5% | 28.4% |
| Marketplace | 20.1% | 28.8% |

| Payment method | Net sales share |
|---|---:|
| UPI | 38.1% |
| Credit Card | 21.5% |
| Debit Card | 16.3% |
| Cash on Delivery | 10.0% |
| Net Banking | 8.1% |
| Wallet | 6.0% |

- Mobile app is the main channel; Marketplace has a slightly higher margin.
- UPI is the dominant payment method, in line with the Indian market. Digital payments account for about 90% of sales.
- Cash on Delivery has the highest return rate (7.3%), though the gap to other methods is small (6.8–7.1%).

### 6.5 Customers

| Segment | Share of net sales | Orders |
|---|---:|---:|
| Consumer | 54.9% | 54,869 |
| Small Business | 20.3% | 20,438 |
| Corporate | 15.0% | 14,573 |
| Student | 9.9% | 10,120 |

- Gender split is even (Female 49.1%, Male 48.9%, Other 2.1% of sales); average customer age is 32 (range 18–70).
- Customers in the "Other" gender group return orders more often (8.2% vs. ~6.9–7.1%); the group is small (1,868 orders), so treat this as indicative only.
- 12,000 customers place 100,000 orders (about 8.3 orders each). Only 3 customers have never ordered.

### 6.6 Discounts

- 87% of orders carry a discount; the average is 8.4% and the maximum is 35%.
- Margin by discount band is flat:

| Discount band | Orders | Margin |
|---|---:|---:|
| 0% | 12,784 | 28.7% |
| 0–5% | 20,798 | 28.4% |
| 5–10% | 27,897 | 28.4% |
| 10–15% | 22,817 | 28.6% |
| 15–20% | 11,503 | 28.4% |
| 20–35% | 4,201 | 28.4% |

- Before discounts, gross margin is 34.5%; after discounts it is 28.5%. Discounts therefore cost about 6 margin points, or ₹8.7 Cr in total.
- Because COGS appears to scale with the discounted price in this dataset, margin looks the same at every discount level. In a real business, a 20%+ discount would normally compress margin, so check how COGS is being derived before drawing conclusions about discount effectiveness.

### 6.7 Fulfilment

- Average time from order to delivery is 8.5 days (median 9, range 2–15).
- All six couriers perform the same: 8.5 days on average, ~16–17% of orders each, and return rates between 6.8% and 7.2%. No courier stands out as better or worse.

### 6.8 Sales vs. target

| Year | Target (₹ Cr) | Delivered net sales (₹ Cr) | Attainment |
|---|---:|---:|---:|
| 2023 | 11.1 | 21.8 | 197% |
| 2024 | 10.8 | 22.2 | 205% |
| 2025 | 11.0 | 21.9 | 198% |
| 2026 (Jan–Aug) | 7.1 | 15.3 | 215% |

| Region | Attainment (delivered) |
|---|---:|
| Central | 288% |
| East | 270% |
| North | 205% |
| South | 167% |
| West | 150% |

- Every one of the 220 region-month targets was beaten, on either a booked or delivered basis.
- Targets are set higher for West and South than for Central and East, but because Region is not tied to State (data issue #1), these regional gaps cannot be trusted as real performance differences.

---

## 7. Recommendations

1. **Fix the data foundations first.** Rebuild Region from State, resolve SignupDate inconsistencies, and re-baseline Targets. Until then, regional and target dashboards should carry a caveat.
2. **Focus on conversion, not just acquisition.** 14% of booked orders fail to convert. Cutting returns and cancellations by even a few points adds more revenue than most acquisition spend, and 4 of 5 return reasons are operational (quality, wrong product, late delivery, damage).
3. **Protect and grow Electronics, but reduce concentration.** Electronics is 47% of sales; a stock-out or price war in Dell or a few other brands has outsized impact. Cross-sell Home & Kitchen, Sports and Fashion to Electronics buyers.
4. **Review the discount policy.** Discounts cost ₹8.7 Cr (about 6 margin points) and show no visible link to higher volume or margin. Run controlled tests, and cap the 20–35% band (4% of orders) unless it demonstrably drives incremental sales.
5. **Investigate why growth is flat.** Order volume has been stable at ~27,000 per year for three years. Levers include new customers, repeat purchase, and Delhi and Telangana, which are the lowest-selling states.
6. **Clean up pending orders** older than a few weeks and add an ageing alert.
7. **Add real SLA tracking.** Define late delivery from ShippingDays so courier performance can be compared meaningfully.

---

## 8. Suggested Power BI Report Pages

| Page | Visuals |
|---|---|
| **1. Executive Overview** | KPI cards (Net Sales, Profit, Margin %, Orders, AOV, Return %), monthly sales and profit trend, YoY growth, order status donut |
| **2. Products** | Category and sub-category treemap, top brands and products, price-segment split, margin by category |
| **3. Customers** | Segment, gender, age band, top states and cities map, orders per customer |
| **4. Channels & Payments** | Channel and payment mix over time, COD vs. prepaid, discount band analysis |
| **5. Fulfilment & Returns** | Shipping days distribution, courier comparison, return rate and reasons, pending-order ageing |
| **6. Targets** | Actual vs. target by month and region (after re-baselining) |

Suggested slicers: Year, Quarter, Month, Region, State, Category, Channel, Order Status.

---

## 9. Appendix — Column Dictionary

**Orders:** OrderID, OrderDate, CustomerID, ProductID, Quantity, UnitPrice, DiscountPct, GrossSales, DiscountAmount, NetSales, COGS, Profit, GSTPct, GSTAmount, OrderValue, PaymentMethod, Channel, OrderStatus, ShipDate, DeliveryDate, ShippingDays, DeliveryStatus, Courier, ReturnReason

**Customers:** CustomerID, CustomerName, Gender, Age, State, City, Segment, SignupDate, Region

**Products:** ProductID, ProductName, Category, SubCategory, Brand, UnitPrice, PriceSegment

**Date:** Date, Year, Quarter, MonthNumber, Month, YearMonth, WeekNumber, DayName, IsWeekend

**Targets:** MonthStart, Region, SalesTarget

*All figures in this report were computed directly from the supplied CSV files. Unless stated otherwise, figures are on a booked (all orders) basis.*