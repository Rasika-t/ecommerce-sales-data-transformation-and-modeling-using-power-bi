# E-Commerce Sales Data Transformation & Modeling in Power BI

## Project Overview
This project demonstrates end-to-end data preparation, cleansing, transformation, aggregation, and relational data modeling using **Power BI Desktop** and **Power Query Editor**. Working with a multi-table e-commerce sales dataset, raw transactional CSV files are transformed into a clean, business-ready star/snowflake-style schema suitable for executive reporting and target-vs-actual analysis.

---

## Dataset Description
The project integrates three core datasets:
1. **`List of Orders.csv`**: Order-level header records (`Order ID`, `Order Date`, `CustomerName`, `City`, `State`).
2. **`Order Details.csv`**: Product-level line-item records (`Order ID`, `Category`, `Sub-Category`, `Quantity`, `Amount`, `Profit`).
3. **`Sales Target.csv`**: Monthly category-level sales benchmarks (`Category`, `Month of Order Date`, `Target`).

---

## Key Data Transformations (Power Query)
* **Data Import & Row Limiting:** Imported all three CSV sources into Power Query Editor and restricted `List of Orders` to the first 500 rows for focused analysis.
* **Data Type Standardization:** Formatted `Amount` and `Target` columns as **Fixed Decimal Number** for financial precision while preserving clean schema types across tables.
* **Text Formatting & Feature Engineering:**
  * Standardized `CustomerName` to **Proper Case** (*Capitalize Each Word*).
  * Merged `City` and `State` into a unified `Location` column (`City, State`).
  * Created a calculated **`Profit Margin`** column (`[Profit] / [Amount]`, formatted as a percentage).
  * Built a conditional **`Profit Status`** column categorizing line items into `Loss` (`Profit < 0`), `Break-Even` (`Profit = 0`), and `Profit` (`Profit > 0`).
* **Table Merging & Exploration:** Created a consolidated **`Orders Data`** query via a Left Outer Join between `List of Orders` and `Order Details` on `Order ID`, sorted descending by `Order Date`, and filtered for regional state analysis.

---

## Data Quality & Validation Strategy
* **Column Profiling:** Utilized Power Query *Column Quality*, *Column Distribution*, and *Column Profile* indicators to inspect validity, empty percentages, and value distributions across all tables.
* **Missing Value Handling:** Removed blank records and missing primary keys (`Order ID`) to protect referential integrity while retaining valid non-key fields.
* **Business-Logic Deduplication:** Removed duplicate `Order ID` rows from `List of Orders` to maintain a unique order-header grain, while intentionally retaining repeating `Order ID` rows in `Order Details` to preserve multi-item order lines.

---

## Grouping & Summary Aggregations
To compute key summary metrics without altering the base transactional tables used in the data model, duplicated queries were created and aggregated using **Group By**:
* **Order Count:** Row count per `Order ID` from `Order Details`.
* **Average Profit by Category:** Mean `Profit` grouped by `Category`.
* **Total Amount by Sub-Category:** Total `Amount` summed by `Sub-Category`.
* **Monthly Sales Target:** Total `Target` summed by `Month of Order Date` from `Sales Target`.

---

## Data Modeling & Relationships
In Power BI **Model View**, extraneous auto-detected links to isolated summary tables were removed to establish a clean, unambiguous schema:
* **`List of Orders` (1) $\leftrightarrow$ `Order Details` (\*)** on `Order ID`: Active **One-to-Many** relationship linking unique order headers to product line items.
* **`Order Details` (\*) $\leftrightarrow$ `Sales Target` (\*)** on `Category`: Active **Many-to-Many** relationship enabling category-level actual-vs-target evaluation.

---

## Repository Structure
```text
├── PowerBI_Assignment1_Data_Modeling.pbix   # Complete Power BI file with Power Query steps & Data Model
├── PowerBI_Assignment1_Documentation.pdf    # Visual walkthrough with screenshots & transformation logic
└── README.md                                # Project documentation
