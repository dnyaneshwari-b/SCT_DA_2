# SCT_DA_2
SkillCraft Technology Data Analyst Internship – Task 2
Task Overview

This project was completed as part of the SkillCraft Technology Data Analyst Internship.

The objective of this task was to load and clean a startup funding dataset using Python and Pandas, identify duplicate records, convert data types, and export the cleaned dataset.

🎯 Objectives
Load the startup funding dataset into a Python environment using Pandas.
Inspect the dataset structure and data types.
Identify duplicate rows.
Handle duplicate records.
Convert the date column from string/object format to a proper datetime format.
Verify the cleaned dataset.
Export the cleaned dataset as a CSV file.
🛠️ Tools & Technologies
Python
Pandas
Google Colab
CSV Dataset
GitHub
📂 Dataset

Dataset: Startup Funding Dataset

Rows: 3,044
Columns: 10
Date column: Date dd/mm/yyyy
Original date datatype: object
Converted date datatype: datetime64[ns]
🔍 Data Cleaning Process
1. Dataset Loading

The dataset was loaded into Google Colab using Pandas:

import pandas as pd

df = pd.read_csv("/content/startup_funding.csv")
2. Dataset Inspection

The dataset was inspected using:

df.head()
df.info()

The dataset contained 3,044 records and 10 columns.

3. Duplicate Detection

Duplicate rows were checked using:

duplicate_count = df.duplicated().sum()
print("Number of duplicate rows:", duplicate_count)

Result: No duplicate rows were found.

Number of duplicate rows: 0

Since no duplicate records were present, no rows were removed.

4. Date Conversion

The Date dd/mm/yyyy column was initially stored as an object datatype.

It was converted to datetime using:

df['Date dd/mm/yyyy'] = pd.to_datetime(
    df['Date dd/mm/yyyy'],
    dayfirst=True,
    errors='coerce'
)

The resulting datatype was:

datetime64[ns]
5. Final Verification

After cleaning:

Rows: 3,044
Columns: 10
Duplicate rows: 0
Date datatype: datetime64[ns]
6. Export

The cleaned dataset was exported using:

import pandas as pd

df = pd.read_csv("/content/startup_funding.csv")
📊 Results
Check	Result
Total Records	3,044
Total Columns	10
Duplicate Rows	0
Date Conversion	Successful
Final Dataset	3,044 × 10
Export	Successful
# 📸 Screenshots

### 1. Dataset Information
![Dataset Information](dataset_info.png)

### 2. Dataset headers
![Duplicate Detection](dataset_head.png)

### 3. Date Conversion
![Date Conversion](date_conversion.png)

### 4. Data Types After Conversion
![Data Types After Conversion](datatypes_after_conversion.png)

### 5. Final Verification
![Final Verification](final_verification_export_success.png)



👩‍💻 Internship

SkillCraft Technology – Data Analyst Internship

Task: 2 – Data Cleaning and Data Type Conversion

Note: The original dataset was preserved, and the cleaned data was exported as a separate CSV file.

