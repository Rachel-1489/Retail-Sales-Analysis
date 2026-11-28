# Retail-Sales-Analysis

An exploratory data analysis (EDA) of a retail transactions dataset, done in Python
as a beginner data science project. The aim is to understand what was sold, to whom,
and when.

## Dataset
- Source: https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset
- Size: 1,000 transactions, 9 columns
- Period: 1 January 2023 to 1 January 2024
- Columns: Transaction ID, Date, Customer ID, Gender, Age, Product Category,
  Quantity, Price per Unit, Total Amount

## Tools
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook (VS Code)

## Project structure
```
retail-sales-analysis/
├── retail_sales_analysis.ipynb   
├── data/retail_sales_dataset.csv
├── images/                       
└── README.md
```

## Methodology
1. Inspection: checked data types, missing values, duplicates and summary statistics.
2. Cleaning and validation: standardised column names, converted dates, trimmed text,
   and confirmed that `Total Amount = Quantity × Price per Unit` for every row.
   The dataset had no missing values or duplicates, so no rows were removed.
3. Feature engineering: created year, month, day-of-week and age-group columns.
4. Analysis and visualisation: summarised sales by category, gender, age and time.

## Key numbers
| Metric | Value |
| Total revenue | 456,000 |
| Average transaction value | 456 |
| Total units sold | 2,514 |
| Average customer age | about 41 (range 18 to 64) |

## Visualizations and findings

### 1. Revenue by product category
![Revenue by category](images/Total Revenue By Category.png)

Electronics (156,905), Clothing (155,580) and Beauty (143,515) earn broadly similar
revenue. Beauty is slightly lower, but it has the highest average transaction value.

### 2. Monthly sales trend
![Monthly trend](images/Monthly Sale Trend.png)

Monthly revenue fluctuates through 2023, with the highest month in May (53,150) and the
lowest in September (23,620). January 2024 contains only one day of data, so its low
value is a partial month and not a real drop.

### 3. Revenue share by gender
![Gender share](images/Gender Distribution.png)

Female customers account for about 51% of revenue and male customers about 49%, so
spending is almost evenly split.

### 4. Revenue by age group
![Revenue by age group](images/Revenue By Age Group.png)

The 46-55 group has the highest total revenue (100,690), but it also has the most
customers. The youngest group (18-25) has the highest *average* spend per transaction
(about 500), while the oldest (56-65) has the lowest (about 412).

### 5. Revenue by category and gender
![Category by gender](images/Revenue by Category and Gender.png)

Women spend more on Beauty and Clothing, while men spend slightly more on Electronics.
The differences are small.

### 6. Revenue by day of week
![Day of week](images/Revenue By Days of the Week.png)

Saturday is the strongest day (78,815) and Thursday the weakest (53,835).

### 7. Correlation heatmap
![Correlation heatmap](images/Correlation Heatmap.png)

Price per unit has a strong positive correlation with total amount (about 0.85), and
quantity has a moderate one (about 0.37). Age has almost no correlation with any
spending measure.

## Limitations
- Small dataset (1,000 rows) covering a single year, so seasonal patterns cannot be
  confirmed.
- The data looks synthetic or simplified (for example, the same price points appear in
  every category), so findings should not be treated as real-world business conclusions.
- This is descriptive analysis only. It shows patterns, not causes.

## Possible next steps
- Customer segmentation (e.g. K-means clustering)
- Sales forecasting
- An interactive dashboard (Plotly or Power BI)

## Author
ZAWEDDE RACHEAL.
zawedderacheal2@gmail.com
