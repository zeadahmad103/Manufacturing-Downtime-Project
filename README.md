
# 🏭 Manufacturing Downtime Analysis
### DEPI Graduation Project | Data Analysis Track

<p align="center">
  <b>Turning Manufacturing Data into Actionable Insights</b>
  <br>
  Analyzing production efficiency, machine downtime, product performance, and operator-related patterns.
</p>

---

## 📌 Project Overview

How much production time is lost due to machine downtime? Which products perform better on the production line? And what are the main factors affecting manufacturing efficiency?

These are the key questions addressed in our **Manufacturing Downtime Analysis** project.

As part of our DEPI Graduation Project, our team analyzed manufacturing data from a beverage production line to understand production performance, identify downtime causes, and discover opportunities for operational improvement.

We followed an end-to-end data analysis workflow, starting with data cleaning using Python, creating a database using MySQL, and building interactive dashboards in Microsoft Power BI.

---

## 🎯 Project Objectives

Our main objectives were to:

- Analyze production performance across different products.
- Measure actual production time against standard production time.
- Identify the main causes of manufacturing downtime.
- Evaluate machine performance and downtime patterns.
- Explore operator-related performance indicators.
- Calculate and monitor key production efficiency metrics.
- Provide actionable insights to support better operational decisions.

---

## 🔄 Project Workflow

Our project followed three main stages:

### 1. Data Cleaning & Preparation — Python 🐍

The initial data was provided in an Excel workbook containing four sheets:

- `Line Productivity`
- `Line Downtime`
- `Products`
- `Downtime Factors`

During this stage, we:

- Inspected column names and data types.
- Reviewed dates, start times, and end times.
- Checked batch numbers and product identifiers.
- Standardized data to prepare it for integration.
- Transformed the Downtime Factors table from a wide format into a structured format using **Unpivot**.
- Calculated downtime durations in minutes.
- Exported the cleaned data into a separate file.

This process helped prepare consistent data for database creation and analysis.

### 2. Database Creation — MySQL 🗄️

After cleaning the data, we used MySQL to create the project database.

This stage helped organize the prepared data and establish a structured data source for the analytical workflow.

### 3. Data Modeling & Visualization — Power BI 📊

We used Microsoft Power BI to connect the data and build the analytical model.

The Power BI stage included:

- Connecting the project data.
- Building relationships between production and downtime data.
- Organizing relevant batch, product, operator, date, and downtime information.
- Using Power Query for additional data transformation.
- Applying DAX to develop calculated measures and KPIs.
- Creating interactive dashboards to explore production performance.

---

## 📊 Key Analysis & Insights

The project focused on five main analytical areas.

### 1. Production Overview

Analyzed the overall production activity across the selected period.

Key indicators included:

- Total production batches.
- Total recorded production duration.
- Total downtime.
- Downtime events.
- Daily production trends.

### 2. Product Performance

Compared the performance of different products on the same production line.

The analysis considered:

- Number of batches per product.
- Average actual batch duration.
- Standard production time.
- Product-level production efficiency.

**Key insight:** Products do not necessarily perform at the same rate. Differences in standard production time and actual batch duration should be considered when comparing performance.

### 3. Downtime Analysis

Investigated where production time was lost and which factors contributed most to interruptions.

The analysis included:

- Total downtime duration.
- Number of downtime events.
- Downtime by machine-related causes.
- Downtime by operational causes.
- Downtime factor comparisons.

**Key insight:** Machine adjustment and machine failure were among the major downtime contributors in the analyzed data, highlighting opportunities for maintenance and operational improvements.

### 4. Operator Efficiency

Explored operator-related performance indicators and downtime classifications.

The analysis considered:

- Average batch duration by operator.
- Number of batches handled.
- Operator-related downtime.
- Different downtime patterns across operators.

**Important note:** Operator-related classifications are treated as analytical indicators, not personal judgments. The limited number of batches per operator means the results should be interpreted carefully.

### 5. Production Efficiency

Combined production performance indicators to evaluate how actual production duration compared with standard production duration.

The analysis used:

- Actual production duration.
- Standard production duration.
- Production efficiency.
- Differences between actual and standard time.

This helped highlight potential efficiency gaps and areas requiring further investigation.

---

## 💡 Recommendations

Based on the analytical findings, the project highlights several opportunities for improvement:

1. **Improve Machine Maintenance:** Investigate machine failure and adjustment patterns to reduce production interruptions.
2. **Optimize Changeover Procedures:** Review batch change and coding procedures to minimize avoidable delays.
3. **Enhance Operational Training:** Use recurring downtime patterns to identify opportunities for improving operating procedures and training.
4. **Improve Downtime Recording:** Record downtime start and end times consistently to support more accurate analysis.
5. **Monitor Product Performance:** Consider product-specific standard times when evaluating production efficiency.

---

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data cleaning and preparation |
| MySQL | Database creation and data storage |
| Microsoft Power BI | Data modeling, dashboards, and visualization |
| Power Query | Data transformation |
| DAX | Calculated measures and KPI development |
| Microsoft Excel | Original data source |

---

## ⚠️ Project Scope & Limitations

To interpret the findings correctly, some limitations should be considered:

- The analysis covers a limited period of six days.
- The dataset contains 38 production batches.
- Some products and operators have limited observations.
- Operator-related classifications do not establish individual responsibility.
- The available data does not provide all the information required to calculate Overall Equipment Effectiveness (OEE).
- The analysis focuses on recorded production time and downtime rather than financial losses or downtime costs.

Therefore, the findings describe the analyzed period and identify opportunities for further investigation. They should not be treated as long-term conclusions about the entire manufacturing operation.

---

## 👥 Project Team

| Team Member | Role |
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

---

<p align="center">
  <b>From Raw Data to Meaningful Insights</b>
  <br>
  <i>Understanding downtime. Improving production. Supporting better decisions.</i>
</p>
