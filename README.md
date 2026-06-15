# 🚕 NYC Taxi Trip Analysis

## Overview

This project analyzes NYC Yellow Taxi trip data to uncover demand patterns, revenue trends, customer behavior, and operational insights.

The goal is to transform raw trip data into actionable business recommendations that can support resource planning and operational decision-making.

---

## Business Objectives

This analysis aims to answer the following questions:

* When does taxi demand peak?
* Which days generate the highest revenue?
* What are the busiest pickup locations?
* How do customer travel behaviors impact revenue?
* Are there unusual patterns or anomalies that require investigation?

---

## Dataset

The dataset contains NYC Yellow Taxi trip records, including:

* Pickup & Dropoff Datetime
* Passenger Count
* Trip Distance
* Fare Amount
* Total Amount
* Pickup Location ID
* Payment Type

---

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

---

## Data Preparation

The following data quality steps were performed:

* Removed duplicate records
* Handled missing values
* Validated trip distance and fare amount
* Converted datetime fields
* Created additional time-based features

---

## Exploratory Data Analysis

### Demand Analysis

Analyzed trip volume by:

* Hour of day
* Day of week
* Month

### Revenue Analysis

Evaluated:

* Revenue trends
* Revenue by time period
* Revenue contribution by location

### Location Analysis

Identified:

* Top pickup zones
* High-demand locations
* Revenue-generating areas

### Customer Behavior Analysis

Examined:

* Passenger count distribution
* Trip distance patterns
* Travel behavior trends

---

## Key Insights

### Demand Peaks During Commuting Hours

Taxi demand increases significantly during morning and evening commuting periods.

### Revenue Closely Follows Demand

Higher trip volumes generally lead to higher revenue generation.

### Location Concentration

A relatively small number of pickup zones contribute a large share of overall demand.

### Operational Opportunities

Demand fluctuations suggest opportunities for better driver allocation and resource planning.

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Visualization
* Business Analysis
* Insight Generation
* Python Programming

---

## Project Structure

```text
nyc-taxi-trip-analysis/
│
├── data/
├── README.md



## Future Improvements

* Build an interactive Power BI dashboard
* Develop demand forecasting models
* Create automated reporting pipelines
* Incorporate external factors such as weather and holidays


