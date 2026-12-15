# 📊 TESDA Data Analytics Level III (NC III) Portfolio

Welcome to my **Data Analytics Level III (NC III)** portfolio! This repository showcases hands-on laboratory exercises, data cleaning workflows, spreadsheet modeling, and interactive Power BI dashboards completed during my training at **TECHVOC Skills, Inc.**

---

## 🎯 Program Overview & Core Competencies

The **TESDA Data Analytics NC III** qualification focuses on transforming raw, unstructured data into actionable business insights. Throughout this program, I have developed proficiency in:

* **Data Preparation & Cleaning:** Auditing raw datasets, handling missing values, standardizing inconsistent text/date formats, removing duplicates, and creating derived categorical buckets.
* **Spreadsheet Modeling & Analysis:** Building dynamic formulas (`VLOOKUP`, `XLOOKUP`, `SUMIFS`, `COUNTIFS`, nested logical functions), Pivot Tables, and automated incentive/commission calculators.
* **Data Visualization & BI Reporting:** Designing interactive dashboards, KPI scorecards, and executive visual reports using **Microsoft Power BI** and **Microsoft Excel**.

---

## 📂 Repository Directory Structure

```text
tesda-data-analytics-nc3-portfolio/
├── CLUSTER QUOTA sheet Activity/
│   ├── Benedict Policarpio - COMMISSION INCENTIVES TRY TEST.xlsx
│   └── Instruction.docx
├── Institutional Assessment_ MOVIE Industry Performance Analytics/
│   ├── benedict_policarpio_institutional_assessment_dashboard_screenshot.jpg
│   ├── benedict_policarpio_institutional_assessment_excel.xlsx
│   └── benedict_policarpio_institutional_assessment_powerbi.pbix
├── Retail Store Sales Activity/
│   └── Benedict Policarpio - retail_store_sales1.xlsx
├── .gitattributes
└── README.md
```

---

## 📁 Featured Projects & Laboratory Exercises

### 1. Institutional Assessment: Movie Industry Performance & Financial Analytics

* **Folder:** `Institutional Assessment_ MOVIE Industry Performance Analytics/`
* **Files:**
  * `benedict_policarpio_institutional_assessment_powerbi.pbix` *(Interactive Power BI Report)*
  * `benedict_policarpio_institutional_assessment_excel.xlsx` *(Cleaned & Modeled Dataset)*
  * `benedict_policarpio_institutional_assessment_dashboard_screenshot.jpg` *(Dashboard Preview)*
* **Objective:** Conduct an end-to-end financial and performance evaluation of the global film industry (2000–2017), analyzing box office revenue, production budgets, audience ratings, and runtime categories.
* **Dashboard Highlights & Analytical Insights:**
  * **Executive KPI Scorecards:** Tracked **\$374.90bn** in Total Revenue, **\$129.97bn** in Total Budget, an **Average Rating of 6.19**, and identified **Minions** as the Top Movie by Popularity.
  * **Release Trend Analysis:** Visualized annual movie production volume from 2000 to 2017 using an area trend chart to identify industry growth peaks.
  * **Budget vs. Revenue Correlation:** Built a scatter plot analyzing return on investment across varying production budget tiers.
  * **Runtime Bucket Segmentation:** Categorized films into `<90 mins`, `90–120 mins`, and `>120 mins` buckets, demonstrating that `90–120 mins` feature films generate the highest total box office revenue (\~\$200bn).
  * **Top Performers & Language Breakdown:** Ranked the **Top 10 Movies by Revenue** (led by *Avatar* and *Star Wars: The Force Awakens*) alongside **Average Rating by Original Language**, paired with dynamic slicers for `Language`, `Year`, and `Runtime Bucket`.

---

### 2. Cluster Quota & Commission Incentives Calculator

* **Folder:** `CLUSTER QUOTA sheet Activity/`
* **Files:**
  * `Benedict Policarpio - COMMISSION INCENTIVES TRY TEST.xlsx`
  * `Instruction.docx`
* **Objective:** Consolidate multi-branch retail sales data (`RAW` and `AREA SUPERVISOR` sheets) into a dynamic `CLUSTER QUOTA` matrix to map area supervisors, aggregate brand-by-store revenue, and compute overall performance totals.
* **Key Skills & Techniques Used:**
  * **Multi-Criteria Aggregation (`SUMIFS`):** Pulled and summed total sales from the `RAW` sheet across a brand-by-store matrix (**Makati, Trinoma, Alabang, Manila Bay**), matching both brand rows and store columns dynamically.
  * **Dynamic Supervisor Mapping (`VLOOKUP` / `XLOOKUP`):** Automated the population of Area Supervisor names above each store column header by cross-referencing the `AREA SUPERVISOR` lookup table.
  * **Sales Performance Rollups:** Calculated overall sales totals per individual seller (e.g., Jerwin, Ivan, Jessa, Alvin) and per store branch to track quota attainment and incentive eligibility.

---

### 3. Retail Store Sales Data Cleaning & Exploratory Analysis

* **Folder:** `Retail Store Sales Activity/`
* **File:** `Benedict Policarpio - retail_store_sales1.xlsx`
* **Objective:** Clean, standardize, and analyze a raw retail transaction dataset to uncover revenue trends, top-selling product categories, and customer purchasing behavior.
* **Key Skills & Techniques Used:**
  * **Data Wrangling & Auditing:** Standardizing currency and date formats, resolving missing or inconsistent entries, and validating transaction records.
  * **Aggregation & Reporting:** Utilizing Pivot Tables and conditional summary formulas (`SUMIFS`, `COUNTIFS`) to break down sales performance across product lines and store locations.

---

## 🛠️ Tools & Technologies

| Category | Tools & Platforms |
| :--- | :--- |
| **BI & Data Visualization** | Microsoft Power BI (DAX, Interactive Slicers, Custom Visuals) |
| **Spreadsheets & Modeling** | Microsoft Excel (Pivot Tables, Power Query, `XLOOKUP`, `VLOOKUP`, `SUMIFS`) |
| **Version Control** | Git & GitHub |

---

## 🚀 How to Explore This Repository

1. **Clone the repository:**

   ```bash
   git clone https://github.com/<your-username>/tesda-data-analytics-nc3-portfolio.git
   ```
2. **Explore the Files:**
   * **Power BI:** Open `.pbix` files using **Microsoft Power BI Desktop** (or view the included `.jpg` dashboard screenshot directly on GitHub).
   * **Excel:** Open `.xlsx` workbooks in **Microsoft Excel** to inspect the underlying formulas, lookup tables, and data models.

---

## 👤 Author

**Benedict Policarpio**\
*Data Analytics Level III Trainee — TECHVOC Skills, Inc.*

* Feel free to connect with me or reach out if you have feedback on any of my analytical workflows!