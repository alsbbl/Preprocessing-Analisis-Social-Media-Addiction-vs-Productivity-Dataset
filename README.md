# Social Media Addiction vs Productivity: Data Preprocessing and Analysis

## Overview

This project focuses on data preprocessing and exploratory analysis of the relationship between social media usage and individual productivity.

The project aims to prepare raw social media and productivity data into a structured format suitable for further statistical analysis and machine learning applications.

The preprocessing workflow includes data type conversion, categorical encoding, feature engineering, data cleaning, and feature scaling.

## Objectives

- Prepare raw datasets for machine learning applications.
- Identify and handle data quality issues.
- Convert variables into appropriate data types.
- Transform categorical variables using Label Encoding.
- Perform feature engineering to generate additional analytical features.
- Apply feature scaling to numerical variables.
- Produce clean and standardized datasets for further analysis.

## Dataset

The project uses a dataset containing information about social media usage and productivity.

**Original Dataset:** `social_media_productivity_6000.csv`

**Dataset characteristics:**
- Domain: Social Media and Productivity
- Data type: Structured tabular data
- Main focus: Social media usage patterns and productivity-related indicators.
- Original dataset size: 6,000 samples.

## Data Preprocessing Workflow

The preprocessing process consists of the following stages:

### 1. Data Loading and Inspection

- Import the original dataset using Pandas.
- Examine dataset dimensions and structure.
- Inspect column names and data types.
- Identify missing values and duplicate records.

### 2. Data Cleaning

- Handle missing values where necessary.
- Check and manage duplicate observations.
- Correct inconsistent data types.
- Ensure data consistency before further processing.

### 3. Data Type Conversion

Convert variables into appropriate data types to ensure consistency and compatibility with subsequent analytical operations.

### 4. Categorical Encoding

Apply Label Encoding to transform categorical variables into numerical representations.

This process allows categorical information to be processed by machine learning algorithms that require numerical inputs.

### 5. Feature Engineering

Create additional features to enrich the dataset and provide more useful information for subsequent analysis.

Feature engineering helps represent relevant relationships within the original variables.

### 6. Feature Scaling

Apply MinMaxScaler to numerical features.

MinMaxScaler transforms numerical values into a standardized range, generally between 0 and 1.

The transformation is defined as:

\[
X_{scaled} = \frac{X-X_{min}}{X_{max}-X_{min}}
\]

This helps ensure that numerical features operate on a comparable scale.

### 7. Export Processed Datasets

Save the processed datasets into CSV files for further analysis and machine learning development.

## Output Files

The repository contains three main dataset files:

| File | Description |
|---|---|
| `social_media_productivity_6000.csv` | Original dataset |
| `social_media_cleaned.csv` | Dataset after cleaning and preprocessing |
| `social_media_scaled.csv` | Dataset after feature scaling |

## Technologies & Libraries

The project uses the following tools and libraries:

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Repository Structure

```text
Preprocessing-Analisis-Social-Media-Addiction-vs-Productivity-Dataset/
│
├── Tugas_preprocessing_ML_Safira K. Salsabila_2304010001.ipynb
│
├── social_media_productivity_6000.csv
│
├── social_media_cleaned.csv
│
├── social_media_scaled.csv
│
└── README.md
```

## Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/alsbbl/Preprocessing-Analisis-Social-Media-Addiction-vs-Productivity-Dataset.git
```

### 2. Navigate to the Project Directory

```bash
cd Preprocessing-Analisis-Social-Media-Addiction-vs-Productivity-Dataset
```

### 3. Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### 4. Run the Notebook

Open the notebook using Jupyter:

```bash
jupyter notebook
```

Alternatively, upload the notebook to Google Colab and execute the cells sequentially.

## Project Information

| Information | Details |
|---|---|
| Author | Safira Khoirulanisa Salsabila |
| Student ID | 2304010001 |
| Course | Machine Learning |
| Project Type | Data Preprocessing |
| Domain | Social Media Analytics |
| Field | Data Science & Machine Learning |

## Conclusion

This project demonstrates a structured data preprocessing workflow for social media addiction and productivity analysis.

The workflow transforms raw data into cleaned and scaled datasets through data cleaning, categorical encoding, feature engineering, and numerical feature scaling.

The resulting datasets can serve as a foundation for subsequent statistical analysis, exploratory data analysis, and machine learning model development.

---

**Keywords:** Data Preprocessing, Social Media Addiction, Productivity Analysis, Feature Engineering, Label Encoding, MinMaxScaler, Machine Learning, Data Science.
