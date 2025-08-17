# Customer 360 Data Integration

This project implements a complete data integration pipeline to build a **360‑degree view of customers** by combining information from multiple sources—online purchases, in‑store transactions, loyalty programs and customer service interactions.  The solution follows a **Bronze → Silver → Gold** architecture on Azure and exposes analytic views and dashboards that enable data‑driven decision making.

## Goals

* Create a unified dataset that links every customer to their transactions, loyalty status, and service history.
* Clean and deduplicate raw CSV files using **Azure Synapse Data Flow** and store the curated data in **Azure SQL Database**.
* Build analytic **views** that provide actionable metrics such as average order values, customer segments, peak shopping times and agent performance.
* Visualize the results in **Power BI** to identify trends (e.g. peak shopping days and high‑value customers).

## Data Sources

Nine CSV files serve as the raw (“Bronze”) layer.  Each file contains one entity:

| File | Description |
| --- | --- |
| `Customers.csv` | Customer profiles (ID, name, email, address) |
| `Products.csv` | Product catalog (ID, name, category, price) |
| `Stores.csv` | Store information (ID, location, manager, hours) |
| `Agents.csv` | Customer service agents (ID, name, department, shift) |
| `OnlineTransactions.csv` | E‑commerce orders (order ID, customer, product, timestamp, payment method, amount) |
| `InStoreTransactions.csv` | Point‑of‑sale transactions (transaction ID, customer, store, timestamp, payment method, amount) |
| `CustomerServiceInteractions.csv` | Support cases (interaction ID, customer, agent, issue type, resolution status) |
| `LoyaltyAccounts.csv` | Loyalty accounts (loyalty ID, customer, points earned, tier level, join date) |
| `LoyaltyTransactions.csv` | Loyalty point changes (loyalty ID, timestamp, points change, reason) |

These files are first uploaded to a **Bronze** container in **Azure Data Lake Storage Gen 2**.

## Pipeline Steps

1. **Ingest data (Bronze layer)** – Raw CSVs are loaded into ADLS Gen 2.  The `Table_creation.sql` script defines the relational schema in Azure SQL Database, establishing primary and foreign keys between entities.

2. **Clean and transform (Silver layer)** – Azure Synapse Data Flows read the Bronze data and perform:
   * **Filtering** to remove rows with null primary keys (e.g. `CustomerID` or `ProductID`).
   * **Deduplication** using aggregation (grouping by key and taking the latest values) to resolve duplicates.
   * **Type conversions** (e.g. string → date) and standardization of column names.
   * Writing the curated tables into SQL tables (`Customers`, `Products`, `Stores`, `Agents`, `OnlineTransactions`, `InStoreTransactions`, `CustomerServiceInteractions`, `LoyaltyAccounts`, `LoyaltyTransactions`).

3. **Analytics (Gold layer)** – SQL views are created to enable business insights.  Four key views are provided:

   * **Average Order Value** (`Average Order Value view.sql`) – Calculates the mean spend per product and store by dividing total order amounts by the number of orders, joining `OnlineTransactions` with `Products`, `InStoreTransactions` and `Stores`.
   * **Customer Segmentation** (`Customer Segmentation view.sql`) – Groups customers into segments (e.g. high‑value, one‑time buyer, loyalty champion) based on total spend, order count and loyalty tier.  It joins `Customers`, `OnlineTransactions` and `LoyaltyAccounts`.
   * **Peak Days and Hours** (`Peak Days and Hours view.sql`) – Identifies the busiest times by day of week and hour for both online and in‑store channels.  It unions aggregated counts from `OnlineTransactions` and `InStoreTransactions`.
   * **Agent Performance** (`Agent Performance view.sql`) – Measures support productivity by counting total interactions and resolved cases per agent using `CustomerServiceInteractions` and `Agents`.

## Usage

To reproduce or adapt this project:

1. **Provision Azure resources** – Deploy an ADLS Gen 2 storage account and an Azure SQL Database (or Synapse dedicated pool).  Create the database tables using `Table_creation.sql`.
2. **Upload raw data** – Upload the nine CSV files into a Bronze folder in your data lake.
3. **Configure Synapse Data Flows** – Use data flows to ingest the Bronze files, apply filtering and deduplication, and write to the SQL tables (Silver layer).  The cleaning logic described in the `Customer 360 Data Integration Project_03_sapana_patel.pdf` report can serve as a guide.
4. **Create analytic views** – Execute the four view scripts to materialize the Gold layer.
5. **Explore in Power BI** – Connect Power BI to the database and build reports to visualize customer segments, peak shopping times and agent performance.

## Files in this repository

| File | Description |
| --- | --- |
| `Agents.csv`, `Customers.csv`, …, `Stores.csv` | Raw source data (Bronze layer) |
| `Table_creation.sql` | DDL for creating the nine normalized tables in SQL |
| `Average Order Value view.sql` | SQL view computing average spend per product and location |
| `Customer Segmentation view.sql` | SQL view categorizing customers by spend, frequency and loyalty |
| `Peak Days and Hours view.sql` | SQL view showing busiest shopping times across channels |
| `Agent Performance view.sql` | SQL view measuring support agent workload and resolution rate |
| `Customer 360 Data Integration Project_03_sapana_patel.pdf` | Detailed project report describing the pipeline architecture, data flows and example Power BI visuals |

## Insights and Observations

- **Peak activity days** – According to the report, Wednesdays and Tuesdays show the highest transaction volumes, while weekends (Friday to Sunday) are comparatively quiet.
- **Customer segmentation** – Grouping customers by spend and order frequency reveals high‑value segments as well as occasional shoppers, providing a basis for targeted marketing strategies.
- **Agent performance** – Counting total vs. resolved cases per agent allows managers to identify high performers and those requiring support.

## License

This repository is provided for educational purposes.  You are welcome to adapt it for your own learning or demonstration projects.