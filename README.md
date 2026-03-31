# 📊 Economic Intelligence Data Warehouse & Analytics System for India

> **Transforming raw economic data into actionable insights through data warehousing, OLAP, clustering, and association rule mining.**

---
## Github Link : https://github.com/sachingiri01/Multidimensional_Economic_Intelligence_System_23
## 👥 Team Members

| Name | Roll Number |
|------|-------------|
| Aman Kumar | 2023BCS0033 |
| Sachin Kumar Giri | 2023BCD009 |
| Ashish Ranjan | 2023BCS0027 |
| Ansh Singh | 2023BCS0120 |

---

## 📌 Problem Statement

India generates massive volumes of economic data from various official and institutional sources — GDP, CPI, WPI, trade statistics, and state-wise economic indicators. However, this data is:

- Distributed across multiple platforms
- Stored in inconsistent formats
- Contains missing values and irregularities
- Difficult to integrate and analyze directly
- Not optimized for decision-making

Due to these issues, extracting meaningful insights becomes complex and inefficient.

### 🎯 Our Solution

We developed an **Economic Intelligence System** that:

- Integrates multiple datasets into a **unified structure**
- Stores data using a **Data Warehouse (Star Schema)**
- Performs advanced analytics using:
  - OLAP (Online Analytical Processing) — Roll-up, Drill-down, Slice, Dice
  - Clustering (K-Means) — Unsupervised pattern discovery
  - Association Rule Mining (Apriori) — Economic relationship discovery
  - Trend Analysis — GDP and trade over time
  - Anomaly Detection — Outlier identification

The system transforms raw economic data into **actionable insights for policy-making and strategic planning**.

---

## 🎯 Objectives

- Convert raw and unstructured economic data into structured insights
- Design and implement a **Data Warehouse architecture (Star Schema)**
- Enable **multi-dimensional data analysis using OLAP operations**
- Identify hidden patterns using:
  - **Clustering** (unsupervised learning via K-Means)
  - **Association Rule Mining** (Apriori algorithm)
- Analyze economic growth trends over time
- Detect anomalies and outliers in economic indicators
- Build visualizations for better interpretation
- Support data-driven economic decision-making

---

## 📂 Dataset

### 📌 Data Sources

The project integrates four national-level datasets:

| Dataset | Description |
|---------|-------------|
| **GDP Dataset** | Monthly → Yearly GDP values; represents overall economic output |
| **Inflation Dataset (CPI & WPI)** | Consumer Price Index and Wholesale Price Index; measures price changes |
| **Trade Dataset** | Exports and imports; reflects international trade dynamics |
| **GSDP Dataset** | Gross State Domestic Product; captures state-wise economic contribution |

### 📊 Dataset Overview

- **Time Range:** Approximately 2010–2022
- **Coverage:** National-level and state-level data
- **Granularity:** Monthly (GDP), Yearly (Trade, GSDP), Annual (Inflation)

### 📈 Variables Used

| Variable | Description |
|----------|-------------|
| `Year` | Time dimension |
| `GDP` | Total economic output (national level) |
| `Exports` | Value of goods/services exported |
| `Imports` | Value of goods/services imported |
| `Trade Balance` | Derived: `Exports − Imports` (surplus/deficit indicator) |
| `Inflation (CPI/WPI)` | Price level changes affecting purchasing power |
| `State` | Region identifier used in GSDP analysis |

### 🧠 Key Attribute Insights

- **GDP** indicates overall economic performance and growth trajectory
- **Exports & Imports** reflect international trade dynamics and competitiveness
- **Trade Balance** shows whether India runs a surplus or deficit
- **Inflation** measures impact on purchasing power and economic stability
- **GSDP** highlights regional economic disparities between states

---

## ⚙️ Methodology

The project follows a structured 7-step pipeline:

```
Data Collection → Data Cleaning → Data Integration → Data Storage
       → Data Analysis → Visualization → Decision Making
```

---

### 🔹 Step 1: Data Preprocessing (Data Cleaning)

Raw datasets contained several issues that needed resolution before analysis.

**Problems Identified:**
- Inconsistent column formats across datasets
- Missing values disrupting calculations
- Year format mismatches (e.g., `"2017-18"` vs `"2017"`)
- Wide (pivot-style) structure incompatible with analysis tools

**Steps Performed:**

#### 1. Standardization
- Converted all column names to lowercase
- Ensured consistent naming conventions across all datasets
- Unified structural format for seamless merging

#### 2. Year Format Correction
- Converted fiscal formats like `"2017-18"` → `"2017"`
- Ensured uniform time representation across all datasets for proper joining

