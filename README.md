# Cosmetics Product and Ingredient Intelligence Analytics

An interactive **Data & Business Analytics with AI** project that explores cosmetic products, companies, brands, product categories, reported chemical ingredients, and product reporting trends using **MySQL** and **Microsoft Power BI**.

> **Dataset source:** California Open Data — California Department of Public Health (CDPH)  
> **Dataset:** Chemicals in Cosmetics

---

## Project Overview

The cosmetics industry includes a broad range of skincare, beauty, and personal-care products manufactured by different companies and marketed under multiple brands and product categories. Understanding product information and reported chemical ingredients is valuable for analysing product portfolios, ingredient distributions, and reporting patterns.

This project uses the **Chemicals in Cosmetics** dataset to examine cosmetic products, companies, brands, categories, reported chemicals, and date-based reporting trends. The data is managed through MySQL and analysed in Power BI using interactive visualisations, KPI cards, and slicers.

## Problem Statement

Cosmetic product information is distributed across companies, brands, and product categories. Identifying companies with large product portfolios, understanding brand distribution, and analysing frequently reported chemical ingredients can be challenging without a structured analytical solution.

This project addresses the need for an interactive dashboard that helps users explore product patterns, ingredient distributions, and reporting trends.

## Objectives

- Analyse cosmetic products, companies, brands, and product categories.
- Identify frequently reported chemicals and understand chemical-count distributions.
- Examine product reporting patterns and date-based trends.
- Develop interactive dashboards that make cosmetic product information easier to explore.
- Present useful business insights through Power BI visualisations, KPI cards, and slicers.

## Dataset Information

