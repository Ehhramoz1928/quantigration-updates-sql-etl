# Quantigration Updates SQL & ETL

This project documents the end-to-end creation, population, querying, maintenance, and export of the `QuantigrationUpdates` relational database in MySQL using Codio. Designed around an entity-relationship structure linking customers, orders, and return merchandise authorizations (RMA), the workflow demonstrates foundational database engineering and data manipulation skills across realistic operational datasets.

## Repository Contents

* `Project1_QuantigrationUpdates_SQL_Implementation.docx` — Full step-by-step project documentation with SQL commands, terminal screenshots, record counts, and result descriptions
* `README.md` — Project overview, architecture summary, and workflow highlights

## Database Schema & Relationships

* **Database:** `QuantigrationUpdates`
* **`Customers`:** Stores customer contact and address records (`CustomerID` primary key)
* **`Orders`:** Stores order records (`OrderID` primary key; `CustomerID` foreign key referencing `Customers`)
* **`RMA`:** Stores return merchandise authorization records (`RMAID` primary key; `OrderID` foreign key referencing `Orders`)

## Workflow & Key Operations

* **CSV Ingestion:** Loaded `customers.csv` (37,994 records), `orders.csv` (37,994 records), and `rma.csv` (38,162 records) using `LOAD DATA LOCAL INFILE` with comma field delimiters, quotation enclosures, and `\r\n` line terminators
* **Analytical & Filtered Queries:**
  * Counted **505** orders placed by customers in Framingham, Massachusetts using a `JOIN` between `Orders` and `Customers` with a `WHERE` clause
  * Selected **982** customer records located in Massachusetts
  * Counted **7** customer records located in Woonsocket, Rhode Island
* **Data Manipulation (CRUD):**
  * Inserted 4 new customer records (`100004`–`100007`) and 4 corresponding order records (`1204305`–`1204308`)
  * Checked and updated the RMA record for `OrderID = 5175` from `Pending` (`Awaiting customer Documentation`) to `Complete` (`Credit Customer Account`)
  * Deleted **596** RMA records where `Reason = 'Rejected'`
* **Schema Evolution & Export:**
  * Renamed the `Customers` table to `Collaborator` using `RENAME TABLE`
  * Exported all **37,998** records from `Orders` to `orders_export.csv` using `SELECT ... INTO OUTFILE`
```[cite: 1]

Save this inside your `quantigration-updates-sql-etl` folder alongside `Project1_QuantigrationUpdates_SQL_Implementation.docx`, and you're ready to commit and push to GitHub. Would you like me to create a standalone `.sql` script file for the folder as well?
