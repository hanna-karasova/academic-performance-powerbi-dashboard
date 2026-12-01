# Academic Performance Analytics — Interactive Power BI Dashboard

An end-to-end **Power BI** business intelligence solution analyzing student academic performance across classes, subjects, assessment formats, and academic years. Designed for school leadership and department heads to monitor grade distributions, identify high-risk assessment formats, and drill down from high-level KPIs to individual student records.

---

## 📊 Key Metrics & Dataset Overview

* **Dataset Scope:** `1,700` grades across `120` unique students, `12` class sections (`Grades 5–10`), `20` subjects, and `5` assessment types (`Homework`, `Test`, `Exam`, `Project`, `Quiz`).
* **Global Benchmarks:** Overall Average Grade **`9.16`** | Median **`9.00`** | Passing Threshold **`6.00`**.
* **Interactive Filtering:** Global slicers for **Grade Type**, **Academic Year**, and **Department** synchronized across report pages.

---

## 🧩 Data Modeling & Star Schema

The report is built on a **Star Schema** data model in Power BI:

* **Fact Table:** `grades` (`grade_id`, `grade_value`, `grade_type`, `grade_date`, linked to `student_id`, `subject_id`, `teacher_id`, `period_id`).
* **Dimension Tables:** `students`, `classes`, `subjects`, `teachers`, `periods`, and a dedicated `Calendar` table for time intelligence.
* **Measures Table:** Centralized `_Measures` table grouping all KPI, variance, risk, and time-intelligence calculations (`Average Grade`, `Median Grade`, `Grades Share %`, `Diff vs Overall AVG`, `Neg Grades Prop`, `YTD_Manual`, `YTD_QuickMeasure`, `MoM_AG%`, `MoM_QuickMeasure`).

![Data Model](07_data_model.png)

---

## 🗂️ Report Architecture (4 Core Pages + 2 Custom Report Page Tooltips)

### 1. Academic Performance Overview (Executive Summary)
![Academic Performance Overview](01_overview.png)

* **Dynamic Sample Context & KPI Cards:** Real-time header displaying filtered sample size (`grades`, `students`, `median`) alongside 6 KPI cards (`AVG Grade`, `Exam AVG`, `Homework AVG`, `Project AVG`, `Quiz AVG`, `Test AVG`).
* **Class & Subject Rankings:** Horizontal bar charts ranking classes (`G9B` leading at `9.50`) and subjects (`Robotics` leading at `9.44`).
* **Geographic Distribution:** Filled map displaying average grade distribution by state.
* **Subject × Class Performance Matrix:** Conditional color-coded heatmap (`red-to-indigo` scale) highlighting strong and underperforming subject-class intersections.
* **Assessment Mix & Timeline:** Donut chart breaking down assessment volume (`Homework 34%`, `Test 31%`, `Exam 14%`, `Project 12%`, `Quiz 9%`), a monthly average grade trend line (`2023-09` to `2026-05`), and a `Core vs. Elective` yearly volume matrix.

---

### 2. Class Performance (Cohort & Risk Analysis)
![Class Performance](02_class_performance.png)

* **Class Summary & Volume Table:** Displays `Students Count`, `Total Grades`, and `Grades Share %` per class without redundant metrics, highlighting cohort concentration (`Grade 10 - Section B` at `15.4%` and `Grade 6 - Section B` at `15.0%`).
* **Benchmark Comparison:** Horizontal bar chart of `Average Grade by Class` with a dynamic **`9.16` overall average reference line**.
* **Negative Grades Risk Analysis:** Combo chart tracking both the count and failure rate (`%`) of grades below `6.00` by assessment type (`Test` shows the highest risk at `21` negative grades / `4.0%`, while `Homework` has the lowest failure rate at `1.6%`).
* **Month-over-Month (MoM) Dynamics & Key Takeaways:** Diverging bar chart highlighting positive vs. negative monthly grade shifts paired with an executive **Key Takeaways** summary card.

---

### 3. Analytics & Time Intelligence
![Analytics & Time Intelligence](03_time_intelligence.png)

* **Daily Average Grade Trend & Benchmarks:** Time-series line chart featuring statistical reference bands (`75th Percentile: 10.00`, `Median: 9.25`, `25th Percentile: 8.43`, `Min Threshold: 6.00`) and built-in forecasting.
* **Time Intelligence Validation (`Quick Measure vs. Custom DAX`):**
  * **Year-to-Date Average Grade:** Compares Power BI's built-in Quick Measure against a custom `DATESYTD` DAX measure (`YTD (Quick)` vs. `YTD (DAX)`).
  * **MoM Grade Change (%):** Validates custom `DATEADD` / `PREVIOUSMONTH` DAX logic against built-in MoM calculations (`MoM % (Quick)` vs. `MoM % (DAX)`).
* **Subject Volume Share:** Ranked bar chart showing percentage share of total grades across all 20 subjects.

---

### 4. Class Details (Drill-Through Page)
![Class Details](04_class_details.png)

* **Interactive Drill-Through:** Configured on both `class_name` and `class_code`, allowing users to right-click any class on the *Overview* or *Class Performance* pages to isolate that cohort.
* **Hierarchical Student Matrix:** Expandable matrix (`Class Name → Student Name`) comparing each student's overall average against `Exam`, `Homework`, `Project`, `Quiz`, and `Test` averages.
* **UX Navigation:** Includes an embedded **Drill-through Guide** card and a minimalist circular **Back** button.

---

### 💡 Custom Report Page Tooltips
* **`MoM%_AG_Details`:** Displays `Year-Month`, `Previous Grade`, `Current Average Grade`, and exact `MoM %` delta on hover over timeline visuals.

![MoM Tooltip](05_tooltip_mom.png)

* **`Matrix_Tooltip`:** Provides instant context (`Average Grade`, `Diff vs Overall AVG`, `Neg Grades Prop`, `Total Grades`) when hovering over class rows.

![Matrix Tooltip](06_tooltip_matrix.png)

---

## 🧮 Key DAX Measures Implemented

* **Core Aggregations & Context:** `Average Grade`, `Median Grade`, `Total Grades`, `Students Count`, `Grades Share %` (using `DIVIDE` and `ALL(classes)`).
* **Variance & Risk Metrics:** `Diff vs Overall AVG` (comparing local filter context against global benchmark) and `Neg Grades Prop` (`%` of grades `< 6.00`).
* **Time Intelligence:** Custom `YTD_Manual`, `Previous Grade`, and `MoM_AG%` validated side-by-side against Power BI Quick Measures.

---

## 🎨 UI/UX & Design Standards

* **Color Palette:** Primary Indigo (`#4F46E5`), Deep Slate (`#1E293B`), Muted Neutral (`#64748B`), and Crimson (`#E11D48`) for negative deltas and risk indicators on a clean light canvas (`#F8FAFC` / `#FFFFFF`).
* **Typography & Layout:** Consistent `Segoe UI` hierarchy, 12px rounded cards with subtle elevation shadows, custom bottom navigation bar, and decluttered data labels.

---

## 🛠️ Tools Used

* **Microsoft Power BI Desktop** (Data Modeling, Star Schema, DAX, Time Intelligence, Conditional Formatting, Custom Tooltips, Drill-Through, Page Navigation)
