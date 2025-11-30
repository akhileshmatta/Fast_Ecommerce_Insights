# Consumer Buying Patterns Analysis (PySpark)

This project analyzes consumer buying patterns on quick commerce platforms using a PySpark data engineering pipeline. It processes raw user and order data to generate insights on product preferences, demographics, geography, and time-based trends.

## Project Overview

*   **Goal**: Analyze buying behavior across demographics, locations, and time.
*   **Tech Stack**: **Databricks** (PySpark), **Power BI**.
*   **Input Data**: `raw_user_data.csv`, `raw_orders.csv`.
*   **Output**: Aggregated CSV files and an interactive Power BI Dashboard (`consumer_buying_pattern_dashboard.pbix`).

## Implementation Steps

The analysis is implemented in `Fast_Ecommerce.ipynb` following these key steps:

### 1. Data Ingestion & Schema Definition
*   Initialized a SparkSession.
*   Defined explicit schemas for `raw_user_data` and `raw_orders` to ensure data type correctness.
*   Loaded data from CSVs, handling special characters (quotes) in JSON columns.

### 2. Data Cleaning & Transformation
*   **User Data**:
    *   Standardized `user_id` (Trim & Uppercase) for reliable joining.
    *   Normalized `gender` (Mapped 'm', 'male' -> 'Male', etc.).
    *   Calculated `age` from `birthdate` and categorized users into **Age Groups** (Gen Z, Millennial, Gen X, Boomer).
*   **Order Data**:
    *   Parsed `location_string` using Regex to extract **City** and **Tier** (e.g., "Delhi-Tier1" -> City: Delhi, Tier: Tier 1).
    *   Cleaned `order_value` by removing currency symbols ("Rs.") and casting to Double.

### 3. Advanced JSON Parsing
*   The `items_json` column contained inconsistent keys (e.g., `qty` vs `quantity`).
*   **Strategy**:
    *   Defined a superset schema covering all possible keys.
    *   Parsed the JSON string into an Array of Structs.
    *   **Exploded** the array to create one row per item.
    *   Used `coalesce()` to merge inconsistent keys into standard columns (`product_id`, `category`, `quantity`, `price`).

### 4. Data Integration
*   Performed a **Left Join** between Orders and Users on `user_id`.
*   Ensured all orders are retained even if user demographic data is missing (handled as "Unknown").

### 5. Aggregation & Insights
Generated four key insight tables:
1.  **Product Trends**: Total revenue and units sold per category.
2.  **Demographic Trends**: Spending patterns by Age Group and Gender.
3.  **Geographic Trends**: Revenue distribution by City and Tier.
4.  **Time Trends**: Order volume by Hour of Day and Time Buckets (Morning, Afternoon, Evening, Night).

### 6. Output Generation
*   Saved the aggregated DataFrames as CSV files in the `output/` directory.
*   These files serve as the data source for the Power BI dashboard.

## Power BI Dashboard
The project includes an interactive dashboard **`consumer_buying_pattern_dashboard.pbix`** built using the processed data.

**Key Visuals:**
*   **Executive Summary**: Cards showing Total Revenue, Units Sold, and Top Category.
*   **Product Insights**: Bar chart ranking categories by revenue.
*   **Demographics**: Donut and Stacked charts analyzing spending by Age Group (Gen Z, Millennial, etc.) and Gender.
*   **Geographic Heatmap**: Matrix view of sales performance across Cities and Tiers.
*   **Time Analysis**: Line chart tracking hourly order volume with "Time of Day" buckets (Morning, Afternoon, Evening, Night).

## How to Run
1.  **Databricks Setup**:
    *   Upload `raw_user_data.csv` and `raw_orders.csv` to your Databricks Volume/DBFS.
    *   Import `Fast_Ecommerce.ipynb` into your Databricks Workspace.
2.  **Execution**:
    *   Run all cells in the notebook to process data and generate output CSVs.
3.  **Dashboarding**:
    *   Download the output CSVs.
    *   Open `consumer_buying_pattern_dashboard.pbix` in Power BI Desktop.
    *   Refresh the data source to point to your local CSV files.

## Dashboard Screenshots

![Consumer Pattern Analysis 1](Consumer_pattern1.png)

![Consumer Pattern Analysis 2](Consumer_pattern2.png)
