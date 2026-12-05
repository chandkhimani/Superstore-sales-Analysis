# 📊 Power BI – Practical Report 1

\<h2 align="center">🚀 Superstore Sales Analytics Dashboard\</h2>

\<p align="center">   \<b>Transforming Raw Sales Data into Meaningful Business Insights\</b> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Power%20BI-Data%20Visualization-F2C811?style=for-the-badge&logo=powerbi&logoColor=black](https://img.shields.io/badge/Power%20BI-Data%20Visualization-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black)" />   \<img src="[https://img.shields.io/badge/Project-Sales%20Analytics-CC0000?style=for-the-badge](https://img.shields.io/badge/Project-Sales%20Analytics-CC0000?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Status-Academic%20Project-4A4A4A?style=for-the-badge](https://img.shields.io/badge/Status-Academic%20Project-4A4A4A?style=for-the-badge)" /> \</p>

\<p align="center">   \<b>👩‍💻 Developed by Chand Khimani\</b>   \<br/>   🎓 BCA Final Year | Data Analytics Learner \</p>

---

## 👋 About Me

Hello! I'm **Chand Khimani**, a BCA Final Year student interested in Data Analytics, Business Intelligence, and Data Visualization.

I enjoy learning how raw data can be transformed into meaningful insights through analytical tools and technologies.

This project is part of my practical learning journey with Microsoft Power BI.

---

## 📌 Project Overview

The **Power BI – Practical Report 1 (PR 1)** is a data analytics and visualization project developed using Microsoft Power BI Desktop.

This project uses the Sample Superstore Sales Dataset to explore sales performance, profitability, customer segments, product categories, and regional performance.

The main objective is to transform raw transactional data into an interactive and understandable dashboard that supports data-driven business analysis.

## 🎯 Project Objectives

- Import and connect a CSV dataset to Power BI.
- Explore the Power Query Editor interface.
- Perform data cleaning and transformation.
- Correct column names and data types.
- Create meaningful KPI measures.
- Build interactive data visualizations.
- Analyze sales and profit performance.
- Apply slicers and report filters.
- Create a detailed Order Details report page.
- Develop a professional and interactive dashboard.

## 🛠️ Tools & Technologies

| Tool                       | Purpose                                   |
| -------------------------- | ----------------------------------------- |
| Microsoft Power BI Desktop | Dashboard development                     |
| Power Query Editor         | Data cleaning and transformation          |
| DAX                        | KPI calculations                          |
| CSV                        | Dataset source                            |
| GitHub                     | Project version control and documentation |

## 📂 Dataset Description

**Dataset:** Sample Superstore Sales Dataset

The dataset contains approximately 9,994 transaction records.

Important columns include:

| Column       | Description                 |
| ------------ | --------------------------- |
| Order ID     | Unique order identifier     |
| Order Date   | Date when order was placed  |
| Ship Date    | Date when order was shipped |
| Ship Mode    | Shipping method             |
| Segment      | Customer segment            |
| Customer     | Customer name               |
| Region       | Sales region                |
| Category     | Product category            |
| Sub Category | Product subcategory         |
| Product      | Product name                |
| Sales        | Sales amount                |
| Quantity     | Quantity sold               |
| Discount     | Discount applied            |
| Profit       | Profit generated            |

## 🧹 Data Cleaning & Transformation

Data preparation was performed using Power Query Editor.

The following transformations were included in the project workflow:

1. Imported the Sample Superstore CSV dataset.
2. Explored Column Quality, Column Distribution and Column Profile.
3. Renamed columns for better readability.
4. Changed data types of important columns.
5. Applied Segment filtering for Consumer and Corporate.
6. Split Order ID using the hyphen (-) delimiter.
7. Removed unnecessary columns such as Row ID, Country and Postal Code.
8. Applied changes using Close & Apply.

These steps help prepare the dataset for analysis and visualization.

## 📈 Key Performance Indicators (KPIs)

The Sales Dashboard includes four KPI cards:

| KPI              | Description              |
| ---------------- | ------------------------ |
| Total Sales      | Overall sales amount     |
| Total Profit     | Overall profit generated |
| Total Quantity   | Total quantity sold      |
| Average Discount | Average discount applied |

### DAX Measure

**Average Discount**

```dax
Average Discount =
AVERAGE('Sample - Superstore'[Discount])
```

This measure calculates the average discount across the currently selected data.

## 📊 Dashboard Visualizations

### 1. Sales by Category

- Clustered Bar Chart.
- Displays sales performance by product category.
- Uses data labels.
- Sorted in descending order.
- Includes Top 5 Sub Category visual filtering.

### 2. Profit by Region

- Clustered Bar Chart.
- Displays profit distribution across different regions.
- Uses data labels.
- Sorted in descending order.

## 🎛️ Interactive Dashboard Features

### Slicers

- **Region Slicer:** Analyze performance by geographical region.
- **Category Slicer:** Explore individual product categories.

### Filters

- Page-level Ship Mode filter.
- Visual-level Top 5 Sub Category filter based on Sales.

These features allow users to explore the data according to different selection criteria.

## 📑 Report Pages

### 📊 Page 1 – Sales Dashboard

The main dashboard provides an overview of sales performance through KPI cards, bar charts and interactive slicers.

### 📋 Page 2 – Order Details

The detailed report page is designed to display transaction-level information.

The intended table fields include:

- Order ID
- Order Date
- Customer
- Region
- Category
- Sales
- Quantity
- Profit

## 🎨 Dashboard Design

The dashboard follows a professional visual design approach.

| Design Element  | Color     |
| --------------- | --------- |
| Primary Color   | `#CC0000` |
| Secondary Color | `#4A4A4A` |
| Background      | `#F5F5F5` |

Design objectives:

- Clean and organized layout.
- Consistent typography.
- Readable KPI cards.
- Clear chart titles and data labels.
- Consistent spacing and alignment.
- Interactive report navigation.

## 💡 Business Insights

The dashboard is designed to help explore the following business questions:

1. Which product categories contribute most to sales?
2. Which regions generate higher profits?
3. How does customer segment selection affect sales performance?
4. What is the overall average discount?
5. How do sales and profits change across different filters?
6. Which subcategories rank among the top five by sales?

**Note:** Actual numerical findings and business conclusions should be added after verifying the final dashboard results. No estimated or fabricated business figures are included.

## 🖼️ Dashboard Screenshots

### 📊 Sales Dashboard

Add the actual Power BI Sales Dashboard screenshot here.



### 📋 Order Details

Add the actual Power BI Order Details screenshot here.



## 📁 Project Structure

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

## 🚀 How to Open the Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `Power-BI-PR-1.pbix`.
4. If Power BI requests the dataset location, browse to `Sample-Superstore.csv` and update the source path.
5. Apply changes if required.
6. Explore the Sales Dashboard and Order Details pages.

## 📚 Learning Outcomes

Through this practical project, I gained experience in:

- Data importing and preparation.
- Power Query transformations.
- Data type management.
- Basic DAX calculations.
- KPI development.
- Data visualization.
- Interactive slicers and filters.
- Dashboard formatting and design.
- Business-oriented data analysis.
- Power BI report documentation.

## 🎓 Academic Information

| Detail         | Information                            |
| -------------- | -------------------------------------- |
| Student Name   | **Chand Khimani**                      |
| Course         | BCA Final Year                         |
| Project        | Power BI – Practical Report 1          |
| Dataset        | Sample Superstore                      |
| Institute      | Red & White Skill Education            |
| Software       | Microsoft Power BI Desktop             |
| Project Domain | Data Analytics & Business Intelligence |

## 🔮 Future Improvements

- Add advanced DAX measures.
- Include year-wise sales trend analysis.
- Develop customer profitability analysis.
- Add dynamic tooltips.
- Improve report navigation.
- Add additional business performance metrics.

## 🏁 Conclusion

This project demonstrates how raw transactional sales data can be transformed into meaningful visual information using Microsoft Power BI.

It provides practical exposure to data cleaning, KPI development, report designing, and interactive data exploration.

This project represents an important step in my journey towards developing practical skills in Data Analytics and Business Intelligence.

---

## 💼 Connect With Me

\<p align="center">
&#x20; \<b>Chand Khimani\</b>
&#x20; \<br/>
&#x20; BCA Final Year | Aspiring Data Analyst
&#x20; \<br/>\<br/>
&#x20; \<i>Learning • Analyzing • Building • Growing\</i>
\</p>

\<p align="center">
&#x20; ⭐ Thank you for visiting my project!
&#x20; \<br/>
&#x20; \<b>Keep Learning. Keep Building. Keep Growing. 🚀\</b>
\</p>
