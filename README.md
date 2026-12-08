# 🏭 Manufacturing Downtime Analysis

## 📌 Project Overview

Manufacturing Downtime Analysis is a Data Analysis project focused on analyzing production performance and downtime in a beverage manufacturing production line.

The project aims to transform raw production data into meaningful insights that help identify operational issues, understand downtime causes, evaluate product and operator performance, and support data-driven decision-making.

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

The project was implemented through three main stages:

### 1. Python – Data Cleaning & Preparation

Python was used to prepare and clean the raw dataset before database creation.

Key activities included:

- Inspecting the raw Excel workbook and its four sheets.
- Reviewing column names and data types.
- Handling date and time fields.
- Checking batch numbers, units, and recorded values.
- Transforming the `Downtime Factors` sheet from a wide format into a structured format using **Unpivot**.
- Calculating downtime durations in minutes.
- Validating consistency between batch, product, and downtime factor information.
- Exporting the cleaned data for the next stage.

### 2. MySQL – Database Creation

MySQL was used to create and organize the database using the cleaned data.

Key activities included:

- Creating the project database.
- Importing the cleaned datasets.
- Organizing the data into structured tables.
- Preparing the database for analysis and Power BI connectivity.

### 3. Power BI – Data Modeling & Visualization

Power BI was used to connect to the MySQL database, build the data model, and develop interactive dashboards.

Key activities included:

- Connecting Power BI to MySQL.
- Building the data model and relationships.
- Using Power Query for data transformation.
- Creating calculated measures and KPIs using DAX.
- Designing interactive dashboards to explore production performance and downtime.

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

## 💡 Recommendations

Based on the analysis areas, the following recommendations can support production improvement:

- Investigate machine adjustments and machine failures to understand their contribution to downtime.
- Improve machine maintenance and monitoring procedures.
- Review batch changeover procedures to reduce unnecessary delays.
- Improve batch coding procedures and standard operating practices.
- Provide additional training where operational processes require improvement.
- Improve the recording of downtime start and end times to support more accurate analysis.
- Continue monitoring production KPIs to evaluate operational improvements.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and preparation |
| Pandas | Data manipulation and transformation |
| MySQL | Database creation and data storage |
| Power BI | Data modeling and visualization |
| Power Query | Data transformation |
| DAX | Measures and KPI calculations |
| Excel | Raw data source |

---

## 📁 Dataset Overview

The project dataset was provided in an Excel workbook containing four sheets:

- `Line Productivity`
- `Line Downtime`
- `Products`
- `Downtime Factors`

The dataset covers production batches, products, operators, and downtime records from a beverage manufacturing production line.

---

## ⚠️ Scope & Limitations

- The analysis is based on the available dataset and its recorded production period.
- The dataset covers a limited period, so the results should not automatically be generalized to long-term production performance.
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
