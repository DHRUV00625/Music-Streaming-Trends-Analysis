# Music Streaming Trends Analysis
**HCL Tech Training Project | Subject: Data Analytics (Project No. 23)**

| Submission Field | Details |
| :--- | :--- |
| **Student Name** | Dhruv Sharma |
| **Roll Number** | `2500321540058` |
| **Admission Number** | `2025B15410073` |
| **Programme & Section** | B.Tech CSE (Specialization in Data Science) — Section A |
| **Institution** | ABES Engineering College, Ghaziabad |
| **HCL Subject** | Data Analytics |
| **Domain** | Sports and Entertainment |
| **Tech Stack** | Python (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`), Oracle SQL, Microsoft Power BI |

---

## Project Overview
An end-to-end data analytics pipeline that ingests raw Spotify streaming track data (`sample_spotify_SYNTHETIC.csv`), resolves data quality anomalies across 12 deterministic cleaning rules, models the cleaned data into an Oracle SQL star schema, verifies headline KPIs across layers, and visualizes trends in a 5-page Power BI Desktop dashboard.

### Repository Contents
* **`Music_Streaming_Trends_Analysis.ipynb`** — Complete Python ETL, 12-rule data-cleaning audit, star-schema builder, multi-stage verification, and statistical visualizations.
* **`SRS_Music_Streaming_Trends_Analysis.docx`** — IEEE Std 830-compliant Software Requirements Specification covering architecture, functional/non-functional requirements, and DAX KPI definitions.
* **`Music_Streaming_Trends_Analysis_Presentation.pptx`** — 12-slide executive presentation summarizing methodology, data model, SQL verification, and analytical findings.

---

## Key Analytical Results (`n = 899` Cleaned Tracks)
* **Data Remediation:** Cleaned `912` raw rows down to `899` deduplicated tracks (`1.4%` removed for corrupted streams and duplicates); flagged `3` viral stream outliers via Tukey IQR fences on $\log_{10}(\text{streams})$ without deletion.
* **Top 10 Artists Concentration:** **Zephyr Frost** leads with `106.43B` streams across `138` tracks; the top 10 artists account for `80.9%` of total credited streams (`446.21B` overall).
* **Mood Segmentation (`Valence × Energy`):** **Happy / Energetic** tracks represent the largest share (`351` tracks, `39.0%`) and achieve the highest average streams per track (`552.5M`).
* **Yearly Audio Trends (2000–2023):** Danceability (`+2.2` pts/decade) and speechiness (`+1.4` pts/decade) rose steadily, whereas acousticness (`-3.6` pts/decade) and valence (`-3.2` pts/decade) declined.
* **Popularity Drivers:** Danceability (`r = +0.256`) and energy (`r = +0.204`) show weak positive correlations with derived popularity, while acousticness (`r = -0.278`) shows a weak negative correlation.

---

## Architecture & Data Model
1. **Python ETL Layer:** UTF-8/Latin-1 ingestion, comma stripping on Deezer playlist counts, percentile-rank popularity derivation (`0–100`), and star-schema CSV export.
2. **Oracle SQL Warehouse:** Star schema comprising `fact_track_stats`, `dim_date`, `dim_track`, `dim_artist`, and `bridge_track_artist` (with `is_primary` attribution) plus analytic queries (`RANK`, `LAG`, `CORR`).
3. **Power BI Dashboard (5 Pages):** *Overview*, *Artists (with Drill-Through)*, *Audio Feature Trends*, *What Drives Popularity?*, and *Data Quality*.
