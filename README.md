# storeWise-Inventory-Analyzer-CradleToContract
Browser-based stores analyzer for SAP exports (MB51, MB52, ME2N). ABC/XYZ/FSN/VED, forecasts, min/max/reorder levels, excess stock and a material S&amp;OP plan. Runs offline, nothing uploaded. Part of CradleToContract.
# StoreWise: Inventory, Demand, S&OP and Procurement Analyzer

A single HTML file that turns raw SAP stores exports into stock policy, demand forecasts and a supply plan. It runs entirely in your browser. Files are never uploaded anywhere.

Part of **Procure with Purpose** by Sai Pavan Mudunuru, CPSM (CradleToContract).

## Why I built it
In a process plant, the stores ledger holds the answers to most inventory questions: what is moving, what is dead, what to reorder and what is sitting in excess. But the answers are spread across MB51, MB52, ME2N and the material master, and most plants compile them by hand in Excel. StoreWise puts them in one place.

## How this fits CradleToContract
Procurement does not start at the purchase order, and it does not end at the invoice. This portfolio follows one purchase from cradle to contract:

| Repo | Question it answers |
|---|---|
| Should-Cost Tool | What should this item cost, and what does it cost to own? |
| Bearing EPD (OpenLCA) | What is its carbon footprint across its life? |
| Bearing Social LCA | Who is affected along the way? |
| Supply Chain Risk (KNIME) | Which suppliers and routes can fail? |
| **StoreWise (this repo)** | **How much do we hold, when do we reorder, and what is sitting idle?** |

The first four help decide what to buy and from whom. StoreWise covers what happens after the order arrives, when stock either serves the plant or ties up cash.

## Inputs
| File | Typical source | Needed at least |
|---|---|---|
| Issues / consumption | SAP MB51 | Date, item, quantity |
| Stock on hand | SAP MB52 | Item, quantity |
| Purchase orders / receipts | SAP ME2N / ME2L | Item, order date, quantity |
| Item master (optional) | Material master extract | Item |

Only the issues file is required. Each extra file unlocks more tabs. Columns are recognised automatically, and you can correct the mapping before running.

## What it does
- **Classification:** ABC (value), XYZ (demand variability), FSN (movement), VED (criticality), HML (unit price).
- **Forecasting:** moving average, exponential smoothing, damped trend, seasonal smoothing, and Croston / Croston-SBA for intermittent demand. The method for each item is picked by testing on held-out months. Forecast error (WAPE) and bias are reported.
- **Stock policy:** minimum, maximum, reorder level, order quantity and danger level for every item, with the working shown. Intermittent items use an empirical lead-time demand distribution.
- **Non-moving and excess stock:** value, carrying cost and a suggested action.
- **Physical verification plan:** which items to count first.
- **S&OP (material side):** a month-by-month supply plan with planned orders, and a flag for orders that are already late. Capacity is not modelled.
- **Procurement:** vendor scorecard, actual lead time, OTIF and price variance, when a PO file is loaded.
- **Formula guide:** every figure has an (i) tooltip with its definition and formula.

## Screenshots

**The four SAP-style input files** (material master, MB51 issues, MB52 stock, ME2N purchase orders)

![Input files](01-data-files.png)

**Item lookup:** one material, with its classes, stock levels and the working behind each number

![Item lookup](02-item-lookup.png)

**Formula guide:** every figure in the tool has a one-line definition and a formula

![Formula guide](03-formula-guide.png)

All screenshots use generated sample data for a fertilizer plant. No company data is shown.

## How to use
1. Open `StoreWise.html` in a browser (Chrome or Edge).
2. Drop your files, check the column mapping, and click **Run analysis**.
3. Start with the Overview tab, then work through the others. Use **Export** to get the results in Excel.

Live version: *add your GitHub Pages link here after enabling Pages.*

## Honest limits
- Built and tested on generated data that follows standard SAP export structure. It has not yet been validated against a plant's full year of real data.
- It is decision support. Check the output against SAP before acting on it.
- S&OP covers materials only, not production capacity.
- Forecasts are statistical. They do not know about planned shutdowns or one-off projects.

## Tools
Plain HTML, CSS and JavaScript. SheetJS reads Excel files. No server, no tracking.

## Related repositories
- Should-Cost-Tool-Process-Industry
- Bearing_mock-epd-OpenLCA
- Bearing-Social-LCA-CradleToContract
- Supply-Chain-Risk-Analysis-KNIME

---
Built by Sai Pavan Mudunuru, CPSM · Deputy Manager, Procurement · [GitHub](https://github.com/SAIPAVAN1412DOT)
