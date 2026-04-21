# Bike Sales Analysis Dashboard
## *End-to-End Excel Data Analysis & Visualization*

### Project Overview
This project focuses on analyzing customer demographics to identify the key drivers behind bike purchases. Using a raw dataset of 1,000 potential customers, I transformed "messy" data into a clean, actionable format and built an interactive dashboard to visualize insights for stakeholders.

### Data Cleaning & ETL Process
To ensure data integrity, I performed the following steps:
*   **Duplicate Removal:** Identified and removed duplicate records to prevent skewed results.
*   **Data Standardization:** 
    *   Updated shorthand in **Marital Status** (`M` → `Married`, `S` → `Single`).
    *   Updated shorthand in **Gender** (`M` → `Male`, `F` → `Female`).
*   **Feature Engineering:** Created a custom column **Age Brackets** using nested `IF` formulas to categorize customers into three distinct groups:
    *   `Adolescent` (<31)
    *   `Middle Age` (31–54)
    *   `Old` (55+)

### Pivot Table Summary
I developed three core pivot tables to isolate trends:
1.  **Income Analysis:** Analyzed average income across genders for buyers vs. non-buyers.
2.  **Commute Analysis:** Visualized the correlation between commuting distance and purchase frequency.
3.  **Age Demographic:** Breakdown of bike sales across the newly created age brackets.

### The Dashboard
The final interactive dashboard features:
*   **Dynamic Charts:** Linked to pivot tables for real-time visualization.
*   **Slicers for Filtering:** Users can filter the entire view by **Region**, **Education**, and **Marital Status** to drill down into specific segments.

---

###  Business Insights & Recommendations
Based on the data, I derived the following strategic takeaways:

*   **Primary Target:** The **Middle Age (31-54)** group is the most profitable, making up ~80% of all bike purchases. Marketing campaigns should prioritize this demographic.
*   **Commute Correlation:** Customers with short commutes (**0-1 miles**) are significantly more likely to buy a bike (200 buyers). This suggests bikes are being used for "last-mile" commuting or local leisure.
*   **Income Benchmark:** Bike buyers have a higher average income ($58k) than non-buyers ($55k). Premium bike models should be positioned toward the high-income Male segment in the Middle Age bracket ($60k+ average income).
*   **Growth Opportunity:** Low conversion rates among customers commuting 10+ miles suggest an opportunity to market electric bikes (e-bikes) as a long-distance solution.

---

### 📂 Repository Structure
*   [Excel_Project_Bike_Buyers.xlsx](Excel_Project_Bike_Buyers.xlsx) - Final Excel file with data, pivot tables, and dashboard.
*   [Dashboard_Preview.png](Dashboard_Preview.png) - Screenshot of the final visualization.
