
# Original Data Dictionary

## 1. Overview

This document describes the original data dictionary provided by the Business Analyst for the graduation project.

The dataset consists of four original tables related to production and downtime analysis.

The purpose of this document is to describe the original tables, fields, and their business definitions before any data modeling or data warehouse enhancements.

## 2. Original Database Tables

The original dataset contains four tables:

1. Line Productivity
2. Products
3. Line Downtime
4. Downtime Factors

---

## 3. Table Descriptions and Fields

### 3.1 Line Productivity

**Description:** Fact table containing details for each batch produced.

| Field | Description |
|---|---|
| Date | Date the batch was produced |
| Product | ID for the product produced in the batch |
| Batch | Unique ID for the batch produced |
| Operator | Production line operator in charge of the batch |
| Start Time | Time the batch production started |
| End Time | Time the batch production ended |

### 3.2 Products

**Description:** Dimension table with details on each product.

| Field | Description |
|---|---|
| Product | Unique product ID |
| Flavor | Soda flavor for the product |
| Size | Product size (volume) |
| Min batch time | Minimum time required to produce a batch (with no downtime) |

### 3.3 Line Downtime

**Description:** Fact table containing downtime (in minutes) by factor for each batch.

| Field | Description |
|---|---|
| Batch | Unique ID for the batch produced |
| Downtime factor | Downtime minutes for each factor ID (across columns) |

### 3.4 Downtime Factors

**Description:** Dimension table with details on each downtime factor.

| Field | Description |
|---|---|
| Factor | Unique ID for each downtime factor |
| Description | Downtime factor description |
| Operator Error | Is this due to operator error? (Yes/No) |

---

## 4. Documentation Notes

- This document represents the original data dictionary received from the Business Analyst.
- It includes only the four original tables.
- No additional dimension tables introduced during the data warehouse modeling phase are included.
- The original field descriptions have been preserved.

## 5. Project Documentation

The enhanced data warehouse schema, including the additional DimBatch and DimDate tables, is documented separately in the Enhanced Data Warehouse Metadata file.
