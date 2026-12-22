# Multi-Hub Logistics & Fleet Performance Analytics

Interactive Power BI report analyzing a 27,979-order pan-India logistics network across 6 hubs, 4 zones (West, North, South, East), 55 drivers, and 45 commercial vehicles (2023–2024)[cite: 12, 13, 14].

## Key Metrics
- **Total Orders:** 27,979 (27,727 Delivered | 252 Cancelled)[cite: 12, 13, 14]
- **On-Time Delivery (OTD %):** 79.60% (5,656 Delayed Deliveries)[cite: 12, 13, 14]
- **Avg Customer Satisfaction (CSAT):** 4.17 / 5.0[cite: 12, 14]
- **Avg Delivery Time:** 35.78 hrs | **Avg Hub Processing Time:** ~1.97 hrs[cite: 12, 14]
- **Fleet Maintenance Alert Rate:** 26.67% (12 of 45 vehicles)[cite: 12, 14]
- **Financials (INR):** ₹8.36 Cr Base Freight Cost | ₹43.33 L SLA Delay Penalty Loss | ₹2,987 Avg Cost/Order[cite: 13]

## Repository Structure
- `powerbi/` — `Multi_Hub_Logistics_Analytics.pbix` (4-page report with embedded data)[cite: 12, 13]
- `data/` — `Orders.csv`, `Hubs.csv`, `Drivers.csv`, `Vehicles.csv`, `Freight_Rates.csv`[cite: 13]
- `docs/` — `etl_and_dax_notes.md` (star schema, Power Query ETL steps, and DAX definitions)[cite: 12, 13]
- `scripts/` — Optional lookup and data-prep scripts[cite: 13]
- `screenshots/` — PNG captures of report pages, drill-through, and tooltips[cite: 12]

## Data Model & ETL Highlights
- **Star Schema:** `Hubs[Hub ID]`, `Drivers[DriverID]`, `Vehicles[Vehicle Code]`, and `Freight_Rates[Vehicle Type]` linked to `Orders` in 1-to-Many single-direction relationships, plus a dedicated Date table[cite: 12, 13, 14].
- **Cleaning & Audit Rules:** Full-dataset profiling in Power Query; blank `Delay Reason` values replaced with `"No Delay"`; cancelled-order delivery nulls preserved so averages stay unskewed; SLA/delay measures scoped to `Order Status = "Delivered"`[cite: 12, 13, 14].

## Setup & Refresh
- **View only:** Open `powerbi/Multi_Hub_Logistics_Analytics.pbix` in Power BI Desktop (data is embedded)[cite: 12, 13].
- **To refresh:** Place all 5 CSVs from `data/` in one local folder, then update source paths under **Home → Transform data → Data source settings**[cite: 12, 13].

## Presentation Video
https://drive.google.com/file/d/1CiHcZ05i68kl9szlRoBaThJwayZb1r6F/view?usp=drive_link
