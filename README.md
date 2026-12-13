# Supply Chain & Inventory Performance Analysis

## Overview

This analysis looks at how well a business is managing its sales, inventory and supply chain operations. It examines revenue and profitability, how quickly inventory moves, where stock shortages occur, and how suppliers and warehouses perform. The aim is to understand what is working, where problems are emerging and which areas may need attention.

The analysis covers **January 2024 to December 2025**, with the final inventory snapshot dated **28 December 2025**. It is presented across three interactive Power BI report pages:

1. **Executive Overview** – revenue, gross profit, sales trends, sales channel contribution and product category performance.
2. **Inventory & Product Performance** – inventory value, turnover, days of inventory, stockout rates and products below reorder level.
3. **Supplier & Warehouse Performance** – supplier lead times and ratings, on-time delivery, delivery times and warehouse efficiency.

## Business Questions

- How have revenue and gross profit changed over the reporting period?
- Which sales channels and product categories contribute most to revenue and profit?
- Are inventory levels keeping pace with sales activity?
- Which product categories have the slowest inventory turnover or most frequent stockouts?
- Which products and warehouse locations are below their reorder levels?
- How do suppliers compare in terms of lead times and ratings?
- Which warehouses deliver orders most efficiently?
- Are there patterns between stock availability, cancellations and delivery delays?

## Key Performance Results

### Financial Performance

| Metric | Result |
|---|---:|
| Total Revenue | $18,168,934 |
| Cost of Goods Sold (COGS) | $12,172,881 |
| Gross Profit | $5,996,053 |
| Gross Margin | 33.00% |
| Revenue Growth (2025 vs. 2024) | 10.77% |
| Gross Profit Growth (2025 vs. 2024) | 16.08% |

Revenue increased from approximately **$8.62 million in 2024 to $9.55 million in 2025**. Gross profit grew even faster, and gross margin rose from **32.19% to 33.73%**.

Direct Sales generated 54.3% of total revenue and 54.0% of gross profit. Online and Marketplace had the stronger gross margins, at approximately 34%, while Retail Partner and Direct Sales recorded lower margins of 32.3%–32.8%.

Electronics contributed 17.5% of revenue but just 8.6% of gross profit. Its gross margin was 16.25%, considerably below the other categories. This makes product costs, pricing and discounting worth a closer look.

### Inventory & Product Performance

| Metric | Result |
|---|---:|
| Latest Inventory Value | $1,128,116 |
| Average Inventory Value | $1,248,414 |
| Inventory Turnover | 9.75x |
| Days of Inventory | 74.7 days |
| Overall Stockout Rate | 5.64% |
| Positions Below Reorder Level | 353 of 1,012 |

Inventory turnover improved from **4.47x in 2024 to 5.33x in 2025**, while days of inventory fell from 82.0 to 67.9 days. Inventory was moving faster in 2025.

However, the stockout rate went in the opposite direction, increasing from **5.16% to 6.13%**. Faster inventory movement did not necessarily mean better product availability.

At the latest snapshot, 353 of 1,012 product-warehouse positions (34.9%) were below their reorder levels. These positions covered 170 distinct products, and 102 had no closing stock.

There were also clear differences between product categories:

- **Tools & Hardware** had the fastest turnover at 11.97x and the lowest stockout rate at 4.26%.
- **Office Supplies** had the slowest turnover at 7.06x, the longest inventory holding period at 103.1 days and the highest stockout rate at 6.79%.
- **Health & Beauty** also had a relatively high stockout rate of 6.21%.

A closer look at slow-moving products identified 24 items with turnover below 5x. Together, they accounted for 10.8% of average inventory value but only 3.7% of COGS. This suggests that some inventory is tying up capital without contributing much to product costs sold.

### Supplier & Warehouse Performance

| Metric | Result |
|---|---:|
| On-Time Delivery | 84.32% |
| Average Delivery Days | 5.39 days |
| Average Supplier Rating | 4.37 / 5 |
| Average Supplier Lead Time | 21.95 days |

On-time delivery is measured using a seven-day threshold from the order date.

Delivery performance differed across warehouses. Chicago recorded an on-time delivery rate of 87.6%, compared with 75.2% for Columbus. Phoenix also recorded a relatively low rate of 79.5%. These differences point to areas where warehouse operations and stock allocation could be reviewed.

Delivery was also less reliable towards the end of the year. On-time delivery fell to **76.0% in November and 77.5% in December**, compared with approximately 85.0%–87.5% in the other months.

Suppliers with lead times of **4–12 days** were associated with 90.8% customer on-time delivery and a 3.9% stockout rate. By comparison, suppliers with lead times of **26–45 days** were associated with 79.2% customer on-time delivery and a 6.5% stockout rate.

These figures compare customer delivery and inventory outcomes for products linked to each supplier. They do not measure suppliers' actual inbound on-time delivery, as supplier delivery dates are not available.

## Additional Business Insights

### Stockouts and Cancellations

Order records associated with stockout weeks had a cancellation rate of 40.4%, compared with 1.5% in other weeks. Although these weeks accounted for only 9.1% of order lines, they represented 73.5% of all recorded cancellations.

