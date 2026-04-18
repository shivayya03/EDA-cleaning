#  Multi-Hospital Lab Data Analysis (EDA)

##  Project Overview

This project focuses on **Exploratory Data Analysis (EDA)** of multi-hospital laboratory test data.
The dataset contains raw and inconsistent healthcare records, which are cleaned, processed, and analyzed to extract meaningful insights.

The goal is to demonstrate how **real-world messy data** can be transformed into a structured format using data cleaning and visualization techniques.

---

##  Objectives

* Clean and preprocess healthcare data
* Handle missing and invalid values
* Standardize test names and units
* Perform exploratory data analysis (EDA)
* Visualize data using multiple libraries

---

##  Dataset Information

The dataset includes:

* **Hospital Name** → Source of data
* **Patient ID** → Unique identifier
* **Test Name** → (Glucose, Cholesterol, HbA1c, etc.)
* **Test Value** → Measured value
* **Unit** → Measurement unit (mg/dL, %, etc.)
* **Reference Range** → Normal range
* **Collection Date** → Date of test

---

##  Data Cleaning Steps

### 1. Column Cleaning

* Removed extra spaces
* Standardized column names

### 2. Handling Missing Values

* Replaced `"not collected"` and `-999` with `NaN`

### 3. Data Type Conversion

* Converted `collection_date` → datetime
* Converted `test_value` → numeric

### 4. Removing Duplicates

* Removed duplicate rows

### 5. Standardization

* Unified different names of same tests
  (e.g., Glucose, glucose, GLU → glucose)

---

##  Exploratory Data Analysis (EDA)

###  Libraries Used

* Matplotlib → Basic plots
* Seaborn → Statistical visualization
* Plotly → Interactive graphs

---

## Visualizations

### Matplotlib

* Histogram → Distribution of test values
* Bar Chart → Test frequency
* Line Plot → Trends over time

###  Seaborn

* Histplot → Distribution with density
* Boxplot → Outlier detection
* Countplot → Category frequency

###  Plotly (Interactive)

* Scatter Plot → Test values over time
* Violin Plot → Distribution comparison
* Sunburst Chart → Hospital-wise analysis
* Line Chart → Trend by test type

---

##  Key Insights

* Missing and invalid values were present in the dataset
* Inconsistent naming caused data irregularities
* Outliers were detected using boxplots
* Test values varied across hospitals and time
* Data cleaning improved clarity of analysis

---

## Technologies Used

* Python 
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly

---


---

## Conclusion

This project demonstrates how raw healthcare data can be transformed into meaningful insights using proper data cleaning and EDA techniques.
EDA helps in understanding patterns, detecting anomalies, and preparing data for machine learning models.

---

## Future Improvements

* Add machine learning model for prediction
* Build interactive dashboard
* Automate data pipeline

