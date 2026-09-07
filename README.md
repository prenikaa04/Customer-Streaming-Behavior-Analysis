# Customer-Streaming-Behavior-Subscription-Analytics
Executive Summary
This project delivers an end-to-end data analytics solution evaluating viewer engagement, content preferences, and subscription retention for a streaming service. Processing a dataset with Netflix-style subscription metrics, the pipeline leverages Python (Pandas, NumPy) for data cleaning, core SQL for foundational queries, and Power BI for dynamic visualization. The final dashboard offers interactive monitoring of churn risk, top-performing genres, and device usage patterns.

Tech Stack & Methodology:


-Python Data Pipeline (Pandas & NumPy): Cleaned missing categorical values (Genre, Device, Payment_Method), parsed date fields (Join_Date, Last_Watch_Date), and validated numerical metrics to ensure data consistency across all 20 columns.

-Database Querying (SQL): Wrote foundational SQL queries utilizing standard joins, filtering (WHERE, HAVING), conditional logic (CASE WHEN), and aggregations (GROUP BY, SUM, AVG, COUNT) to extract key metrics like active subscriber totals, revenue by plan, and total watch hours per genre.

-Business Intelligence (Power BI): Constructed an interactive report featuring custom DAX measures (ARPU, churn rate) and responsive filter panels for dynamic cross-filtering by Country, Subscription_Plan, and Device.
