# Students Performance in Exams

This repository contains a compact exploratory analysis of the **Students Performance in Exams** dataset using a single Jupyter notebook and the original CSV data.

## About the Project

The goal of this project is to understand how background factors (such as gender, lunch type, and test preparation) relate to student outcomes across three exam scores:

- Math
- Reading
- Writing

The analysis focuses on:

- Quick exploratory data analysis (EDA)
- Score relationships and correlations
- Group comparisons
- Classical statistical modeling (OLS regression and ANOVA)

## Repository Structure

- `Students Performance in Exams.ipynb` — main notebook that performs the analysis.
- `archive/StudentsPerformance.csv` — the dataset used by the notebook.
- `archive.zip` — a zipped copy of the dataset folder.

## Dataset Overview

The dataset includes **1,000 rows** and **8 columns**:

### Categorical features

- `gender`
- `race/ethnicity`
- `parental level of education`
- `lunch`
- `test preparation course`

### Numeric score columns

- `math score`
- `reading score`
- `writing score`

## Quick Findings (computed directly from the CSV in this repo)

### Average scores and spread

Approximate means:

- `math score`: **66.09**
- `reading score`: **69.17**
- `writing score`: **68.05**

Approximate standard deviations:

- `math score`: **15.16**
- `reading score`: **14.60**
- `writing score`: **15.20**

### Correlations between scores

Pearson correlations show strong relationships:

- `math` vs `reading`: **0.818**
- `math` vs `writing`: **0.803**
- `reading` vs `writing`: **0.955** (strongest)

### Notable group differences

Clear patterns appear when comparing group means:

- **Test preparation course**: students who **completed** preparation score higher across all three subjects.
- **Lunch**: students with **standard** lunch score substantially higher than those with **free/reduced** lunch.
- **Gender**:
  - `male` tends to score higher in math.
  - `female` tends to score higher in reading and writing.

## Notebook Summary

The notebook `Students Performance in Exams.ipynb` includes:

1. Data loading and basic checks
2. Correlation and linearity analysis
3. Visualizations (scatter plots and correlation heatmaps)
4. OLS regression with `statsmodels`
5. ANOVA, including a two-way ANOVA example

> Important note: the current notebook uses a hard-coded Windows path (e.g., `D:\...`). You should update it to a relative path before running in this repository.

## How to Run the Notebook (recommended)

### 1) Install dependencies

```bash
pip install pandas matplotlib seaborn scipy statsmodels jupyter
```

### 2) Use a relative dataset path

Replace the hard-coded path in the notebook with:

```python
import os
import pandas as pd

path = os.path.join("archive", "StudentsPerformance.csv")
df = pd.read_csv(path)
```

### 3) Launch Jupyter

```bash
jupyter notebook
```

Then open `Students Performance in Exams.ipynb`.

## Suggested Next Improvements

If you want to extend this project, good next steps include:

- Refactor the notebook to use relative paths throughout
- Add a small `src/` script version for reproducible runs without Jupyter
- Introduce a simple modeling pipeline (feature encoding + baseline models)
- Add a short report section summarizing conclusions and limitations
