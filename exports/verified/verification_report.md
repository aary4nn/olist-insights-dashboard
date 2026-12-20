# Olist Insights — Stage 2 Verification Report
**Generated:** 2026-11-10 12:47:35 | **Source DB:** `c:\Users\DELL\Documents\olist folder\data\olist_verified.db` (Read-only mode)

## 1. Verified Headline Totals
| Metric Scope | Revenue (Payment Value) | Orders | Customers (Unique) | AOV (R$) |
|--------------|--------------------------|--------|---------------------|----------|
| **All-time (2016-2018)** | R$ 15,422,461.77 | 96,478 | 93,358 | R$ 159.85 |
| **Year 2017** | R$ 6,922,900.24 | 43,428 | 42,136 | R$ 159.41 |
| **Year 2018** | R$ 8,452,975.20 | 52,783 | 51,612 | R$ 160.15 |

## 2. Unpaid Delivered Order Count Handling
- **Order ID:** `bfbd0f9bdef84302105ad712db648a6c`
- **Status:** `delivered` on `2016-09-15 12:16:38` | **Customer Unique ID:** `830d5b7aaa3b6f1e9ad63703bec97d23`
- **Items:** 3 items (total price R$ 134.97, freight R$ 8.49)
- **Payments Table:** 0 rows.
- **Handling:** Using a `LEFT JOIN` on pre-aggregated order payments preserves this delivered order in `orders` (96,478) and `customers` (93,358). If an `INNER JOIN` had been used, orders would have been falsely reported as 96,477 and customers as 93,357. Its payment revenue evaluates to `0.0`.

## 3. Automated Reconciliation & Spot Checks
| Verification Check | Details | Status |
|-------------------|---------|--------|
| Monthly Revenue Sum vs All-time Revenue | Sum = 15,422,461.77 | Totals.all = 15,422,461.77 | **PASS** |
| Monthly Orders Sum vs All-time Orders | Sum = 96,478 | Totals.all = 96,478 | **PASS** |
| AOV Calculation Check (Revenue / Orders) | Calculated = 159.85 | Totals.all.aov = 159.85 | **PASS** |
| categoryMonthly Matrix Dimensions | Rows = 23 (matches months 23), Cols = 10 | **PASS** |
| Recent Orders Uniqueness | Count = 50, Unique IDs = 50 | **PASS** |
| Spot Check A: Direct Delivered Orders Count | Direct COUNT = 96,478 | Totals = 96,478 | **PASS** |
| Spot Check B: Direct Delivered Payments Value | Direct payments = R$ 15,422,461.77 | Totals = R$ 15,422,461.77 | **PASS** |
| Spot Check C: Order Status Total vs Orders Table | Status sum = 99,441 | Table count = 99,441 | **PASS** |
| Spot Check D: Top Category Revenue (health_beauty) | Isolated query = R$ 1,233,131.72 | Exported = R$ 1,233,131.72 | **PASS** |
| Spot Check E: SP State Delivered Unique Customers | Isolated query = 39,156 | Exported = 39,156 | **PASS** |

## 4. Overall Stage 2 Status: **PASS**

### Exported Files in `exports/verified/`:
1. `data.json` — complete consolidated payload with metadata
2. `totals.csv` — headline metrics for all/2017/2018
3. `monthly_series.csv` — monthly chronological progression
4. `top_categories.csv` — top 10 categories by item price revenue
5. `category_monthly_matrix.csv` — monthly breakdown for category race
6. `order_status.csv` — overall order status breakdown
7. `payment_methods.csv` — count of payment method rows
8. `states.csv` — top 7 states by revenue and customers
9. `repeat_customers.csv` — new vs repeat counts
10. `top_cities.csv` — top 4 cities by unique customers
11. `recent_orders.csv` — latest 50 orders cross-status