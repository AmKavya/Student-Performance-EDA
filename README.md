# Student Performance Analysis
##  Project Overview
This project performs Exploratory Data Analysis (EDA) on a student performance dataset to identify the key academic, behavioral, and environmental factors influencing students' final grades (G3).

The primary goal is to uncover meaningful patterns and relationships that explain variations in academic performance.

---

##  Objectives
- Analyze factors affecting students’ final grade (G3)
- Identify strongest predictors of academic success
- Study relationships between academic history, lifestyle, and performance
- Apply appropriate visualization techniques for categorical and numerical data

---

##  Dataset Description
The dataset contains academic, demographic, and behavioral attributes, including:

- Academic Grades: G1, G2, G3
- Past Failures
- Study Time
- School Support
- Family Support
- Internet Access
- Travel Time
- Free Time & Social Activity
- School & Gender Information

**Target Variable:** G3 (Final Grade)

---

## Data Preprocessing
- Checked dataset structure and missing values
- Performed median imputation for skewed numerical variables
- Replaced invalid values (e.g., -1) with appropriate estimates
- Handled categorical variables correctly

---

## Exploratory Data Analysis

###  Distribution Analysis
- Study time distribution
- Failure distribution
- Absence distribution
- Support system distribution

###  Relationship Analysis
- Study Time vs Failures (Stacked Bar Chart)
- Free Time vs Going Out (Heatmap)
- School Support vs Failures
- Travel Time vs Final Grade (Trend Analysis)

###  Categorical vs Numerical Analysis
- Group-wise mean comparison of G3
- School vs Average Final Grade
- Higher Education Aspiration vs G3

### Correlation Analysis
- Correlation matrix for numerical variables
- Identified strongest predictors of final grade

---

## Key Findings
- Previous academic performance (G2) is the strongest predictor of G3.
- Past failures negatively impact final grade.
- Increased study time is associated with fewer failures.
- Longer travel time shows a moderate decline in performance.
- Institutional differences exist between schools.
- Lifestyle variables have weaker direct impact compared to academic history.

---

##  Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Conclusion
Student performance is primarily driven by academic consistency and prior achievement. Effort-based factors such as study time contribute positively, while environmental factors like travel time and school differences also influence outcomes. Behavioral variables show patterns but have comparatively weaker direct impact on final academic performance.

