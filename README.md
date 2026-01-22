# 📘 Experiment 2: Descriptive Statistics & Data Preprocessing  
**Course:** ENCS5141  
**Experiment Title:** Data Exploration, Visualization, and Cleaning  
**Tools Used:** Python, Pandas, Matplotlib, Seaborn, Scikit-learn  

---

## 📌 **Experiment Objectives**  
1. Perform **descriptive statistics** (mean, median, standard deviation).  
2. **Visualize** data distributions and relationships using Matplotlib and Seaborn.  
3. Handle **missing values** using deletion and imputation techniques.  
4. Detect and remove **outliers** using IQR and Z-score methods.  
5. Perform **feature selection** using variance threshold and information gain.  

---

## 📂 **Dataset**  
- File: `ENCS5141_Exp2_DescriptiveStatistics.csv`  
- Contains multiple numerical columns (`col_1`, `col_2`, ..., `col_6`).  

---

## 🧮 **Steps Performed**

### 1. **Load and Inspect Data**
```python
import pandas as pd
df = pd.read_csv('ENCS5141_Exp2_DescriptiveStatistics.csv')
print(df.head())
print(df.info())
```

### 2. **Descriptive Statistics**
- **Mean**: `df.mean()`
- **Median**: `df.median()`
- **Standard Deviation**: `df.std()`
- Example output table provided in the report.

### 3. **Data Visualization**
- **Histogram** with KDE:
  ```python
  sns.histplot(data=df, x='col_1', kde=True)
  ```
- **Boxplot** for outlier detection:
  ```python
  sns.boxplot(data=df, x='col_2')
  ```

### 4. **Missing Value Handling**
- **Deletion**:
  ```python
  df.dropna(inplace=True)
  ```
- **Imputation** (mean):
  ```python
  df['col_1'].fillna(df['col_1'].mean(), inplace=True)
  ```

### 5. **Outlier Removal using IQR**
```python
Q1 = df['col_2'].quantile(0.25)
Q3 = df['col_2'].quantile(0.75)
IQR = Q3 - Q1
lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR
df = df[(df['col_2'] >= lower) & (df['col_2'] <= upper)]
```

### 6. **Feature Selection using Variance Threshold**
```python
from sklearn.feature_selection import VarianceThreshold
selector = VarianceThreshold(threshold=0.01)
df_selected = selector.fit_transform(df)
```

---

## 📈 **Results Summary**
- **Initial Rows**: Not specified, final after cleaning: 4 rows (outlier removal example).
- **Features**: 6 initial, 5 after variance-based feature selection.
- **Missing Values**: Handled successfully via deletion/imputation.
- **Outliers**: Removed using IQR method.

---

## 📌 **Key Functions & Tools Used**

| Function               | Use Case                          | Example                          |
|------------------------|-----------------------------------|----------------------------------|
| `pd.read_csv()`        | Load CSV file                     | `df = pd.read_csv('data.csv')`   |
| `df.mean()` / `df.std()` | Descriptive stats                | `print(df.mean())`               |
| `sns.histplot()`       | Distribution plot                 | `sns.histplot(df, x='col_1')`    |
| `sns.boxplot()`        | Outlier visualization             | `sns.boxplot(df, x='col_2')`     |
| `df.dropna()`          | Remove missing values             | `df.dropna(inplace=True)`        |
| `df.fillna()`          | Fill missing values               | `df.fillna(df.mean())`           |
| `VarianceThreshold()`  | Low-variance feature removal      | `selector.fit_transform(df)`     |
| `SelectKBest()`        | Feature selection by info gain    | `SelectKBest(mutual_info_classif)` |

---

## 💡 **Best Practices Highlighted**
- Always check `df.info()` and `df.isnull().sum()` before processing.
- Use `encoding='utf-8'` if reading errors occur.
- Save cleaned data: `df.to_csv('cleaned_data.csv', index=False)`.
- Verify paths and file integrity before loading.

---

## 📎 **Files Generated**
- `cleaned_data.csv` – Processed dataset after cleaning and feature selection.
- Visualizations: Histograms, boxplots saved as images (optional).

---

## ✅ **Conclusion**
This experiment successfully demonstrated:
- **Data summarization** using descriptive statistics.
- **Visual exploration** of distributions and outliers.
- **Data cleaning** via missing value handling and outlier removal.
- **Dimensionality reduction** using variance-based feature selection.

The cleaned dataset is now ready for further analysis or modeling.

--- 

**Prepared by:** [Layan Buirat]  
**Date:** [2025]  
**Course:** ENCS5141 – Data Analysis & Visualization
