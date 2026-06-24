# Cyclistic-Bike-Share-Analysis-Case-Study
### Google Data Analytics Professional Certificate — Capstone Project
Analyzing Cyclistic bike-share trip data to uncover behavioral differences between casual riders and annual members — Google Data Analytics Capstone.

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

1. **Launch marketing campaigns in Q3** — both user groups are most active during this period, maximizing campaign visibility and conversion potential.

2. **Introduce weekend and leisure-focused membership tiers** — casual riders are already engaged users; they just need a membership that fits how they ride. A leisure-oriented tier (e.g., weekend-only or evening-focused) removes the mismatch between their usage pattern and the standard membership structure.

3. **Run time-limited weekend promotions and discounts** — lowering the financial barrier at the point of highest casual ridership (weekends) reduces friction and encourages sign-ups.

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
