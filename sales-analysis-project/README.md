# Superstore Sales Analysis 📊

## Project Overview

This project performs an exploratory data analysis (EDA) on a retail sales dataset to uncover business insights related to customer behavior, regional performance, and product sales trends.

The goal of this project is to transform raw sales data into actionable insights that can help businesses improve decision-making related to marketing strategy, inventory planning, and customer targeting.

---

## Dataset

The dataset contains **9800 retail sales records** with information about:

* Order details
* Customer information
* Product categories
* Sales revenue
* Shipping details
* Geographic data

Key columns include:

* Order Date
* Ship Date
* Customer Name
* Segment
* Region
* State
* City
* Category
* Sub-Category
* Product Name
* Sales

---

## Tools & Technologies Used

* **Python**
* **Pandas** – data manipulation
* **Matplotlib** – visualization
* **Seaborn** – statistical visualization
* **Jupyter Notebook** – analysis environment

---

## Project Structure

```
superstore-sales-analysis
│
├── data
│   └── superstore_sales.csv
│
├── notebooks
│   └── sales_analysis.ipynb
│
├── visuals
│   ├── monthly_sales_trend.png
│   ├── sales_by_category.png
│   ├── top_cities_sales.png
│   ├── segment_sales.png
│   └── top_subcategories.png
│
├── README.md
└── requirements.txt
```

---

## Key Visual Insights

### Monthly Sales Trend

![Monthly Sales Trend](visuals/monthly_sales_line.png)

### Revenue by Category

![Sales by Category](visuals/revenue_contribution_pie.png)

### Top Cities by Sales

![Top Cities by Sales](visuals/top_cities.png)

### Revenue by Customer Segment

![Sales by Segment](visuals/sales_by_segment_seaborn.png)

### Top Sub-Categories by Sales

![Top Subcategories](visuals/sales_by_subcategory.png)

---

## Key Business Insights

* **November shows the highest sales**, indicating strong seasonal demand during the holiday shopping period.
* **Technology is the top-performing category**, contributing the largest share of revenue.
* **Phones lead all sub-categories**, showing strong demand for communication technology products.
* **New York generates the highest city-level revenue**, making it a critical market for the business.
* **The Consumer segment contributes the majority of total sales**, indicating that individual customers are the primary revenue drivers.

---

## Business Recommendations

* Increase inventory and marketing efforts before **November** to capitalize on seasonal demand.
* Focus promotional campaigns on **technology products**, especially phones and office equipment.
* Strengthen logistics and marketing efforts in **high-performing cities such as New York**.
* Develop loyalty programs targeting the **consumer segment** to increase repeat purchases.

---

## Future Improvements

Possible extensions for this project include:

* Building an **interactive dashboard using Power BI or Tableau**
* Performing **customer segmentation analysis**
* Adding **SQL-based data analysis**
* Implementing **sales forecasting models**

---

## Author

Data Analysis Project built using Python to demonstrate exploratory data analysis, visualization, and business insight generation.

---
