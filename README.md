# Academic Performance Analytics — Interactive Power BI Dashboard

![Academic Performance Overview](01_overview.png)

An end-to-end **Power BI** business intelligence solution analyzing student academic performance across classes, subjects, assessment formats, and academic years. Designed for school leadership and department heads to monitor grade distributions, identify high-risk assessment formats, and drill down from high-level KPIs to individual student records.

> **Note:** This is an educational project completed as part of a data analytics course. The dataset was provided for training purposes, is synthetic, and is not included in this repository. All student and teacher names are fictional.

---

## 📑 Table of Contents
- [Key Metrics & Dataset Overview](#-key-metrics--dataset-overview)
- [Data Modeling & Star Schema](#-data-modeling--star-schema)
- [Report Architecture](#%EF%B8%8F-report-architecture)
- [Custom Report Page Tooltips](#-custom-report-page-tooltips)
- [Key DAX Measures](#-key-dax-measures)
- [Limitations & Next Steps](#-limitations--next-steps)
- [UI/UX & Design Standards](#-uiux--design-standards)
- [Project Files & Data Availability](#-project-files--data-availability)
- [Tools Used](#-tools-used)
- [License](#%EF%B8%8F-license)
- [Author](#-author)

---

## 📊 Key Metrics & Dataset Overview

* **Dataset scope:** `1,700` grades across `120` unique students, `12` class sections (`Grades 5–10`), `20` subjects, and `5` assessment types (`Homework`, `Test`, `Exam`, `Project`, `Quiz`).
* **Grading scale:** Grade values range from `0` to `13` (most fall between `4` and `12`), with a passing threshold of `6.00`. **Data period:** September 2023 – May 2026.
* **Global benchmarks:** Overall Average Grade **`9.16`** | Median **`9.00`** | Passing Threshold **`6.00`**.
* **Interactive filtering:** Global slicers for **Grade Type**, **Academic Year**, and **Department**, synchronized across report pages.

---

## 🧩 Data Modeling & Star Schema

The report is built on a **star schema** data model in Power BI:

* **Fact table:** `grades` (`grade_id`, `grade_value`, `grade_type`, `grade_date`, linked to `student_id`, `subject_id`, `teacher_id`, `period_id`).
* **Dimension tables:** `students`, `classes`, `subjects`, `teachers`, `periods`, and a dedicated `Calendar` table for time intelligence.
* **Measures table:** Centralized `_Measures` table grouping all KPI, variance, risk, and time-intelligence calculations.

![Data Model](07_data_model.png)

---

## 🗂️ Report Architecture

The report has **4 core pages** and **2 custom report page tooltips**.

<details open>
<summary><b>1. Academic Performance Overview (Executive Summary)</b></summary>

* **Dynamic sample context & KPI cards:** Real-time header displaying filtered sample size (`grades`, `students`, `median`) alongside 6 KPI cards (`AVG Grade`, `Exam AVG`, `Homework AVG`, `Project AVG`, `Quiz AVG`, `Test AVG`).
* **Class & subject rankings:** Horizontal bar charts ranking classes (`G9B` leading at `9.50`) and subjects (`Robotics` leading at `9.44`).
* **Geographic distribution:** Filled map displaying average grade distribution by state (the student's state of residence).
* **Subject × Class performance matrix:** Conditional color-coded heatmap (`red-to-indigo` scale) highlighting strong and underperforming subject-class intersections.
* **Assessment mix & timeline:** Donut chart breaking down assessment volume (`Homework 34%`, `Test 31%`, `Exam 14%`, `Project 12%`, `Quiz 9%`), a monthly average grade trend line (`2023-09` to `2026-05`), and a `Core vs. Elective` yearly volume matrix.

</details>

<details>
<summary><b>2. Class Performance (Cohort & Risk Analysis)</b></summary>

![Class Performance](02_class_performance.png)

* **Class summary & volume table:** `Students Count`, `Total Grades`, and `Grades Share %` per class, highlighting cohort concentration (`Grade 10 - Section B` at `15.4%` and `Grade 6 - Section B` at `15.0%`).
* **Benchmark comparison:** Horizontal bar chart of `Average Grade by Class` with a dynamic `9.16` overall average reference line.
* **Negative grades risk analysis:** Combo chart tracking both the count and failure rate (`%`) of grades below `6.00` by assessment type. `Test` shows the highest risk at `21` negative grades / `4.0%`, while `Homework` has the lowest failure rate at `1.6%`.
* **Month-over-Month (MoM) dynamics & Key Takeaways:** Diverging bar chart highlighting positive vs. negative monthly grade shifts, paired with an executive **Key Takeaways** summary card.

</details>

<details>
<summary><b>3. Analytics & Time Intelligence</b></summary>

![Analytics & Time Intelligence](03_time_intelligence.png)

* **Daily average grade trend & benchmarks:** Time-series line chart featuring statistical reference bands (`75th Percentile: 10.00`, `Median: 9.25`, `25th Percentile: 8.43`, `Min Threshold: 6.00`) and built-in forecasting.
* **Time intelligence validation (Quick Measure vs. custom DAX):**
  * **Year-to-Date Average Grade:** Compares Power BI's built-in Quick Measure against a custom `TOTALYTD` DAX measure (`YTD (Quick)` vs. `YTD (DAX)`); both use the same pattern, so the lines overlap.
  * **MoM Grade Change (%):** Validates custom `DATEADD`-based DAX logic against built-in MoM calculations (`MoM % (Quick)` vs. `MoM % (DAX)`).
* **Subject volume share:** Ranked bar chart showing the percentage share of total grades across all 20 subjects.

</details>

<details>
<summary><b>4. Class Details (Drill-Through Page)</b></summary>

![Class Details](04_class_details.png)

* **Interactive drill-through:** Configured on both `class_name` and `class_code`, allowing users to right-click any class on the *Overview* or *Class Performance* pages to isolate that cohort.
* **Hierarchical student matrix:** Expandable matrix (`Class Name → Student Name`) comparing each student's overall average against `Exam`, `Homework`, `Project`, `Quiz`, and `Test` averages.
* **UX navigation:** An embedded **Drill-through Guide** card and a minimalist circular **Back** button.

</details>

---

## 💡 Custom Report Page Tooltips

* **`MoM%_AG_Details`:** Displays `Year-Month`, `Previous Grade`, `Current Average Grade`, and the exact `MoM %` delta on hover over timeline visuals.

![MoM Tooltip](05_tooltip_mom.png)

* **`Matrix_Tooltip`:** Provides instant context (`Average Grade`, `Diff vs Overall AVG`, `Neg Grades Prop`, `Total Grades`) when hovering over class rows.

![Matrix Tooltip](06_tooltip_matrix.png)

---

## 🧮 Key DAX Measures

* **Core aggregations & context:** `Average Grade`, `Median Grade`, `Total Grades`, `Students Count`, `Grades Share %` (using `DIVIDE` and `ALL(classes)`).
* **Variance & risk metrics:** `Diff vs Overall AVG` (comparing local filter context against the global benchmark) and `Neg Grades Prop` (`%` of grades `< 6.00`).
* **Time intelligence:** Custom `YTD_Manual`, `Previous Grade`, and `MoM_AG%` validated side-by-side against Power BI Quick Measures.

**Examples:**

```dax
Neg Grades Count =
CALCULATE (
    [Total Grades],
    grades[grade_value] < 6
)

Neg Grades Prop =
DIVIDE ( [Neg Grades Count], [Total Grades] )

Grades Share % =
DIVIDE ( [Total Grades], CALCULATE ( [Total Grades], ALL ( classes ) ), 0 )

Diff vs Overall AVG =
[Average Grade] - CALCULATE ( [Average Grade], ALL ( subjects ), ALL ( classes ) )

Previous Grade =
CALCULATE (
    [Average Grade],
    DATEADD ( 'Calendar'[Date], -1, MONTH )
)

MoM_AG% =
IF (
    ISBLANK ( [Average Grade] ),
    BLANK (),
    DIVIDE ( [Average Grade] - [Previous Grade], [Previous Grade] )
)

YTD_Manual =
TOTALYTD (
    [Average Grade],
    'Calendar'[Date]
)
```

---

## 🔭 Limitations & Next Steps

This is an educational project, so some simplifications were made on purpose:
* `YTD` resets on 1 January, while the school year runs from September to May. A school-year YTD (`TOTALYTD([Average Grade], 'Calendar'[Date], "8/31")`) would be more accurate.
* `MoM` uses `DATEADD(..., -1, MONTH)`, so it is blank for September (there is no August data) and the summer break is not bridged.
* Averages for small groups (e.g., classes with few grades) have no minimum-sample threshold.
* Forecasting is applied to daily averages, which is a rough approach for a school calendar with breaks.

**Data quality notes (the data is synthetic):**
* `10` of `1,700` grades have no `grade_type`, so assessment-type breakdowns add up to `1,690` grades (e.g., `46` negative grades by type vs. `47` in total).
* Grade values include `9` zeros and `3` values of `13`, which are outside the typical `4–12` range.

---

## 🎨 UI/UX & Design Standards

* **Palette:** Primary Indigo (`#4F46E5`), Deep Slate (`#1E293B`), Muted Neutral (`#64748B`), and Crimson (`#E11D48`) for negative deltas and risk indicators, on a clean light canvas (`#F8FAFC` / `#FFFFFF`).
* **Typography & layout:** Consistent `Segoe UI` hierarchy, `12px` rounded cards with subtle shadows, custom bottom navigation bar, and decluttered data labels.

---

## 📁 Project Files & Data Availability

The Power BI file (`.pbix`) and the source dataset are **not published** in this repository: the data was provided as part of a training course and is not available for redistribution. Screenshots of all report pages and the data model are included for preview.

---

## 🛠️ Tools Used

* **Microsoft Power BI Desktop** (Data Modeling, Star Schema, DAX, Time Intelligence, Conditional Formatting, Custom Tooltips, Drill-Through, Page Navigation)

---

## ⚖️ License

© 2026 Hanna Karasova. All rights reserved. This repository is published for portfolio and viewing purposes only. Copying, modification, or reuse of any part of this work is not permitted without the author's written permission.

---

## 👤 Author

**Hanna Karasova**  
[GitHub](https://github.com/hanna-karasova) · [LinkedIn](https://www.linkedin.com/in/hanna-karasova/)
