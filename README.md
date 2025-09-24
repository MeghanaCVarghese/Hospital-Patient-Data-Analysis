# Hospital Patient Data Analysis

This project performs a basic statistical analysis on hospital patient data using Python and the pandas library. The goal is to clean, transform, and merge patient records and billing information to create a comprehensive dataset for billing analysis.

## Problem Statement

A hospital has two datasets: one with patient details and another with billing information. The patient dataset contains some missing bill amounts and duplicate records due to follow-up visits. The task is to process these datasets to:

  * Clean and preprocess the data.
  * Calculate total bill amounts per department.
  * Merge patient and billing data.
  * Incorporate new patient and billing information.

## Key Tasks Performed

The analysis is broken down into several steps:

1.  **Load and Summarize Data**: The `Patient_Data.csv` and `Billing_Data.csv` files are loaded into pandas DataFrames. A summary of the patient data is provided using `df.info()`, which shows data types and identifies missing values in the `BillAmount` column.

2.  **Select Relevant Columns**: Administrative columns like `'ReceptionistID'` and `'CheckInTime'` are removed, and a new DataFrame is created with only the columns relevant for billing: `['PatientID', 'Department', 'Doctor', 'BillAmount']`.

3.  **Group and Aggregate Data**: The total bill amount for each department is calculated by grouping the data by `'Department'` and summing the `'BillAmount'`.

4.  **Handle Duplicate Records**: Duplicate patient records are removed based on the `'PatientID'` column to ensure each patient is represented only once.

5.  **Clean Missing Data**: Missing values in the `'BillAmount'` column are filled with the mean of the existing bill amounts to ensure the data is complete for analysis.

6.  **Merge DataFrames**: The cleaned patient dataset is merged with the billing dataset on the common key, `'PatientID'`, to combine all relevant information into a single DataFrame.

7.  **Concatenate Data**: New patient records for the current week are added to the dataset row-wise using `pd.concat()`. Additionally, new billing columns are added column-wise to the DataFrame.

## How to Run the Analysis

### Prerequisites

  * Python 3.x
  * pandas library

You can install pandas using pip:

```
pip install pandas
```

### Files

  * `Basic_Stats_2_Meghana.ipynb`: The Jupyter Notebook containing all the code and analysis steps.
  * `Patient_Data.csv`: The dataset with patient information.
  * `Billing_Data.csv`: The dataset with billing details.

### Steps

1.  Place all the files in the same directory.
2.  Open the Jupyter Notebook `Basic_Stats_2_Meghana.ipynb`.
3.  Run the cells sequentially to see the data processing and analysis in action.

## Summary of Results

The final output is a clean, merged DataFrame that includes patient demographics, department details, and comprehensive billing information with no missing values or duplicate patient entries. This dataset is ready for further analysis, such as generating reports or performing advanced statistical modeling.
