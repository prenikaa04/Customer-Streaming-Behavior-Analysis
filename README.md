# Streaming Service Customer Analysis | Python, SQL & Power BI

## Project Overview

This project analyses streaming-service customer data to understand customer retention, engagement, and revenue performance.

The workflow covers data cleaning and preparation using Python, business analysis using SQL, and interactive dashboard development using Power BI. The analysis explores account status, subscription plans, viewing activity, customer segments, and calculated revenue to identify business patterns and opportunities for further investigation.

**Dataset Disclaimer:** This is an independent portfolio project analysing streaming-service customer data. The Netflix name and visual theme are used for presentation purposes only. The project is not affiliated with, sponsored by, or endorsed by Netflix, and the data should not be interpreted as actual Netflix customer or business data.

## Business Problem

For a subscription-based streaming service, attracting customers is only part of the challenge. Retaining subscribers, maintaining engagement, and understanding revenue performance are also important.

Customer cancellations and paused subscriptions can affect retention, while differences in viewing activity, subscription plans, and customer segments may provide useful context for understanding business performance.

This project addresses five business questions:

1. What proportion of customers have active, cancelled, or paused accounts?
2. How are customers distributed across subscription plans and devices?
3. Which age groups and payment methods contribute the most to calculated revenue?
4. How can viewing activity and customer engagement be analysed to investigate retention?
5. What metrics should the business monitor to identify opportunities to improve retention and revenue performance?

## Tools and Technologies

- **Python:** Data cleaning and transformation
- **Pandas and NumPy:** Data manipulation and feature creation
- **SQL (PostgreSQL):** Customer segmentation and business analysis
- **Power BI:** Dashboard development and interactive reporting
- **Excel:** Source dataset

## Dataset and Data Preparation

The project uses a streaming-service customer dataset containing demographic information, subscription plans, account status, viewing activity, payment methods, and revenue-related fields.

The original dataset contained 1,013 records. After cleaning and filtering, 927 records remained for analysis.

Data preparation included:

- Removing duplicate records and standardising inconsistent text values.
- Handling missing values and unwanted placeholders.
- Correcting date and numerical data types.
- Filtering invalid age and viewing-hour records.
- Standardising column names.
- Creating additional analytical fields, including customer revenue, engagement score, watch category, age group, and an active-account flag.
- Exporting the cleaned data and loading it into PostgreSQL for SQL analysis.

## Project Workflow

### 1. Data Cleaning Using Python

Python was used to prepare the dataset for analysis. Pandas and NumPy supported data manipulation, missing-value handling, duplicate checks, type conversions, and feature creation.

The cleaning process helped establish a more consistent dataset for subsequent SQL analysis and dashboard development.

### 2. Business Analysis Using SQL

SQL queries were used to answer questions about customer behaviour and business performance, including:

- Total customer count and average customer age.
- Customer distribution by subscription plan and device.
- Active, cancelled, and paused account counts.
- Total calculated customer revenue.
- Average watch time by subscription plan.
- Top countries by customer count.
- Calculated revenue by subscription plan.
- Average engagement score among active customers.

These queries provided the basis for examining customer segments, subscription performance, and engagement.

### 3. Power BI Dashboard

Power BI was used to present key metrics and comparisons in an interactive dashboard.

The dashboard includes:

- KPI cards for total customers, calculated revenue, active customers, cancelled customers, and average watch hours.
- Customer distribution by subscription plan.
- Account status breakdown.
- Customer distribution by device.
- Calculated revenue by payment method.
- Calculated revenue by age group.

The dashboard also includes interactive controls for filtering and navigating the report, making it easier to explore the data from different perspectives.

## Business Questions, Findings & Recommendations

### 1. What does the current customer retention picture look like?

**Finding**

Out of 927 customers:

- **655 (70.66%)** had active accounts.
- **185 (19.96%)** had cancelled accounts.
- **87 (9.39%)** had paused accounts.

Cancelled and paused accounts together represented approximately 29.34% of the dataset.

**Recommendation**

Monitor cancelled and paused accounts separately. Compare their subscription plans, engagement scores, viewing activity, and last-watch dates to identify patterns that may be associated with account inactivity or cancellation.

Paused customers could be evaluated separately for re-engagement campaigns, while cancellation analysis could help identify areas for further investigation.

**Business value:** Provides a clearer view of account status and establishes a baseline for tracking future retention performance.

### 2. Which subscription plans attract the most customers?

**Finding**

Customer counts were relatively evenly distributed across the three subscription plans:

- Premium: 316 customers
- Standard: 312 customers
- Basic: 299 customers

No single plan accounted for a substantially larger share of the customer base.

**Recommendation**

Compare subscription plans using calculated revenue, average watch hours, and cancellation rates rather than customer counts alone. This would help determine whether plans with similar subscriber numbers differ in revenue contribution or retention.

**Business value:** Supports more informed evaluation of subscription plan performance and highlights where further analysis may be useful.

### 3. Which payment methods contribute the most to calculated revenue?

**Finding**

The dashboard displays the following calculated revenue by payment method:

| Payment method | Calculated revenue |
|---|---:|
| Credit Card | 1.51M |
| UPI | 1.50M |
| Net Banking | 1.39M |
| PayPal | 1.17M |
| Debit Card | 1.16M |

Credit Card and UPI have the highest displayed values.

**Recommendation**

Monitor revenue contribution by payment method alongside transaction success rates and payment failures. Additional transaction data could help determine whether payment-related issues are associated with subscription interruptions or cancellations.

**Business value:** Highlights the payment channels contributing most to the reported revenue measure and identifies where further payment-performance analysis could be useful.

### 4. Which age groups contribute the most to calculated revenue?

**Finding**

The 51+ age group has the highest displayed calculated revenue, followed by the 36–50 age group. The 18–25 age group has the lowest displayed revenue.

**Recommendation**

Compare customer counts, revenue per customer, subscription plans, viewing activity, and cancellation rates across age groups before prioritising marketing or retention efforts.

Revenue totals alone may reflect differences in group size, so revenue per customer and retention rates would provide a more useful basis for comparison.

**Business value:** Helps identify differences in customer segment performance and supports more targeted analysis of engagement and retention opportunities.

### 5. How can viewing activity help explain customer retention?

**Finding**

The dataset includes watch hours, monthly sessions, download counts, and engagement scores. These measures provide a starting point for exploring customer activity.

The current findings do not establish whether lower engagement is associated with a higher cancellation rate.

**Recommendation**

Compare viewing activity and engagement scores across active, paused, and cancelled accounts. If the data shows a consistent relationship between declining activity and cancellation, targeted content recommendations or re-engagement campaigns could be tested and evaluated using subsequent retention results.

**Business value:** Provides a structured approach to investigating engagement-related retention issues and evaluating potential customer retention initiatives.

## Overall Business Recommendations

The analysis highlights three priorities for further investigation:

1. **Monitor retention:** Track active, cancelled, and paused accounts separately, using consistent definitions and reporting periods.
2. **Compare customer segments:** Evaluate subscription plans and age groups using customer counts, revenue per customer, viewing activity, and cancellation rates.
3. **Investigate engagement:** Examine viewing activity and last-watch dates to identify potential patterns associated with account inactivity and cancellation.

The Power BI dashboard provides a starting point for monitoring customer and revenue metrics. Additional historical data and further analysis would be required to validate the proposed recommendations and evaluate whether any resulting initiatives improve retention.

