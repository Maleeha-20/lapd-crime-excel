LAPD Crime Statistics Dashboard (Excel)
This project analyzes LAPD crime data from 2020 to 2023 using Microsoft Excel, Power Query and Power Pivot.

The goal is to identify crime trends, weapon usage patterns, area-wise crime distribution, and victim demographics through an automated and insight-driven dashboard.

The dashboard is built to auto-update when new yearly data files are added to the data folder.

TOOLS & TECHNOLOGIES
  -Microsoft Excel
  -Power Query 
  -Power Pivot 
  -Pivot Tables & Pivot Charts


Data Cleaning & Transformation (Power Query)

Power Query was used extensively to clean, transform, and prepare the raw LAPD crime data for analysis before loading it into the Power Pivot Data Model.

Key Data Cleaning Steps
  -Converted date fields such as Date Reported and Date Occurred from text format to proper date data types
  -Handled inconsistent date formats across yearly files to ensure uniform time-series analysis
  -Removed unnecessary and irrelevant columns to optimize model performance
  -Renamed columns for clarity and consistency across datasets


 Created a derived Age Groupcolumn based on victim age:
  0–17
  - 18–25
  - 26–35
  - 36–45
  - 46–55
  - 56–65
  - 65+
  Cleaned and standardized Gender values by:
    Handling missing or ambiguous values
    Converting inconsistent labels into a unified format (Male / Female / Unknown)


 DASHBOARD FEATURES
 - Total crimes reported KPI
 -Monthly crime trend analysis
 -Most frequently reported weapon types
 - Area-wise crime distribution
 - Victim analysis by gender and age group
 - Written insight section summarizing key findings
