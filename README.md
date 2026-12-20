# Online Retail – EDA and Feature Engineering

## 1. Project Overview
This project performs Exploratory Data Analysis (EDA) and Feature Engineering on the Online Retail II dataset to understand sales patterns and customer purchasing behaviour.

## 2. Dataset Source
- **Dataset:** Online Retail II
- **Source:** Hugging Face
- **Format:** CSV
- **Dataset Link:** https://huggingface.co/datasets/attik/Online-Retail-II-UCI/blob/main/online_retail_II.csv

The dataset contains invoice numbers, product details, quantities, prices, invoice dates, customer IDs and countries.

## 3. Objectives
- Understand the dataset structure.
- Handle missing values and duplicates.
- Identify invalid records and outliers.
- Perform exploratory data analysis.
- Discover meaningful insights.
- Create new features.

## 4. Methodology
1. Dataset understanding and inspection.
2. Data cleaning and preprocessing.
3. Missing value and duplicate handling.
4. Outlier detection using the IQR method.
5. Exploratory Data Analysis using visualizations.
6. Feature Engineering and final analysis.

## 5. Key Findings
- The UK has the highest number of transaction records.
- November 2011 recorded the highest monthly sales.
- Popular products and country-wise sales patterns were identified.
- Outliers were found in Quantity and Price.
- Quantity and Price have almost no linear correlation.

## 6. Engineered Features
TotalPrice, Year, Month, Day, DayOfWeek, Hour, TimeOfDay, InvoicePrefix and ProductCodeLength.

## 7. Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 8. Project Files
- `online_retail.ipynb` – Complete code for data cleaning, EDA and feature engineering.
- `README.md` – Project information and execution instructions.

## 9. Instructions to Run
1. Download the dataset from the Hugging Face link above.
2. Place the CSV file in the project folder.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Open Jupyter Notebook.
5. Open `online_retail.ipynb`.
6. Run all cells in sequence.

**Note:** CSV files are not uploaded to GitHub. Download the dataset separately before running the notebook.

## 10. Conclusion
This project uses data cleaning, EDA and feature engineering to identify meaningful insights and understand retail transaction patterns.