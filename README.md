# Machine Learning Lab Notebooks

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)

Google Colab notebooks from my **Machine Learning / AIML** coursework at **Symbiosis Institute of Technology (SIT) Nagpur**, B.Tech Computer Science and Engineering (batch 2024). The repo covers the lab practicals (NumPy, Pandas, EDA, preprocessing, regression), statistics and hypothesis testing, K-Means clustering, and Python and visualisation practice.

**Author:** Arya Khandekar

---

## Contents

- [Repository structure](#repository-structure)
- [1. Lab practicals](#1-lab-practicals)
- [2. Statistics and ML](#2-statistics-and-ml)
- [3. Python and visualisation practice](#3-python-and-visualisation-practice)
- [Topics covered](#topics-covered)
- [Tech stack](#tech-stack)
- [Datasets](#datasets)
- [How to run](#how-to-run)
- [Notes](#notes)
- [Author](#author)

---

## Repository structure

```
ml-lab-notebooks/
├── 01_Lab_Practicals/
│   ├── Practical_01_NumPy.ipynb
│   ├── Practical_02a_Pandas_Reading_Data.ipynb
│   ├── Practical_02b_Pandas_Data_Analysis.ipynb
│   ├── Practical_02c_Pandas_Sorting_and_Modifying.ipynb
│   ├── Practical_03a_EDA_Univariate_Multivariate.ipynb
│   ├── Practical_03b_EDA_Short_Version.ipynb
│   ├── Practical_04_Data_Preprocessing.ipynb
│   ├── Practical_05_Logistic_Regression.ipynb
│   ├── Practical_06_Linear_Regression.ipynb
│   ├── Practical_List.ipynb
│   ├── Student_Dataset_Excel_Import.ipynb
│   └── Seaborn_Histogram_Practice.ipynb
│
├── 02_Statistics_and_ML/
│   ├── Hypothesis_Testing.ipynb
│   ├── KMeans_Elbow_Method_and_Clustering.ipynb
│   ├── KMeans_Clustering_Silhouette.ipynb
│   ├── ML_Theory_Superstore_Dataset.ipynb
│   └── AIML_Theory_Sem3_EDA_and_Imputation.ipynb
│
├── 03_Python_and_Visualisation_Practice/
│   ├── Python_Variables_and_Types.ipynb
│   ├── Python_Literals_and_Type_Conversion.ipynb
│   ├── Python_String_Methods.ipynb
│   ├── Matplotlib_Line_Plot.ipynb
│   ├── Matplotlib_Bar_Chart.ipynb
│   └── Multi_Agent_LLM_Research_Pipeline.ipynb
│
└── README.md
```

---

## 1. Lab practicals

| Practical | Notebook | Aim and contents |
|---|---|---|
| **1** | `Practical_01_NumPy` | Study and implement **NumPy**: version check, lists to arrays, 1-D and 2-D indexing, slicing, `dtype`, data types, `shape`, `ndim`, array attributes and operations |
| **2a** | `Practical_02a_Pandas_Reading_Data` | **Pandas**: loading data from CSV (`pokemon_data.csv`) and Excel into DataFrames |
| **2b** | `Practical_02b_Pandas_Data_Analysis` | **Pandas** with Google Drive: data size, column data types, null values, duplicates and correlation (`train.csv`) |
| **2c** | `Practical_02c_Pandas_Sorting_and_Modifying` | **Pandas**: sorting, describing and making changes to data |
| **3a** | `Practical_03a_EDA_Univariate_Multivariate` | **Exploratory Data Analysis**: (a) univariate and (b) bivariate/multivariate analysis with Seaborn on `titanic`, `tips` and `iris` (catplot, countplot, displot, kdeplot, boxplot, boxenplot, barplot, scatterplot, pairplot, heatmap) |
| **3b** | `Practical_03b_EDA_Short_Version` | Shorter version of Practical 3 |
| **4** | `Practical_04_Data_Preprocessing` | **Data preprocessing**: mean, median and mode imputation, `fillna`, de-duplication with `drop_duplicates`, outlier detection and removal (boxplot and **Z-score**), using `flowers.csv` and scikit-learn's diabetes dataset |
| **5** | `Practical_05_Logistic_Regression` | **Logistic regression** classification on `Social_Network_Ads.csv` with `train_test_split` and feature scaling |
| **6** | `Practical_06_Linear_Regression` | **Linear regression**: years of experience vs salary with `LinearRegression`, plus plot |

Supporting notebooks:

| Notebook | Contents |
|---|---|
| `Practical_List` | List of the practical aims for the course |
| `Student_Dataset_Excel_Import` | Create a student dataset in Excel, import it, and display its properties with `head`, `shape` and related calls |
| `Seaborn_Histogram_Practice` | Seaborn histogram with KDE on a generated age column |

---

## 2. Statistics and ML

| Notebook | Contents |
|---|---|
| `Hypothesis_Testing` | Independent-samples **t-test** (new vs old teaching method), **z-test** (control vs treated packet weights) and **chi-square** test of independence |
| `KMeans_Elbow_Method_and_Clustering` | **K-Means** on `make_blobs` (300 samples, 4 centres): elbow method using WCSS for k = 1 to 10, then clustering with `k-means++` |
| `KMeans_Clustering_Silhouette` | **K-Means** with cluster and centroid scatter plot and model evaluation using the **silhouette score** |
| `ML_Theory_Superstore_Dataset` | Loads and explores the *Sample - Superstore* dataset |
| `AIML_Theory_Sem3_EDA_and_Imputation` | AIML theory work: Titanic and Superstore datasets, missing-value checks, mean and median imputation, distribution plots (normal / bell curve) |

---

## 3. Python and visualisation practice

| Notebook | Contents |
|---|---|
| `Python_Variables_and_Types` | Variable declaration, `type()`, `id()`, string case methods |
| `Python_Literals_and_Type_Conversion` | Numeric, complex, string and boolean literals; type conversion; binary, octal and hex |
| `Python_String_Methods` | String method practice (`upper`, `isalpha`, `isnumeric`, `isdecimal`); contains some unfinished lines |
| `Matplotlib_Line_Plot` | Line plot of daily sales |
| `Matplotlib_Bar_Chart` | Bar graph of sugar vs blood values |
| `Multi_Agent_LLM_Research_Pipeline` | Multi-agent LLM pipeline with `Planner`, `SearchAgent` (Tavily), `FundamentalsAnalyst`, `Writer` and a `MultiAgentOrchestrator`, using OpenAI `gpt-4o`. API keys are read from environment variables |

---

## Topics covered

- **Data handling:** NumPy arrays, Pandas DataFrames, CSV and Excel import, Google Drive mounting
- **EDA:** univariate, bivariate and multivariate analysis
- **Preprocessing:** missing values and imputation, duplicates, outliers (boxplot, Z-score), scaling
- **Supervised learning:** linear regression, logistic regression
- **Unsupervised learning:** K-Means, elbow method, silhouette score
- **Statistics:** t-test, z-test, chi-square test
- **Visualisation:** Matplotlib and Seaborn

---

## Tech stack

- **Environment:** Python 3, Google Colab, Jupyter
- **Data and maths:** NumPy, Pandas, SciPy, statsmodels
- **Visualisation:** Matplotlib, Seaborn
- **Machine learning:** scikit-learn (`LinearRegression`, `LogisticRegression`, `KMeans`, preprocessing, metrics)
- **LLM tooling (one practice notebook):** `openai`, `tavily-python`

---

## Datasets

Datasets are not included in this repository.

| Data | Used in |
|---|---|
| `pokemon_data.csv` | Practical 2a, 2c |
| `train.csv` | Practical 2b |
| `flowers.csv` | Practical 4 |
| `Social_Network_Ads.csv` | Practical 5 |
| `Sample - Superstore.xls` | ML Theory, AIML Theory |
| `Book1excel.xlsx`, `Untitled spreadsheet.xlsx` | Excel import tasks |
| `titanic`, `tips`, `iris` | Seaborn built-in datasets (EDA) |
| diabetes, `make_blobs` | scikit-learn built-in (Practical 4, K-Means) |

---

## How to run

1. Open a notebook in [Google Colab](https://colab.research.google.com) (**File → Upload notebook**, or open it from GitHub).
2. For notebooks that use `files.upload()`, upload the dataset named in the notebook when prompted.
3. For notebooks that use `drive.mount`, place the data in the Drive folder used in the path (for example `My Drive/ML LAB/`).
4. For `Multi_Agent_LLM_Research_Pipeline`, set `OPENAI_API_KEY` and `TAVILY_API_KEY` as environment variables first.

Local setup (optional):

```bash
pip install numpy pandas scipy statsmodels matplotlib seaborn scikit-learn openpyxl xlrd
```

---

## Notes

- Some practicals exist in more than one version (Practicals 2 and 3, K-Means), kept as separate notebooks.
- Notebook outputs are saved in the files, so they preview directly on GitHub.

---

## Author

**Arya Khandekar**, B.Tech CSE, Symbiosis Institute of Technology, Nagpur (batch 2024)
Contact: aryakhandekar09@gmail.com