#### 3. Data Reshaping (Wide → Long Format)
- Converted wide-format datasets to long format (pivoting)
- Benefits:
  - Easier aggregation and grouping
  - Better compatibility with visualization libraries (ggplot, seaborn)
  - Enables proper OLAP operations

#### 4. Missing Value Handling
- `0` — used for minimal-impact scenarios (e.g., missing trade records)
- **Mean imputation** — used for statistically meaningful replacement of numeric indicators

---

### 🔹 Step 2: Data Integration & Warehouse Design

A **Data Warehouse** was built using a **Star Schema** to provide a single source of truth for all analytics.

#### ⭐ What is a Star Schema?

A schema where:
- One central **Fact Table** stores all measurable (quantitative) data
- Multiple **Dimension Tables** provide contextual/descriptive attributes

#### ⭐ Fact Table: `fact_economy`

The core table storing all measurable economic metrics:

| Column | Type | Description |
|--------|------|-------------|
| `year_id` | int | Foreign key → `Dim_Year` |
| `state_id` | int | Foreign key → `Dim_State` |
| `gdp` | double | Total economic output |
| `exports` | double | Trade outflow value |
| `imports` | double | Trade inflow value |
| `trade_balance` | double | Derived: `exports − imports` |

#### 📌 Derived Feature

```python
trade_balance = exports - imports
```

This derived metric directly identifies:
- **Trade Surplus** → positive trade balance
- **Trade Deficit** → negative trade balance

#### ⭐ Dimension Tables

| Table | Primary Key | Key Attributes | Purpose |
|-------|-------------|----------------|---------|
| `Dim_Year` | `year_id` | `year`, `period` | Time-related attributes |
| `Dim_State` | `state_id` | `state_name`, `region` | State information for GSDP |
| `Dim_Indicator` | `indicator_id` | `type`, `unit` | Type of economic indicator |
| `Dim_Trade` | `trade_id` | `export_category`, `import_category` | Trade categories |

#### 🎯 Why a Data Warehouse?

- Provides a **single source of truth** across all datasets
- Enables **fast queries** through pre-aggregated structures
- Supports **OLAP operations** (Roll-up, Drill-down, Slice, Dice)
- Allows **multi-variable analysis** across time, state, and indicator dimensions
- Merges GDP + Inflation to check economic relationships
- Merges GDP + GSDP to verify national GDP vs. sum of states

---

### 🔹 Step 3: OLAP Operations (Online Analytical Processing)

OLAP enables **multi-dimensional data analysis** across various levels of granularity.

| Operation | Description | Example |
|-----------|-------------|---------|
| **Roll-up** | Aggregates data to higher level | Monthly GDP → Yearly GDP |
| **Drill-down** | Breaks data into finer levels | Year → Quarter → Month |
| **Slice** | Filters on one dimension | `WHERE year = 2020` |
| **Dice** | Filters on multiple dimensions | GDP + CPI for specific states & years |

**Used for:**
- Trend analysis across time periods
- Comparative studies between states and years

---

### 🔹 Step 4: Data Mining Techniques

#### 📌 (A) Clustering — K-Means Algorithm

**What is Clustering?**
An unsupervised learning technique that groups similar data points together without predefined labels.

**Features Used:**
- GDP
- Exports
- Imports
- Trade Balance

**Why K-Means?**
- Simple, efficient, and scalable
- Works well for numerical economic data
- Discovers hidden patterns without requiring pre-labeled data

**Goal:**
Group similar economic years/states to identify:
- **High-growth clusters** (Cluster 1 — high GDP, high trade)
- **Medium-growth clusters** (Cluster 2 — moderate indicators)
- **Low-growth clusters** (Cluster 3 — lower GDP, lower trade)

**Output:** The clustering visualization (quarterly data, 2012–2022) clearly separates years into 3 economic performance groups.

---

#### 📌 (B) Association Rule Mining — Apriori Algorithm

**What is Apriori?**
A rule-based algorithm used to find frequent patterns and relationships between variables.

**Example Rule Discovered:**
```
If Exports = High → GDP = High
(Support: X%, Confidence: Y%)
```

**Steps:**
1. Convert numerical data → categorical bins: **High / Medium / Low**
2. Apply Apriori algorithm on the binned data
3. Generate association rules based on:
   - **Support** — how frequently the pattern appears
   - **Confidence** — how reliably the rule holds

**Why Apriori?**
- Identifies hidden economic relationships
- Useful for policy-level economic pattern discovery
- Analogous to market basket analysis, applied to economic indicators

---

### 🔹 Step 5: Exploratory Data Analysis (EDA)

EDA was performed to understand the data before advanced modeling.

**Analysis Performed:**
- GDP growth over time (line trend)
- Relationship between exports and imports (scatter plot)
- Trade balance distribution (boxplot)
- GDP distribution shape (density/KDE plot)
- Correlation analysis between all key variables (heatmap)

