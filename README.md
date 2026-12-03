# CSV Data Cleaning & Excel Export

A Streamlit application for preparing Netflix-style tabular datasets for exploratory analysis. Upload a CSV, preview the input, run transformations and export the cleaned dataset as an Excel workbook.

## Processing pipeline

1. Fill missing text fields with `Unknown`; impute supported numeric fields using the median.
2. Trim and lowercase text fields.
3. Parse `date_added` and derive year/month features.
4. Extract duration values and units.
5. Drop duplicate rows and clip numeric values using the 1.5× IQR rule.
6. Export the complete dataset or a 100-row sample to XLSX.

## Run locally

```bash
git clone https://github.com/Ganeshbasani/data_preprocessing.git
cd data_preprocessing/data_preprocessing-main
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install -r requirements.txt
streamlit run pycode.py
```

## Repository contents

- [Streamlit application](data_preprocessing-main/pycode.py)
- [Sample input CSV](data_preprocessing-main/netflix_titles.csv)
- [Example cleaned Excel output](data_preprocessing-main/cleaned_netflix_data.xlsx)

## Limitations

This is a data-preparation demonstration, not a general-purpose ETL service. Median imputation and IQR clipping can change meaningful values; inspect the transformed dataset before using it for analysis. The input dataset's upstream source is referenced in the [original project notes](data_preprocessing-main/README.md). No benchmark or production deployment is claimed.

**Stack:** Python, pandas, NumPy, Streamlit, openpyxl.
