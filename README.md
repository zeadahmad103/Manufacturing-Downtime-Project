# 🏭 Manufacturing Downtime Analysis

## 📌 Project Overview

Manufacturing Downtime Analysis is a Data Analysis project focused on analyzing production performance and downtime in a beverage manufacturing production line.

The project transforms raw production data into meaningful insights that help identify operational issues, understand downtime causes, evaluate product and operator performance, and support data-driven decision-making.

The project was developed as part of the **Digital Egypt Pioneers Initiative (DEPI)** – Data Analysis Track.

---

## 🎯 Project Objectives

- Analyze production performance and productivity.
- Identify the main causes of machine downtime.
- Evaluate product performance and production efficiency.
- Analyze operator performance and downtime patterns.
- Build interactive dashboards to support business decisions.
- Provide recommendations to improve production operations and reduce downtime.

---

## 🗺️ Project Roadmap

<p align="center">
  <img src="images/project-roadmap.png" alt="Manufacturing Downtime Analysis Roadmap" width="900">
</p>

---

## ⚙️ Project Workflow

The project was delivered through two connected pipelines built on the same data model:

1. **Primary pipeline (powers the final dashboards):** Excel → Power Query → Power BI Data Model (DAX) → 5 dashboards.
2. **Database extension (built after the dashboards were completed):** Python → MySQL → tested with Power BI.

### 1. Primary Pipeline – Power Query & DAX → Dashboards

The final dashboards in this project are built directly on the Excel workbook using Power Query and DAX.

Key activities included:

- Loading the four worksheets of the source workbook into Power BI.
- Using **Power Query** to clean the data, fix data types, and **unpivot** the wide `Line Downtime` matrix into one row per batch and downtime factor.
- Calculating batch durations from start and end times and converting minutes to hours for reporting.
- Building two additional dimension tables, **DimDate** and **DimBatches**, using **DAX** to improve the data model.
- Defining relationships and modeling the data as a **Galaxy Schema** (two fact tables sharing common dimensions).
- Creating a dedicated measures table with calculated columns, measures, and KPIs using **DAX**, so every dashboard reports the same numbers.
- Designing five interactive dashboards, including custom HTML visuals.

### 2. Database Extension – Python & MySQL

After the Power BI work was completed, the same model was rebuilt as a relational database to show that it can be moved into a proper database layer.

**Python – Data Cleaning & Preparation**

- Inspecting the raw Excel workbook and its four sheets.
- Reviewing column names and data types.
- Handling date and time fields.
- Transforming the `Line Downtime` sheet from a wide format into a structured format using **Unpivot**.
- Validating consistency between batch, product, and downtime factor information.
- Exporting the cleaned data as files ready for import.

**MySQL – Database Creation**

- Creating the `fazi` database on MySQL 8.0.
- Creating six tables (two fact tables and four dimension tables) with five foreign keys.
- Importing the cleaned datasets and defining the relationships.
- Connecting Power BI to the MySQL database as a test. The model worked as expected.

> **Note:** The final dashboards are based on the Power Query + DAX pipeline. The MySQL layer was built after the project was completed, mirroring the same model. `DimBatch` / `DimDate` in Power BI correspond to `dimbatches` / `dimdate` in MySQL.

---

## 📸 Dashboards

> Add the dashboard screenshots to `images/dashboards/` using the file names below.

### 1. Production Overview
![Production Overview](images/01-production-overview.png)

### 2. Product Performance
![Product Performance](images/02-product-performance.png)

### 3. Downtime Analysis
![Downtime Analysis](images/03-downtime-analysis.png)

### 4. Operator Efficiency
![Operator Efficiency](images/04-operator-efficiency.png)

### 5. Production Efficiency
![Production Efficiency](images/05-production-efficiency.png)

---

## 🧱 Data Model

The data model follows a **Galaxy Schema (Fact Constellation)**:

| Table | Type | Description |
|---|---|---|
| Line Productivity | Fact | One row per production batch (date, product, operator, start and end time). |
| Line Downtime | Fact | Downtime minutes per batch and downtime factor. |
| Products | Dimension | Flavor, size, and minimum batch time. |
| Downtime Factors | Dimension | Factor description and operator-error flag. |
| DimBatch | Dimension | Shared dimension linking both fact tables. |
| DimDate | Dimension | Calendar attributes for time-based analysis. |

<p align="center">
  <img src="Database%20Design/PowerBI_Data_Model.png" alt="Power BI Data Model" width="800">
</p>

---

## 📊 Key Analysis & Insights

The analysis focused on five main areas:

### 1. Production Overview

