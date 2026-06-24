# Cyclistic-Bike-Share-Analysis-Case-Study
### Google Data Analytics Professional Certificate — Capstone Project
Analyzing Cyclistic bike-share trip data to uncover behavioral differences between casual riders and annual members — Google Data Analytics Capstone.

---

## Project Overview

This project is the capstone case study for the **Google Data Analytics Professional Certificate**. Using the full data analysis process — **Ask, Prepare, Process, Analyze, Share, and Act** — I analyzed 12 months of Cyclistic bike-share trip data to uncover how annual members and casual riders use the service differently, and what that means for Cyclistic's marketing strategy.

---

## Business Task

> **How do annual members and casual riders use Cyclistic bikes differently?**

Understanding this difference is key to helping Cyclistic's marketing team design strategies that convert casual riders into annual members.

---

## 📂 Data Source

- **Source:** First-party data generated internally by Cyclistic
- **Period covered:** 2025 (12 monthly CSV files)
- **Reliability:** Original, comprehensive, current, and cited. No personal rider information is included, so there are no privacy concerns.
- **Integrity check:** All 12 datasets were verified to have consistent column names and correct data types before processing.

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

| Metric | Members | Casual Riders |
|---|---|---|
| Trip frequency | Higher | Lower |
| Average trip duration | Shorter | Longer |
| Peak days | Weekdays | Weekends |
| Peak hours | 8am & 5pm (rush hours) | Evenings |
| Busiest season | Q3 | Q3 |
| Preferred bike type | Electric (short trips) | Electric (short trips) |
| Longer rides | Classic bike | Classic bike |

**Summary of insights:**
- Members use Cyclistic primarily for commuting — consistent weekday, rush-hour patterns
- Casual riders use Cyclistic for leisure — longer rides concentrated on weekends and evenings
- Electric bikes are the default choice for quick trips across both groups, but classic bikes average longer ride durations for both
- Q3 is peak season for all riders

---

## ✅ Recommendations

1. 1. Launch major membership campaigns during Q3 when ridership is highest.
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

*Feel free to explore the files above, and reach out via [LinkedIn](https://www.linkedin.com/in/emeka-osakwe) if you have any questions or feedback!*
