# Cosmetics Product and Ingredient Intelligence Analytics

An interactive **Power BI analytics project** exploring cosmetic
products, companies, brands, product categories, reported chemical
ingredients, and product reporting trends using the *Chemicals in
Cosmetics* dataset.

## Project Overview

The cosmetics industry includes a wide range of skincare, beauty, and
personal care products manufactured by different companies and sold
under multiple brands and product categories. This project uses data
analytics to examine product information and reported chemical
ingredients, identify distribution patterns, and understand reporting
trends.

The solution combines **MySQL Workbench**, **Power Query Editor**,
**DAX**, and **Microsoft Power BI** to prepare the dataset and build
four interactive dashboards.

## Problem Statement

Cosmetic product information is spread across companies, brands, and
product categories. Identifying companies with large product portfolios,
understanding brand distribution, and analysing frequently reported
chemical ingredients and reporting records can be challenging without
structured analysis.

This project addresses the need for an interactive analytical solution
to explore product patterns, ingredient distributions, and reporting
trends.

## Project Objectives

-   Analyse cosmetic products, companies, brands, and product
    categories.
-   Identify frequently reported chemicals and understand chemical-count
    distributions.
-   Examine product reporting patterns and date-based trends.
-   Develop interactive dashboards that make cosmetic product
    information easier to explore.

## Dataset

  -------------------------------------------------------------------------------------------------------------------------------
  Detail                              Description
  ----------------------------------- -------------------------------------------------------------------------------------------
  Dataset name                        Chemicals in Cosmetics

  Source platform                     California Open Data

  Publishing organisation             California Department of Public Health (CDPH)

  Dataset link                        [Chemicals in Cosmetics -- California Open
                                      Data](https://data.ca.gov/@california-department-of-public-health/chemicals-in-cosmetics)

  Data format used                    CSV
  -------------------------------------------------------------------------------------------------------------------------------

### Key Dataset Columns

-   `ProductName`
-   `CompanyName`
-   `BrandName`
-   `PrimaryCategory`
-   `SubCategory`
-   `ChemicalName`
-   `ChemicalCount`
-   `InitialDateReported`
-   `MostRecentDateReported`
-   `DiscontinuedDate`

## Tools and Technologies

-   **MySQL Workbench** --- database creation and dataset import.
-   **Microsoft Power BI** --- data modelling, analysis, and dashboard
    development.
-   **Power Query Editor** --- data cleaning and preparation.
-   **DAX (Data Analysis Expressions)** --- creation of seven analytical
    measures.

## Project Workflow

1.  **Data collection:** Downloaded the *Chemicals in Cosmetics* CSV
    dataset.
2.  **Database setup:** Created a database in MySQL Workbench and
    imported the dataset.
3.  **Data preparation:** Connected MySQL to Power BI and cleaned the
    data using Power Query Editor.
4.  **DAX measures:** Created seven DAX measures for the dashboard
    analysis.
5.  **Dashboard development:** Built four interactive dashboards in
    Power BI using KPI cards, charts, matrices, and slicers.

## Dashboards

### 1. Cosmetics Market Overview

**KPIs** - Total Products - Total Companies - Total Brands

**Visualisations** - Bar chart: Products by Company - Column chart:
Products by Subcategory - Donut chart: Products by Primary Category

**Slicer:** Primary Category

**Analysis focus:** Company with the highest product count, leading
product category, and subcategory with the largest product count.

### 2. Product and Brand Performance Analysis

**KPIs** - Total Products - Total Brands

**Visualisations** - Bar chart: Products by Brand - Column chart:
Products by Subcategory - Matrix: Company Name and Brand Name

**Slicer:** Company Name

**Analysis focus:** Brand with the highest product count, leading
subcategory, and companies managing multiple brands.

### 3. Chemical Composition and Ingredient Analysis

**KPIs** - Total Products - Total Chemicals - Total Records

**Visualisations** - Bar chart: Records by Chemical Name - Donut chart:
Records by Chemical Count

**Slicer:** Chemical Name

**Analysis focus:** Most frequently appearing chemical and distribution
of records across different chemical-count groups.

### 4. Product Reporting and Lifecycle Trends

**KPIs** - Total Records - Total Companies

**Visualisations** - Line chart: Initial Reporting Records by Year -
Column chart: Most Recent Reporting Records by Year

**Slicer:** Initial Date Reported

**Analysis focus:** Year with the highest initial reporting records and
changes in most recently reported records across the selected years.

## Expected Outcomes

-   Identify companies and brands with larger cosmetic product
    portfolios.
-   Understand product distribution across categories and subcategories.
-   Identify frequently reported chemicals and analyse chemical-count
    patterns.
-   Understand product reporting trends through interactive Power BI
    visualisations.

## Conclusion

The project integrates MySQL database management with Power BI
dashboards to analyse cosmetic products, companies, brands, chemical
ingredients, and reporting dates. The four interactive dashboards
provide an accessible way to explore reported cosmetic product
information and identify useful business insights.

## Author and Training Details

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  Student Code                        `AF05362621`

  Student Name                        **Kiruba Harini G**

  Training Organization               Anudip Foundation

  Course                              Data & Business Analytics With AI

  Project Name                        Cosmetics Product and Ingredient
                                      Intelligence Analytics
  -----------------------------------------------------------------------

------------------------------------------------------------------------

*Project documentation prepared as part of the Data & Business Analytics
With AI course at Anudip Foundation.*
