# DAX Measures and Columns

This file contains all DAX used in the project, with line-by-line comments.

## Calculated Column (Dim_Product_With_Supplier)
```DAX
Product Lead Time Days = -- Calculated column name. 
RELATED ( Dim_Supplier[Lead_Time_Days] ) -- Pull lead time from related supplier. 
```

## Measures: Usage and Reorder
```DAX
Average Daily Usage (90D) = -- Measure definition. 
VAR LastDate = MAX ( Fact_Inventory_Movements[Date] ) -- Anchor date from current filter context. 
VAR DateWindow = DATESINPERIOD ( Fact_Inventory_Movements[Date], LastDate, -90, DAY ) -- Build last 90 days window. 
VAR OutQty = -- Total OUT quantity in the window. 
    CALCULATE ( -- Apply filters. 
        SUM ( Fact_Inventory_Movements[Quantity] ), -- Sum quantities. 
        Fact_Inventory_Movements[Movement_Type] = "OUT", -- Only OUT movements. 
        DateWindow -- Limit to 90 days. 
    ) -- End CALCULATE. 
RETURN DIVIDE ( OutQty, 90 ) -- Average usage per calendar day. 
```

```DAX
Max Daily Usage (90D) = -- Measure definition. 
VAR LastDate = MAX ( Fact_Inventory_Movements[Date] ) -- Anchor date from current filter context. 
VAR DateWindow = DATESINPERIOD ( Fact_Inventory_Movements[Date], LastDate, -90, DAY ) -- Build last 90 days window. 
VAR DailyOutTable = -- Daily OUT totals table. 
    CALCULATETABLE ( -- Apply filters. 
        SUMMARIZE ( -- Aggregate to daily totals. 
            Fact_Inventory_Movements, -- Source table. 
            Fact_Inventory_Movements[Date], -- Group by date. 
            "DailyOut", SUM ( Fact_Inventory_Movements[Quantity] ) -- Daily OUT sum. 
        ), -- End SUMMARIZE. 
        Fact_Inventory_Movements[Movement_Type] = "OUT", -- Only OUT movements. 
        DateWindow -- Limit to 90 days. 
    ) -- End CALCULATETABLE. 
RETURN MAXX ( DailyOutTable, [DailyOut] ) -- Maximum daily OUT usage. 
```

```DAX
Average Lead Time (Days) = -- Measure definition. 
AVERAGE ( Dim_Supplier[Lead_Time_Days] ) -- Average lead time in current filter context. 
```

```DAX
Max Lead Time (Days) = -- Measure definition. 
MAX ( Dim_Supplier[Lead_Time_Days] ) -- Maximum lead time in current filter context. 
```

```DAX
Safety Stock = -- Measure definition. 
VAR MaxUsage = [Max Daily Usage (90D)] -- Peak daily usage. 
VAR MaxLT = [Max Lead Time (Days)] -- Maximum lead time. 
VAR AvgUsage = [Average Daily Usage (90D)] -- Average daily usage. 
VAR AvgLT = [Average Lead Time (Days)] -- Average lead time. 
RETURN ( MaxUsage * MaxLT ) - ( AvgUsage * AvgLT ) -- Safety stock formula. 
```

```DAX
Reorder Point = -- Measure definition. 
VAR AvgUsage = [Average Daily Usage (90D)] -- Average daily usage. 
VAR LeadTime = [Average Lead Time (Days)] -- Lead time in days. 
RETURN ( AvgUsage * LeadTime ) + [Safety Stock] -- Reorder point formula. 
```

## Measures: Revenue and ABC
```DAX
Product Revenue = -- Measure definition. 
SUMX ( -- Iterate rows. 
    FILTER ( Fact_Inventory_Movements, Fact_Inventory_Movements[Movement_Type] = "OUT" ), -- Only OUT rows. 
    Fact_Inventory_Movements[Quantity] * RELATED ( Dim_Product_With_Supplier[Unit_Cost] ) -- Quantity * Unit Cost. 
) -- End SUMX. 
```

```DAX
Total Revenue (Selected) = -- Measure definition. 
CALCULATE ( [Product Revenue], ALLSELECTED ( Dim_Product_With_Supplier[Product_ID] ) ) -- Respect slicers. 
```

```DAX
Revenue Rank = -- Measure definition. 
RANKX ( ALLSELECTED ( Dim_Product_With_Supplier[Product_ID] ), [Product Revenue], , DESC, DENSE ) -- Dense rank by revenue. 
```

```DAX
Cumulative Revenue % = -- Measure definition. 
VAR CurrentRank = [Revenue Rank] -- Current product rank. 
VAR RankedTable = -- Table with revenue and rank. 
    ADDCOLUMNS ( -- Add calculated columns. 
        ALLSELECTED ( Dim_Product_With_Supplier[Product_ID] ), -- All selected products. 
        "ProductRev", [Product Revenue], -- Revenue per product. 
        "ProductRank", RANKX ( ALLSELECTED ( Dim_Product_With_Supplier[Product_ID] ), [Product Revenue], , DESC, DENSE ) -- Rank per product. 
    ) -- End ADDCOLUMNS. 
VAR CumRevenue = -- Cumulative revenue up to current rank. 
    SUMX ( -- Sum revenue across filtered ranks. 
        FILTER ( RankedTable, [ProductRank] <= CurrentRank ), -- Keep ranks up to current. 
        [ProductRev] -- Revenue to sum. 
    ) -- End SUMX. 
VAR TotalRev = [Total Revenue (Selected)] -- Total revenue in selection. 
RETURN DIVIDE ( CumRevenue, TotalRev ) -- Cumulative percent. 
```

```DAX
ABC Class = -- Measure definition. 
VAR CumPct = [Cumulative Revenue %] -- Cumulative revenue percent. 
RETURN SWITCH ( TRUE(), CumPct <= 0.7, "A", CumPct <= 0.9, "B", "C" ) -- A/B/C thresholds. 
```

## Optional Measure: Current On Hand
```DAX
Current On Hand = -- Measure definition. 
VAR LastDate = MAX ( Fact_Daily_Inventory_Balances[Date] ) -- Latest visible date. 
RETURN CALCULATE ( -- Return closing balance for latest date. 
    SUM ( Fact_Daily_Inventory_Balances[Closing_Balance] ), -- Sum closing balance. 
    Fact_Daily_Inventory_Balances[Date] = LastDate -- Filter to latest date. 
) -- End CALCULATE. 
```
