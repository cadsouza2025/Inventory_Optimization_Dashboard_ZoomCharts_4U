# 🎄 Inventory Optimization Dashboard | Where Is Our Cash, and What Do We Reorder First?

A three-page Power BI report built for the **ZoomCharts Inventory Optimization Challenge (December 2026)** and submitted on Christmas Eve. It answers the challenge question in one story: *we are not overstocked, we are short of the right stock, so where is the cash, what do we reorder first and which suppliers can keep up?*

> **Live report:** [Interactive Link](https://app.powerbi.com/view?r=eyJrIjoiOGI2MjE4NDQtMzg4Yy00NjYzLTkxZTEtODMzYTNhZjhjNzM0IiwidCI6IjQ2NTRiNmYxLTBlNDctNDU3OS1hOGExLTAyZmU5ZDk0M2M3YiIsImMiOjl9)

> **Author:** Candy | [LinkedIn](https://www.linkedin.com/in/candy-angeleye-dsouza-22617a405/)

Page 1: Inventory & Cash

<img width="1280" height="720" alt="Slide1" src="https://github.com/user-attachments/assets/16165766-32ce-493d-90fe-00fd453832bf" />

Page 2: Replenishment

<img width="1280" height="720" alt="Slide2" src="https://github.com/user-attachments/assets/ebf0da6c-0a79-4a76-8cf6-da7c4eefca77" />

Page 3: Availability & Suppliers

<img width="1280" height="720" alt="Slide3" src="https://github.com/user-attachments/assets/1f268aa0-ee93-49f2-bdda-2749e2bef488" />

---

## The story in one minute

Only **€26K (4%)** of the **€697K** in stock is above 45 days of cover, so cash is not trapped in excess. The problem is the opposite: stock covers just **7.5 days** of demand, **€5.63M** of sales were lost to empty shelves and the fill rate is **88.0%**. The reorder list is **56 product-warehouse lanes** long, **45 lanes are already empty**, and the two suppliers behind most of the suggested order are the least reliable ones.

---

## Key findings

| Finding | Number |
|---|---|
| Inventory value at 31 Dec 2025 | €696,556 |
| Excess stock above 45 days of cover | €26,311 (4% of value) |
| Days of cover | 7.5 days |
| Inventory turns (annualised) | 32.0x |
| Open purchase orders | €844K |
| Lost sales at selling price | €5,629,339 (12.0% of units) |
| Fill rate | 88.0% |
| Electronics share of lost sales | 57% (€3.20M) |
| Highest-lost month | November 2025 (about 22K lost units) |
| Lanes below reorder point | 56 of 225 orderable lanes |
| Lanes below safety stock / out of stock now | 24 / 45 |
| Suggested order | 8,930 units, €250,176 |
| Supplier OTIF (on time and in full) | 81.6% |
| Meridian Imports | 51.9% OTIF, +3.0 days vs contract, 42% of the suggested order |
| Pacific Link | 67.7% OTIF, 21.7-day average lead time |

A *lane* is one product at one warehouse. Figures are read from the report as it stands on 31 December 2025 and may differ slightly from rounded chart labels.

---

## Report pages and charts

Every page shares the same shell: a snapshot or period chip, a page navigator, four slicers (Date, Warehouse, Category, Supplier), a strip of six KPI cards and a left rail with a reset button and links.

### Page 1: Inventory & Cash
*Where is our cash tied up in stock?*

| Visual | Type | What it shows | How to read it |
|---|---|---|---|
| KPI cards | Card | Inventory value, excess stock value, days of cover, inventory turns, open PO value, suggested order value | The strip sizes the cash picture at a glance |
| Where is the cash? | Drill Down Donut PRO | Stock value by category | Electronics (38%) and Furniture (37%) hold three quarters of the cash |
| Which warehouses hold the cash? | Drill Down Map PRO | Stock value by warehouse location | Bigger bubbles mean more cash; Rhine Hub is the largest pocket |
| Inventory Value at month end | Column chart + Metric Selector | One metric by month, chosen with a field parameter | Switch between inventory value, excess, cover, open PO, lost revenue and fill rate |
| Warehouse × category | Matrix | Stock value as a colour-scaled heatmap | Darker red cells are the biggest cash concentrations |
| Healthy vs excess stock | Bar chart | Healthy and excess stock value by category, with product drill-down | Furniture carries most of the €26K excess; the largest single item is Foldaway Desk (SKU-020) |

### Page 2: Replenishment
*Which products should we reorder first?*

| Visual | Type | What it shows | How to read it |
|---|---|---|---|
| KPI cards | Card | Lanes below reorder point, lanes below safety stock, lanes out of stock, suggested order units and value, open PO units | The size of today's ordering job |
| Short of cover and losing sales | Drill Down Scatter PRO (bubbles) | Days of cover against fill rate, sized by stock value | Bottom-left means thin cover and poor availability, so reorder those first |
| Cash needed vs already on order | Drill Down Combo Bar PRO | Suggested order value next to open PO value by category | €250K still to order, €844K already on order |
| Suggested order value by … | Bar chart + Dimension Selector | The suggested order split by supplier, warehouse, category or subcategory | Meridian Imports (€105K) and Pacific Link (€91K) lead by supplier |
| Reorder first | Table | Every product-warehouse lane with priority, stock, open PO, reorder point, cover and suggested order | A priority flag and colour formatting guide the eye; work from the top |
| Who do we order from? | Drill Down Donut PRO | Share of the suggested order by supplier | Meridian Imports alone is 42% of the order |

### Page 3: Availability & Suppliers
*Are we serving demand, and can suppliers keep up?*

| Visual | Type | What it shows | How to read it |
|---|---|---|---|
| KPI cards | Card | Fill rate, lost revenue, stockout rate, OTIF, average receipt lead days, lead time vs contract | Overall service and delivery health |
| When does availability break? | Drill Down ZoomCharts time chart | Demand, sold and lost units by month, drilling to days | Lost units climb in the autumn peak, with November the highest |
| Which categories lose the most revenue? | Drill Down Combo Bar PRO | Lost revenue by category | Electronics loses €3.2M, more than the other three combined |
| Supplier scorecard | Matrix | Receipt lines, lead days, lead vs contract, on-time %, in-full % and OTIF % by supplier | Meridian Imports and Pacific Link sit at the bottom |
| Slow and unreliable suppliers | Drill Down Scatter PRO (bubbles) | Lead time against OTIF, sized by received units | Lower and further right is worse; CoreHouse Goods is the benchmark |

**Slicers on every page:** Date, Warehouse, Category and Supplier, synced across pages, plus a reset button.

---

## Dynamic titles and subtitles

Headlines are measures, so they update with the filters and state the point of each chart.

| Where | Example text |
|---|---|
| Page 1 subtitle | `€696,556 is tied up in stock; €26,311 (4%) sits above 45 days of cover.` |
| Donut subtitle | `€696,556 in stock | largest: Electronics (38%)` |
| Map subtitle | `Stock position as of 31 Dec 2025 | biggest cash pocket: Rhine Hub` |
| Healthy vs excess | `Excess is 4% of value | largest excess: Foldaway Desk - SKU-020` |
| Reorder table | `56 of 225 lanes need orders | 24 critical | order value €250,176` |
| Order donut | `Meridian Imports is 42% of the €250K suggested order` |
| Page 3 subtitle | `€5,629,339 of demand went unfilled (12.0% of units); fill rate is 88.0%.` |
| Supplier bubble | `Most reliable: CoreHouse Goods | weakest: Meridian Imports` |
| Period chip | `Period: 1 Jan 2025 – 31 Dec 2025` |
| Metric Selector chart title | `Inventory Value at month end` (changes with the selected metric) |
| Dimension Selector chart title | `Suggested order value by Supplier` (changes with the selected field) |

---

## Interactive controls

- **Metric Selector** (field parameter): Inventory Value, Excess Stock Value, Days of Cover, Open PO Value, Lost Revenue, Fill Rate.
- **Dimension Selector** (field parameter): Supplier, Warehouse, Category, Subcategory.
- **Excess Days** (numeric parameter, 15 to 120 days in steps of 5, default 45): redefines what counts as excess stock.
- **ZoomCharts drill-down** on the donuts, map, combo bar, bubbles and time chart, with zoom-out and reset controls.
- **Cross-filtering:** click a bar, slice, bubble or matrix cell to filter the rest of the page.

---

## Data model

Star schema with single-direction, one-to-many relationships from each dimension to the fact table. The fact table holds one row per day, product and warehouse for 2025 (48 products, 6 warehouses, 8 suppliers).

<img width="1101" height="690" alt="image" src="https://github.com/user-attachments/assets/c9f07bb3-5775-4fd5-a354-20683d7ed7db" />

--- 

| Relationship | From (many) | To (one) |
|---|---|---|
| `Fact_to_Date` | FactInventoryDaily[DateKey] | DimDate[DateKey] |
| `Fact_to_Product` | FactInventoryDaily[ProductKey] | DimProduct[ProductKey] |
| `Fact_to_Warehouse` | FactInventoryDaily[WarehouseKey] | DimWarehouse[WarehouseKey] |
| `Fact_to_Supplier` | FactInventoryDaily[SupplierKey] | DimSupplier[SupplierKey] |

**Supporting tables (no relationships):** `_Measures` (all measures), `Excess Days`, `Metric Selector` and `Dimension Selector`.

**Power Query:** column types set in every table, `OpeningUnits` removed from the fact table (redundant with `ClosingUnits`), and extra columns added to the dimensions (`MonthName`, `QuarterLabel`, `WeekdayNo`, a clean `ProductName` and `ProductLabel`).

**Helper tables**

```dax
Excess Days = GENERATESERIES ( 15, 120, 5 )

Metric Selector =
{
    ( "Inventory Value", NAMEOF ( '_Measures'[Inventory Value] ), 0 ),
    ( "Excess Stock Value", NAMEOF ( '_Measures'[Excess Stock Value] ), 1 ),
    ( "Days of Cover", NAMEOF ( '_Measures'[Days of Cover] ), 2 ),
    ( "Open PO Value", NAMEOF ( '_Measures'[Open PO Value] ), 3 ),
    ( "Lost Revenue", NAMEOF ( '_Measures'[Lost Revenue] ), 4 ),
    ( "Fill Rate", NAMEOF ( '_Measures'[Fill Rate] ), 5 )
}

Dimension Selector =
{
    ( "Supplier", NAMEOF ( 'DimSupplier'[Supplier] ), 0 ),
    ( "Warehouse", NAMEOF ( 'DimWarehouse'[Warehouse] ), 1 ),
    ( "Category", NAMEOF ( 'DimProduct'[Category] ), 2 ),
    ( "Subcategory", NAMEOF ( 'DimProduct'[Subcategory] ), 3 )
}
```

---

## Assumptions
These are my own modelling choices and can be changed:

- **Stock is a snapshot.** Closing stock, open POs and demand rate are never summed over time. Every stock measure takes the **last day in the selected date range**.
- **Excess stock** = units above `demand rate × threshold days` (default 45), valued at cost. The threshold is set by the Excess Days parameter.
- **Reorder point** = daily demand rate × (planned lead days + warehouse transit buffer) + safety stock.
- **Reorder trigger:** on hand plus open purchase orders is below the reorder point.
- **Suggested order** = the gap to an order-up-to level (reorder point plus review days of demand), rounded up to pack size and never below the minimum order quantity.
- **Only orderable lanes** (`IsOrderable = 1`) are counted for replenishment, so discontinued and not-yet-launched products are excluded.
- **Supplier measures** are weighted by receipt lines, because receipts exist only on delivery days.
- **Lost revenue** is valued at list price.

---

## Measures
All 70 measures live in the `_Measures` table and are organised in display folders. Click a folder to expand it.

<details>
<summary><b>📁 0 Helpers</b> (2)</summary>

| Measure | What it does |
|---|---|
| `Snapshot Date` | Last date in the current selection |
| `Excess Cover Threshold Days` | Days of cover above which stock counts as excess |

```dax
Snapshot Date = MAX ( DimDate[Date] )

Excess Cover Threshold Days = SELECTEDVALUE ( 'Excess Days'[Excess Days], 45 )
```

</details>

<details>
<summary><b>📁 1 Inventory & Cash</b> (12)</summary>

| Measure | What it does |
|---|---|
| `Stock Units` | Closing units on the snapshot date |
| `Inventory Value` | Stock at cost on the snapshot date |
| `Avg Inventory Value` | Average daily inventory value over the period |
| `Open PO Units` / `Open PO Value` | Units and cost on open purchase orders |
| `Avg Daily Demand (28d)` | Trailing 28-day demand per day |
| `Days of Cover` | Stock units divided by daily demand |
| `COGS` | Cost of goods sold |
| `Inventory Turns (annualised)` | COGS over average inventory, scaled to 365 days |
| `Excess Stock Value` | Stock above the cover threshold, at cost |
| `Excess % of Inventory` | Excess as a share of inventory value |
| `Healthy Stock Value` | Inventory value minus excess |

```dax
Stock Units =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    CALCULATE ( SUM ( FactInventoryDaily[ClosingUnits] ), DimDate[DateKey] = d )

Inventory Value =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    CALCULATE (
        SUMX ( FactInventoryDaily, FactInventoryDaily[ClosingUnits] * RELATED ( DimProduct[UnitCostEUR] ) ),
        DimDate[DateKey] = d
    )

Avg Inventory Value =
DIVIDE (
    SUMX ( FactInventoryDaily, FactInventoryDaily[ClosingUnits] * RELATED ( DimProduct[UnitCostEUR] ) ),
    DISTINCTCOUNT ( FactInventoryDaily[DateKey] )
)

Open PO Units =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    CALCULATE ( SUM ( FactInventoryDaily[OpenPOUnits] ), DimDate[DateKey] = d )

Open PO Value =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    CALCULATE (
        SUMX ( FactInventoryDaily, FactInventoryDaily[OpenPOUnits] * RELATED ( DimProduct[UnitCostEUR] ) ),
        DimDate[DateKey] = d
    )

Avg Daily Demand (28d) =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    CALCULATE ( SUM ( FactInventoryDaily[DemandRate28] ), DimDate[DateKey] = d )

Days of Cover = DIVIDE ( [Stock Units], [Avg Daily Demand (28d)] )

COGS = SUMX ( FactInventoryDaily, FactInventoryDaily[SoldUnits] * RELATED ( DimProduct[UnitCostEUR] ) )

Inventory Turns (annualised) =
DIVIDE ( [COGS], [Avg Inventory Value] ) * DIVIDE ( 365, DISTINCTCOUNT ( DimDate[DateKey] ) )

Excess Stock Value =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, DimDate[DateKey] = d ),
        MAX ( 0, FactInventoryDaily[ClosingUnits] - FactInventoryDaily[DemandRate28] * [Excess Cover Threshold Days] )
            * RELATED ( DimProduct[UnitCostEUR] )
    )

Excess % of Inventory = DIVIDE ( [Excess Stock Value], [Inventory Value] )

Healthy Stock Value = [Inventory Value] - [Excess Stock Value]
```

</details>

<details>
<summary><b>📁 2 Demand & Availability</b> (9)</summary>

| Measure | What it does |
|---|---|
| `Demand Units` | Units customers wanted |
| `Sold Units` | Units actually sold |
| `Lost Units` | Demand that could not be met |
| `Fill Rate` | Sold units as a share of demand |
| `Lost Sales %` | Lost units as a share of demand |
| `Lost Revenue` | Lost units at selling price |
| `Stockout Days` | Lane-days that ended with zero stock |
| `Stockout Rate` | Stockout days as a share of ranged lane-days |
| `Lanes Out of Stock Now` | Ranged lanes with zero stock on the snapshot date |

```dax
Demand Units = SUM ( FactInventoryDaily[DemandUnits] )

Sold Units = SUM ( FactInventoryDaily[SoldUnits] )

Lost Units = SUM ( FactInventoryDaily[LostUnits] )

Fill Rate = DIVIDE ( [Sold Units], [Demand Units] )

Lost Sales % = DIVIDE ( [Lost Units], [Demand Units] )

Lost Revenue = SUMX ( FactInventoryDaily, FactInventoryDaily[LostUnits] * RELATED ( DimProduct[UnitPriceEUR] ) )

Stockout Days =
CALCULATE (
    COUNTROWS ( FactInventoryDaily ),
    FactInventoryDaily[IsRanged] = 1,
    FactInventoryDaily[ClosingUnits] = 0
)

Stockout Rate =
DIVIDE (
    [Stockout Days],
    CALCULATE ( COUNTROWS ( FactInventoryDaily ), FactInventoryDaily[IsRanged] = 1 )
)

Lanes Out of Stock Now =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    CALCULATE (
        COUNTROWS ( FactInventoryDaily ),
        DimDate[DateKey] = d,
        FactInventoryDaily[IsRanged] = 1,
        FactInventoryDaily[ClosingUnits] = 0
    )
```

</details>

<details>
<summary><b>📁 3 Replenishment</b> (7)</summary>

| Measure | What it does |
|---|---|
| `Orderable Lanes` | Product-warehouse lanes that can be ordered |
| `Reorder Point Units` | Demand over lead time plus safety stock |
| `Lanes Below Reorder Point` | Lanes whose stock plus open POs is below the reorder point |
| `Lanes Below Safety Stock` | Lanes already under safety stock (critical) |
| `Suggested Order Units` | Order quantity, rounded to pack size and at least the MOQ |
| `Suggested Order Value` | Cash needed for the suggested orders |
| `Reorder Priority` | Sortable flag: Critical, Reorder now or OK |

```dax
Orderable Lanes =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    COUNTROWS (
        CALCULATETABLE ( FactInventoryDaily, DimDate[DateKey] = d, FactInventoryDaily[IsOrderable] = 1 )
    )

Reorder Point Units =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, DimDate[DateKey] = d, FactInventoryDaily[IsOrderable] = 1 ),
        FactInventoryDaily[DemandRate28]
            * ( FactInventoryDaily[PlannedLeadDays] + RELATED ( DimWarehouse[TransitBufferDays] ) )
            + FactInventoryDaily[SafetyStockUnits]
    )

Lanes Below Reorder Point =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, DimDate[DateKey] = d, FactInventoryDaily[IsOrderable] = 1 ),
        VAR Rop =
            FactInventoryDaily[DemandRate28]
                * ( FactInventoryDaily[PlannedLeadDays] + RELATED ( DimWarehouse[TransitBufferDays] ) )
                + FactInventoryDaily[SafetyStockUnits]
        RETURN
            IF ( FactInventoryDaily[ClosingUnits] + FactInventoryDaily[OpenPOUnits] < Rop, 1, 0 )
    )

Lanes Below Safety Stock =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, DimDate[DateKey] = d, FactInventoryDaily[IsOrderable] = 1 ),
        IF ( FactInventoryDaily[ClosingUnits] < FactInventoryDaily[SafetyStockUnits], 1, 0 )
    )

Suggested Order Units =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, DimDate[DateKey] = d, FactInventoryDaily[IsOrderable] = 1 ),
        VAR LeadDays = FactInventoryDaily[PlannedLeadDays] + RELATED ( DimWarehouse[TransitBufferDays] )
        VAR ReorderPoint = FactInventoryDaily[DemandRate28] * LeadDays + FactInventoryDaily[SafetyStockUnits]
        VAR TargetLevel =
            FactInventoryDaily[DemandRate28] * ( LeadDays + FactInventoryDaily[ReviewDays] )
                + FactInventoryDaily[SafetyStockUnits]
        VAR StockPosition = FactInventoryDaily[ClosingUnits] + FactInventoryDaily[OpenPOUnits]
        VAR PackUnits = RELATED ( DimProduct[PackSize] )
        VAR MinQty = RELATED ( DimProduct[MinOrderQty] )
        RETURN
            IF (
                StockPosition < ReorderPoint,
                MAX ( MinQty, CEILING ( TargetLevel - StockPosition, PackUnits ) ),
                0
            )
    )

Suggested Order Value =
VAR d = MAX ( DimDate[DateKey] )
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, DimDate[DateKey] = d, FactInventoryDaily[IsOrderable] = 1 ),
        VAR LeadDays = FactInventoryDaily[PlannedLeadDays] + RELATED ( DimWarehouse[TransitBufferDays] )
        VAR ReorderPoint = FactInventoryDaily[DemandRate28] * LeadDays + FactInventoryDaily[SafetyStockUnits]
        VAR TargetLevel =
            FactInventoryDaily[DemandRate28] * ( LeadDays + FactInventoryDaily[ReviewDays] )
                + FactInventoryDaily[SafetyStockUnits]
        VAR StockPosition = FactInventoryDaily[ClosingUnits] + FactInventoryDaily[OpenPOUnits]
        VAR PackUnits = RELATED ( DimProduct[PackSize] )
        VAR MinQty = RELATED ( DimProduct[MinOrderQty] )
        VAR OrderQty =
            IF (
                StockPosition < ReorderPoint,
                MAX ( MinQty, CEILING ( TargetLevel - StockPosition, PackUnits ) ),
                0
            )
        RETURN
            OrderQty * RELATED ( DimProduct[UnitCostEUR] )
    )

Reorder Priority =
IF (
    [Lanes Below Safety Stock] > 0,
    "1 - Critical",
    IF ( [Lanes Below Reorder Point] > 0, "2 - Reorder now", "3 - OK" )
)
```

</details>

<details>
<summary><b>📁 4 Supplier Performance</b> (7)</summary>

| Measure | What it does |
|---|---|
| `Receipt Lines` | Deliveries received |
| `Avg Receipt Lead Days` | Average actual lead time, weighted by receipt lines |
| `Avg Contract Lead Days` | Average contracted lead time, weighted by receipt lines |
| `Lead Time vs Contract (days)` | Positive means slower than contract |
| `On-Time %` | Share of deliveries on time |
| `In-Full %` | Share of deliveries complete |
| `OTIF %` | Share on time and in full |

```dax
Receipt Lines = SUM ( FactInventoryDaily[ReceiptLines] )

Avg Receipt Lead Days =
DIVIDE (
    SUMX ( FactInventoryDaily, FactInventoryDaily[ActualLeadDays] * FactInventoryDaily[ReceiptLines] ),
    [Receipt Lines]
)

Avg Contract Lead Days =
DIVIDE (
    SUMX ( FactInventoryDaily, RELATED ( DimSupplier[ContractLeadDays] ) * FactInventoryDaily[ReceiptLines] ),
    [Receipt Lines]
)

Lead Time vs Contract (days) = [Avg Receipt Lead Days] - [Avg Contract Lead Days]

On-Time % = DIVIDE ( SUM ( FactInventoryDaily[OnTimeReceiptLines] ), [Receipt Lines] )

In-Full % = DIVIDE ( SUM ( FactInventoryDaily[InFullReceiptLines] ), [Receipt Lines] )

OTIF % = DIVIDE ( SUM ( FactInventoryDaily[OTIFReceiptLines] ), [Receipt Lines] )
```

</details>

<details>
<summary><b>📁 5 Storytelling</b> (4)</summary>

```dax
Title - Snapshot = "Stock position as of " & FORMAT ( [Snapshot Date], "d mmm yyyy" )

Insight - Cash =
FORMAT ( [Inventory Value], "€#,0" ) & " is tied up in stock; "
    & FORMAT ( [Excess Stock Value], "€#,0" ) & " (" & FORMAT ( [Excess % of Inventory], "0%" )
    & ") sits above " & [Excess Cover Threshold Days] & " days of cover."

Insight - Lost Sales =
FORMAT ( [Lost Revenue], "€#,0" ) & " of demand went unfilled ("
    & FORMAT ( [Lost Sales %], "0.0%" ) & " of units); fill rate is "
    & FORMAT ( [Fill Rate], "0.0%" ) & "."

Insight - Supplier =
"Suppliers deliver in " & FORMAT ( [Avg Receipt Lead Days], "0.0" ) & " days on average, "
    & FORMAT ( [Lead Time vs Contract (days)], "+0.0;-0.0" ) & " vs contract, with "
    & FORMAT ( [OTIF %], "0%" ) & " OTIF."
```

</details>

<details>
<summary><b>📁 7 Chart Subtitles</b> (21)</summary>

| Measure | What it does |
|---|---|
| `Scope Label` | Describes the current warehouse, category, supplier and date selection |
| `Top Category by Value` / `Top Category Share` | Largest category by stock value and its share |
| `Top Warehouse by Value` | Largest cash pocket by warehouse |
| `Top Product by Excess` | Product with the most excess stock |
| `Top Category by Lost Revenue` | Category losing the most revenue |
| `Best Supplier OTIF` / `Weakest Supplier OTIF` | Most and least reliable supplier |
| `Sub - Heatmap` | Uses `Scope Label` |
| `Sub - Trend` | Scope plus a month-end note |
| `Sub - Bubble Cover` | How-to-read text for the cover bubble chart |
| `Sub - Time Series` | Scope plus fill rate |
| `Sub - Supplier Matrix` | Uses `Insight - Supplier` |

```dax
Scope Label =
VAR w =
    IF (
        ISFILTERED ( DimWarehouse[Warehouse] ),
        IF (
            COUNTROWS ( VALUES ( DimWarehouse[Warehouse] ) ) = 1,
            SELECTEDVALUE ( DimWarehouse[Warehouse] ),
            COUNTROWS ( VALUES ( DimWarehouse[Warehouse] ) ) & " warehouses"
        ),
        "All warehouses"
    )
VAR cat =
    IF (
        ISFILTERED ( DimProduct[Category] ),
        IF (
            COUNTROWS ( VALUES ( DimProduct[Category] ) ) = 1,
            SELECTEDVALUE ( DimProduct[Category] ),
            COUNTROWS ( VALUES ( DimProduct[Category] ) ) & " categories"
        ),
        "All categories"
    )
VAR sup =
    IF (
        ISFILTERED ( DimSupplier[Supplier] ),
        IF (
            COUNTROWS ( VALUES ( DimSupplier[Supplier] ) ) = 1,
            SELECTEDVALUE ( DimSupplier[Supplier] ),
            COUNTROWS ( VALUES ( DimSupplier[Supplier] ) ) & " suppliers"
        ),
        "All suppliers"
    )
VAR dt = FORMAT ( MIN ( DimDate[Date] ), "d mmm" ) & " - " & FORMAT ( MAX ( DimDate[Date] ), "d mmm yyyy" )
RETURN
    w & " | " & cat & " | " & sup & " | " & dt

Top Category by Value =
VAR t = TOPN ( 1, ALLSELECTED ( DimProduct[Category] ), [Inventory Value] )
RETURN
    MAXX ( t, DimProduct[Category] )

Top Category Share =
VAR cat = [Top Category by Value]
RETURN
    DIVIDE ( CALCULATE ( [Inventory Value], DimProduct[Category] = cat ), [Inventory Value] )

Top Warehouse by Value =
VAR t = TOPN ( 1, ALLSELECTED ( DimWarehouse[Warehouse] ), [Inventory Value] )
RETURN
    MAXX ( t, DimWarehouse[Warehouse] )

Top Product by Excess =
VAR t = TOPN ( 1, ALLSELECTED ( DimProduct[Product] ), [Excess Stock Value] )
RETURN
    MAXX ( t, DimProduct[Product] )

Top Category by Lost Revenue =
VAR t = TOPN ( 1, ALLSELECTED ( DimProduct[Category] ), [Lost Revenue] )
RETURN
    MAXX ( t, DimProduct[Category] )

Best Supplier OTIF =
VAR t = TOPN ( 1, ALLSELECTED ( DimSupplier[Supplier] ), [OTIF %], DESC )
RETURN
    MAXX ( t, DimSupplier[Supplier] )

Weakest Supplier OTIF =
VAR t = TOPN ( 1, ALLSELECTED ( DimSupplier[Supplier] ), [OTIF %], ASC )
RETURN
    MAXX ( t, DimSupplier[Supplier] )

Sub - Donut =
FORMAT ( [Inventory Value], "€#,0" ) & " in stock | largest: " & [Top Category by Value]
    & " (" & FORMAT ( [Top Category Share], "0%" ) & ")"

Sub - Map = [Title - Snapshot] & " | biggest cash pocket: " & [Top Warehouse by Value]

Sub - Trend = [Scope Label] & " | month-end values"

Sub - Top Products =
"Excess is " & FORMAT ( [Excess % of Inventory], "0%" ) & " of value | largest excess: " & [Top Product by Excess]

Sub - Heatmap = [Scope Label]

Sub - Priority Table =
[Lanes Below Reorder Point] & " of " & [Orderable Lanes] & " lanes need orders | "
    & [Lanes Below Safety Stock] & " critical | order value " & FORMAT ( [Suggested Order Value], "€#,0" )

Sub - Bubble Cover =
"Left = thin cover, low = poor fill rate. Bubble = stock value. Reorder the bottom-left first."

Sub - Time Series = [Scope Label] & " | fill rate " & FORMAT ( [Fill Rate], "0.0%" )

Sub - Lost Bar = FORMAT ( [Lost Revenue], "€#,0" ) & " lost | biggest gap: " & [Top Category by Lost Revenue]

Sub - Supplier Matrix = [Insight - Supplier]

Sub - Supplier Bubble = "Most reliable: " & [Best Supplier OTIF] & " | weakest: " & [Weakest Supplier OTIF]

Sub - Needed vs On Order =
"Still to order €" & FORMAT ( [Suggested Order Value] / 1000, "#,##0" ) & "K  |  already on order €"
    & FORMAT ( [Open PO Value] / 1000, "#,##0" ) & "K"

Sub - Order Donut =
VAR vTotal = [Suggested Order Value]
VAR vTable =
    ADDCOLUMNS ( VALUES ( DimSupplier[Supplier] ), "@Value", [Suggested Order Value] )
VAR vTopRow = TOPN ( 1, vTable, [@Value], DESC )
VAR vTopName = MAXX ( vTopRow, DimSupplier[Supplier] )
VAR vTopValue = MAXX ( vTopRow, [@Value] )
RETURN
    IF (
        vTotal = 0,
        "No reorders needed in this selection",
        vTopName & " is " & FORMAT ( DIVIDE ( vTopValue, vTotal ), "0%" ) & " of the €"
            & FORMAT ( vTotal / 1000, "#,##0" ) & "K suggested order"
    )
```

</details>

<details>
<summary><b>📁 8 Page Titles</b> (8)</summary>

| Measure | What it does |
|---|---|
| `Page Title - Cash` | "Where is our cash tied up in stock?" |
| `Page Title - Replenishment` | "Which products should we reorder first?" |
| `Page Title - Availability` | "Are we serving demand, and can suppliers keep up?" |
| `Page Subtitle - Cash` | Uses `Insight - Cash` |
| `Page Subtitle - Availability` | Uses `Insight - Lost Sales` |

```dax
Title - Trend =
VAR SelectedMetric = VALUES ( 'Metric Selector' )
RETURN
    IF (
        COUNTROWS ( SelectedMetric ) = 1,
        MAXX ( SelectedMetric, 'Metric Selector'[Metric Selector] ) & " at month end",
        "Trend at month end"
    )

Title - Dim Bar =
VAR SelectedDim = VALUES ( 'Dimension Selector' )
RETURN
    "Suggested order value by "
        & IF (
            COUNTROWS ( SelectedDim ) = 1,
            MAXX ( SelectedDim, 'Dimension Selector'[Dimension Selector] ),
            "Supplier"
        )

Title - Period =
VAR vMin = MIN ( DimDate[Date] )
VAR vMax = MAX ( DimDate[Date] )
RETURN
    "Period: " & FORMAT ( vMin, "d MMM yyyy" ) & " – " & FORMAT ( vMax, "d MMM yyyy" )
```

</details>

---

## Design and build techniques

- **Christmas theme:** a custom canvas background with snowfall and string lights, a deep green left rail, soft white cards, crimson as the accent and sage green as the secondary colour.
- **Colour logic:** red means cash, loss or risk; green means healthy stock and supply; sage marks the secondary series such as lost units.
- **1920 × 1080 layout** on an 8 px grid with 16 px gaps, a consistent KPI strip and a slicer strip on every page.
- **ZoomCharts Drill Down PRO** visuals (donut, map, combo bar, scatter, time chart) with native matrix, table and column charts where they read better.
- **Field parameters** (Metric Selector, Dimension Selector) and a numeric parameter (Excess Days) so the viewer can change the question without leaving the page.
- **Dynamic text:** every page and chart headline is a DAX measure.
- **TMDL view** to create relationships and organise measures into display folders.
- **Page navigator**, snapshot chip, reset button and rail links.

---

## Acknowledgements
Thank you to **ZoomCharts** for the challenge and the Drill Down PRO visuals.

#PowerBI #ZoomCharts #DAX #TMDL #InventoryOptimization
