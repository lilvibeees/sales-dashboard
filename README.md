# Sales & Revenue Analysis Dashboard

An interactive Sales & Revenue Analysis Dashboard designed to track key business KPIs, revenue trends, top-performing products, top customers, and segment-wise profitability.

## Key Features
- **Excel & CSV Data Import:** Upload any `.xlsx` or `.csv` sales dataset directly into the dashboard for instant analysis.
- **Executive KPI Tracking:** Displays Total Customers, Total Orders, Total Quantity, Total Sales, Total Profit, and Profit Margin %.
- **Interactive Slicers & Filters:** Filter all visuals dynamically by **Year**, **City**, **Category**, and **Segment**.
- **Visualizations:**
  - **Sales vs. Profit by City** (Clustered Bar Chart)
  - **Profit Trend by Month** (Area Chart)
  - **Top 5 Customers by Sales** (Ranked Horizontal Bar Chart)
  - **Top 5 Products by Sales** (Ranked Horizontal Bar Chart)
  - **Profit % by Segment** (Doughnut Chart)
  - **Interactive Sales Switcher** (Bookmark-style tabs for *Sales by Month*, *Sales by Category*, and *Sales by Segment*)

## Repository Contents
- `index.html` — Standalone interactive web dashboard (works directly in any browser or via GitHub Pages).
- `sales_data.xlsx` — Formatted Excel workbook with raw `Sales_Data` and an automated `Dashboard_Summary` sheet with formulas and charts.
- `sales_data.csv` — Clean 260-row sales dataset ready for Power BI or Python/SQL import.
- `DAX_Measures.txt` — Ready-to-use Power BI DAX measures (`CALENDARAUTO`, `DISTINCTCOUNT`, `SUM`, `RANKX` Top 5 Customers & Products).

## How to Run
1. Open `index.html` in any modern web browser (or enable **GitHub Pages** in repository Settings → Pages → Deploy from `main` branch).
2. Use the top dropdown slicers to filter the data interactively, or click **Import Excel / CSV** to load your own dataset.
