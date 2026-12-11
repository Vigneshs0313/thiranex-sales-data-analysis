# 📊 Sales Data Cleaning & Visualization Project

## 📌 Project Overview

This project focuses on cleaning, analyzing, and visualizing sales data using Python. The objective is to explore a retail sales dataset, understand business performance, identify trends, and generate meaningful insights through data analysis and visualization.

The project uses **Python, Pandas, NumPy, Matplotlib, and Seaborn** to perform data inspection, preprocessing, analysis, and visualization.

## 🎯 Objectives

- Inspect and understand the sales dataset.
- Identify missing values and duplicate records.
- Check data types and convert date columns where required.
- Investigate outliers in numerical columns.
- Analyze sales and profit performance.
- Visualize business trends and patterns.
- Generate meaningful business insights.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Development environment |

## 📂 Dataset Information

- **Dataset:** Sample Superstore Sales Dataset
- **Records:** 9,994 rows
- **Columns:** 21
- **Categories:** Furniture, Office Supplies, Technology
- **Regions:** Central, East, South, West

The dataset contains information about orders, customers, products, sales, profits, discounts, and shipping.

## 🔍 Project Workflow

### 1. Data Inspection
- Loaded the CSV dataset using Pandas.
- Examined the first few records.
- Checked dataset dimensions, column names, and data types.
- Generated descriptive statistics.

### 2. Data Cleaning
- Checked for missing values.
- Checked for duplicate records.
- Converted Order Date and Ship Date into datetime format.
- Investigated outliers using the Interquartile Range (IQR) method.
- Created a cleaned dataset for further analysis.

**Data quality results:**
- Missing values found: 0
- Duplicate records found: 0
- Records available after inspection: 9,994

*Note: The original dataset contained no missing values or duplicate rows, so none needed to be removed.*

### 3. Data Analysis
Analyzed:
- Total sales and total profit.
- Category-wise sales and profit.
- Region-wise sales and profit.
- Monthly sales trends.
- Top-performing products.

### 4. Data Visualization

Created five visualizations:

1. Sales by Category
2. Monthly Sales Trend
3. Profit by Region
4. Top 10 Products
5. Sales Distribution

## 📈 Key Business Insights

| Metric | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Overall Profit Margin | 12.47% |
| Total Records | 9,994 |

### Important Findings

- **Technology** generated the highest sales and total profit among the three categories.
- **West Region** recorded the highest sales and profit.
- **Canon imageCLASS 2200 Advanced Copier** was the top product by sales.
- **November 2017** recorded the highest monthly sales.
- Furniture generated considerably less profit than Technology and Office Supplies.

## 📁 Project Structure

```text
Sales-Data-Cleaning-and-Visualization/
│
├── dataset/
│   └── Sample - Superstore.csv
│
├── charts/
│   ├── chart1_sales_by_category.png
│   ├── chart2_monthly_sales_trend.png
│   ├── chart3_profit_by_region.png
│   ├── chart4_top_10_products.png
│   └── chart5_sales_distribution.png
│
├── cleaned_sales_data.csv
├── Sales_Analysis.ipynb
└── README.md
```

<img width="1901" height="897" alt="image" src="https://github.com/user-attachments/assets/a7664f56-0ab3-48ae-ac10-a9d5bdd6bf89" />
<img width="1896" height="897" alt="image" src="https://github.com/user-attachments/assets/f71dde7f-71f7-4afd-9ea6-662e4481151b" />
<img width="1887" height="896" alt="image" src="https://github.com/user-attachments/assets/e650dcbd-d9fc-4c90-b904-c3c2db3da2fd" />


## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open `Sales_Analysis.ipynb` using Google Colab or Jupyter Notebook.
3. Upload the Sample Superstore CSV dataset if it is not already available.
4. Install the required libraries if needed:

```bash
pip install pandas numpy matplotlib seaborn
```

5. Run the notebook cells in order.
6. Explore the data cleaning results, analysis, and visualizations.

## 📚 What I Learned

Through this project, I gained practical experience in:

- Data inspection and preprocessing using Pandas.
- Handling missing values and duplicate records.
- Working with date and numerical data.
- Investigating outliers using the IQR method.
- Performing exploratory data analysis (EDA).
- Creating meaningful visualizations.
- Extracting business insights from real-world-style sales data.

## 👨‍💻 Author

**Vignesh S**

Data Science Intern – Thiranex EduTech LLP

GitHub: [Vigneshs0313](https://github.com/Vigneshs0313)

---

⭐ If you find this project useful, feel free to explore the repository!
