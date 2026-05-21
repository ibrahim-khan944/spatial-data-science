
[← Back to Portfolio README](../../README.md)

### Month 1, Week 2 Reflection:

## [Day 1: CSV + DataFrame Basics](./01_csv_intro.ipynb)
**Goal:** Load world cities data and configure display limits.
* **Key Commands:** 
  * `read_csv()` to load data into a DataFrame (`df`).
  * `shape` to check row/column counts.
  * `set_option()` to prevent columns from cutting off.
  * `head()` and `tail()` to inspect the top and bottom rows.

## [Day 2: Filtering + Conditions](./02_filtering.ipynb)
**Goal:** Extract specific rows and columns from the dataset using conditional logic and indexing tools.
* **Key Commands:**
  * `df[filt]` and `df.loc[]` to slice data based on specific criteria.
  * `&` (AND), `|` (OR), and `~` (NOT) to combine multiple conditions.
  * `isin()` to check for matches against a list of options.
  * `str.contains()` to search for specific text patterns within strings.
  * `iloc[]` to look up data by its exact numerical row/column position.
  * `set_index()` to change the row labels from numbers to a specific data column.

## [Day 3: Sorting + value_counts](./03_sorting.ipynb)
**Goal:** Clean population data, isolate above-average cities, aggregate counts by country, and visualize the top 10 results.
* **Key Commands:** 
  * `pd.to_numeric()` with `errors="coerce"` to convert text/corrupted data into clean numbers.
  * `dropna()` to strip away rows missing critical metrics.
  * `median()` to find the exact middle breakpoint of a numeric column.
  * `value_counts()` to count how many times each category appears in the data.
  * `sort_values()` to rank data in ascending or descending order.
  * `reset_index()` to turn index labels back into standard workflow columns.
  * `plt.barh()` to render a clean, horizontal bar chart for categorical ranking.

## [Day 4: Grouping (groupby basics)](./04_groupby.ipynb)
**Goal:** Use group-by operations to break down the global dataset by country, running regional audits and complex multi-feature statistical summaries.
* **Key Commands:** 
  * `groupby()` to slice the dataset into distinct subsets based on a categorical column.
  * `get_group()` to extract all records belonging to a specific group (e.g., "Pakistan").
  * `agg()` to calculate multiple summary statistics simultaneously.

## [Day 5: Data Cleaning (missing values)](./05_cleaning.ipynb)
**Goal:** Run a complete data-quality audit, categorize columns by missingness, remove rows missing core identification fields, fill numeric gaps using robust statistics, and drop duplicate records.
* **Key Commands:** 
  * `isna().sum()` to quantify missing entries per column.
  * `dropna(subset=[...])` to eliminate records missing foundational tracking variables.
  * `fillna()` to plug data gaps with a calculated baseline value.
  * `drop_duplicates()` to detect and eliminate redundant observations.
  * `to_csv(index=False)` to export the verified, production-ready dataset.

## [Day 6: Mini Project: Population Analysis](./06_global_urban_analysis.ipynb)
**Goal:** Execute a multi-scale population analysis comparing global urbanization profiles against sub-national provincial patterns in Pakistan using index mapping and engineered metrics.
* **Key Commands:** 
  * `info()` to audit column data profiles.
  * Sub-filtering (`df[df["country"] =="Pakistan"]`) to isolate local geographical subsets.
  * `idxmax()` to identify the exact index position containing the maximum value.

---
[← Back to Portfolio README](../../README.md)