# Bike-Buyers-Data-Analysis-Dashboard-Project

Project Overview

This project focuses on analyzing customer demographics to understand the key factors driving bicycle purchases. Using a dataset containing information on 1,000 potential bike buyers, the data was cleaned, transformed, and analyzed using Excel. Pivot tables were then leveraged to construct an interactive Bike Sales Dashboard, providing clear, actionable insights for targeted marketing and business strategies.
Dataset Description

The dataset contains demographics and descriptive attributes of consumers, including:

    ID: Unique identifier for each customer.

    Marital Status: Married (M) or Single (S).

    Gender: Male (M) or Female (F).

    Income: Yearly income of the individual.

    Children: Number of children.

    Education: Level of education achieved (Bachelors, Graduate Degree, Partial College, High School, Partial High School).

    Occupation: Job category (Professional, Management, Skilled Manual, Clerical, Manual).

    Home Owner: Indicates whether the customer owns a home (Yes/No).

    Cars: Number of cars owned.

    Commute Distance: Distance traveled from home to work.

    Region: Customer geographic location (Europe, Pacific, North America).

    Age: Age of the customer.

    Purchased Bike: Target column indicating if the customer purchased a bike (Yes/No).

Step-by-Step Workflow
1. Data Cleaning & Standardization

Before building any visual representations, the raw bike_buyers data was copied into a working sheet and prepared using the following steps:

    Duplicate Removal: Identified and removed duplicate rows based on unique customer IDs to ensure data integrity.

    Standardizing Values:

        Used Find & Replace to change M to Married and S to Single in the Marital Status column.

        Changed F to Female and M to Male in the Gender column.

    Custom Data Formatting: The Income column was explicitly formatted as currency with no decimal places for better readability.

    Adding Calculated Columns:

        Age Brackets: To group customers logically, an IF formula was introduced to categorize the numerical Age column into three distinct life stages:
        =IF(A2>54, "Old", IF(A2>=31, "Middle Age", "Adolescent"))

        Commute Distance Standardization: Cleaned string values like 10+ Miles to ensure accurate logical sorting on the dashboard.

2. Pivot Table Analysis

Multiple pivot tables were created to explore relationships between consumer demographics and bike purchasing behavior:

    Income Analysis: Evaluated the average income of buyers vs. non-buyers split across genders.

    Commute Analysis: Quantified the volume of bike purchases categorized by the distance customers travel to work.

    Age Demographic Analysis: Aggregated bike sales volume by the custom-defined Age Brackets (Adolescent, Middle Age, Old).

3. Interactive Dashboard Creation

An interactive reporting dashboard was compiled using the pivot charts generated in the previous step. Key components include:

    KPI Visualizations:

        Line Chart: Tracking average income per gender alongside purchase status.

        Line Chart / Bar Chart: Showing how the distance traveled daily impacts the choice to buy a bike.

        Bar Chart: Grouping purchases by customer life stages (Age Brackets).

    Interactive Slicers: Connected interactive buttons across all charts to seamlessly filter the entire view dynamically by Region, Education, and Marital Status.

Key Insights & Findings

    Income Factor: On average, individuals with higher disposable incomes (especially in professional or management roles) are more likely to buy a bicycle.

    The Sweet Spot (Age): Middle-aged adults (ages 31–54) represent the largest consumer segment for bike purchases compared to adolescents and seniors.

    Commute Distance Impact: Customers with shorter daily commutes (0-1 miles) demonstrate a significantly higher conversion rate for purchasing bikes, pointing toward utility/short-commute marketing potential.

Repository Structure

├── README.md

└── Excel Project Dataset.xlsx

├── bike_buyers

├── Working sheet

├── Pivot Table

└── Dashboard
How to Interact with the Dashboard

    Clone or download the repository to your local machine.

    Open the file Excel Project Dataset.xlsx using Microsoft Excel (Desktop version recommended for full slicer functionality).

    Navigate to the Dashboard tab.

    Click on the different Slicer options (Region, Education, Marital Status) to watch the charts update dynamically in real time.
