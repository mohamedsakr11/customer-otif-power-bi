# Customer OTIF Dashboard | Oracle Fusion ERP → Power BI

An end-to-end customer OTIF (On-Time In-Full) solution, from Oracle Fusion ERP through OCI and Oracle Autonomous Data Warehouse to Power BI. It tracks whether sales orders reach customers on time and in full across five sites and eight customer classes for a lubricants manufacturer.

> All data is fictional and used for demonstration only.

![OTIF Performance Overview](customer-otif-power-bi/images/01-otif-overview.png)

## Business problem
Late or short shipments to distributors, fleets, exporters and government customers damage service levels and put contracts at risk. This solution answers three questions for the sales and logistics teams:

1. What share of customer orders ship on time and in full?
2. Which sites and customer classes fail most often?
3. Which specific order lines failed, and was the cause timing, quantity, or both?

## Architecture

```mermaid
flowchart LR
    A["Oracle Fusion ERP<br/>Order Management and Shipping"] -->|BICC extracts| B["OCI Object Storage"]
    B -->|OIC ETL/ELT| C["ADW<br/>Staging layer"]
    C -->|SQL joins and calculations| D["ADW<br/>Data Mart"]
    D --> E["Power BI<br/>Customer OTIF report"]
```

### Data pipeline
1. **Extract:** BI Cloud Connector (BICC) runs scheduled extracts of Fusion ERP data (sales orders, order lines, shipments, customers, items, organizations) to OCI Object Storage.
2. **Load:** Oracle Integration Cloud (OIC), the primary ETL/ELT tool, picks up the extract files and loads them into staging tables in Oracle Autonomous Data Warehouse (ADW).
3. **Transform:** SQL in ADW joins orders to shipments and calculates the On-Time, In-Full and OTIF result for every order line.
4. **Model:** Results are published to a reporting-ready data mart in the data warehouse.
5. **Report:** Power BI connects to the data mart for visuals, DAX measures and interactivity.

### Tech stack

| Layer | Tool | Role |
|---|---|---|
| Source | Oracle Fusion Cloud ERP | Sales order and shipping transactions |
| Extraction | BI Cloud Connector (BICC) | Scheduled data extracts to OCI |
| Storage | OCI Object Storage | Landing zone for extract files |
| ETL/ELT | Oracle Integration Cloud (OIC) | Orchestrates loads into the warehouse |
| Staging | Oracle Autonomous Data Warehouse (ADW) | Raw staging tables |
| Transformation | SQL in ADW | Joins and OTIF calculations |
| Data mart | ADW | Fact and dimension tables for reporting |
| Reporting | Power BI (Power Query, DAX) | Dashboard and measures |

**Design choice:** Heavy joins and business logic run in the database rather than in Power BI. This keeps the Power BI model light, fast to refresh, and ensures every tool reading the data mart gets the same OTIF results.

## Headline results

| KPI | Value |
|---|---|
| Total orders | 1,000 |
| Passed orders | 767 |
| Failed orders | 233 |
| OTIF pass rate | 76.7% |
| Organizations | 5 |
| Customer classes | 8 |

### Key insights
- **The problem is process-wide, not site-specific:** all five organizations fall between 75.8% (Harbor Blending Plant) and 78.4% (East Coast Warehouse).
- **Customer class shows a wider gap:** Retail (86.2%) and Distributors (80.7%) perform best, while Government (72.8%) and Industrial (73.9%) are lowest.
- **Export is the biggest improvement lever:** it is the largest class (294 orders, nearly 30% of volume) and sits below average at 75.2%.

## Report pages

### 1. OTIF Performance Overview
KPI cards, an OTIF pass-rate gauge, orders by organization and by customer class (bars for order count, line for pass rate), and summary tables with pass rates shaded by performance.

### 2. Order Line Details
Every order line with its customer, order and line number, item, packaging and product class, organization, quantities, dates and OTIF flags. Filter by OTIF result, On Time, In Full and order line status.

![Order Line Details](customer-otif-power-bi/images/02-order-line-details.png)

## KPI definitions

| Measure | Definition |
|---|---|
| On-Time | Order line shipped on or before its max promise date |
| In-Full | Shipped quantity meets the ordered quantity |
| Passed Orders | Orders that pass both On-Time and In-Full |
| Failed Orders | Total orders minus passed orders |
| OTIF Pass Rate | Passed orders ÷ total orders |

## Report features
- Side navigation between pages
- Business Unit, Organization and Customer Class slicers synced across pages
- Timeline slicers for shipment date and max promise date
- Extra filters in the Filters pane: packing type, target days, item, customer and OTIF balance
- Combo charts showing order volume and pass rate together
- Conditional formatting that shades pass rates (darker green = higher)

## Repository contents

```
customer-otif-power-bi/
├── README.md
├── Customer_OTIF.pbix
├── Customer_OTIF.pdf
└── images/
    ├── 01-otif-overview.png
    └── 02-order-line-details.png
```

## Tools & Skills

- **Oracle Fusion Cloud ERP:** understanding of order-to-cash source data, including sales orders, order lines, shipments, customers, items and organizations
- **BI Cloud Connector (BICC):** scheduled extracts from Fusion ERP to OCI Object Storage
- **Oracle Integration Cloud (OIC):** building scheduled integrations to extract and load ERP data
- **Oracle Autonomous Data Warehouse (ADW):** staging, data mart design, SQL-based calculations, and business-rule logic (On-Time, In-Full and OTIF flags)
- **Power BI Desktop:** report design, page navigation, timeline slicers, and slicers synced across pages
- **Power Query:** data shaping and transformation
- **Data modeling:** relationships between order line facts and customer, item, organization and date dimensions
- **DAX:** pass-rate measures by organization and customer class, and KPI cards

## Related project
[Supplier OTIF Dashboard](https://github.com/your-username/supplier-otif-power-bi): the inbound side of the same supply chain, measuring packaging supplier deliveries.

## Contact

**Mohamed Ashraf Sakr**, Data Engineer

- LinkedIn: [linkedin.com/in/mohamed-sakr-2799182bb](https://www.linkedin.com/in/mohamed-sakr-2799182bb/)
- Email: [mohamed-sakr11@outlook.com](mailto:mohamed-sakr11@outlook.com)