---

### 🔹 Step 6: Visualization

Visualizations convert complex data into understandable insights.

| Visualization | Purpose |
|---------------|---------|
| Scatter Plot (Exports vs Imports) | Shows trade relationship and growth trend |
| Line Graph (GDP Trend) | Depicts GDP growth over 2011–2022 |
| Boxplot (Trade Balance Spread) | Reveals distribution and outliers in trade deficit |
| Density Plot (GDP Distribution) | Shows shape and spread of GDP values |
| Bar Chart (Year-wise GDP — Roll-up) | OLAP Roll-up aggregation visualization |
| Clustering Plot (GDP Quarterly) | K-Means cluster separation across years |
| Correlation Heatmap | Shows pairwise relationships between year, GDP, and cluster |
| Economic Score Trend | Composite economic performance trajectory over time |

---

### 🔹 Step 7: Decision Making

Insights derived from the entire analytics pipeline support:

- Understanding **economic growth trends** year over year
- Identifying **trade patterns** and persistent deficits
- Supporting **economic and policy planning** at national and state levels
- **Detecting anomalies** and unusual fluctuations requiring investigation

---

## 📊 Results

### 📈 Key Findings

**1. Economic Growth**
- GDP shows a **consistent upward trend** across 2010–2022
- Indicates strong and sustained economic expansion

**2. Trade Behavior**
- Both exports and imports are increasing over time
- **Imports consistently exceed exports** → persistent trade deficit

**3. Trade Balance Analysis**
- Trade balance is **mostly negative** across all years
- Very few (or zero) surplus years observed

**4. Correlation Findings**
| Relationship | Correlation |
|--------------|-------------|
| GDP ↔ Exports | Strong positive |
| GDP ↔ Imports | Strong positive |
| GDP ↔ GSDP | Near-perfect positive |
| GDP ↔ Inflation | Very weak |

Interpretation: As trade activity increases, GDP also increases. Inflation has minimal impact on GDP growth.

**5. Distribution Observations**
- Economic variables show **slight right skewness**
- Indicates **growth acceleration** in more recent years

**6. Outlier Detection**
- Boxplots reveal extreme GDP values
- These correspond to **high-growth years** and represent genuine economic milestones, not errors

**7. Clustering Results**
- K-Means produced 3 distinct clusters from quarterly GDP data:
  - **Cluster 1 (Red):** High GDP growth years — latest years (2019–2022)
  - **Cluster 2 (Green):** Moderate growth years — mid-range (2014–2018)
  - **Cluster 3 (Blue):** Early/lower growth years — earlier period (2012–2014)

---

## 📈 Key Visualizations

### 1. Exports vs Imports Scatter Plot
Shows the strong positive relationship between India's exports and imports, confirming they grow together. Imports consistently plot higher than exports.

### 2. GDP Trend Over Time
Linear upward trend confirming consistent GDP growth from ~4.8×10⁷ to ~5.5×10⁷ over the observed period.

### 3. Trade Balance Spread (Boxplot)
Confirms the trade balance remains consistently negative (around −840,000), with relatively low variance — indicating a stable but persistent deficit.

### 4. GDP Density Plot
Bimodal distribution suggesting two distinct economic phases — an earlier phase and a post-acceleration phase.

### 5. Year-wise GDP (OLAP Roll-up)
Bar chart aggregating GDP by year, clearly showing growth from 2011 to 2012 and beyond.

### 6. GDP Clustering (Quarterly Data)
Scatter plot showing K-Means clusters (3 groups) over years 2012–2022. Cluster 1 (high growth) dominates recent years; Cluster 3 (low growth) represents earlier data.

### 7. Correlation Heatmap
Strong negative correlation between `cluster` and `gdp_value` confirms that lower cluster numbers correspond to higher GDP values.

### 8. Economic Score Trend
Composite economic score rises steadily from negative values (2011) to positive (2012), confirming economic improvement over time.

---

## ▶️ How to Run the Project

### 🔧 Requirements

**R version:** 4.0 or higher recommended
**RStudio:** Recommended IDE

Install all required packages by running the following in your R console:

```r
# Core data manipulation & visualization
install.packages(c(
  "data.table",   # Fast data loading and manipulation
  "tidyverse",    # Includes dplyr, tidyr, ggplot2, readr, purrr
  "dplyr",        # Data wrangling
  "tidyr",        # Data reshaping (wide ↔ long)
  "ggplot2"       # Visualization
))

# Database / Data Warehouse
install.packages("DBI")       # Database interface
install.packages("RSQLite")   # SQLite backend for data warehouse

# Clustering
install.packages("cluster")     # K-Means and clustering algorithms
install.packages("factoextra")  # Cluster visualization (fviz_cluster)

# Association Rule Mining
install.packages("arules")      # Apriori algorithm
install.packages("arulesViz")   # Association rule visualization

# Correlation analysis
install.packages("corrplot")    # Correlation heatmaps
```

