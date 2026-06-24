# Cyclistic-Bike-Share-Analysis-Case-Study
### Google Data Analytics Professional Certificate — Capstone Project
Analyzing Cyclistic bike-share trip data to uncover behavioral differences between casual riders and annual members — Google Data Analytics Capstone.

---

# 🚲 Cyclistic Bike-Share Analysis
### Google Data Analytics Professional Certificate — Capstone Project

---

## 📌 Project Overview

This project is the capstone case study for the **Google Data Analytics Professional Certificate**. Using the full data analysis process — **Ask, Prepare, Process, Analyze, Share, and Act** — I analyzed 12 months of Cyclistic bike-share trip data to uncover how annual members and casual riders use the service differently, and what that means for Cyclistic's marketing strategy.

---

## 🎯 Business Task

> **How do annual members and casual riders use Cyclistic bikes differently?**

Understanding this difference is key to helping Cyclistic's marketing team design strategies that convert casual riders into annual members.

---

## 📂 Data Source

- **Source:** First-party data generated internally by Cyclistic
- **Period covered:** 2025 (12 monthly CSV files)
- **Reliability:** Original, comprehensive, current, and cited. No personal rider information is included, so there are no privacy concerns.
- **Integrity check:** All 12 datasets were verified to have consistent column names and correct data types before processing.
- **Download the original data:** The raw datasets are publicly available and can be downloaded from the [Divvy trip data repository](https://divvy-tripdata.s3.amazonaws.com/index.html). Due to file size constraints, only the cleaned and processed dataset is included in this repository.

---

## 🔧 Tools Used

- **Microsoft Excel** — Power Query for loading, cleaning, and transforming data

---

## 🧹 Data Cleaning & Preparation

All 12 monthly datasets were loaded and processed using Power Query in Excel. The following steps were taken:

1. **Loaded** all 12 CSV files into Excel via Power Query
2. **Removed irrelevant columns:** `ride_id`, `start_station_name`, `start_station_id`, `end_station_name`, `end_station_id`, `start_lat`, `start_lng`, `end_lat`, `end_lng`
3. **Extracted time features** from `started_at`: `start_month`, `start_day`, `start_hour`
4. **Calculated trip duration** by subtracting `started_at` from `ended_at`, converted to minutes, and used absolute values to handle any negative results
5. **Removed 151,915 rows** where `trip_duration_minutes` equalled zero
6. **Checked for duplicates** — none found

---

## 📊 Key Findings

![Cyclistic Analysis Dashboard](visuals/dashboard.png)

---

### 1. Members ride more often; casual riders ride longer

Members recorded a higher number of trips overall, but casual riders averaged a longer trip duration per ride. This suggests members use the service for frequent, purposeful trips, while casual riders treat each ride as a more extended outing.

---

### 2. Usage patterns reveal two distinct rider profiles

Casual riders peak on **weekends**, while members peak on **weekdays during rush hours (8am and 5pm)**. This is a strong signal that members are primarily commuters and casual riders are primarily leisure users — a distinction that should directly shape how Cyclistic markets membership.

---

### 3. Both groups slow down in Q1 and Q2, then surge in Q3

Q3 is the busiest period for both members and casual riders. This seasonal pattern creates a natural window for marketing campaigns and membership promotions when rider engagement is already at its highest.

---

### 4. Electric bikes are the default; classic bikes go the distance

Both groups prefer electric bikes across all hours of the day, making them the go-to choice for quick, convenient trips. However, classic bikes consistently average longer ride durations for both groups — suggesting riders switch to classic bikes when they plan a longer, more leisurely outing.

---

### Summary Table

| Metric | Members | Casual Riders |
|---|---|---|
| Trip frequency | Higher | Lower |
| Average trip duration | Shorter | Longer |
| Peak days | Weekdays | Weekends |
| Peak hours | 8am & 5pm (rush hours) | Evenings |
| Busiest season | Q3 | Q3 |
| Preferred bike type | Electric (short trips) | Electric (short trips) |
| Longer rides | Classic bike | Classic bike |

---

## ✅ Recommendations

1. Launch major membership campaigns during Q3 when ridership is highest.
2. Offer weekend membership promotions targeted at casual riders, who are most active during this period.
3. Develop commuter-focused marketing campaigns that highlight the cost and convenience benefits of membership for frequent riders.
---

## 📁 Repository Structure

```
cyclistic-bike-share-analysis/
│
├── data/               # Cleaned dataset(s)
├── visuals/            # Charts and graphs from the analysis
└── README.md           # Project documentation
```

---

## 🏅 Certificate

This project was completed as part of the [Google Data Analytics Professional Certificate](https://grow.google/certificates/data-analytics/) on Coursera.

---

*Feel free to explore the files above, and reach out via [LinkedIn](#) if you have any questions or feedback!*

---

*Feel free to explore the files above, and reach out via [LinkedIn](https://www.linkedin.com/in/emeka-osakwe) if you have any questions or feedback!*
