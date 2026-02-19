# NYC Yellow Taxi 2025 Analysis using Rust and DataFusion

This project performs analytical processing on the NYC TLC Yellow Taxi Trip Records for the year 2025 using Rust and Apache DataFusion. The application loads all 2025 monthly Parquet files, registers them as a single logical table, and computes the required aggregations using both the DataFrame API and SQL API.

---

## Project Overview

- Loads all 12 NYC Yellow Taxi Parquet files for 2025  
- Registers data in DataFusion as a unified logical table  
- Performs required aggregations using DataFrame API and SQL  
- Prints results in a readable terminal format  
- Saves output screenshot in `screenshots/output.png`  

---

## Dataset Source

NYC TLC Trip Record Data  
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page  

Data Dictionary  
https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf  

---

## Data Setup

1. Download Yellow Taxi Parquet files for January–December 2025 from the TLC website.
2. Create a folder named `data` in the project directory.
3. Place all files inside the `data/` folder.

Expected filenames:

yellow_tripdata_2025-01.parquet  
yellow_tripdata_2025-02.parquet  
yellow_tripdata_2025-03.parquet  
...  
yellow_tripdata_2025-12.parquet  

 The `data/` folder is excluded using `.gitignore` and must NOT be uploaded to GitHub.

---

## How to Run

From the project root directory:

cargo run

The program automatically loads all Parquet files from the `data/` folder.

---

## Aggregations Implemented

### 1. Trips and Revenue by Month

Grouped by pickup month derived from `tpep_pickup_datetime`.

Computed:
- Trip count  
- Total revenue (SUM of `total_amount`)  
- Average fare (AVG of `fare_amount`)  

Sorted by month ascending.

Implemented using:
- DataFrame API  
- SQL API  

---

### 2. Tip Behavior by Payment Type

Grouped by `payment_type`.

Computed:
- Trip count  
- Average tip amount  
- Tip rate = SUM(`tip_amount`) / SUM(`total_amount`)  

Sorted by trip count descending.

Implemented using:
- DataFrame API  
- SQL API  

---

## Output

The output includes:

- Results from DataFrame API  
- Results from SQL API  
- Confirmation message:  
  All aggregations completed successfully.

### Screenshot

![NYC Yellow Taxi 2025 Output](screenshots/output.png)

---

## Repository Structure

yellow_taxi_datafusion/
│
├── data/              (ignored via .gitignore; not uploaded)  
├── screenshots/  
│   └── output.png  
├── src/  
│   └── main.rs  
├── .gitignore  
├── Cargo.toml  
└── README.md  

---
