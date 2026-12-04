# Duka Electronics H1 2026 — Live Looker Studio Dashboard

## Public Dashboard Link

**Looker Studio Report URL:** https://datastudio.google.com/reporting/a8a92f1a-9fba-42db-a530-9e7419772e8e  
*(Access setting: "Anyone with the link can view")*

---

## Data Source & Calculated Fields

1. Exported `duka_dashboard_data.csv` from `board_report.ipynb` (1,000 H1 2026 orders, Jan–Jun 2026).
2. Imported into Google Sheets and connected to Looker Studio with `order_date` typed as **Date** and `revenue` typed as **Number (KES)**.
3. Configured three executive scorecards:
   - **Total Revenue:** `SUM(revenue)` (KES 71,792,500)
   - **Total Orders:** `COUNT_DISTINCT(order_id)` (1,000)
   - **Average Order Value (Calculated Field):** `SUM(revenue) / COUNT_DISTINCT(order_id)` (KES 71,793)

---

## Dashboard Components & Controls

- **Scorecard Row:** Total Revenue, Total Orders, Average Order Value.
- **Monthly Trend:** Time-series line chart of `revenue` by `order_date` (Month granularity), styled in PLP Deep Teal (`#0BA184`).
- **Breakdowns:** Sorted horizontal bar chart of `revenue` by `branch` and sorted horizontal bar chart of `revenue` by `product`, highlighting top performers in PLP Redberry (`#8E0000`).
- **Interactive Controls:** Global **Date Range** control and **Channel** drop-down filter (`In-store`, `Online`, `Phone order`).
- **Source Note:** `Source: Duka Electronics H1 2026 Sales Ledger (Jan–Jun 2026, n = 1,000 orders)`

---

## Dashboard Screenshots

### 1. Full Dashboard Overview (Scorecards, Trend, Breakdowns & Filter Controls)

![Looker Studio Dashboard Overview](screenshots/looker_overview.png)

### 2. Filtered View (Channel Drop-Down & Date Range Control Active)

![Looker Studio Dashboard Filtered View](screenshots/looker_filtered.png)
