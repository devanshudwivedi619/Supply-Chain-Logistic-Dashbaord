# Supply Chain & Logistics Analytics Dashboard

An interactive Power BI dashboard for exploring procurement, purchase-order performance, shipment distribution, inventory status, and logistics costs using a realistic practice dataset.

> **Project type:** Portfolio / practice project  
> **Primary tool:** Microsoft Power BI  
> **Source file:** Excel practice dataset  
> **Data disclaimer:** This is an independent analytics project built with practice data. It is not an official MAHLE system, company deployment, or representation of confidential MAHLE data.

## Dashboard Preview

![Supply Chain and Logistics Dashboard](Supply%20Chain%20%26%20Logistic%20Analytics.png)

## Project Overview

The dashboard brings several supply-chain and logistics views together in one report. It is designed to help a viewer explore purchase-order value, PO status, on-time delivery comparison, shipment distribution by region, material stock status, and freight cost by logistics type.

The report includes six headline KPI cards, five visible slicers, and seven visualisations.

## KPI Snapshot

The following values are displayed on the dashboard screenshot:

| KPI | Displayed value |
|---|---:|
| Total Purchase Orders | 2K |
| Total PO Value (Cr) | ₹712.443 |
| PO Fill Rate | 69.47% |
| Active Suppliers | 87 |
| Inventory Value (Cr) | ₹409.2606 |
| Low Stock Items | 245 |

These are the values visible in the published dashboard image. They should be interpreted in the context of the included practice dataset and current report filters.

## Dashboard Filters

The report screenshot shows these slicers:

- Date
- PO Status
- Customer Region
- Logistics
- Stock Status

The slicers are provided to support focused exploration of the report. Their behaviour should be tested in Power BI after opening the PBIX file.

## Visualisations

### 1. Total PO Value Trend

A line chart showing the trend in purchase-order value over time.

![Total PO Value Trend](Total%20PO%20Value%20Trend.png)

### 2. On-Time Delivery (OTD) Comparison

A comparison of the on-time-delivery measure for Inbound and Outbound logistics.

![OTD Comparison](OTD%20Comparison%20%25.png)

### 3. Purchase Orders by Status

A donut chart showing the distribution of purchase orders by status.

![Purchase Orders by Status](Count%20of%20PO_ID%20BY%20PO%20status.png)

The visible screenshot shows:
- Closed: 1.12K (56.2%)
- Partially Received: 0.42K (21.05%)
- Open: 0.36K (17.95%)
- Cancelled: 0.10K (4.8%)

### 4. Shipments by Customer Region

A regional view of shipment counts.

![Shipments by Region](Count%20of%20Shipment%20by%20Region.png)

The visible screenshot shows a total of approximately 1.6K shipments, distributed as:
- North: 327 (20.44%)
- Central: 326 (20.38%)
- South: 326 (20.38%)
- West: 315 (19.69%)
- East: 306 (19.13%)

### 5. Materials by Stock Status

A chart comparing material counts across the stock-status categories shown in the report.

![Materials by Stock Status](Count%20of%20Material%20By%20Stock.png)

### 6. Purchase Order Status Trend

A time-based view of purchase-order counts split by PO status.

![Purchase Order Status Trend](Count%20of%20PO_ID%20BY%20Year-month%20BY%20Po%20Status.png)

### 7. Freight Cost by Logistics Type

A comparison of freight cost for Inbound and Outbound logistics.

![Freight Cost Comparison](Freight%20Cost%20Comparison%20Logistic.png)

## Key Observations from the Dashboard

- Closed purchase orders form the largest visible PO-status segment at 56.2%.
- Partially received orders account for 21.05% of the displayed PO-status distribution.
- The shipment distribution is relatively even across the five displayed regions; each region contributes approximately 19–20%.
- The freight-cost visual shows a higher displayed total for Outbound than Inbound logistics.
- The dashboard displays 245 low-stock items and an inventory value KPI of ₹409.2606 Cr.

These are observations from the dashboard screenshots, not independently validated operational findings. They should not be treated as actual company performance conclusions.

## Files in This Repository

| File | Purpose |
|---|---|
| `Supply Chain And Logistic Dashbaord.pbix` | Power BI report file |
| `MAHLE_Supply_Chain_Realistic_Practice_Dataset.xlsx` | Excel practice dataset |
| `Supply Chain & Logistic Analytics.png` | Main dashboard screenshot |
| `Total PO Value Trend.png` | Purchase-order value trend |
| `OTD Comparison %.png` | Inbound vs Outbound OTD visual |
| `Count of PO_ID BY PO status.png` | Purchase orders by status |
| `Count of Shipment by Region.png` | Shipments by region |
| `Count of Material By Stock.png` | Materials by stock status |
| `Count of PO_ID BY Year-month BY Po Status.png` | PO status trend |
| `Freight Cost Comparison Logistic.png` | Freight cost comparison |

## Tools

- **Microsoft Power BI** — dashboard and data visualisation
- **Microsoft Excel** — supplied practice dataset

The repository contains the PBIX and Excel files. The exact workbook sheet structure, Power Query steps, model relationships, and DAX definitions have not been documented here because they have not been independently verified from the source files.

## How to View the Project

1. Download or clone this repository.
2. Open `Supply Chain And Logistic Dashbaord.pbix` in Microsoft Power BI Desktop.
3. If Power BI prompts for a data-source location, point it to the included Excel workbook and follow the prompts.
4. Review the report pages and test the available slicers.
5. Use the PNG screenshots above for a quick preview without opening Power BI.

## Data and Reporting Notes

- The Excel file is identified as a realistic practice dataset; this README does not claim that it is official company data.
- KPI values and category breakdowns above are transcribed from the dashboard screenshots.
- The OTD visual and some count-based visuals show axis labels with an apparent formatting issue (for example, percentage/count axes displayed with a `bn` suffix). Verify and correct the formatting in Power BI before using those visuals for precise interpretation.
- Exact source row counts, workbook sheet names, cleaning operations, relationship cardinalities, and DAX formulas are intentionally not stated until they can be checked directly in the workbook and PBIX.

## Potential Improvements

- Correct number formats and axis units across all visuals.
- Add clear definitions and tooltips for each KPI, especially PO Fill Rate and OTD.
- Document the actual data model and important DAX measures.
- Validate totals against the source workbook and add data-quality checks.
- Add a concise business summary that updates with report filters.

## About

**Devanshu Dwivedi**

- GitHub: [devanshudwivedi619](https://github.com/devanshudwivedi619)
- LinkedIn: [Devanshu Dwivedi](https://www.linkedin.com/in/devanshu-dwivedi-403783371/)
