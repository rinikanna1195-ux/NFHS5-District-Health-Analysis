# NFHS5-District-Health-Analysis
A Power BI data analytics project analyzing NFHS-5 (2019–21) district-level health indicators across India, focusing on women’s anaemia, family planning, skilled birth attendance, and maternal health using data cleaning, DAX measures, interactive dashboards, and visual insights.
# NFHS-5 District-Level Health Analysis (2019–2021)

## Project Overview

This project analyzes district-level health indicators from India's National Family Health Survey (NFHS-5), covering the period 2019–2021.

The project uses Microsoft Excel and Power BI to clean, analyze, visualize, and interpret health data across Indian states and districts.

## Business Objective

The main objective is to analyze important public health indicators and identify variations across states and districts.

The analysis focuses on:
- Women's anaemia (15–49 years)
- Family planning – any method
- Births attended by skilled health personnel
- Caesarean-section deliveries

## Tools and Technologies

- Microsoft Excel – Data cleaning and preparation
- Power Query – Data transformation
- Power BI Desktop – Data visualization
- DAX – Statistical calculations and measures
- GitHub – Project documentation and portfolio

## Dataset Information

| Description | Details |
|---|---|
| Dataset | District-Level NFHS Sample Data |
| Survey | NFHS-5 |
| Period | 2019–2021 |
| Records | 156 |
| States/UT labels | 29 |
| Districts | 155 unique district names |
| Analysis tool | Power BI |

*Note: The dataset contains 156 records and 155 unique district names. State/UT labels are counted as represented in the source data.*

## Data Cleaning Process

The following cleaning steps were performed:

1. Selected records for the 2019–2021 survey period.
2. Removed unnecessary spaces from text fields.
3. Checked missing and blank values.
4. Converted indicator columns into numeric data types wherever possible.
5. Checked duplicate records.
6. Preserved missing values rather than replacing them with zero.
7. Prepared the cleaned dataset for Power BI analysis.

## Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| District Records | 155 |
| Average Women Anaemia | 56.54% |
| Average Family Planning | 65.81% |
| Average Skilled Birth Attendance | 88.79% |
| Median Women Anaemia | 57.30% |
| Minimum Women Anaemia | 21.90% |
| Maximum Women Anaemia | 79.70% |

*Values shown are from the current Power BI report before any additional filtering.*

## DAX Measures and Formulas

### 1. District Count

```DAX
District Count =
DISTINCTCOUNT('Cleaned_Data'[district_name])
```

### 2. Average Women Anaemia

```DAX
Average Women Anaemia =
AVERAGE('Cleaned_Data'[women_15_49_anaemic])
```

### 3. Median Women Anaemia

```DAX
Median Women Anaemia =
MEDIAN('Cleaned_Data'[women_15_49_anaemic])
```

### 4. Minimum Women Anaemia

```DAX
Minimum Women Anaemia =
MIN('Cleaned_Data'[women_15_49_anaemic])
```

### 5. Maximum Women Anaemia

```DAX
Maximum Women Anaemia =
MAX('Cleaned_Data'[women_15_49_anaemic])
```

### 6. Standard Deviation Anaemia

```DAX
Standard Deviation Anaemia =
STDEV.P('Cleaned_Data'[women_15_49_anaemic])
```

### 7. Average Family Planning

```DAX
Average Family Planning =
AVERAGE('Cleaned_Data'[family_planning_any_method])
```

### 8. Average Skilled Birth Attendance

```DAX
Average Skilled Birth Attendance =
AVERAGE('Cleaned_Data'[births_skilled_personnel])
```

### 9. Average Caesarean Deliveries

```DAX
Average Caesarean Deliveries =
AVERAGE('Cleaned_Data'[births_c_section])
```

## Statistical Analysis

| Statistical Formula | DAX Function | Purpose |
|---|---|---|
| Mean | AVERAGE() | Calculates the average |
| Median | MEDIAN() | Finds the middle value |
| Minimum | MIN() | Finds the lowest value |
| Maximum | MAX() | Finds the highest value |
| Standard Deviation | STDEV.P() | Measures data variation |
| Count | COUNT() | Counts numeric values |
| Distinct Count | DISTINCTCOUNT() | Counts unique values |

## Power BI Dashboard

The dashboard contains:

1. District count KPI card
2. Average women anaemia KPI
3. Average family planning KPI
4. Average skilled birth attendance KPI
5. Median, minimum and maximum anaemia cards
6. State-wise women anaemia bar chart
7. State-wise family planning bar chart
8. Skilled birth attendance comparison chart
9. Top 10 states family planning pie chart
10. State and district slicers for interactive filtering

## Dashboard Screenshot

Add your final Power BI dashboard screenshot to the repository's `images` folder.

Save it with this filename:

`NFHS5_Dashboard.png`

Then display it here:

```markdown
![NFHS-5 Power BI Dashboard](images/NFHS5_Dashboard.png)
```

## Key Insights

- The average women anaemia indicator in the analyzed districts is 56.54%.
- The median women anaemia indicator is 57.30%.
- The minimum and maximum district values are 21.90% and 79.70%, respectively.
- Average family planning indicator is 65.81%.
- Average skilled birth attendance indicator is 88.79%.
- State-wise comparisons help identify differences in health indicators.

## Project Workflow

```text
Raw Dataset
    ↓
Data Cleaning using Excel and Power Query
    ↓
Data Preparation
    ↓
Statistical Analysis using DAX
    ↓
Power BI Visualizations
    ↓
Interactive Dashboard
    ↓
Insights and Documentation
```

## Project Files

| File Name | Description |
|---|---|
| NFHS5_Raw_Data.xlsx | Original NFHS-5 data |
| NFHS5_Cleaned_Data.xlsx | Cleaned dataset |
| NFHS5_Health_Analysis.pbix | Power BI dashboard |
| NFHS5_Dashboard.png | Dashboard screenshot |
| README.md | Project documentation |

## Conclusion

This project demonstrates the use of data analytics techniques to understand district-level public health indicators in India using NFHS-5 data.

By combining data cleaning, statistical analysis, DAX calculations, and Power BI visualizations, the project provides an interactive view of health indicator variations across states and districts.

## Author

**Rini Khanna**

MSc Biotechnology | Aspiring Data Analyst

Skills: Microsoft Excel | Power Query | Power BI | DAX | Data Cleaning | Data Visualization

GitHub: https://github.com/rinikanna1195-ux
