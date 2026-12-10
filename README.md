# Mint Classics Warehouse Consolidation & Inventory Optimization

## Business Context & Decision
Mint Classics operates 4 warehouses (`A`, `B`, `C`, and `D`) storing 555,131 units across 110 model-vehicle products. Leadership is evaluating whether one warehouse can be closed to reduce fixed storage overhead without disrupting order fulfillment.

* **Core Decision:** Which warehouse should be nominated for closure, how can its stock be redistributed across the remaining sites, and which overstocked items should be discounted first to minimize transfer volume?
* **Northstar Metrics:** Total Inventory Units (`555.1K`), Gross Profit Share (`$3.83M` total), Reported Capacity Utilization (`%`), Customer Overlap (`%`), and Stock Coverage (`Months`).

---

## Executive Summary & Recommendations

| Priority | Action | Target Scope | Expected Impact & Next Step |
| :--- | :--- | :--- | :--- |
| **P0 (Pre-Closure)** | **Discount & Sell Down Overstock First** | Top 4 overstocked items in Warehouse D (`30,392` units) | Cuts relocation volume by **38.3%** (from `79,380` down to `48,988` units) before moving stock. |
| **P1 (Procurement)** | **Halt Reorders on High-Coverage SKUs** | Remaining high-coverage products in Warehouse D | Prevents fresh stock buildup while liquidation and transfer planning are underway. |
| **P2 (Operations)** | **Validate Physical Capacity & Relocate by Scale** | Warehouses A, B, and C | Confirm physical bay capacity and 24-hour shipping SLAs before executing transfers (`+15.7%` to `+19.4%` stock increase). |

---

## Deep-Dive Findings & Visual Evidence

### 1. Baseline Business Performance
Across 2003–2005, Mint Classics generated **$9.60M in revenue** and **$3.83M in gross profit** across **122 customers** and **110 products**, with recurring Q4 (November) seasonal demand spikes and top revenue concentration in the USA (`$3.27M`), Spain (`$1.10M`), and France (`$1.01M`).

<p align="center">
  <img src="Visualizations/01_Business_Overview.png" width="800" alt="Mint Classics Business Overview Dashboard" />
</p>

---

### 2. Warehouse Closure Feasibility & Scale-Based Relocation Plan
* **Why Warehouse D:** Warehouse D holds the smallest inventory footprint (**79,380 units**, 14.3% of total stock across 23 products) and contributes the lowest gross profit share (**19.01%**), while **100% of its 76 customers** already order from at least two other warehouses. *(Note: Warehouse C is a close secondary alternative at `19.27%` profit share if physical capacity audits favor C.)*
* **Simulated Relocation Impact:** Mapping Warehouse D's 23 products by `productScale` to receiving warehouses that already stock those scales distributes the transfer cleanly:
  * **Warehouse A** (`1:700`, `1:72`): `131,688` → `152,364` units (**+15.70%**)
  * **Warehouse B** (`1:18`, `1:12`): `219,183` → `253,613` units (**+15.71%**)
  * **Warehouse C** (`1:32`, `1:24`, `1:50`): `124,880` → `149,154` units (**+19.44%**)

<p align="center">
  <img src="Visualizations/02_Warehouse_Closure_Feasibility.png" width="800" alt="Warehouse Closure Feasibility and Relocation Dashboard" />
</p>

---

### 3. Pre-Closure Overstock Screening (Warehouse D)
Moving all 79,380 units immediately would transfer slow-moving stock onto Warehouses A, B, and C. Screening all 23 Warehouse D products by stock coverage and demand trends identifies **4 top overstocked items totaling 30,392 units (38.3% of Warehouse D inventory)**—led by *1950's Chicago Surface Lines Streetcar* (`8,601` units) and *1964 Mercedes Tour Bus* (`8,258` units)—that should be discounted and sold down on-site prior to closure.

<p align="center">
  <img src="Visualizations/03_Warehouse_D_Overstock_Screening.png" width="800" alt="Warehouse D Overstock Screening Dashboard" />
</p>

---

## Assumptions, Limitations & Technical Appendix
* **Analytical Scope:** Full MySQL data audit, CTEs, multi-table joins, and `CASE` screening queries are documented in [`Mint_Classic_Query_Script_Original_Version.sql`](./Mint_Classic_Query_Script_Original_Version.sql).
* **Key Caveats:** `warehousePctCap` (75% for D) lacks documented units/cubic volume; `products.warehouseCode` reflects inventory assignment rather than proven fulfillment origin; `orderDate` lacks timestamps to verify 24-hour shipping SLAs; and `productScale` serves as a simulation proxy rather than physical shelf dimensions.
