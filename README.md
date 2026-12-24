# Hotel Booking Management Analysis

An end-to-end Python and Excel data analytics project evaluating customer reservation behaviour, cancellation drivers, seasonal occupancy patterns, and revenue performance across **City Hotel** and **Resort Hotel** properties (DATAFRIK Practical Data Analytics Project).

---

## Project Overview

Hotels receive reservations across multiple online, offline, corporate, and direct channels. While most guests complete their scheduled stays, pre-arrival cancellations disrupt room inventory, staffing, and revenue forecasting. This project cleans, transforms, and analyses historical hotel booking records to answer 12 core business questions, visualize operational trends, and deliver actionable recommendations for hotel management.

### Core Business Problem
How can hotel management leverage historical booking data to understand customer reservation behaviour, identify cancellation patterns, evaluate revenue performance, and improve booking and occupancy planning?

---

## Dataset Summary

* **Raw Volume:** 119,390 booking records across 32 original columns
* **Cleaned Volume:** ~87,229 validated records across 29 analytical columns
* **Properties Covered:** City Hotel and Resort Hotel
* **Key Dimensions:** Booking lead time, arrival year/month/day, stay duration (weekday and weekend nights), party composition (adults, children, babies), Average Daily Rate (`adr`), market segments, distribution channels, customer types, and special requests

---

## Tools & Technologies

* **Python:** Data cleaning, transformation, and exploratory analysis (`Pandas`, `NumPy`)
* **Data Visualisation:** Statistical and publication-ready charts (`Matplotlib`, `Seaborn`)
* **Development Environment:** VS Code & Jupyter Notebook (`.ipynb`)
* **Business Intelligence & Reporting:** Microsoft Excel (`.xlsx` interactive dashboard) & PowerPoint (`.pptx` executive report)

---

## Methodology & Data Pipeline

1. **Data Inspection & Auditing:** Audited data types, parsed `"NULL"` and `"Undefined"` strings as missing values, and quantified null percentages across all 32 columns.
2. **Deduplication:** Identified and removed **31,994 exact duplicate rows** (~26.8% of raw records), reducing the dataset to 87,396 unique entries and eliminating artificial inflation in group cancellation counts.
3. **Standardisation & Imputation:** Renamed columns for readability, stripped trailing whitespace from categorical text fields, and imputed missing values based on hospitality domain logic (`0` for `children`, `agent`, and `company`; `"Unknown"` for `country`).
4. **Validation & Outlier Handling:** Filtered out **180 zero-guest bookings** (`total_guests == 0`) and **1 negative room rate** (`adr = -€6.38`), resulting in **~87,229 validated records**. Retained an extreme `€5,400` ADR outlier in the dataset for total revenue accuracy while capping visual boxplots at `<€500` for readability.
5. **Feature Engineering:** Created six analytical variables:
   * `total_nights` (`weekday_nights + weekend_nights`)
   * `total_guests` (`adults + children + babies`)
   * `cancellation_status` (`Cancelled` vs. `Not Cancelled`)
   * `is_family` (`Family` vs. `Non-Family`)
   * `estimated_revenue` (`adr × total_nights`)
   * `booking_year_month` & `lead_time_band`
6. **Exploratory Analysis & Reporting:** Answered all 12 project business questions, exported 8 high-resolution charts, built a formula-driven Excel dashboard, and compiled an 11-slide executive PowerPoint report.

---

## Key Performance Indicators (Cleaned Dataset)

| Metric | Value | Key Comparison |
| :--- | :--- | :--- |
| **Total Valid Bookings** | **~87,229** | City Hotel: **61.1%** (~53,274) \| Resort Hotel: **38.9%** (~33,955) |
| **Overall Cancellation Rate** | **27.52%** | City Hotel: **30.10%** \| Resort Hotel: **23.49%** |
| **Average Booking Lead Time** | **~80.0 days** | Cancelled: **~105.7 days** \| Completed: **~70.2 days** |
| **Average Length of Stay** | **~3.63 nights** | Resort Hotel: **~4.38 nights** \| City Hotel: **~3.15 nights** |
| **Peak Arrival Month** | **August** | ~11,242 bookings (**12.9%** of annual volume) |
| **Top Market Segment** | **Online TA** | **59.1%** of bookings (~51,553 reservations) |
| **Top Distribution Channel** | **TA/TO** | **79.2%** of bookings (~69,057 reservations) |
| **Highest ADR Customer Type** | **Transient** | **~€110.06** average daily rate (and **0.75** avg special requests) |
| **Estimated Revenue Leader** | **City Hotel** | **~€18.4M** scheduled \| **~€12.6M** realized (vs. Resort ~€14.6M / ~€10.9M) |

