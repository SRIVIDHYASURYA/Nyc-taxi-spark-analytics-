# NYC Taxi Trip Analytics with PySpark

Analysis of 9.38 million NYC yellow taxi trips (Jan to Mar 2023) using PySpark and Spark SQL, including a CSV vs Parquet performance benchmark.

## What I did
- Loaded 9,384,487 trip records from three monthly Parquet files and unified their schemas (cast mismatched column types)
- Cleaned the data by removing invalid or incomplete records (negative fares, zero distance, trips over 100 miles, missing passenger counts, dropoff before pickup): kept 8,807,179 rows (93.8%)
- Engineered features: trip duration, pickup hour, pickup date
- Answered 5 business questions with Spark SQL: peak hours, busiest days, tipping behavior, fare per mile by hour, top pickup zones
- Benchmarked the same aggregation on CSV vs Parquet

## Key findings
- Demand peaks around 6 PM and is lowest around 4 to 5 AM
- Average tip on card payments is about 25% of the fare (an average of per-trip percentages, so very cheap fares can inflate it)
- **Parquet was 16.6x faster than CSV** (1.18s vs 19.63s) for the same aggregation

![Trips by hour](hourly_trips.png)

## Benchmark note
Single run on Google Colab in local mode, so exact timings will vary. The gap comes from Parquet being columnar and compressed, so Spark reads only the columns it needs.

## Tech
PySpark, Spark SQL, Parquet, pandas, matplotlib, Google Colab

## How to run
Open `Taxi_Analysis.ipynb` in Google Colab and click Runtime, then Run all.
