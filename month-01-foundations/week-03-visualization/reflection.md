[← Back to Portfolio README](../../README.md)

### Month 1, Week 3 Reflection:

## [Day 1: Intro to Matplotlib (Line vs Bar Charts)](./01_matplotlib_basics.ipynb)
**Goal:** Learn basic data visualization by creating and customizing line charts and bar charts using Matplotlib.
* **Key Commands:** * `plt.plot()` to look at data points in sequence and evaluate trends over time.
  * `plt.bar()` to compare exact population sizes of independent categorical districts.
  * `plt.xticks(rotation=45)` to rotate labels and prevent overlapping text.
  * `plt.savefig()` with `plt.tight_layout()` to crop whitespace and export production-ready graphics.

## [Day 2: Multi-Scale Population Visualization](./02_district_charts.ipynb)
**Goal:** Create and analyze line and horizontal bar charts from local provincial datasets.
* **Key Commands:**
  * `pd.DataFrame()` to construct clean local testing datasets from scratch.
  * `sort_values(ascending=False)` to rank the top-populated districts efficiently.
  * `plt.barh()` to render horizontal bars for cleaner label presentation on ranking charts.
  * `plt.grid(linestyle='--')` to drop customizable alignment grids into data fields.

## [Day 3: Missing Values & Standardization Audit](./03_data_cleaning_audit.ipynb)
**Goal:** Execute missing value audits, complete numeric imputations using stats, and standadize categorical columns.
* **Key Commands:**
  * `isna().sum()` to calculate absolute counts of missing values across all parameters.
  * `fillna(df["col"].mean())` to plug column data gaps with calculated mathematical baselines.
  * `str.strip().str.lower()` to clean and remove whitespaces and casing errors from text labels.
  * `astype("Int64", errors="ignore")` to force text/decimal columns into unified whole integers.

## [Day 4: Advanced Transformations (map & apply)](./04_titanic_preprocessing.ipynb)
**Goal:** Process missing parameters on complex categorical datasets and engineer derived features using string extraction.
* **Key Commands:**
  * `df["col"].fillna("Unknown")` to acknowledge and handle complex missing text patterns without skewing records.
  * `str.extract(r"...")` to isolate specific regex string structures from messy text features.
  * `map(dict)` to quickly translate raw numeric binary codes into meaningful text labels.
  * `apply(lambda x: ...)` to engineer custom categorical groupings based on conditional age splits.

## [Day 5: Univariate Categorical Plotting](./05_categorical_distribution.ipynb)
**Goal:** Convert categorical distributions into clean visual aggregates using built-in Pandas plot methods.
* **Key Commands:**
  * `value_counts().plot(kind="bar")` to calculate structural counts and display categorical splits.
  * `plot(kind='hist', bins=20)` to calculate frequencies and analyze continuous age variations.
  * `groupby("col")["target"].mean().plot()` to process numeric survival success rates against categorical groups.
  * `plt.close()` to close active plot routines and release memory allocations.

## [Day 6: Mini-Project: Exploratory Data Analysis (EDA)](./06_titanic_eda_report.ipynb)
**Goal:** Complete a full-scale exploratory data analysis mapping univariate distribution patterns and group survival rates.
* **Key Commands:**
  * `df.info()` and `df.describe()` to audit initial dataset metadata structures and variations.
  * `sort_values(ascending=False).plot(kind="bar")` to display custom missing data reports.
  * Double group evaluation (`groupby("Sex")["Survived"].mean()`) to extract clean socio-demographic survival statistics.

---
[← Back to Portfolio README](../../README.md)