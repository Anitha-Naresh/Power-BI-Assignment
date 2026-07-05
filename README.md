Project Overview

This project demonstrates the process of importing, transforming, cleaning, aggregating, and modeling data in Power BI using three datasets:

List of Orders.csv
Order Details.csv
Sales Target.csv

The objective was to prepare the data for analysis, improve data quality, create meaningful business metrics, and establish relationships between datasets for reporting and visualization.
1. Data Import

The following datasets were imported into Power BI:

List of Orders.csv
Order Details.csv
Sales Target.csv

All datasets were opened and transformed using the Power Query Editor through the Transform Data option.

2. Row Limiting and Data Type Transformation

The following transformations were applied:

List of Orders
Limited the dataset to the first 500 rows.
Converted the Order Date column to the Date data type.
Order Details and Sales Target
Converted the Amount column to Fixed Decimal Number.
Converted the Target column to Fixed Decimal Number.

These transformations ensured consistency and accuracy for further analysis.

3. Text Formatting

To maintain consistency in customer names:

The CustomerName column was transformed to Proper Case.

Example:

john doe → John Doe
SARAH SMITH → Sarah Smith
4. Column Creation
Location Column

A new column named Location was created by merging:

City
State

Format used:

City, State

Example:

Chennai, Tamil Nadu
Bengaluru, Karnataka
Profit Margin Column

A custom column named Profit Margin was created using:

Profit ÷ Amount

The result was formatted as a percentage to indicate profitability for each order.

5. Conditional Column

A new conditional column named Profit Status was created using the following business rules:

Condition	Output
Profit < 0	Loss
Profit = 0	Break-Even
Profit > 0	Profit

This classification enables quick identification of profitable and non-profitable transactions.
6. Data Merging (Joins)

The following tables were merged:

List of Orders + Order Details

Join Key:

Order ID

Output Table:

Orders Data

This merge combined order-level information with transaction-level details, creating a consolidated dataset for analysis.

7. Handling Missing Data and Duplicate Data
Missing Values

All tables were analyzed using:

Column Quality
Column Distribution
Column Profile

Appropriate strategies were applied based on business requirements:

Missing numeric values were reviewed and replaced where appropriate.
Missing non-critical values were retained when they did not impact analysis.
Records with critical missing information were flagged for review or removal.
Duplicate Records

Duplicate rows were identified using Power Query's duplicate detection features.

Business Logic Applied:

Exact duplicate records were removed.
Valid duplicate Order IDs representing multiple products within the same order were retained.
Any conflicting duplicate records would require source-data validation before removal.
8. Sorting and Filtering
Sorting

The Orders Data table was sorted by:

Order Date (Descending)

This ensured that the most recent transactions appeared first.

Filtering

Filters were applied to analyze records from a specific state:

Example:

Tamil Nadu

This enabled regional analysis of order performance.

9. Grouping and Aggregating Data
Order Details (Duplicated Table)

The duplicated Order Details table was used to calculate:

Count of Order ID
Average Profit by Category
Total Amount by Sub-Category

These aggregations provided insights into category performance and sales distribution.

Sales Target (Duplicated Table)

The duplicated Sales Target table was grouped by:

Month of Order Date

Aggregation Performed:

Total Target by Month

This enabled monthly target tracking and comparison.

10. Data Modeling

Relationships were established in Model View as follows:

Relationship 1

Table 1:

List of Orders

Table 2:

Order Details

Key:

Order ID

Relationship Type:

One-to-Many
Relationship 2

Table 1:

Order Details

Table 2:

Sales Target

Key:

Category

Relationship Type:

One-to-Many
