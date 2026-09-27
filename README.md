# Heart-Disease-Analysis-Dashboard

## Heart Disease Analysis Dashboard
1. Project Title / Headline

Heart Disease Clinical Analytics: Predicting Patient Survival and Risk Factors
An interactive Power BI dashboard developed to analyze clinical records of heart disease patients, evaluate survival rates, and identify major health risk factors affecting patient outcomes.

2. Short Description / Purpose

This Power BI project focuses on exploring clinical data of heart disease patients to derive meaningful insights about survival rates and key medical indicators.
It helps healthcare professionals and analysts identify patterns in patient demographics, medical conditions, and treatment outcomes — enabling data-driven healthcare decisions.

3. Tech Stack

* Power BI Desktop – Used for visualization and dashboard creation.

* Power Query – For data cleaning, preparation, and transformation.

* DAX (Data Analysis Expressions) – Created measures like Survival Rate, Total Deaths, and Average Age Survival.

* Data Modeling – Relationships built between demographic and clinical attributes.

* CSV Dataset – Containing patient clinical records (age, serum levels, blood pressure, etc.).

4. Key Features

KPI Cards showing Total Patients, Total Deaths, and Overall Survival Rate.

Age-based segmentation using custom column Age_Group (Below 40, 40–50, 51–60, 61–70, 71+).

Comparison visuals between clinical metrics (serum creatinine, sodium, platelets, ejection fraction).

Analysis of risk factors such as anaemia, diabetes, high blood pressure, and smoking.

Interactive filters to explore patient survival trends by age, gender, and conditions.

5. Insights & Observations

* Survival Rate: Approximately 67.9% of patients survived — showing potential for clinical improvement.

* Age Impact: Mortality increases significantly in patients aged 60 and above.

* Medical Indicators:

Low ejection fraction and high serum creatinine correlate strongly with death events.

Anaemia and diabetes contribute to higher mortality risk.

* Lifestyle Factors: Smokers show a slightly lower survival rate compared to non-smokers.

* Clinical Focus: Early detection and management of blood pressure and creatinine levels can improve patient outcomes.

6. Workflow / Process

Data Import: Loaded clinical records dataset (CSV) into Power BI.

Data Cleaning: Handled missing values, corrected data types, and standardized columns.

Data Modeling: Established relationships and created a clean schema for analysis.

DAX Measures:

-Total_Death = SUM('heart_disease_clinical_records'[DEATH_EVENT])

-Total_Survivor = COUNTROWS('heart_disease_clinical_records') - [Total_Death]

-Survival_Rate = DIVIDE([Total_Survivor], COUNTROWS('heart_disease_clinical_records'), 0)

-Age Grouping: Created calculated column using SWITCH function for age segmentation.

-Dashboard Design: Combined KPIs, bar charts, and correlation visuals for clinical storytelling.

7. File Structure
Heart_Disease_Analysis_PowerBI/

│
├── data/

│   └── heart_disease_clinical_records.csv

│
├── dashboard/

│   └── Heart_Disease_Analysis.pbix

│
├── images/

│   └── heart_disease_dashboard_preview.png

│
└── README.md  (This file)


9. Business / Clinical Impact

-Helps identify key health metrics influencing patient survival.

-Supports preventive decision-making by visualizing high-risk groups.

-Enables hospital administrators to track outcomes and allocate resources effectively.

-Encourages data-driven public health research in cardiovascular care.

9. Preview
    <img width="1331" height="745" alt="image" src="https://github.com/user-attachments/assets/6709b111-f4d0-486e-8b28-fb60d04948f8" />

    https://github.com/Faheem-makandar/Heart-Disease-Analysis-Dashboard/blob/main/Heart%20Disease%20Analysis%20Dashboard.png
