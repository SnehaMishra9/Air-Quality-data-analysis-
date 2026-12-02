AIR QUALITY ANALYSIS
====================

PROJECT OVERVIEW
----------------
This project explores the relationship between carbon monoxide (CO) levels
and selected environmental variables using Python. The notebook performs
basic data inspection, handles the dataset's -200 missing-value marker,
creates visualisations, calculates correlations, and fits an Ordinary Least
Squares (OLS) regression model.

FILES
-----
- AirQuality.ipynb: Jupyter Notebook containing the analysis.
- AirQualityUCI.xlsx: Excel dataset required by the notebook.
- requirements.txt: Python packages used by the notebook.

TOOLS AND LIBRARIES
-------------------
- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- statsmodels
- openpyxl (Excel file support for pandas)

VARIABLES USED
--------------
- CO(GT): Carbon monoxide ground-truth measurement (dependent variable).
- T: Temperature.
- RH: Relative humidity.
- AH: Absolute humidity.

ANALYSIS INCLUDED
-----------------
1. Load and inspect the Excel dataset.
2. Check the dataset dimensions and missing values.
3. Replace -200 values with missing values (NaN).
4. Select CO(GT), T, RH, and AH for analysis.
5. Generate descriptive statistics.
6. Visualise CO(GT) against temperature and relative humidity.
7. Calculate and display a correlation matrix and heatmap.
8. Fit an OLS regression model using T, RH, and AH to explain CO(GT).
9. Display regression coefficients and p-values, and identify the strongest
   absolute correlation with CO(GT).

HOW TO RUN
----------
1. Install Python and Jupyter Notebook.
2. Keep AirQuality.ipynb and AirQualityUCI.xlsx in the same project folder.
3. Install the required packages by running:

   pip install -r requirements.txt

4. Open Jupyter Notebook from that folder:

   jupyter notebook

5. Open AirQuality.ipynb and run the cells in order.

DATASET PATH NOTE
-----------------
The notebook currently contains a local Windows file path for the Excel
 dataset. Before running it on another computer, change the read_excel path
 to the dataset's location. If both files are in the same folder, use:

   df = pd.read_excel("AirQualityUCI.xlsx")

IMPORTANT NOTE
--------------
The notebook includes an unfinished final code cell. Review or remove that
cell before running the complete notebook from top to bottom. Check all
outputs and model assumptions before drawing conclusions.

This repository is an exploratory analysis project. Results describe
relationships in the selected data and do not, by themselves, establish
causation.
