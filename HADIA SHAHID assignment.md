# Sales Data Exploratory Analysis: Finding Business Insights

## CS3703 – Artificial Intelligence | Assignment 3

**Student Name:** Arooj Fatima  
**University:** Riphah International University, Sahiwal Campus  
**Department:** Computing and Innovation  
**Program:** BS Artificial Intelligence

---

## 1. Introduction

The purpose of this assignment is to perform Exploratory Data Analysis (EDA) on the Sample Superstore dataset.

The analysis focuses on understanding sales, profit, quantity, discounts, product categories, and regional performance.

The main objective is to identify useful business patterns, investigate unexpected results, and provide recommendations that can help the retail company improve its performance.

Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn were used for data analysis and visualization in Google Colab.

## 2. Business Questions

This analysis aims to answer the following questions:

- Which product categories generate the highest sales?
- Which regions generate the most profit?
- How are discounts related to profit?
- How do sales change over time?
- Which products or subcategories generate losses?
- What actions can help improve business profitability?

## 3. Dataset Description

The Sample Superstore dataset contains retail sales records and information about orders, customers, products, regions, sales, discounts, quantities, and profits.

The dataset was loaded into Python using the Pandas library.

**Dataset file:** `Superstore.csv`

Important columns used in the analysis include:

- Order Date
- Region
- Category
- Sub-Category
- Sales
- Quantity
- Discount
- Profit

## 4. Tools and Libraries

The following tools and Python libraries were used:

- Jupyter
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 5. Data Inspection and Preparation

The dataset was inspected to understand its structure and quality.

The following checks were performed:

- Number of rows and columns
- Data types of columns
- Missing values
- Duplicate records
- Date column formats

The date columns were converted to datetime format where required. Missing values and duplicate records were checked before performing the analysis.

## 6. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed using summary statistics, grouping, and visualizations.

The analysis included:

- Sales and profit by product category
- Sales and profit by region
- Monthly sales trends
- Relationship between discount and profit
- Distribution of sales values

The charts and calculations are available in the Jupyter Notebook included in this repository.
### 6.1 Sales by Category

The following chart compares total sales across product categories.

<img width="681" height="450" alt="image" src="https://github.com/user-attachments/assets/edb3c365-0ebb-4f9f-88b5-d71645eb5211" />


**Figure 1:** Total sales by product category. This chart helps compare the sales performance of different categories.

### 6.2 Profit by Region

<img width="688" height="447" alt="image" src="https://github.com/user-attachments/assets/f8c29fe3-8632-4343-bf5b-3c2f6a0e79ff" />


**Figure 2:** Total profit by region. This chart helps identify regional differences in profitability.

### 6.3 Monthly Sales Trend

<img width="911" height="429" alt="image" src="https://github.com/user-attachments/assets/42744458-486a-40ea-858c-27e89d561b4d" />


**Figure 3:** Monthly sales trend. This chart shows how sales change over time.

### 6.4 Discount and Profit Relationship

<img width="751" height="460" alt="image" src="https://github.com/user-attachments/assets/e66aeb42-09e8-4216-b6e8-53de29fc2709" />


**Figure 4:** Relationship between discount and profit. This chart helps investigate whether higher discounts are associated with lower profit.

### 6.5 Sales Distribution

<img width="727" height="446" alt="image" src="https://github.com/user-attachments/assets/aa7e1d92-62d9-47b6-a59b-708a86a47383" />


**Figure 5:** Distribution of sales values. The histogram shows how frequently different sales amounts occur.

## 7. Business Insights

The analysis was used to identify patterns in sales and profitability.

Three evidence-based insights will be presented using the results and visualizations from the dataset.
## 7. Business Insights

### Insight 1: Technology Generates the Highest Sales and Profit

The category-wise analysis showed that Technology generated the highest total sales of **836,154.03** and the highest total profit of **145,454.95** among the three product categories. This indicates that Technology is an important contributor to the company's sales and profitability. The company should continue monitoring this category and identify opportunities to maintain its strong performance.

### Insight 2: The West Region Has the Highest Sales and Profit

The regional analysis showed that the West region generated the highest total sales of **725,457.82** and the highest total profit of **108,418.45**. This suggests that the West region is performing strongly compared with the other regions. The company can study its successful products and sales practices to understand what may be contributing to its performance.

### Insight 3: Many Records Result in Negative Profit

The analysis identified **1,871 records with negative profit**, representing approximately **18.7%** of the 9,994 records in the dataset. These loss-making records had an average discount of approximately **48.1%** and an average profit of **-83.45**. This indicates that a significant number of transactions are unprofitable. The company should investigate these records and review discount levels, product costs, and other expenses to improve profitability.

## 8. Unexpected Result

The analysis identified records with negative profit.

A total of 1,871 records had negative profit. These records had an average discount of approximately 48% and an average loss of 83.45.

This suggests that high discounts may be associated with losses. However, further investigation is required to determine the effect of product costs, shipping expenses, and other factors.

## 9. Recommendations

### Recommendation 1: Review Discount Policy

The company should review its discount policy and avoid excessive discounts on products with low profit margins.

### Recommendation 2: Monitor Loss-Making Products

The company should regularly monitor products that generate losses and review their prices, costs, and shipping expenses.

## 10. Limitations

This analysis is based on the available Sample Superstore dataset. The dataset may not include all factors affecting business performance, such as detailed product costs, marketing expenses, or customer behavior.

The observed relationships do not prove that one factor directly causes another.

## 11. Conclusion

Exploratory Data Analysis helped identify patterns in sales and profit across product categories, regions, and discount levels.

The findings can help the company review its discount strategy and monitor loss-making products. Further analysis using additional business data would help confirm these findings and support better decisions.

## 12. Repository Files

- `Sales_Data_Analysis.ipynb` – Python analysis, calculations, and visualizations
- `Cleaned_Superstore.csv` – Prepared dataset
- `README.md` – Assignment report and summary

## 13. Reflection

One important analysis choice was grouping sales and profit by category and region. This made it easier to compare business performance across different groups instead of looking at individual records.

The analysis also investigated negative-profit records to understand unexpected business results.
