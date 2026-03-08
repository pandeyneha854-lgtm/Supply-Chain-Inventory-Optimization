# Supply Chain Inventory Optimization - Summary

**Overview**
This project defines a compact supply chain inventory model in Power BI built from a raw inventory movement fact table and two dimensions (product and supplier). The pipeline converts daily IN/OUT movements into daily closing balances, then uses DAX to compute reorder points, safety stock, and dynamic ABC inventory classes that respond to date slicers.

**Data Model**
- `Dim_Product` provides SKU-level attributes and unit cost.
- `Dim_Supplier` provides lead time attributes.
- `Fact_Inventory_Movements` captures daily inventory movements (IN/OUT) at the product level.

**Power Query Transformation**
- The M query aggregates daily net movement per product using `Table.Group`.
- It then computes a running total per product using `List.Sum` to produce daily closing balances.
- The output table is named `Fact_Daily_Inventory_Balances` and is optimized for time-series visuals and DAX measures.

**DAX Measures**
- Average daily usage is computed from OUT movements over the last 90 days.
- Max daily usage over the same window drives the safety stock calculation.
- Reorder point is calculated using: `(Average Daily Usage * Lead Time in Days) + Safety Stock`.

**ABC Classification**
- Revenue per product is computed as `Quantity OUT * Unit Cost`.
- Products are ranked by revenue using `RANKX`, and cumulative revenue percent is computed across the selected date range.
- ABC class is assigned dynamically (A = top 70%, B = next 20%, C = bottom 10%), so slicers automatically re-classify products.

**Modeling Note**
To use supplier lead times in product-level measures, the Power BI model needs a relationship path between `Dim_Product` and `Dim_Supplier`. If your raw SQL does not include a product-to-supplier key, add a small mapping table in Power Query or augment `Dim_Product` with `Supplier_ID` during ingestion so DAX can filter supplier lead times per product.

**Product–Supplier Mapping (Power Query)**
- A `Product_Supplier_Map` query can be created with a small, maintainable mapping table.
- Merge the map into `Dim_Product` to produce `Dim_Product_With_Supplier`, enabling a direct relationship to `Dim_Supplier` without changing raw SQL.

**Sample PBIX Layout**
- Page 1: Inventory Overview (stock on hand trend, reorder alerts, and key KPIs).
- Page 2: Reorder Planning (lead time, safety stock, and reorder point by SKU).
- Page 3: ABC Analysis (Pareto curve and A/B/C category breakdown).
