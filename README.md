# Practical Case 1 — World Happiness Report Analysis

This repository contains a Jupyter Notebook for exploratory data analysis of the **World Happiness Report** datasets for **2015** and **2016**. The main objective is to load, combine, clean, and visualize the data while investigating relationships between indicators such as happiness, health, family, government trust, generosity, freedom, and dystopia residual.

## Main file

- `Caso práctico1 .ipynb`: Jupyter Notebook containing the complete data analysis workflow for the 2015 and 2016 datasets.

## Notebook objective

The notebook performs an exploratory analysis of the **World Happiness Report**, comparing and consolidating information from 2015 and 2016. After merging the datasets, it evaluates column differences, missing values, descriptive statistics, and graphical relationships between relevant variables.

## Libraries used

The notebook uses the following Python libraries:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

## Required data

The notebook expects two CSV files:

- `2015.csv`
- `2016.csv`

In the original notebook, the files are loaded from a local path:

```python
df_2015 = pd.read_csv('/Users/evertonperes/Downloads/2015.csv')
df_2016 = pd.read_csv('/Users/evertonperes/Downloads/2016.csv')
```

To make the notebook more portable, place the CSV files in the same folder as the notebook and change the loading code to:

```python
df_2015 = pd.read_csv('2015.csv')
df_2016 = pd.read_csv('2016.csv')
```

## Analysis workflow

### 1. Library import

The notebook imports libraries for data manipulation, numerical operations, and data visualization.

### 2. Dataset loading

The files `2015.csv` and `2016.csv` are loaded into two separate DataFrames:

- `df_2015`
- `df_2016`

### 3. Dataset shape inspection

The notebook prints the number of rows and columns in each dataset.

### 4. Column comparison

The columns of both datasets are listed and compared to identify structural differences between the 2015 and 2016 files.

### 5. DataFrame concatenation

The two datasets are combined into a single DataFrame called `df_total` using `pd.concat`.

### 6. Missing value analysis

The notebook calculates the number and percentage of missing values per column. The result is organized in a DataFrame named `resumen_nulos`.

### 7. Missing value treatment

The notebook applies specific treatments to some columns:

- `Lower Confidence Interval`: missing values are replaced with a random number between the column's minimum and maximum values.
- `Upper Confidence Interval`: missing values are replaced with a random number between the column's minimum and maximum values.
- `Standard Error`: missing values are replaced with the squared mean of the column.

### 8. Clean DataFrame creation

After treating missing values, the notebook creates a clean DataFrame named `df_clean` by removing rows that still contain missing values.

### 9. Descriptive statistics

The notebook generates a statistical summary with `describe()` for the numerical variables in the cleaned DataFrame.

### 10. Data visualizations

The notebook creates charts to analyze relationships between variables:

- Relationship between `Family` and `Health (Life Expectancy)`.
- Relationship between `Happiness Score` and `Trust (Government Corruption)`.
- Correlation matrix of numerical variables.
- Highest happiness score by country, regardless of year.
- Relationship between `Generosity`, `Happiness Score`, and `Freedom`.
- Distribution of `Dystopia Residual` by region.

## Main analyses

### Relationship between family and health

The notebook creates a scatter plot to evaluate whether countries with higher family support also show higher healthy life expectancy.

### Relationship between happiness and trust in government

The notebook graphically analyzes the relationship between happiness score and trust associated with the perception of government corruption.

### Correlation matrix

The correlation matrix helps identify which numerical variables have stronger associations with each other.

### Maximum happiness score by country

Since the 2015 and 2016 datasets are combined, the same country may appear more than once. For this reason, the notebook groups the data by country and selects the highest value of `Happiness Score`.

### Happiness, generosity, and freedom

The notebook evaluates the relationship between generosity and happiness, using the size of the plotted points to represent the level of freedom.

### Dystopia residual by region

A boxplot shows how the `Dystopia Residual` indicator is distributed across different world regions.

## How to run

1. Install Python 3.
2. Install Jupyter Notebook or JupyterLab.
3. Install the dependencies:

```bash
pip install pandas numpy matplotlib seaborn notebook
```

4. Place the files `2015.csv` and `2016.csv` in the same folder as the notebook.
5. Adjust the CSV file paths if necessary.
6. Run the notebook cell by cell.

## Suggested project structure

```text
.
├── Caso práctico1 .ipynb
├── 2015.csv
├── 2016.csv
└── README.md
```

## Important notes

- The notebook uses absolute local paths to load the CSV files. To share the project with others, relative paths are recommended.
- Some columns exist in only one of the two years, which causes missing values after concatenating the DataFrames.
- The missing value treatment based on random numbers may generate different results on each execution.
- To ensure reproducibility, you can define a random seed with `np.random.seed()` before generating random values.

## Possible improvements

- Create a `Year` column before concatenating the datasets to allow comparisons by year.
- Use relative paths for the CSV files.
- Standardize column names between the datasets.
- Improve missing value treatment using more robust statistical criteria.
- Add textual interpretations after each chart.
- Save generated charts as image files.
- Add a final conclusions section with the main insights obtained from the analysis.

## Conclusion

The notebook presents a basic and effective exploratory data analysis workflow, covering data loading, inspection, missing value treatment, descriptive statistics, and visualizations. It is suitable for practicing data manipulation with Pandas and data visualization with Seaborn and Matplotlib using the World Happiness Report data.