- Analyzing overall production performance.
- Monitoring production batches and recorded production time.
- Exploring production trends over the available period.
- Understanding the relationship between production time and downtime.

### 2. Product Performance

- Comparing production performance across different products.
- Analyzing batch counts and average batch duration.
- Comparing actual production duration with standard production time.
- Identifying products that may require further operational investigation.

### 3. Downtime Analysis

- Analyzing total recorded downtime.
- Identifying the most frequent downtime causes.
- Comparing downtime duration across different factors.
- Investigating machine-related issues and other operational interruptions.

### 4. Operator Efficiency

- Comparing production performance across operators.
- Analyzing average batch duration.
- Exploring downtime patterns associated with operator records.
- Identifying areas where additional investigation or training may be useful.

### 5. Production Efficiency

- Comparing actual production duration with standard production duration.
- Calculating production efficiency.
- Identifying the gap between actual and expected production time.

---

## 🔑 Headline Results

| Metric | Value |
|---|---|
| Production batches analyzed | 38 (29 Aug – 3 Sep 2024) |
| Recorded production time | 64.3 hours |
| Recorded downtime | 23.1 hours across 61 events |
| Production efficiency | 64.02% (2,470 standard min ÷ 3,858 actual min) |
| Largest downtime causes | Machine adjustment and machine failure: 9.7 hours, 23 of 61 events |
| Downtime classified as operator error | 56% of downtime minutes |
| Average batch time vs. standard | 101.5 min vs. 60 min |

---

## 💡 Recommendations

Based on the analysis, the following recommendations can support production improvement:

- Investigate machine adjustments and machine failures to understand their contribution to downtime.
- Improve machine maintenance and monitoring procedures.
- Review batch changeover procedures to reduce unnecessary delays.
- Improve batch coding procedures and standard operating practices.
- Provide additional training where operational processes require improvement.
- Review slow products (for example CO-2L) to check whether standard times or line settings need revisiting.
- Improve the recording of downtime start and end times to support more accurate analysis.
- Continue monitoring production KPIs to evaluate operational improvements.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Excel | Raw data source |
| Power BI | Data modeling and visualization |
| Power Query | Data cleaning, unpivoting, and transformation |
| DAX | DimDate, DimBatches, calculated columns, measures, and KPIs |
| Python (Pandas) | Data cleaning and preparation for the database layer |
| MySQL | Relational database creation and data storage |

---

## 📁 Dataset Overview

The project dataset was provided in an Excel workbook containing four sheets:

- `Line Productivity`
- `Line Downtime`
- `Products`
- `Downtime Factors`

The dataset covers production batches, products, operators, and downtime records from a beverage manufacturing production line.

---

## 📂 Repository Structure

```
Manufacturing-Downtime-Project/
├── README.md
├── images/
│   ├── project-roadmap.png
│   └── dashboards/                  # dashboard screenshots
├── Database Design/
│   ├── ERD.png
│   ├── EER Diagram.pdf
│   ├── PowerBI_Data_Model.png
│   └── Enhanced_Data_Warehouse_Metadata.md
└── Project Documentation/
    ├── Manufacturing_Line_Productivity.xlsx          # raw dataset
    ├── Original_Data_Dictionary.md
    ├── Planning, Literature Review & Requirements Gathering.pdf
    ├── Manufacturing Downtime System Analysis & Design.pdf
    ├── Implementation (Source Code & Execution).pdf  # Python, DAX, HTML visuals
    ├── Implementation DB (Source Code).pdf           # MySQL scripts
    └── Final Presentation & Reports.pdf
```

---

## ⚠️ Scope & Limitations

- The analysis is based on the available dataset and its recorded production period (38 batches over six days and four operators).
- The dataset covers a limited period, so the results should not automatically be generalized to long-term production performance.
- The operator-error flag comes from the source workbook and is reported as recorded, not as proof that an individual caused an incident.
- Some recorded downtime information may require further validation for more accurate calculations.
- Cost and revenue information was not available; therefore, the financial impact of downtime could not be calculated.
- Overall Equipment Effectiveness (OEE) was not calculated because the available data did not contain all the required components.

---

## 👥 Project Team

| Name | Role |
|---|---|
| Ziad Ahmed | Team Leader |
| Eng. Moddather Hamada | Team Member |
| Eng. Fathi Shehta | Team Member |
| Eng. Mohammed Gamal | Team Member |
| Eng. Alaa Salah | Team Member |
| Eng. Nada Elshaer | Team Member |

---

## 🎓 Program Information

**Program:** Digital Egypt Pioneers Initiative (DEPI)  
**Track:** Data Analysis  
**Project:** Manufacturing Downtime Analysis
