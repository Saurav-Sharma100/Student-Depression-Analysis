# Student Depression Analysis Dashboard

## Project Summary

An interactive Tableau dashboard developed to analyze student wellbeing by examining the relationship between academic pressure, financial stress, study satisfaction, sleep duration, and study hours. The project integrates Microsoft SQL Server for data preparation and Tableau for interactive visualization, enabling users to explore patterns across multiple student wellbeing indicators.

---

# Dashboard Preview

> *<img width="1517" height="899" alt="Image" src="https://github.com/user-attachments/assets/622f24a4-d856-4a56-a562-5a209d229821" />*

---

# Project Snapshot

| Category | Details |
|----------|---------|
| **Project Type** | Business Intelligence Dashboard |
| **Tool** | Tableau Desktop |
| **Domain** | Education & Student Wellbeing Analytics |
| **Primary Data Source** | Microsoft SQL Server |
| **Data Preparation** | SQL Server |
| **Dashboard** | Student Count Analysis |
| **Deployment** | Tableau Cloud |
| **Primary Analysis** | Student Wellbeing & Behaviour Analysis |

---

# Project Overview

Educational institutions often collect student wellbeing information covering academic workload, financial conditions, lifestyle habits, and mental health indicators. Transforming this data into meaningful insights helps educators and administrators better understand student populations and identify trends that may support future wellbeing initiatives.

This project demonstrates the development of an interactive Tableau dashboard using Microsoft SQL Server as the primary data source. The solution combines SQL-based data preparation with Tableau's visualization capabilities to analyze student counts across multiple wellbeing dimensions while providing an intuitive and interactive reporting experience.

---

# Business Problem

Student wellbeing is influenced by a variety of academic, financial, and personal factors. Understanding how students are distributed across these dimensions can help educational institutions evaluate overall trends and support data-informed planning.

Analyzing this information through raw datasets or spreadsheets makes it difficult to compare multiple variables simultaneously. The objective of this project was to develop an interactive dashboard that simplifies exploratory analysis by presenting student distributions across several key wellbeing indicators.

---

# Project Objectives

- Develop an interactive Tableau dashboard for student wellbeing analysis.
- Use Microsoft SQL Server as the primary reporting data source.
- Prepare and standardize data before visualization.
- Compare student counts across multiple academic and lifestyle factors.
- Deliver an intuitive dashboard that supports exploratory analysis.
- Publish the completed dashboard to Tableau Cloud.

---

# Tools & Technologies

| Tool | Purpose |
|------|----------|
| **Microsoft SQL Server** | Data Storage & Preparation |
| **Tableau Desktop** | Dashboard Development |
| **Tableau Cloud** | Dashboard Publishing |
| **SQL** | Data Cleaning & Transformation |

---

# Dataset Overview

The dashboard is built using student wellbeing data stored within Microsoft SQL Server.

The dataset contains information related to:

- Gender
- Age
- Academic Pressure
- Financial Stress
- Study Satisfaction
- Study Hours
- Sleep Duration
- Dietary Habits
- Suicidal Thoughts
- Family History of Mental Illness
- Depression Status

The dataset contains **502 student records** and supports descriptive analysis of multiple wellbeing-related factors through interactive visualizations.

---

---

# Data Model

The dashboard is built using a single prepared dataset imported from Microsoft SQL Server.

Rather than performing extensive transformations inside Tableau, the required business-friendly fields were created during SQL preparation. This approach simplifies dashboard development while ensuring consistent reporting across all visualizations.

### Derived Fields Created in SQL

#### Age_Group

Applicants were categorized into three age groups to simplify demographic analysis.

| Age Range | Category |
|-----------|----------|
| 18–24 | A1 |
| 25–30 | A2 |
| Above 30 | A3 |

Grouping students into broader age segments improves report readability and supports demographic comparisons across the dashboard.

---

#### Depression Status

The original numeric values representing depression status were converted into descriptive categories.

| Original Value | Converted Value |
|---------------|-----------------|
| 0 | No |
| 1 | Yes |

Using descriptive categories improves report readability and makes dashboard visuals easier for business users to interpret.

---

# SQL Implementation

The dataset was prepared in Microsoft SQL Server before being connected to Tableau. Performing data preparation at the database level ensured that the dashboard consumed clean, standardized, and business-friendly data while minimizing the need for additional transformations during visualization.

---

## Data Standardization

To improve reporting consistency, the **Gender** column was standardized by converting full text values into abbreviated categories.

- **Male** → **M**
- **Female** → **F**

The dataset was also validated to ensure no blank or null gender values remained before reporting.

### Business Value

- Standardizes categorical values.
- Improves visual consistency.
- Simplifies filtering and reporting.

---



---

## Data Validation

Before developing the dashboard, SQL queries were used to review the distribution of key categorical variables, including:

- Academic Pressure
- Study Satisfaction
- Sleep Duration
- Dietary Habits
- Study Hours
- Financial Stress
- Family History of Mental Illness
- Suicidal Thoughts
- Depression Status

Validating category distributions before visualization improves confidence in the dataset and helps identify potential data quality issues early in the reporting process.

---

## Record Identification

An identity-based **Index_Column** was added to uniquely identify each student record within the dataset.

This additional identifier improves record management while supporting future data maintenance if required.