---


### Demand, Cancellations & Seasonality

| Bookings by Hotel Type | Cancellation Rate by Hotel |
| :---: | :---: |
| ![Total Bookings by Hotel Type](chart_1_bookings_by_hotel.png) | ![Cancellation Rate by Hotel Type](chart_2_cancellation_by_hotel.png) |

| Monthly Hotel Arrivals | Booking Lead Time Distribution |
| :---: | :---: |
| ![Monthly Hotel Arrivals](chart_3_monthly_arrivals.png) | ![Booking Lead Time Distribution](chart_4_lead_time_dist.png) |

### Pricing, Market Segments & Lead-Time Risk

| ADR by Hotel Type | Bookings by Market Segment |
| :---: | :---: |
| ![ADR by Hotel Type](chart_5_adr_by_hotel.png) | ![Bookings by Market Segment](chart_6_bookings_by_segment.png) |

| Cancellation Rate by Lead-Time Band | Correlation Matrix of Numeric Variables |
| :---: | :---: |
| ![Cancellation Rate by Lead-Time Band](chart_7_cancellation_by_lead_band.png) | ![Correlation Matrix](chart_8_correlation_heatmap.png) |

---

## Key Analytical Insights

* **Urban Demand vs. Higher Volatility:** City Hotel captures **61.1%** of total reservations and generates the highest revenue, but suffers a substantially higher cancellation rate (**30.10%**) than Resort Hotel (**23.49%**).
* **Advance Booking Horizon Drives Churn:** Cancelled reservations are booked more than a month earlier on average (**~105.7 days**) than completed stays (**~70.2 days**). Cancellation probability climbs steadily from **~8.5%** for same-week bookings (`0–7 Days`) to **~39.8%** for bookings made more than six months ahead (`180+ Days`).
* **Strong Summer Seasonality:** Arrivals peak sharply in **July** and **August** (accounting for **12.9%** of total annual bookings in August alone) before dropping to annual lows during winter (**November–January**).
* **Heavy Third-Party Intermediary Reliance:** Nearly four in five reservations (**79.2%**) arrive through Travel Agents / Tour Operators (`TA/TO`), with **Online TA** alone generating **59.1%** of total bookings.
* **High-Value Transient Guests:** Independent **Transient** travelers pay the highest average daily rate (**~€110.06/night**) and submit the most special requests (**0.75 per booking**), compared to discounted **Group** bookings (**~€84.24 ADR** and **0.24** special requests).

---

## Strategic Recommendations

1. **Mitigate Early-Booking Cancellations:** Introduce tiered non-refundable rate options or partial deposits for reservations made **>90 days** in advance—particularly within City Hotel and Online TA channels—and deploy automated confirmation reminders 14 days before arrival.
2. **Reduce Third-Party OTA Dependence:** Launch direct-booking incentives (such as complimentary breakfast, flexible check-in, or loyalty perks) on the hotel website to shift volume away from high-commission `TA/TO` channels while prioritizing retention of high-ADR **Transient** guests.
3. **Align Dynamic Pricing with Seasonality:** Enforce dynamic surge pricing and minimum-night stay policies during peak **July–August** summer demand, while introducing off-peak winter promotions and corporate packages between **November and February** to stabilize occupancy.

---

## Project Deliverables & Repository Files

* [`cleaned_hotel_bookings.csv`](cleaned_hotel_bookings.csv) — Validated and feature-engineered dataset ready for reuse
* [`Hotel_Booking_Excel_Dashboard.xlsx`](Hotel_Booking_Excel_Dashboard.xlsx) — Interactive Excel workbook featuring dynamic KPI cards, summary formula tables, and embedded charts
* [`Hotel_Booking_Management_Analysis.pptx`](Hotel_Booking_Management_Analysis-v4.pptx) — 11-slide executive presentation report summarizing methodology, findings, charts, and recommendations

---

## Skills Demonstrated

* **Data Wrangling & Quality Auditing:** Duplicate detection, domain-driven null imputation, outlier handling, data type enforcement, and transparent row-count audit trails.
* **Feature Engineering:** Translating raw operational logs into business metrics (`estimated_revenue`, `total_nights`, `is_family`, `lead_time_band`).
* **Exploratory Data Analysis (EDA):** Multi-dimensional grouping, cross-tabulation, and statistical correlation analysis in Pandas.
* **Data Storytelling & Executive Reporting:** Designing clear Matplotlib/Seaborn visualisations, formula-driven Excel dashboards, and structured PowerPoint decks tailored to stakeholder decision-making.
