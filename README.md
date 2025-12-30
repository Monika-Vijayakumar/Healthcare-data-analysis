# Healthcare Data Analysis and Insights

**Domain:** Healthcare / Data Visualization  
**Tools Used:** Excel  

---

## Project Overview
This project analyzes a healthcare dataset to extract actionable insights for patient care, medical history, and healthcare costs.  
By cleaning, transforming, and visualizing the data, the project helps understand relationships between health metrics, patient demographics, and charges, supporting informed decision-making.

---

## Dataset Information
- **Download Link:** [Healthcare Dataset](https://drive.google.com/uc?export=download&id=1zelh7bZrE7F290QtTABHgHYn4B7JDbZO)  
- **Description:** Contains three tables: Medical Examinations, Hospitalization Details, and Customer Names.  
  Key features include BMI, HbA1C, heart issues, surgeries, smoker status, diabetes status, hospital tier, charges, and demographic information.  

---

## Project Steps

### 1. Data Cleaning
- Handled missing values and replaced them with averages, most frequent values, or appropriate placeholders  
- Standardized categorical columns such as `smoker`, `Hospital tier`, and `City tier`  

### 2. Data Transformation
- Split `names` into `Title`, `First Name`, and `Last Name`  
- Converted columns like `NumberOfMajorSurgeries` to numeric values  
- Created new columns:
  - `Weight Status` based on BMI  
  - `Diabetes Status` based on HbA1C  
  - `Date of Birth` and `Age`  
- Formatted charges as currency  

### 3. Data Exploration & Visualization
- Combined all tables into one using **VLOOKUP**  
- Created pivot tables to analyze:
  - Cancer history vs smoker status  
  - Major surgeries and HbA1C for transplant patients  
  - Charges by weight status, diabetes status, and hospital tier  
  - Age correlation with BMI, HbA1C, and charges  
- Visualized insights using **Pie, Column/Bar, Line, and Scatter charts**  

### 4. Dashboard Creation
- Built an **interactive Excel dashboard** consolidating all key insights  
- Added slicers for `Weight Status` and `Diabetes Status` for easy filtering  

---

## Skills Demonstrated
- Data cleaning and preprocessing in Excel  
- Pivot tables, formulas, and charting  
- Creating calculated columns and custom metrics  
- Interactive dashboard creation  
- Data visualization for healthcare insights  

---


