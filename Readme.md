# Superstore Data Analysis & Wrangling

This project focuses on performing Exploratory Data Analysis (EDA) and Data Wrangling on the famous **Superstore Dataset** from Kaggle.

## ✍️ Author
- **Muhammad Abuzar**
- [LinkedIn](www.linkedin.com/in/muhammad-abuzar-dev)

## 📬 Contact
If you have any questions, feel free to reach out:
- **Author:** Muhammad Abuzar
- **Email:** abuzaransri448@gmail.com

## 💡 Project Overview
The goal is to analyze sales data to find patterns in profitability, shipping times, and customer segments.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Tool:** Jupyter Notebook / VS Code

## 🧹 Data Wrangling Steps
In this project, I performed the following cleaning steps:
1.  **Missing Values Check:** Verified the dataset for any null or missing entries. Found that the dataset is clean with 0 missing values.
2.  **Date-Time Conversion:** Converted `Order Date` and `Ship Date` columns from object (string) format to `datetime` objects to enable time-series analysis.
3.  **Data Sorting:** Sorted the entire dataframe chronologically based on the `Order Date` to maintain a proper timeline for sales trends.
4.  **Duplicate Removal:** Identified and removed duplicate records to ensure data integrity and avoid overestimation of sales and profit metrics.
5.  **Outlier Detection & Handling:** Identified 1,167 high-sales transactions but decided to retain them as they represent valid bulk orders. My analysis revealed that extreme values, especially in Technology, often show negative profit due to high discounts (e.g., 50%), providing a critical insight into profit-draining business strategies.

## 🔍 Detailed Data Insights & Analytical Findings

- **The Profitability Threshold (10% Sweet Spot):** Net profit peaks at a **10% discount**. Beyond this, profit drops drastically. Technology remains the most resilient category at this level.

![Effect of Discount on Profit](Graph_images/Effect_of_discount.png)

- **The Discount-Volume Fallacy:** Increasing discounts from 10% to 80% does **not** significantly increase the quantity sold. This proves that deep discounts are unnecessary and harmful.

![Discount vs Profit](Graph_images/discount_vs_average_quantity_and_profit.png)

- **Sub-Category "Profit Eaters" (The Table Paradox):** Tables are the biggest source of loss (-$18,000+). While Chairs are profitable, Tables suffer from high shipping costs and excessive discounting.

![Sub-Category Profit Loss](Graph_images/Sub_category_loss.png)

- **Regional Performance Isolation:** The Furniture loss is almost entirely localized to the **Central Region**. Other regions manage Furniture much more efficiently.

![Regional Profit Analysis](Graph_images/regionl_profit_analysis.png)


- **Segment Responsiveness:** - **Consumers** are most efficient at 10% discount.
  - **Corporate** is currently over-discounted (50%) with no profit gain.
  - **Home Office** shows "empty growth" at 80% discount (high volume, but high loss).

![Segment Analysis](Graph_images/segmentation_impact_of_discount_on_sales.png)

## 🚀 Strategic Business Recommendations

Based on the detailed analysis of Sales, Profit, and Discounts, the following strategic actions are recommended:

- **Universal "Profit-First" Discount Policy:** Standardize a **10% discount cap** for most transactions. The data shows that this level maintains high profitability (especially in Technology) without sacrificing sales volume.

- **Segment-Targeted Pricing:**
  - **Consumer:** Maintain a strict **10% discount** limit as they show peak buying interest at this profitable level.
  - **Corporate:** Transition from high-loss 50% discounts to a **15% discount** strategy to stabilize margins while keeping the segment active.
  - **Home Office:** Eliminate high-discount tiers (80%) and bring them down to a **10% discount** to stop the current "Empty Growth" (high volume, but high loss).

- **Regional & Category Correction (Central Region):**
  - Immediately stop or limit discounts on **Furniture (specifically Tables and Bookcases)** in the **Central Region**.
  - Review shipping and logistics costs for bulky items in the Central area, as these costs are currently exceeding the profit margins.

- **Product Mix Optimization:**
  Prioritize marketing and inventory for high-performing sub-categories like **Copiers, Phones, and Accessories**, while reducing reliance on low-margin **Tables** to ensure overall business health.

## 🚀 How to Run
1. Clone the repo: `git clone https://github.com/yourusername/project-name.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in VS Code or Jupyter.