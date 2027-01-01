# Interactive Sales Dashboard – India

Interactive dashboard created from `store_sales_india.csv` for 2024–2025.

## Includes
- KPI cards: sales, profit, distinct orders, average order value and profit margin
- Monthly sales trend
- Sales by category
- State sales proportional-bubble map
- Top 10 cities by profit
- Date range, region and category filters (all update every KPI and chart)

Charts use native SVG, so no external chart library or CDN is required.

## Publish
Upload `index.html`, `README.md` and `data/store_sales_india.csv` to GitHub. In Settings → Pages, select Deploy from a branch, `main`, and `/(root)`.

## Limitation
The dataset is synthetic. State positions are approximate centroids; the map is not a state-boundary choropleth.
