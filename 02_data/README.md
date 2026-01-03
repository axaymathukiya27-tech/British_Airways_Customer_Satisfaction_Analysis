# Data Folder Overview

This folder contains all datasets used in the Customer Satisfaction Analysis project.

## Folder Structure

### raw/
Contains original datasets collected from external sources.  
These files are kept unchanged to preserve data integrity.

- ba_reviews.csv – Raw customer survey data
- countries.csv – Country reference dataset

### cleaned/
Contains processed and cleaned versions of the raw datasets.

Cleaning steps include:
- Handling missing values
- Standardizing column names
- Removing duplicate records
- Data type corrections
- Filtering invalid entries

These cleaned datasets are used for all analysis and dashboard creation.

## Note
All transformations were performed using reproducible data cleaning steps documented in the analysis notebooks.