The cancelled order value associated with these weeks was approximately **$685,327**.

This is a notable pattern, but it does not establish that stockouts caused the cancellations. The data does not include cancellation reasons.

### Seasonal Delivery Pressure

November and December had both lower on-time delivery rates and longer delivery times. Average delivery duration increased to 6.24 days in November and 6.08 days in December, compared with approximately 5.10–5.26 days in the other months.

This makes seasonal preparation important, particularly when planning stock levels and fulfilment capacity ahead of the final months of the year.

### Cross-Region Fulfilment

Approximately 61% of delivered orders were fulfilled outside the customer's region. These orders had an on-time delivery rate of 80.9% and an average delivery time of 6.01 days. Same-region fulfilment recorded 89.6% on-time delivery and an average of 4.42 days.

The difference suggests that where inventory is held, and how far it must travel to reach customers, are worth considering when reviewing fulfilment performance.

## Recommendations

1. **Prepare for peak season earlier.** Review demand and replenishment plans ahead of November and December, particularly for Electronics and Home & Kitchen.
2. **Address stock availability issues.** Investigate positions below reorder level, with attention to Columbus, Phoenix and Atlanta, as well as Office Supplies and Health & Beauty.
3. **Review slow-moving products.** Reconsider purchasing quantities and stock allocation for products with turnover below 5x, especially those holding a relatively large share of inventory value.
4. **Pay closer attention to long-lead-time suppliers.** Review suppliers such as Granite Imports, Dunmore Industries and Northgate Supply Co. Supplier scorecards, alternative sourcing and supplier-specific reorder points could help manage replenishment risk.
5. **Review warehouse and regional fulfilment.** Investigate why delivery results differ across warehouses and consider whether inventory can be positioned closer to customer demand.
6. **Look into the lower-margin areas.** Review product costs, pricing and discounts in Electronics, Retail Partner and Direct Sales to understand what is reducing their margins.

## Data Preparation

Power Query was used to clean and prepare the source tables before building the data model.

Key preparation steps included:

- Removing duplicate sales and inventory records.
- Standardising date formats and data types.
- Correcting invalid delivery dates.
- Standardising discount values and correcting negative quantities.
- Cleaning product categories, subcategories and sales channel labels.
- Handling missing values according to their intended use.
- Checking inventory quantities and validating table relationships.

## Data Model

The report uses a dimensional data model with two fact tables and five supporting dimension tables.

**Fact tables**

- FactSales
- FactInventory

**Dimension tables**

- DimDate
- DimProduct
- DimCustomer
- DimSupplier
- DimWarehouse

This structure supports analysis across sales, inventory, products, customers, suppliers, warehouses and time.

## Key Measures and Definitions

DAX measures were used to calculate the financial, inventory and operational metrics.

- **Revenue:** Quantity × Unit Price × (1 − Discount), excluding cancelled orders.
- **COGS:** Quantity × product unit cost, excluding cancelled orders.
- **Gross Profit:** Revenue − COGS.
- **Gross Margin:** Gross Profit ÷ Revenue.
- **Inventory Value:** Closing stock multiplied by product unit cost, using the relevant inventory snapshot.
- **Average Inventory Value:** Average inventory value across the available weekly snapshots in the selected period.
- **Inventory Turnover:** COGS ÷ Average Inventory Value.
- **Days of Inventory:** Average Inventory Value ÷ COGS × number of days in the selected period.
- **Stockout Rate:** Share of weekly product-warehouse records flagged for stockout.
- **On-Time Delivery:** Share of records with valid delivery dates completed within seven days.
- **Average Delivery Days:** Average elapsed days between order date and delivery date for qualifying delivered records.
- **Average Supplier Lead Time:** Average recorded supplier replenishment lead time in days.

Returned orders are included in revenue and COGS calculations. The available data does not provide enough refund or return-cost detail to calculate a separate return-adjusted financial result. Outbound shipping costs are also excluded from gross profit.

## Limitations

- Cancellation reasons are not available, so the reasons behind cancelled orders cannot be established.
- Original requested quantities are unavailable, making it difficult to quantify units lost through short-shipping.
- Supplier inbound delivery dates are unavailable, so supplier on-time delivery cannot be measured.
- On-order inventory quantities are unavailable. A position below reorder level may therefore already have replenishment in transit.
- Product unit costs are treated as static throughout the reporting period.
- The 2025 reporting period ends on 28 December 2025 and does not cover the full calendar year.
- Comparisons between groups show patterns in the data; they do not establish cause and effect.

## Tools & Technologies

- **Power BI Service:** Data modelling, DAX measures and interactive reporting.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Financial, inventory and operational calculations.
- **Dimensional Modelling:** Fact and dimension tables with defined relationships.

## Dashboard Preview

### Executive Overview

![Executive Overview](<Dashboard screenshots/Executive Overview.png>)

### Inventory & Product Performance

![Inventory & Product Performance](<Dashboard screenshots/Inventory and Product Performance.png>)

### Supplier & Warehouse Performance

![Supplier & Warehouse Performance](<Dashboard screenshots/Supplier and Warehouse Performance.png>)
