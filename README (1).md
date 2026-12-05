# Exploratory Sales Data Analysis — Superstore Dataset

<p align="center">
  <strong>Turning raw retail data into meaningful business insights</strong><br>
  <em>Python • Pandas • NumPy • Matplotlib • Seaborn • Exploratory Data Analysis</em>
</p>

---

## About the Project

This project performs an end-to-end **Exploratory Data Analysis (EDA)** of the Sample Superstore retail dataset. The goal is to understand how the business performs across regions, product categories, customer segments, discount levels, and time.

Rather than looking at sales alone, the analysis also studies **profitability**. This helps identify strong-performing areas, loss-making product groups, and patterns that deserve further business investigation.

**Main business question:** Where is the company generating sales and profit, and which areas may need attention?

## Project Objectives

- Inspect the dataset's structure, columns, data types, and descriptive statistics.
- Check for missing values and duplicate records.
- Prepare date information for yearly and monthly analysis.
- Explore individual variables and relationships between variables.
- Compare sales and profit across regions, categories, sub-categories, and customer segments.
- Examine how discount levels relate to profit.
- Identify possible outliers using the Interquartile Range (IQR) method and boxplots.
- Save a cleaned dataset and analytical summary files.

## Dataset Overview

The analysis uses the **Sample Superstore** retail dataset. The cleaned CSV included in this repository contains:

| Dataset detail | Result |
|---|---:|
| Records | 9,994 |
| Columns | 23 |
| Order date range | January 3, 2014 – December 30, 2017 |
| Missing values in cleaned file | 0 |
| Duplicate rows in cleaned file | 0 |

The dataset includes order and shipping details, customer segments, geographic information, product categories, sales, quantity, discounts, and profit.

### Main analytical fields

`Order Date`, `Ship Date`, `Region`, `Segment`, `Category`, `Sub-Category`, `Sales`, `Quantity`, `Discount`, `Profit`, `Year`, and `Month`.

## Tools and Technologies

| Tool / Library | How it is used |
|---|---|
| **Python** | Main programming language |
| **Pandas** | Reading CSV data, inspecting data, cleaning, grouping, aggregation, and summaries |
| **NumPy** | Numerical operations and missing-value handling |
| **Matplotlib** | Building charts and visualizing trends |
| **Seaborn** | Statistical plots, distributions, scatterplots, heatmaps, and boxplots |
| **Jupyter Notebook** | Interactive environment for running the analysis and viewing outputs |

## Analysis Workflow

### 1. Data loading and inspection
- Imported the required Python libraries.
- Loaded the Superstore CSV into a Pandas DataFrame.
- Inspected records with `head()`, dataset dimensions with `shape`, column names with `columns`, and data types with `info()`.
- Used `describe()` to review descriptive statistics.

### 2. Data quality checks and preparation
- Checked missing values using `isnull().sum()`.
- Checked duplicate records using `duplicated().sum()`.
- Removed duplicate rows with `drop_duplicates()`.
- Filled missing numerical values with the column median and missing categorical values with the mode when missing values were present.
- Converted `Order Date` to datetime format and extracted `Year` and `Month`.
- Exported the cleaned data to `Superstore_Cleaned.csv`.

The supplied cleaned CSV has **9,994 rows, 23 columns, no missing values, and no duplicate rows**.

### 3. Statistical analysis
Generated descriptive statistics for:
- Sales
- Profit
- Quantity
- Discount

### 4. Univariate analysis
Studied the distribution of individual variables using:
- Sales histogram with a KDE curve
- Profit histogram with a KDE curve
- Quantity count plot

### 5. Bivariate analysis
Explored relationships and comparisons through:
- Total sales by region
- Total profit by product category
- Discount versus profit scatterplot

### 6. Correlation analysis
Created a correlation heatmap for the numerical columns:
`Sales`, `Profit`, `Quantity`, and `Discount`.

### 7. Regional and product analysis
- Aggregated sales and profit by region.
- Compared sales and profit by category and sub-category.
- Visualized sales across product sub-categories.

### 8. Discount analysis
Grouped the data by discount level and calculated:
- Total sales
- Total profit
- Average profit