Or install everything in one call:

```r
install.packages(c(
  "data.table", "tidyverse", "dplyr", "tidyr", "ggplot2",
  "DBI", "RSQLite", "cluster", "factoextra",
  "arules", "arulesViz", "corrplot"
))
```

Then load all libraries at the start of each script:

```r
library(data.table)
library(tidyverse)
library(dplyr)
library(tidyr)
library(ggplot2)
library(DBI)
library(RSQLite)
library(cluster)
library(factoextra)
library(arules)
library(arulesViz)
library(corrplot)
```

---

### 🚀 Steps to Reproduce

Run the scripts **in order** from the `scripts/` directory:

```r
# Step 1 — Data Preparation (cleaning, reshaping, warehouse creation)
source("scripts/01_data_preparation.R")

# Step 2 — Exploratory Data Analysis (EDA, trends, correlations, OLAP)
source("scripts/02_exploratory_analysis.R")

# Step 3 — Modeling (K-Means Clustering + Apriori Association Rules)
source("scripts/03_modeling.R")

# Step 4 — Evaluation (results, summaries, anomaly detection)
source("scripts/04_evaluation.R")
```

All output figures are saved to `results/figures/` and tables to `results/tables/` automatically.

---

### 📁 Folder Structure

```
project-repository/
│
├── README.md                        # Project documentation
│
├── data/
│   ├── dataset_description.md       # Description of all raw datasets
│   ├── gdp_data.csv                 # National GDP (monthly → yearly)
│   ├── inflation_data.csv           # CPI & WPI inflation indicators
│   ├── trade_data.csv               # Exports and imports data
│   └── gsdp_data.csv                # State-wise GDP (GSDP)
│
├── scripts/
│   ├── File.R        # Data cleaning, reshaping, warehouse 
│
│
├── results/
│   ├── figures/                     # All generated plots (PNG/PDF)
│
└── presentation/
    └── project_presentation.pptx    # Final project presentation slides
```

---

## ✅ Conclusion

- **India's economy is steadily growing**, as evidenced by consistent GDP increases from 2010–2022
- **Trade significantly contributes to GDP** — strong positive correlation between exports/imports and GDP
- **Inflation has minimal impact on GDP** — weak correlation confirmed through EDA and Apriori
- **Economic contribution varies significantly across states** — GSDP analysis reveals regional disparities
- **Data analytics provides actionable insights** — clustering identifies economic phases; Apriori reveals policy-relevant economic rules

---

## 🤝 Contribution

| Member | Roll Number | Contribution |
|--------|-------------|--------------|
| Aman Kumar | 2023BCS0033 | Data preprocessing, EDA, initial data pipeline setup |
| Sachin Kumar Giri | 2023BCD009 | Data warehouse design, Star Schema implementation, K-Means clustering |
| Ashish Ranjan | 2023BCS0027 | Apriori algorithm implementation, association rule evaluation |
| Ansh Singh | 2023BCS0120 | Visualization (all plots), report writing, presentation design |

---

## 🚀 Future Scope

- **Expand feature set:** Include population, FDI, investment, employment indicators
- **Build predictive models:** ARIMA for time-series forecasting; ML models (Random Forest, XGBoost) for GDP prediction
- **Develop interactive dashboards:** Power BI or Tableau for real-time economic monitoring
- **State-level forecasting:** Predict GSDP growth for individual states
- **Real-time data pipeline:** Integrate live API feeds from RBI, MOSPI, and World Bank

---

## 📚 References

- Ministry of Statistics and Programme Implementation (MOSPI) — GDP & GSDP data
- Reserve Bank of India (RBI) — Inflation (CPI, WPI) data
- Ministry of Commerce and Industry — Trade (Exports & Imports) data
- Inmon, W.H. — *Building the Data Warehouse* (Star Schema concepts)
- Han, J., Kamber, M., Pei, J. — *Data Mining: Concepts and Techniques* (K-Means, Apriori)
- R Libraries: `data.table`, `tidyverse`, `dplyr`, `tidyr`, `ggplot2`, `DBI`, `RSQLite`, `cluster`, `factoextra`, `arules`, `arulesViz`, `corrplot`
- Agrawal, R. & Srikant, R. (1994) — *Fast Algorithms for Mining Association Rules* (Apriori original paper)

---

*This project was developed as part of a Data Analytics course to demonstrate end-to-end economic data analysis using warehouse design, OLAP, and data mining techniques.*
