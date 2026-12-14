# 📺 Streaming Service Customer Analysis | Python, PostgreSQL & Power BI

## 📌 Project Overview

This project analyzes streaming service customer data to understand customer retention, engagement, and revenue performance.

The workflow covers data cleaning and preparation using Python, business analysis using PostgreSQL, and interactive dashboard development using Power BI. The analysis explores account status, subscription plans, viewing activity, customer segments, and calculated revenue to identify business patterns and practical retention and revenue actions.

**Dataset Disclaimer:** This is an independent portfolio project analyzing streaming service customer data. The Netflix name and visual theme are used for presentation purposes only. The project is not affiliated with, sponsored by, or endorsed by Netflix, and the data should not be interpreted as actual Netflix customer or business data.

## 🎯 Business Problem

For a subscription based streaming service, attracting customers is only part of the challenge. Retaining subscribers, maintaining engagement, and understanding revenue performance are also important.

Customer cancellations and paused subscriptions can affect retention, while differences in viewing activity, subscription plans, and customer segments may provide useful context for understanding business performance.

This project addresses five business questions:

1. What proportion of customers have active, cancelled, or paused accounts?
2. How are customers distributed across subscription plans and devices?
3. Which age groups and payment methods contribute the most to calculated revenue?
4. How can viewing activity and customer engagement be analyzed to investigate retention?
5. What actions can the business take to improve retention and revenue performance?

## 🛠️ Tools & Technologies

* **Python:** Data cleaning and transformation
* **Pandas & NumPy:** Data manipulation and feature creation
* **PostgreSQL:** Customer segmentation and business analysis
* **Power BI:** Dashboard development and interactive reporting
* **Excel:** Source dataset

## 🗂️ Dataset & Data Preparation

The project uses a streaming service customer dataset containing demographic information, subscription plans, account status, viewing activity, payment methods, and revenue related fields.

The original dataset contained **1,013 records**. After cleaning and filtering, **927 records** remained for analysis.

Data preparation included:

* Removing duplicate records and standardizing inconsistent text values.
* Handling missing values and unwanted placeholders.
* Correcting date and numerical data types.
* Filtering invalid age and viewing hour records.
* Standardizing column names.
* Creating additional analytical fields, including customer revenue, engagement score, watch category, age group, and an active account flag.
* Exporting the cleaned data and loading it into PostgreSQL for SQL analysis.

## 🔄 Project Workflow

### 1. Data Cleaning — Python

Python was used to prepare the dataset for analysis (`Netflix_cleaned.ipynb`). Pandas and NumPy supported data manipulation, missing value handling, duplicate checks, type conversions, and feature creation.

The cleaning process helped establish a more consistent dataset for subsequent PostgreSQL analysis and dashboard development.

### 2. Business Analysis — PostgreSQL

PostgreSQL queries (`netflix_data_analysis.sql`) were used to answer questions about customer behavior and business performance, including:

* Total customer count and average customer age.
* Customer distribution by subscription plan and device.
* Active, cancelled, and paused account counts.
* Total calculated customer revenue.
* Average watch time by subscription plan.
* Top countries by customer count.
* Calculated revenue by subscription plan.
* Average engagement score among active customers.

These queries provided the basis for examining customer segments, subscription performance, and engagement.

### 3. Power BI Dashboard

Power BI was used to present key metrics and comparisons in an interactive dashboard (`Netflix Customers Dashboard.pbix`, with a preview exported as `Netflix Customers Dashboard.png`).

The dashboard includes:

* KPI cards for total customers, calculated revenue, active customers, cancelled customers, and average watch hours.
* Customer distribution by subscription plan.
* Account status breakdown.
* Customer distribution by device.
* Calculated revenue by payment method.
* Calculated revenue by age group.

The dashboard also includes interactive controls for filtering and navigating the report, making it easier to explore the data from different perspectives.

## 💡 Business Questions, Findings & Recommendations

### 1. What does the current customer retention picture look like?

**Finding**

Out of 927 records:

* **655 (70.66%)** had active accounts.
* **185 (19.96%)** had cancelled accounts.
* **87 (9.39%)** had paused accounts.

Cancelled and paused accounts together represented approximately **29.34%** of the dataset.

**Recommendation**

Run targeted win back offers and one click resume prompts for paused accounts (9.39%), while introducing timely plan downgrade or pause options at cancellation points to retain at risk subscribers (19.96%).

**Business value:** Helps recover paused subscribers and reduce permanent churn across the 29.34% non active base.

### 2. Which subscription plans attract the most customers?

**Finding**

Counts were relatively evenly distributed across the three subscription plans:

* **Premium:** 316
* **Standard:** 312
* **Basic:** 299

No single plan accounted for a substantially larger share.

**Recommendation**

Differentiate plan upgrades with targeted perks, such as higher stream quality, offline downloads, or bundled add ons, and run targeted upsell prompts from Basic (299) and Standard (312) toward higher tier plans.

**Business value:** Drives higher average revenue per user across evenly balanced subscription tiers.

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

Prioritize Credit Card (1.51M) and UPI (1.50M) in checkout flows and recurring billing defaults, while encouraging users on lower revenue methods like Debit Card (1.16M) and PayPal (1.17M) to save backup payment options for uninterrupted renewals.

**Business value:** Protects recurring billing flow and maximizes revenue through high performing payment channels.

### 4. Which age groups contribute the most to calculated revenue?

**Finding**

The **51+** age group has the highest displayed calculated revenue, followed by the **36 to 50** age group. The **18 to 25** age group has the lowest displayed revenue.

**Recommendation**

Tailor catalog spotlights and promotional campaigns to older high revenue cohorts (51+ and 36 to 50), while introducing budget friendly entry offers, mobile friendly plans, or student or youth promotions to grow revenue from the 18 to 25 segment.

**Business value:** Captures high value retention in top earning age brackets while expanding revenue from younger subscribers.

### 5. How can viewing activity help explain customer retention?

**Finding**

The dataset includes watch hours, monthly sessions, download counts, and engagement scores. These measures provide a starting point for exploring customer activity.

The current findings do not establish whether lower engagement is associated with a higher cancellation rate.

**Recommendation**

Trigger automated in app recommendations, personalized watchlists, and re engagement notifications when a subscriber's watch hours, monthly sessions, or downloads drop.

**Business value:** Keeps active viewers habitual and prompts re engagement before inactivity turns into cancellation.

## ✅ Overall Action Plan

The analysis highlights three immediate actions to strengthen retention and revenue:

1. **Recover paused and at risk accounts:** Launch targeted win back nudges for paused users and offer pause or downgrade alternatives during cancellation flows.
2. **Optimize plan and payment conversions:** Promote tier upgrades with clear feature perks and streamline top payment channels (Credit Card and UPI) alongside backup payment prompts.
3. **Act on engagement dips:** Send timely content recommendations and reminders to users showing lower watch hours, fewer monthly sessions, or reduced downloads.

## 📁 Project Structure

```text
streaming customer analysis/
├── README.md
├── Netflix Customers Dashboard.pbix
├── Netflix Customers Dashboard.png
├── Netflix_Unclean_Project.xlsx
├── Netflix_cleaned.ipynb
└── netflix_data_analysis.sql
```[cite: 12]