This helps highlight discount levels associated with positive or negative total profit.

### 9. Time-based analysis
- Extracted year and month from order dates.
- Compared yearly sales.
- Aggregated monthly sales by year and month.
- Visualized monthly sales trends.

### 10. Customer segment analysis
Compared customer segments using total sales, total profit, and total quantity.

### 11. Outlier investigation
Used the **Interquartile Range (IQR)** approach to calculate lower and upper limits and identify possible outliers. Sales and profit boxplots were also created to inspect unusual values.

Outliers and negative-profit transactions are treated as records to investigate, not automatically as errors to delete.

## Key Findings

The following findings are calculated from the included cleaned CSV.

| Area | Finding | Result |
|---|---|---:|
| Regional performance | Highest total sales | West — $725,457.82 |
| Regional performance | Highest total profit | West — $108,418.45 |
| Category performance | Highest total sales | Technology — $836,154.03 |
| Category performance | Highest total profit | Technology — $145,454.95 |
| Customer segment | Highest total sales | Consumer — $1,161,401.35 |
| Sub-category | Lowest total profit | Tables — -$17,725.48 |

### What these findings suggest

- **West** leads the regions in both total sales and total profit in this dataset.
- **Technology** contributes the highest total profit among the three product categories.
- The **Consumer** segment generates the highest sales.
- **Tables** has the lowest total profit among the sub-categories and is a useful area for further investigation.
- The discount summary shows negative total profit at several higher discount levels. This is an association in the observed data; it does not, by itself, prove that discounts caused the losses.

## Business Recommendations

1. **Review discount practices.** Investigate products and discount levels associated with negative profit before changing discount policies.
2. **Investigate loss-making sub-categories.** Review Tables, Bookcases, and Supplies to understand their costs, pricing, discounts, and returns.
3. **Study strong regional performance.** Examine the West region to identify practices that may be useful elsewhere.
4. **Compare profitability, not just revenue.** Use both sales and profit when evaluating products and customer segments.
5. **Gather more business data before making decisions.** Unit costs, shipping costs, returns, marketing expenses, inventory information, and customer lifetime value would support stronger conclusions.

## Repository Contents

```text
.
├── ASSIGNMENT (3)  EXPLORATORY SALES DATA ANALYSIS.ipynb
├── Superstore_Cleaned.csv
└── README.md
```

The notebook also contains code to export analytical summaries when the relevant cells are executed:

- `Region_Summary.csv`
- `Category_Summary.csv`
- `Subcategory_Summary.csv`
- `Discount_Summary.csv`
- `Monthly_Sales_Summary.csv`
- `Segment_Summary.csv`

These summary CSV files are generated outputs; they are not listed as included repository files unless you upload them separately.

## How to Run the Project

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `ASSIGNMENT (3)  EXPLORATORY SALES DATA ANALYSIS.ipynb` and run the cells in order.

**Dataset filename note:** The notebook's initial data-loading cell refers to `Sample - Superstore.csv`. If you are running this repository with only the supplied cleaned file, change that cell to:

```python
df = pd.read_csv("Superstore_Cleaned.csv")
```

The notebook's cleaning/export section can then be run as part of the workflow.

## Limitations

- This is historical, observational retail data; relationships do not establish cause and effect.
- The dataset may not contain every business cost, return, marketing expense, inventory detail, or customer lifetime value.
- Findings depend on the specific Sample Superstore dataset version used.
- Unusual values and negative profits may represent genuine business activity and should be investigated before removal.

## Learning Outcomes

Through this project, I practiced:
- Working with real-world tabular data using Pandas.
- Inspecting and preparing data for analysis.
- Applying descriptive statistics and grouping operations.
- Performing univariate and bivariate EDA.
- Visualizing data with Matplotlib and Seaborn.
- Exploring correlations, trends, and outliers.
- Translating numerical results into evidence-based business observations.

## Author

**Arshia Zafar**  
BS Artificial Intelligence — 3rd Semester  
Riphah International University, Sahiwal Campus

---

<p align="center">
  <em>Exploring data. Discovering patterns. Supporting better decisions.</em>
</p>
