# Employee Excel De-duplication Using Python

## Problem Statement
Organizations often receive employee data from multiple Excel files originating from different sources or departments. These files may contain **duplicate employee records**, which can lead to inaccurate reporting, data quality issues, and problems in downstream analytics or data warehousing processes. A reliable method is required to consolidate these files and remove duplicate records while preserving data integrity.

## Background
In this scenario, three Excel files containing employee information (`EmployeeId`, `Fname`, `Lname`) are stored in a *RawData* folder. The Jupyter Notebook, located in a separate *Pythoncode* folder, reads these files, combines them into a single dataset, and removes duplicate employee records. This workflow simulates a common **ETL (Extract, Transform, Load)** data preparation task used in analytics and data engineering projects.

## Objectives
The main objectives of this notebook are:
- To read multiple Excel files from a structured folder hierarchy
- To ensure `EmployeeId` values are read correctly as text (preserving leading zeros)
- To combine multiple datasets into a single dataset
- To identify and remove duplicate employee records
- To output a clean, de-duplicated dataset for further use

## Technical Requirements

### Software & Tools
- **Anaconda Distribution** (for Python and package management)
- **Jupyter Notebook** (development and execution environment)

### Programming Language
- **Python 3.x**

### Python Libraries
- `pandas` – for reading Excel files, data manipulation, and deduplication
- `os` or `pathlib` – for file and directory path handling

### Folder Structure
```
root
│
├─ Pythoncode
│   └─ ExcelConcat.ipynb
│
├─ RawData
│   ├─ employees1.xlsx
│   ├─ employees2.xlsx
│   └─ employees3.xlsx
│
└─ CleanData
    └─ employees_cleaned.xlsx
	└─ employees_duplicates.xlsx
	
```

## Steps Followed

1. **Import Required Libraries**  
   The notebook begins by importing Python libraries such as `pandas` to handle Excel files and dataframes.

2. **Define File Paths**  
   Relative paths are used to access Excel files stored in the *RawData* folder from the notebook located in *Pythoncode*.

3. **Read Excel Files**  
   Each Excel file is read into a pandas DataFrame. The `EmployeeId` column is explicitly read as a string to preserve leading zeros (e.g., `001`).

4. **Combine DataFrames**  
   The individual DataFrames are concatenated into a single DataFrame, creating a unified employee dataset.

5. **Identify and Remove Duplicates**  
   Duplicate employee records are removed based on the `EmployeeId` column, ensuring that each employee appears only once in the final dataset.

6. **Validate the Cleaned Data**  
   The notebook checks record counts before and after deduplication to confirm that duplicates were successfully removed.

7. **Write Clean Data to Output Folder**  
   The cleaned, de-duplicated dataset is written to an Excel file in the *CleanData* folder for downstream use.

## Conclusion
This notebook demonstrates a simple yet effective approach to consolidating multiple Excel files and removing duplicate employee records using Python and pandas. By following a structured folder layout, enforcing correct data types, and applying deduplication logic, the process ensures clean and reliable data output. This approach can be easily extended for larger datasets, additional validation rules, or integration into automated ETL pipelines and data warehousing solutions.

