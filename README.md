A/B Testing Statistical Analysis & Dashboard
📌 Project Overview

This project performs an end-to-end A/B testing analysis to determine whether a new website landing page (Treatment) improves conversion rate compared to the Control version.

The analysis was conducted using Python for statistical testing and Power BI for interactive dashboard visualization.

🎯 Objective

Compare conversion rates between Control and Treatment groups

Perform hypothesis testing using Two-Proportion Z-Test

Determine statistical significance

Provide business recommendation

🛠 Tools Used

Python (Pandas, NumPy, SciPy)

Power BI

DAX

Statistical Hypothesis Testing

📂 Dataset Information

Columns:

user_id

timestamp

group (control / treatment)

landing_page

converted (0/1)

Total users: ~290K

📈 Statistical Approach

Calculated conversion rates

Computed pooled probability

Calculated standard error

Computed Z-score

Derived P-value

Significance level: α = 0.05

📊 Key Results

Control Conversion Rate: 12.04%

Treatment Conversion Rate: 11.89%

Difference: 0.15%

P-value: 0.1897

Conclusion:
The Treatment version does not show statistically significant improvement over Control.

📊 Dashboard Features

KPI Cards (Conversion Rates, P-Value, Difference)

Conversion Comparison Chart

Sample Size Distribution

/A-B-Testing-Project
│── AB_Testing.ipynb
│── AB_Testing_Dashboard.pbix
│── dataset.csv
│── dashboard_screenshot.png
│── README.md


💡 Skills Demonstrated

Statistical Analysis

A/B Testing

Business Decision Making

Data Visualization

Analytical Storytelling
