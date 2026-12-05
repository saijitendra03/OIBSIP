# Exploratory Data Analysis on Retail Sales Data

**Oasis Infobyte Internship (OIBSIP) — Data Analytics · Level 1 · Task 1**

## Objective
Explore a retail sales dataset to find sales patterns, customer behaviour and the main drivers of revenue, and turn the findings into business recommendations.

## Dataset
[Retail Sales Dataset](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset) (Kaggle) — 1,000 transactions from 2023 with date, customer gender and age, product category, quantity, unit price and total amount.

## Tools
Python · pandas · NumPy · matplotlib · seaborn · Jupyter Notebook

## What the notebook covers
1. Data loading and inspection (shape, data types, missing values, duplicates)
2. Descriptive statistics (mean, median, mode, standard deviation)
3. Time series analysis — monthly and quarterly revenue
4. Customer demographics — age groups and gender
5. Product analysis — revenue by category and top 10 product lines
6. Correlation heatmap
7. Additional insight — revenue concentration in premium items
8. Conclusions and business recommendations

## Key findings
- **Premium items (price 300–500) are ~40% of transactions but ~88% of revenue.** Price per unit is strongly correlated with total spend (0.85).
- Revenue peaks in **May, October, February and December**; **September** is the weakest month (~38% below the monthly average). Electronics drives most of the peaks.
- Customers are gender-balanced (51% female / 49% male). The **46–55** group is the largest; **18–25** spends the most per transaction.
- The three categories contribute roughly a third of revenue each.

## Recommendations
1. Prioritise and upsell premium products — they generate most of the revenue.
2. Run a targeted promotion in September and plan stock around the peak months.
3. Target Beauty marketing at 18–25 year-olds and Electronics at 46–64 year-olds.
4. Bundle budget items with premium items to raise the average basket value.

## How to run
1. Download `retail_sales_dataset.csv` from the Kaggle link above.
2. Place it in the same folder as `Task1_EDA_Retail_Sales.ipynb`.
3. Open the notebook in Jupyter or Google Colab and run all cells.
