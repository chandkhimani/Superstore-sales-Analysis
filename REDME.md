# 📊 Superstore Sales Dashboard

<div align="center">

### Power BI – Practical Report 1

**Power Query · Data Cleaning · DAX · KPI Cards · Interactive Dashboard**

### Created by ✨ Chand Khimani ✨

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Dashboard](https://img.shields.io/badge/Dashboard-2_Pages-2563EB?style=for-the-badge)
![Analysis](https://img.shields.io/badge/Analysis-KPI_Cards_%7C_Slicers-7C3AED?style=for-the-badge)

![Project](https://img.shields.io/badge/Project-Academic-16A34A?style=flat-square)
![Made in](https://img.shields.io/badge/Made_in-India-F97316?style=flat-square)
![Author](https://img.shields.io/badge/Author-Chand_Khimani-0F172A?style=flat-square)

*Turning raw transactional data into meaningful business insights through Power BI.*

</div>

---

<div align="center">

| 📄 2 | 🔢 4 | 📊 2 | 🎛️ 2 | 📋 1 |
|:---:|:---:|:---:|:---:|:---:|
| **Report Pages** | **KPI Cards** | **Bar Charts** | **Slicers** | **Detail Table** |

</div>

### ⚡ Project at a Glance

| Project Detail | Information |
|---|---|
| Project Name | Superstore Sales Analytics Dashboard |
| Practical | Power BI – PR 1 |
| Dataset | Sample Superstore |
| Records | Approximately 9,994 before filtering |
| Visualization Tool | Microsoft Power BI Desktop |
| Data Preparation | Power Query Editor |
| Calculation Language | DAX |
| Institute | Red & White Skill Education |
| Student | Chand Khimani |

> [!NOTE]
> The dashboard contains a page-level Ship Mode filter for Standard Class and Second Class. The dataset also has a Segment filter for Consumer and Corporate. Final numerical results should be reported using the verified saved dashboard state.

---

# 📑 Table of Contents

1. [📌 Project Overview](#-project-overview)
2. [🎯 Problem Statement](#-problem-statement)
3. [✨ Key Features](#-key-features)
4. [🗂️ Project Structure](#️-project-structure)
5. [🔄 Project Workflow](#-project-workflow)
6. [🧹 Part A – Data Preparation in Power Query](#-part-a--data-preparation-in-power-query)
7. [🧮 Part B – Data Analysis & DAX](#-part-b--data-analysis--dax)
8. [📊 Part C – Sales Dashboard](#-part-c--sales-dashboard)
9. [📋 Part D – Order Details](#-part-d--order-details)
10. [🎨 Part E – Theme & Design](#-part-e--theme--design)
11. [🛠️ Tech Stack](#️-tech-stack)
12. [💡 Business Analysis](#-business-analysis)
13. [🐞 Known Issues & Improvements](#-known-issues--improvements)
14. [🚀 Advantages](#-advantages)
15. [📚 Learning Outcomes](#-learning-outcomes)
16. [👩‍💻 About the Author](#-about-the-author)
17. [🙏 Acknowledgements](#-acknowledgements)
18. [🖼️ Dashboard Preview](#️-dashboard-preview)

---

## 📌 Project Overview

**Superstore Sales Analytics Dashboard** is a practical Business Intelligence project developed using Microsoft Power BI Desktop.

The project is based on the Sample Superstore Sales Dataset, which contains customer transactions, product information, sales, quantities, discounts, and profit details.

The main purpose is to convert raw sales records into an interactive visual report that makes it easier to understand business performance.

The report contains two pages:

- **Sales Dashboard:** Provides an overview of sales and profit using KPI cards, charts, and slicers.
- **Order Details:** Provides a detailed view of customer transaction information.

The project demonstrates the complete basic Power BI workflow, starting from data import and cleaning to dashboard creation and reporting.

> [!TIP]
> Start with the Sales Dashboard to understand the overall report, then explore Order Details to view transaction-level information.

### Project Objectives

- Import the Sample Superstore CSV dataset.
- Explore Power Query Editor.
- Perform data cleaning and transformation.
- Correct column names and data types.
- Create KPI cards for business metrics.
- Build clustered bar charts.
- Apply slicers and filters.
- Develop a detailed Order Details page.
- Create a clean and professional dashboard design.

---

## 🎯 Problem Statement

> **Objective:** Analyze retail transaction data using Microsoft Power BI and transform it into a structured, interactive dashboard that helps users explore sales performance, profitability, product categories, and regional performance.

Raw transaction data can be difficult to understand when viewed in a spreadsheet.

This project uses Power BI to organize the data, calculate important metrics, and present information through meaningful visualizations.

### Report Structure

| Page | Type | Description |
|---|---|---|
| Sales Dashboard | Interactive Dashboard | Four KPI cards, two bar charts and two slicers |
| Order Details | Detailed Report | Transaction-level table with customer and sales information |

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📑 **Two Report Pages** | Sales Dashboard and Order Details |
| 🔢 **Four KPI Cards** | Total Sales, Total Profit, Total Quantity and Average Discount |
| 📊 **Clustered Bar Charts** | Sales by Category and Profit by Region |
| 🎛️ **Interactive Slicers** | Region and Category selection |
| 🏅 **Top N Filter** | Top 5 Sub Categories based on Sales |
| 🚚 **Page-Level Filter** | Standard Class and Second Class Ship Modes |
| 🧹 **Power Query** | Data cleaning and transformation |
| 🧮 **DAX** | Average Discount measure |
| 🎨 **Dashboard Design** | Red, Charcoal and Light Background colour scheme |

---

## 🗂️ Project Structure

```text
Power-BI-PR-1/
│
├── Power-BI-PR-1.pbix
│
├── Sample-Superstore.csv
│
├── Theme/
│   └── Professional-Theme.json
│
├── Screenshots/
│   ├── Sales-Dashboard.png
│   └── Order-Details.png
│
├── README.md
│
└── Project-Documentation.md
```

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[Sample Superstore CSV] --> B[Import Data into Power BI]
    B --> C[Explore Power Query Editor]
    C --> D[Clean and Transform Data]
    D --> E[Correct Data Types]
    E --> F[Apply Segment Filter]
    F --> G[Load Data into Power BI]
    G --> H[Create KPI Cards]
    G --> I[Build Bar Charts]
    H --> J[Sales Dashboard]
    I --> J
    J --> K[Add Slicers and Filters]
    K --> L[Order Details Page]
    L --> M[Final Report and Documentation]
```

---

## 🧹 Part A – Data Preparation in Power Query

The Sample Superstore CSV dataset was imported into Power BI Desktop using the Get Data option.

Power Query Editor was used to explore, clean, and prepare the data before creating visualizations.

### Data Cleaning Steps

| Step | Transformation | Purpose |
|:---:|---|---|
| 1 | Import CSV Dataset | Connect the source data |
| 2 | Column Quality | Examine data quality |
| 3 | Column Distribution | Understand column values |
| 4 | Column Profile | Explore data statistics |
| 5 | Rename Columns | Improve readability |
| 6 | Change Data Types | Ensure correct data formats |
| 7 | Filter Segment | Keep Consumer and Corporate |
| 8 | Split Order ID | Separate values using hyphen |
| 9 | Remove Unnecessary Columns | Simplify the dataset |
| 10 | Close & Apply | Load transformed data |

### Column Renaming

The following column names were updated:

| Original Name | Updated Name |
|---|---|
| Sub-Category | Sub Category |
| Customer Name | Customer |
| Product Name | Product |

### Data Type Management

| Column | Data Type |
|---|---|
| Order Date | Date |
| Sales | Decimal Number |
| Quantity | Whole Number |
| Discount | Decimal Number |
| Profit | Decimal Number |

### Additional Transformations

- Split Order ID using the `-` delimiter into three columns.
- Removed Row ID.
- Removed Country.
- Removed Postal Code.
- Applied Consumer and Corporate Segment filtering.

These transformations help make the dataset more suitable for reporting and analysis.

---

## 🧮 Part B – Data Analysis & DAX

Power BI provides different aggregation functions to calculate useful business metrics.

### KPI Aggregations

| KPI | Field | Calculation |
|---|---|---|
| Total Sales | Sales | Sum |
| Total Profit | Profit | Sum |
| Total Quantity | Quantity | Sum |
| Average Discount | Discount | Average |

### DAX Measure

The following DAX measure is used for Average Discount:

```dax
Average Discount =
AVERAGE('Sample - Superstore'[Discount])
```

**Explanation:**

- `AVERAGE()` calculates the average value.
- `[Discount]` is the column used for calculation.
- The result changes according to applicable report filters.

---

## 📊 Part C – Sales Dashboard

The Sales Dashboard is the main page of the project.

It provides an overview of important sales metrics through KPI cards, charts, and interactive slicers.

### KPI Cards

The dashboard includes four KPI cards.

| KPI | Description |
|---|---|
| 💰 Total Sales | Displays the overall sales amount |
| 💹 Total Profit | Displays the overall profit |
| 📦 Total Quantity | Displays total units sold |
| 🏷️ Average Discount | Displays the average discount percentage |

### Dashboard Charts

#### 1. Sales by Category

**Chart Type:** Clustered Bar Chart

Purpose:

- Compare sales across product categories.
- Understand category-level sales performance.
- Display data labels.
- Sort values in descending order.

#### 2. Profit by Region

**Chart Type:** Clustered Bar Chart

Purpose:

- Compare profitability across regions.
- Understand regional profit performance.
- Display data labels.
- Sort values in descending order.

### Top 5 Sub Category Filter

A visual-level Top N filter is applied to identify the five highest-selling subcategories based on Sales.

### Interactive Slicers

| Slicer | Purpose |
|---|---|
| Region | Filter the dashboard by region |
| Category | Filter the dashboard by product category |

### Page-Level Filter

The dashboard includes a Ship Mode filter:

- Standard Class
- Second Class

This allows analysis of the selected shipping methods.

---

## 📋 Part D – Order Details

The second report page is designed to provide detailed transaction information.

It helps users explore individual customer orders instead of only viewing summarized dashboard metrics.

### Intended Table Structure

| Column | Purpose |
|---|---|
| Order ID | Identify the order |
| Order Date | Display the order date |
| Customer | Identify the customer |
| Region | Display geographical region |
| Category | Identify product category |
| Sales | Display sales amount |
| Quantity | Display units sold |
| Profit | Display generated profit |

> [!IMPORTANT]
> The current inspected PBIX table needs correction before submission: Category and Profit are missing, and Order Date is configured as a hierarchy. These fields should be corrected in Power BI Desktop.

---

## 🎨 Part E – Theme & Design

The dashboard uses a professional red and charcoal design direction.

### Colour Palette

| Design Element | Hex Code | Purpose |
|---|---|---|
| Primary | `#CC0000` | Main accent colour |
| Secondary | `#4A4A4A` | Text and secondary elements |
| Background | `#F5F5F5` | Report canvas |

### Design Guidelines

- Use consistent typography.
- Keep KPI values large and readable.
- Maintain proper spacing and alignment.
- Use clear chart titles.
- Keep data labels visible.
- Avoid unnecessary chart gridlines.
- Maintain a consistent visual appearance across both pages.

### Page Settings

| Setting | Requirement |
|---|---|
| Page Size | 16:9 |
| Background | `#F5F5F5` |
| Gridlines | Enabled |
| Snap to Grid | Enabled |
| Theme | Professional Red & Charcoal |

**Theme JSON:** `Theme/Professional-Theme.json`

The custom theme file will be included after it has been created and imported into the report.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard creation |
| Power Query Editor | Data preparation |
| DAX | Calculated measures |
| CSV | Dataset source |
| GitHub | Project hosting and version control |
| Markdown | Project documentation |

---

## 💡 Business Analysis

The dashboard is designed to answer important business questions.

### Key Questions

1. Which product categories generate higher sales?
2. Which regions generate higher profit?
3. How does selecting different regions affect KPI values?
4. How does product category selection affect sales?
5. Which five subcategories have the highest sales?
6. What is the average discount across the selected records?

### Analysis Approach

| Analysis Area | Visual / Feature |
|---|---|
| Overall Sales | KPI Card |
| Overall Profit | KPI Card |
| Quantity Analysis | KPI Card |
| Discount Analysis | KPI Card |
| Category Comparison | Clustered Bar Chart |
| Regional Profitability | Clustered Bar Chart |
| Regional Filtering | Region Slicer |
| Category Filtering | Category Slicer |
| Top Subcategories | Top 5 Visual Filter |

> [!NOTE]
> Actual numerical business insights will be added after final dashboard verification. No unverified sales figures, profit values, or rankings are presented as project results.

---

## 🐞 Known Issues & Improvements

The following items were identified during the initial PBIX inspection.

| Area | Current Observation | Required Improvement |
|---|---|---|
| Region Slicer | South was selected | Clear default selection |
| Category Slicer | Office Supplies was selected | Clear default selection |
| Average Discount KPI | Sum of Discount also appears | Keep only Average Discount |
| Order Details | Category missing | Add Category |
| Order Details | Profit missing | Add Profit |
| Order Date | Date hierarchy used | Display actual Order Date |
| Dashboard Theme | Fluent2 theme configured | Import professional theme |
| Chart Formatting | Requires visual review | Improve colours, labels and spacing |
| Edit Interactions | Not fully verified | Test slicers, charts and KPI interactions |
| Dashboard Quality | Final rendering not verified | Check for broken or blank visuals |

These improvements should be completed before final submission.

---

## 🚀 Advantages

| Advantage | Description |
|---|---|
| 📊 **Easy Visualization** | Converts transaction records into visual information |
| ⚡ **Interactive Analysis** | Allows users to filter data |
| 🔢 **KPI Monitoring** | Provides quick access to important metrics |
| 🌍 **Regional Analysis** | Supports regional profit comparison |
| 🛒 **Category Analysis** | Helps compare product categories |
| 🧹 **Data Preparation** | Demonstrates practical Power Query skills |
| 📋 **Detailed Reporting** | Includes a separate order information page |
| 📈 **Business Understanding** | Supports data-driven analysis |

---

## 📚 Learning Outcomes

Through this practical project, I developed an understanding of:

- Connecting CSV files to Power BI.
- Exploring Power Query Editor.
- Data cleaning and transformation.
- Data type correction.
- Applying filters to datasets.
- Creating KPI cards.
- Working with DAX measures.
- Creating clustered bar charts.
- Using slicers and filters.
- Designing interactive dashboards.
- Preparing reports for business analysis.
- Documenting projects using GitHub.

---

## 🚀 How to Run This Project

1. Download or clone this GitHub repository.
2. Install Microsoft Power BI Desktop.
3. Open `Power-BI-PR-1.pbix`.
4. If a data source error appears, update the CSV file path.
5. Select `Sample-Superstore.csv`.
6. Apply changes if required.
7. Open the Sales Dashboard page.
8. Explore the KPI cards, charts, and slicers.
9. Navigate to the Order Details page.

---

## 📜 Project Information

| Detail | Information |
|---|---|
| Project Name | Superstore Sales Analytics Dashboard |
| Practical | Power BI – PR 1 |
| Student Name | **Chand Khimani** |
| Course | BCA Final Year |
| Institute | Red & White Skill Education |
| Software | Microsoft Power BI Desktop |
| Dataset | Sample Superstore |
| Domain | Data Analytics & Business Intelligence |

---

## 👩‍💻 About the Author

<div align="center">

### ✨ Chand Khimani ✨

**BCA Final Year Student | Aspiring Data Analyst**

Interested in:

`Data Analytics` · `Power BI` · `Python` · `SQL` · `Artificial Intelligence`

I am continuously learning and building practical projects to improve my technical skills, analytical thinking, and problem-solving abilities.

*Learning • Analyzing • Building • Growing*

</div>

---

## 🙏 Acknowledgements

- [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) – Official Power BI learning resources.
- [Microsoft Learn](https://learn.microsoft.com/) – Technical learning resources.
- [DAX Guide](https://dax.guide/) – DAX function reference.
- [Kaggle](https://www.kaggle.com/) – Dataset discovery and learning resources.

---

## 🖼️ Dashboard Preview

### 📊 Sales Dashboard

Add the actual screenshot of the Sales Dashboard:

![Sales Dashboard](Screenshots/Sales-Dashboard.png)

### 📋 Order Details

Add the actual screenshot of the Order Details page:

![Order Details](Screenshots/Order-Details.png)

---

## 🔗 Project Repository

**Repository:** `Power-BI-PR-1`

**Main File:** `Power-BI-PR-1.pbix`

**Documentation:** `README.md`

*Add your actual GitHub repository URL here after publishing.*

---

<div align="center">

# ⭐ Thank You for Visiting! ⭐

### Made with ❤️ by Chand Khimani

**Power BI – Practical Report 1**

*Keep Learning. Keep Building. Keep Growing. 🚀*

</div>
