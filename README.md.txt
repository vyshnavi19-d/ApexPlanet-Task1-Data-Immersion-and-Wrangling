# ApexPlanet Internship - Task 1: Data Immersion & Wrangling

## Objective
The objective of this task is to explore, assess, and clean the given retail sales dataset using Python and Pandas.

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Google Colab
- Git & GitHub

## Dataset
- Retail Sales Dataset (Excel)

## Steps Performed
- Loaded the dataset using Pandas.
- Explored the dataset using head(), tail(), info(), shape(), and describe().
- Identified missing values and duplicate records.
- Filled missing values:
  - Age → Median
  - City → Mode
- Converted the Order_Date column to datetime format.
- Standardized text columns.
- Detected outliers using Boxplots and the IQR method.
- Retained valid business outliers in the Total_Sales column.
- Saved the cleaned dataset.

## Files Included
- Task1_Data_Immersion_Wrangling.ipynb
- ApexPlanet_DataAnalytics_Dataset.xlsx
- Cleaned_ApexPlanet_DataAnalytics_Dataset.xlsx

## Outcome
Successfully completed data immersion and wrangling by preparing a clean and analysis-ready dataset for future visualization and business insights.