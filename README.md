# Retail Intelligence Power BI Portfolio (Light Edition)

A light-colour, multi-page GitHub Pages website with a persistent left-hand sidebar. It documents the original Power BI report and includes a separate walkthrough for each of the nine report pages.

## Pages
- `index.html` — Overview
- `problem.html` — Business problem
- `report.html` — Original nine-page PDF viewer
- `architecture.html` — Data architecture
- `analytics.html` — Visual inventory
- `technical.html` — DAX library
- `executive-overview.html` — Executive Overview screenshot, 12 visuals, field wells and DAX
- `product-analytics.html` — Product Analytics screenshot, 6 visuals, field wells and DAX
- `store-performance.html` — Store Performance screenshot, 6 visuals, field wells and DAX
- `supplier-performance.html` — Supplier Performance screenshot, 6 visuals, field wells and DAX
- `profitability-analytics.html` — Profitability Analytics screenshot, 7 visuals, field wells and DAX
- `returns-analysis.html` — Returns Analysis screenshot, 8 visuals, field wells and DAX
- `inventory-analytics.html` — Inventory Analytics screenshot, 10 visuals, field wells and DAX
- `statistical-analysis.html` — Statistical Analysis screenshot, 10 visuals, field wells and DAX
- `sales-forecasting.html` — Sales Forecasting screenshot, 6 visuals, field wells and DAX

## Evidence and implementation notes
- Page screenshots are rasterised from the supplied Power BI PDF.
- Visual types, field projections, roles and canvas positions are extracted from the supplied PBIP report definition.
- DAX measures and calculated-column expressions are reproduced from the supplied semantic model metadata.
- The walkthrough construction steps translate the stored field roles into Power BI Desktop actions. They do not claim to reproduce formatting options that are not present in the visual definition.
- Implicit aggregations such as `SUM(Sales[Sales Amount])` are identified as implicit aggregations, not mislabelled as named DAX measures.
- The report is a PDF and therefore static: slicers and cross-filtering are not interactive in the embedded PDF.

## Publish to GitHub Pages
1. Extract the ZIP.
2. Upload the **contents** of the extracted folder into the root of your GitHub repository.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Open the published GitHub Pages URL.

For local testing, run `python -m http.server 8000` from this folder and open `http://localhost:8000`.
