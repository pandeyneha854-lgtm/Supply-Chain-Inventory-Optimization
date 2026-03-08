# Product–Supplier Mapping (Power Query)

This file adds a small mapping table and merges it into the product dimension so `Dim_Product` can filter `Dim_Supplier` without changing raw SQL.

## Query: Product_Supplier_Map
```powerquery
let // Begin Product_Supplier_Map query. 
    Source = #table( // Create an in-memory mapping table. 
        type table [Product_ID=Int64.Type, Supplier_ID=Int64.Type], // Define schema. 
        { // Begin rows. 
            {1001, 10}, // Example: Product 1001 supplied by Supplier 10. 
            {1002, 10}, // Example: Product 1002 supplied by Supplier 10. 
            {1003, 12}  // Example: Product 1003 supplied by Supplier 12. 
        } // End rows. 
    ) // End #table. 
in // End query. 
    Source // Output mapping table. 
```

## Query: Dim_Product_With_Supplier
```powerquery
let // Begin Dim_Product_With_Supplier query. 
    Source = Sql.Database("YOUR_SERVER", "YOUR_DATABASE"), // Connect to SQL Server (replace placeholders). 
    Dim_Product = Source{[Schema="dbo", Item="Dim_Product"]}[Data], // Load Dim_Product. 
    #"Changed Types" = Table.TransformColumnTypes( // Enforce types. 
        Dim_Product, // Input table. 
        { // Column type mappings. 
            {"Product_ID", Int64.Type}, // Product key. 
            {"SKU", type text}, // SKU. 
            {"Unit_Cost", type number} // Unit cost. 
        } // End mappings. 
    ), // End type conversion. 
    #"Merged Map" = Table.NestedJoin( // Merge product map. 
        #"Changed Types", // Left table. 
        {"Product_ID"}, // Left join key. 
        Product_Supplier_Map, // Right table (mapping query). 
        {"Product_ID"}, // Right join key. 
        "Map", // New column for joined rows. 
        JoinKind.LeftOuter // Keep all products. 
    ), // End merge. 
    #"Expanded Map" = Table.ExpandTableColumn( // Flatten the joined map. 
        #"Merged Map", // Input table. 
        "Map", // Column to expand. 
        {"Supplier_ID"}, // Column to extract. 
        {"Supplier_ID"} // Output column name. 
    ) // End expand. 
in // End query. 
    #"Expanded Map" // Output extended product dimension. 
```

## Model Wiring
- Use `Dim_Product_With_Supplier` instead of `Dim_Product`.
- Create relationship `Dim_Product_With_Supplier[Supplier_ID] -> Dim_Supplier[Supplier_ID]`.
- Keep `Fact_Inventory_Movements[Product_ID] -> Dim_Product_With_Supplier[Product_ID]`.
