
# Enhanced Data Warehouse Metadata

## 1. Overview

This document describes the enhanced data warehouse design developed during the graduation project.

The original dataset was provided by the Business Analyst and consisted of four tables related to production and downtime analysis.

During the data modeling phase, two additional dimension tables, DimBatch and DimDate, were introduced to improve the data warehouse structure and support analytical reporting.

The final design consists of two fact tables and four dimension tables, following a Galaxy Schema (Fact Constellation Schema) architecture.

---

## 2. Final Data Warehouse Tables

The enhanced data warehouse consists of six tables:

### Fact Tables
1. Line Productivity
2. Line Downtime

### Dimension Tables
1. Products
2. Downtime Factors
3. DimBatch
4. DimDate

---

## 3. Table-Level Metadata

| Table Name | Table Type | Description |
|---|---|---|
| Line Productivity | Fact Table | Contains production details for each manufactured batch, including product, operator, production date, and production start and end times. |
| Line Downtime | Fact Table | Contains downtime duration in minutes for each batch, classified by downtime factor. |
| Products | Dimension Table | Contains descriptive information about manufactured products, including flavor, size, and minimum batch production time. |
| Downtime Factors | Dimension Table | Contains descriptions and classifications of factors responsible for production downtime. |
| DimBatch | Dimension Table | Contains unique batch identifiers and acts as a shared dimension between the two fact tables. |
| DimDate | Dimension Table | Contains calendar attributes used for time-based production analysis. |

---

## 4. Column-Level Metadata

### 4.1 Line Productivity

**Table Type:** Fact Table

**Description:** Contains details for each production batch.

| Column Name | Description |
|---|---|
| Date | Date on which the production batch was manufactured. |
| Product | Unique identifier of the product manufactured in the batch. |
| Batch | Unique identifier of the production batch. |
| Operator | Operator responsible for the production batch. |
| Start Time | Time at which production started. |
| End Time | Time at which production ended. |

### 4.2 Line Downtime

**Table Type:** Fact Table

**Description:** Contains downtime duration for each batch and downtime factor.

| Column Name | Description |
|---|---|
| Batch | Unique identifier of the production batch. |
| Downtime Factor | Identifier of the factor responsible for production downtime. |
| Downtime Minutes | Number of minutes lost due to the associated downtime factor. |

### 4.3 Products

**Table Type:** Dimension Table

**Description:** Contains descriptive details about manufactured products.

| Column Name | Description |
|---|---|
| Product | Unique identifier for each product. |
| Flavor | Soda flavor associated with the product. |
| Size | Product size or volume. |
| Min Batch Time | Minimum time required to produce a batch without downtime. |

### 4.4 Downtime Factors

**Table Type:** Dimension Table

**Description:** Contains details about production downtime factors.

| Column Name | Description |
|---|---|
| Factor | Unique identifier for each downtime factor. |
| Description | Description of the downtime factor. |
| Operator Error | Indicates whether the downtime factor is related to operator error (Yes/No). |

### 4.5 DimBatch

**Table Type:** Dimension Table

**Description:** Contains batch identifiers and serves as a shared dimension between the production and downtime fact tables.

| Column Name | Description |
|---|---|
| Batch | Unique identifier for each production batch. |

### 4.6 DimDate

**Table Type:** Dimension Table

**Description:** Contains calendar information to support time-based analysis.

| Column Name | Description |
|---|---|
| Date | Unique calendar date. |
| Day | Day number within the month. |
| Day_Name | Name of the day of the week. |
| Month_Name | Full name of the month. |
| Month_Number | Numeric representation of the month. |
| Month_Short | Abbreviated month name. |
| Quarter | Calendar quarter. |
| Year | Calendar year. |
| YearMonth | Year and month combination (YYYY-MM). |

---

## 5. Primary Keys and Foreign Keys

### 5.1 Primary Keys

| Table Name | Primary Key |
|---|---|
| Products | Product |
| Downtime Factors | Factor |
| DimBatch | Batch |
| DimDate | Date |

### 5.2 Foreign Keys

| Fact Table | Foreign Key | Referenced Dimension | Referenced Key |
|---|---|---|---|
| Line Productivity | Product | Products | Product |
| Line Productivity | Date | DimDate | Date |
| Line Productivity | Batch | DimBatch | Batch |
| Line Downtime | Batch | DimBatch | Batch |
| Line Downtime | Downtime Factor | Downtime Factors | Factor |

---

## 6. Relationships Metadata

| Parent Dimension | Child Fact Table | Relationship |
|---|---|---|
| Products | Line Productivity | One-to-Many |
| DimDate | Line Productivity | One-to-Many |
| DimBatch | Line Productivity | One-to-Many |
| DimBatch | Line Downtime | One-to-Many |
| Downtime Factors | Line Downtime | One-to-Many |

---

## 7. Data Warehouse Schema Design

The final data warehouse follows a Galaxy Schema (Fact Constellation Schema).

This architecture contains multiple fact tables that share common dimensions.

### Shared Dimension

DimBatch is shared between:
- Line Productivity
- Line Downtime

### Other Dimension Relationships

- Products is connected to Line Productivity.
- DimDate is connected to Line Productivity.
- Downtime Factors is connected to Line Downtime.

This structure avoids direct relationships between fact tables and provides a more organized dimensional model.

---

## 8. Design Enhancements

Two dimension tables were introduced during the data warehouse modeling phase.

### 8.1 DimBatch

DimBatch was added to act as a shared dimension between the two fact tables.

Its purpose is to establish relationships through a common batch dimension rather than creating a direct fact-to-fact relationship.

### 8.2 DimDate

DimDate was added to provide calendar attributes and support time-based analysis.

It enables reporting by day, month, quarter, and year.

---

## 9. Business Rules

1. Each production batch is identified by a unique Batch ID.
2. Each production batch is associated with a product and production date.
3. Production duration is determined using the start and end times.
4. Downtime is recorded in minutes and classified by downtime factor.
5. Each downtime factor has an associated description and operator error classification.
6. Min Batch Time represents the minimum production time required without downtime.

---

## 10. Documentation Notes

- This document represents the enhanced data warehouse structure developed by the project team.
- The original four tables were retained and integrated into the enhanced model.
- DimBatch and DimDate were introduced during the data modeling phase.
- The final architecture follows a Galaxy Schema.
- The original data dictionary is documented separately in Original_Data_Dictionary.md.
- The Enhanced ERD represents the relationships between the six tables.