| Attribute | Details |
|---|---|
| Dataset name | Chemicals in Cosmetics |
| Source organization | California Department of Public Health (CDPH) |
| Source platform | California Open Data |
| Dataset page | [Chemicals in Cosmetics — California Open Data](https://data.ca.gov/@california-department-of-public-health/chemicals-in-cosmetics) |
| Dataset format used | CSV |
| Main subject | Cosmetic products and reported chemical information |

### Important Columns

The project report identifies the following important dataset fields:

- `ProductName`
- `CompanyName`
- `BrandName`
- `PrimaryCategory`
- `SubCategory`
- `ChemicalName`
- `ChemicalCount`
- `InitialDateReported`
- `MostRecentDateReported`
- `DiscontinuedDate`

*The dataset is provided by the source organization. Refer to the linked California Open Data page for the source dataset and its current metadata.*

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| MySQL Workbench | Database creation and CSV data import |
| Microsoft Power BI | Interactive dashboard development and data analysis |
| Power Query Editor | Data cleaning and transformation |
| DAX | Creation of analytical measures and KPIs |

## Project Workflow

1. **Data Collection** — Downloaded the Chemicals in Cosmetics CSV dataset from California Open Data.
2. **Database Connection** — Created a database in MySQL Workbench and imported the dataset.
3. **Data Cleaning** — Connected MySQL to Power BI and performed data cleaning using Power Query Editor.
4. **DAX Measures** — Created seven DAX measures for the analysis.
5. **Dashboard Development** — Developed four interactive dashboards in Power BI.

---

## Dashboard Pages

The project contains four Power BI dashboard pages. The sections below document each page's KPIs, visualisations, slicers, and intended analytical insights.

### Dashboard 1 — Cosmetics Market Overview

**Purpose:** Explore the overall cosmetic product market across companies and product categories.

**KPI Cards**
- Total Products
- Total Companies
- Total Brands

**Visualisations**
- Bar chart — Products by Company
- Column chart — Products by Subcategory
- Donut chart — Products by Primary Category

**Slicer**
- Primary Category

**Insights explored**
- Company with the highest product count.
- Leading product category.
- Subcategory with the largest product count.

**Screenshot**

<img width="1197" height="688" alt="Dashboard 1" src="https://github.com/user-attachments/assets/f7551a12-576a-4e6b-aee4-4aa7441d6eaf" />

---

### Dashboard 2 — Product and Brand Performance Analysis

**Purpose:** Analyse product distribution across brands, subcategories, and companies.

**KPI Cards**
- Total Products
- Total Brands

**Visualisations**
- Bar chart — Products by Brand
- Column chart — Products by Subcategory
- Matrix — Company Name and Brand Name

**Slicer**
- Company Name

**Insights explored**
- Brand with the highest product count.
- Leading subcategory.
- Companies managing multiple brands.

**Screenshot**

<img width="1180" height="661" alt="Dashboard 2" src="https://github.com/user-attachments/assets/04816ba7-3800-4354-9294-7a3fade390aa" />

---

### Dashboard 3 — Chemical Composition and Ingredient Analysis

**Purpose:** Examine reported chemical ingredients and the distribution of chemical records.

**KPI Cards**
- Total Products
- Total Chemicals
- Total Records

**Visualisations**
- Bar chart — Records by Chemical Name
- Donut chart — Records by Chemical Count

**Slicer**
- Chemical Name

**Insights explored**
- Most frequently appearing chemical.
- Distribution of records across different chemical-count groups.

**Screenshot**
<img width="1183" height="662" alt="Dashboard 3" src="https://github.com/user-attachments/assets/db1f97c7-821f-4172-9269-485934b574a3" />

---

### Dashboard 4 — Product Reporting and Lifecycle Trends

**Purpose:** Explore product reporting patterns over time.

**KPI Cards**
- Total Records
- Total Companies

**Visualisations**
- Line chart — Initial Reporting Records by Year
- Column chart — Most Recent Reporting Records by Year

**Slicer**
- Initial Date Reported

**Insights explored**
- Year with the highest initial reporting records.
- Changes in most recently reported records across the selected years.

**Screenshot**
<img width="1172" height="675" alt="Dashboard 4" src="https://github.com/user-attachments/assets/9da29f66-e031-4d52-b22c-693a5e1e8d53" />

> **Adding screenshots:** Export each report page from Power BI as a PNG image. Create an `assets` folder in the repository and save each image using the exact filename shown above. GitHub will then render the images in this README.

---

## Key Outcomes

The project is designed to help users:

- Identify companies and brands with larger cosmetic product portfolios.
- Understand product distribution across categories and subcategories.
- Identify frequently reported chemicals and analyse chemical-count patterns.
- Understand product reporting trends through interactive Power BI visualisations.
- Explore cosmetic product information through an integrated MySQL and Power BI workflow.

## Repository Structure

Use the following structure when publishing the project to GitHub:

```text
cosmetics-product-and-ingredient-intelligence-analytics/
│
├── dataset/
│   ├── raw_data/
│   └── cleaned_data/
├── sql/
│   └── cosmetics analysis.sql
├── powerbi/
│   └── Cosmetics Product and Ingredient Intelligence Analytics.pbix
├── screenshots/
│   ├── dashboard-1-cosmetics-market-overview.png
│   ├── dashboard-2-product-and-brand-performance.png
│   ├── dashboard-3-chemical-composition-and-ingredient-analysis.png
│   └── dashboard-4-product-reporting-and-lifecycle-trends.png
└── documentation/
    └── Cosmetics Product And Ingredient Intelligence Analytics.pdf

```

*The folder structure is a recommended GitHub layout. Add the corresponding data, SQL scripts, Power BI file, and screenshot assets if you intend to publish them.*

## How to Use

1. Clone or download this GitHub repository.
2. Obtain the **Chemicals in Cosmetics** dataset from the [California Open Data dataset page](https://data.ca.gov/@california-department-of-public-health/chemicals-in-cosmetics).
3. Import the CSV dataset into MySQL Workbench.
4. Connect the database to Power BI.
5. Apply the data preparation steps in Power Query Editor.
6. Open the Power BI report file, if included in the repository, to explore the dashboard pages and slicers.

## Author Details

| Field | Details |
|---|---|
| **Student Code** | AF05362621 |
| **Student Name** | Kiruba Harini G |
| **Training Organization** | Anudip Foundation |
| **Course** | Data & Business Analytics With AI |
| **Project Name** | Cosmetics Product and Ingredient Intelligence Analytics |
| **Dataset Source** | California Open Data |

---

