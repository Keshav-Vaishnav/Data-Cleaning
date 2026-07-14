# Data Cleaning and Preprocessing Pipeline

## Project Overview
This project demonstrates a complete data cleaning and preprocessing pipeline using the Superstore Sales Dataset.

## Objectives
- Load the dataset
- Explore the dataset
- Handle missing values
- Check duplicate records
- Convert date columns into datetime format
- Rename column names
- Save the cleaned dataset

## Dataset
- Superstore Sales Dataset
- Rows: 9800
- Columns: 18

## Libraries Used
- Pandas
- NumPy

## Data Cleaning Steps

### 1. Imported Libraries
- pandas
- numpy

### 2. Loaded Dataset

### 3. Explored Dataset
- Shape
- Column Names
- Dataset Information
- Summary Statistics

### 4. Missing Value Treatment
- Filled missing values in Postal Code using median.

### 5. Duplicate Check
- Duplicate Rows Found: 0

### 6. Date Conversion
Converted:
- Order Date
- Ship Date

to datetime format.

### 7. Renamed Columns
Converted all column names into lowercase and replaced spaces with underscores.

### 8. Saved Cleaned Dataset

Output File:
output/cleaned_superstore_dataset.csv

## Conclusion

The dataset has been successfully cleaned and is ready for further analysis and machine learning tasks.