---

## Business-Friendly Categories

The **Depression** field was converted from numeric values to descriptive categories.

- **0** → **No**
- **1** → **Yes**

Using descriptive values improves dashboard readability and makes report outputs easier for business users to interpret.

---

# Tableau Dashboard Features

## SQL Server Integration

The dashboard connects directly to **Microsoft SQL Server**, demonstrating Tableau's ability to consume structured relational data for interactive analytical reporting.

Using SQL Server as the primary data source separates data preparation from visualization, resulting in a cleaner reporting workflow.

---

## Interactive Dashboard Actions

The **Student Count Analysis** dashboard includes interactive dashboard actions that automatically filter related visualizations based on user selections.

Rather than creating isolated charts, the dashboard enables users to explore multiple wellbeing factors while maintaining analytical context across the report.

### Business Value

- Improves dashboard interactivity.
- Simplifies exploratory analysis.
- Enables users to investigate multiple wellbeing dimensions.
- Reduces the need for separate dashboards.

---

## Tableau Cloud Publishing

After development, the dashboard was published to **Tableau Cloud**, enabling centralized report sharing and secure access for end users.

Publishing to Tableau Cloud supports collaboration while ensuring users always access the latest published version of the dashboard.

---

# Dashboard Walkthrough

## Student Count Analysis

> *<img width="1517" height="899" alt="Image" src="https://github.com/user-attachments/assets/622f24a4-d856-4a56-a562-5a209d229821" />*

The **Student Count Analysis** dashboard provides a consolidated view of student distribution across multiple wellbeing indicators.

The dashboard enables users to compare student counts by:

- Academic Pressure
- Financial Stress
- Study Satisfaction
- Sleep Duration
- Study Hours

Interactive filtering allows users to explore relationships between these dimensions while maintaining context across all visualizations.

It is important to note that the dashboard is intended for **descriptive analysis** of the available dataset. It helps users understand how students are distributed across different wellbeing factors but should not be interpreted as establishing causal relationships or diagnosing mental health conditions.

### Business Value

- Provides a centralized view of student wellbeing indicators.
- Supports exploratory analysis across multiple dimensions.
- Simplifies comparison of academic and lifestyle factors.
- Enables educators and analysts to better understand student population characteristics.

---

# Key Business Insights

The dashboard provides a descriptive overview of student wellbeing by presenting the distribution of students across several academic and lifestyle dimensions.

Key analytical capabilities include:

- Comparing student counts across different levels of academic pressure.
- Evaluating financial stress distribution among students.
- Exploring study satisfaction levels.
- Analyzing sleep duration patterns.
- Comparing study hour distributions.
- Interactively exploring multiple wellbeing dimensions through dashboard actions.

The dashboard transforms raw student records into an intuitive reporting solution that supports exploratory analysis and informed discussion around student wellbeing.

---

# Business Recommendations

Based on the analytical capabilities provided by this dashboard, educational institutions can use the report to support student wellbeing initiatives.

- Monitor student distributions across wellbeing indicators to identify emerging trends.
- Review academic pressure and financial stress patterns when planning student support programs.
- Analyze study satisfaction and sleep duration alongside other wellbeing indicators to gain a broader understanding of student experiences.
- Continue maintaining standardized data within SQL Server to support reliable reporting.
- Use Tableau Cloud to make dashboards easily accessible to educators and decision-makers.

These recommendations support evidence-informed discussions while recognizing that the dashboard is intended for descriptive analysis rather than clinical assessment.

---

# Technical Highlights

This project demonstrates several Business Intelligence practices commonly used in analytical reporting.

- Imported and prepared data within Microsoft SQL Server.
- Standardized categorical fields before visualization.
- Created demographic segmentation through SQL.
- Validated categorical distributions prior to dashboard development.
- Added unique record identifiers using SQL identity columns.
- Connected Tableau directly to SQL Server.
- Designed an interactive Tableau dashboard using multiple linked worksheets.
- Published the completed dashboard to Tableau Cloud for report sharing and collaboration.

---

# Skills Demonstrated

This project demonstrates practical SQL and Tableau development skills, including:

### Database Management

- Microsoft SQL Server
- SQL-based data preparation
- Data validation
- Data standardization

### SQL

- UPDATE
- ALTER TABLE
- CASE
- GROUP BY
- COUNT()
- IDENTITY
- Data cleaning
- Category creation

### Tableau Development

- Dashboard design
- Interactive dashboard actions
- Multi-worksheet dashboards
- Data visualization
- Tableau Cloud publishing

### Business Analysis

- Student wellbeing analysis
- Demographic analysis
- Exploratory reporting
- Educational analytics
- Interactive data exploration

---

# Conclusion

This project demonstrates the development of an interactive Tableau dashboard for student wellbeing analysis by combining Microsoft SQL Server with Tableau's visualization capabilities. Through SQL-based data preparation and interactive dashboard design, the solution enables users to explore student distributions across academic pressure, financial stress, study satisfaction, sleep duration, and study habits within a single reporting environment.

Beyond visualization, the project showcases practical Business Intelligence practices such as database preparation, data standardization, category creation, and cloud-based dashboard publishing. Together, these components demonstrate the ability to develop clean, interactive, and business-focused analytical solutions that support exploratory analysis and informed decision-making.
