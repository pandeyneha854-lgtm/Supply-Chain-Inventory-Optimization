# Sample PBIX Layout

This layout creates a complete inventory optimization report using the measures and tables defined earlier.

## Page 1: Inventory Overview
- Stock on Hand Trend: Line chart.
- Axis: `Fact_Daily_Inventory_Balances[Date]`.
- Values: `Fact_Daily_Inventory_Balances[Closing_Balance]`.
- Legend: `Dim_Product_With_Supplier[SKU]` or use a slicer.
- Reorder Alerts: Table visual.
- Columns: `SKU`, `Reorder Point`, `Safety Stock`, `Average Daily Usage (90D)`, `Current On Hand`.
- KPI Cards: Total On Hand, SKUs Below Reorder Point, Avg Lead Time.
- Slicers: Date, Supplier, SKU, ABC Class.

## Page 2: Reorder Planning
- Matrix visual: Rows = `Supplier_Name`, `SKU`.
- Values: `Reorder Point`, `Safety Stock`, `Average Daily Usage (90D)`, `Lead Time Days`.
- Scatter/Bubble: X = `Lead Time Days`, Y = `Average Daily Usage (90D)`, Size = `Unit_Cost`, Color = `ABC Class`.

## Page 3: ABC Analysis
- ABC Matrix: Matrix visual with Rows = `ABC Class`, Columns = `SKU`, Values = `Product Revenue`.
- Pareto Curve: Combo chart with Columns = `Product Revenue`, Line = `Cumulative Revenue %`, Axis = `SKU` sorted by revenue.
- Slicers: Date, Supplier.

## Recommended Measures for Page 1
- `Current On Hand`: Latest closing balance per SKU.
- `SKUs Below Reorder Point`: Count of SKUs where On Hand < Reorder Point.
