# Amazon Sales Analysis and Forecasting

A comprehensive, Python-based analysis of Amazon sales data aimed at uncovering business insights and forecasting future trends.

##  Overview

This repository performs a data-driven analysis of Amazon sales transactions, offering insights into:

- Sales trends over time  
- Product and category performance  
- Customer segmentation & behavior  
- Profitability and return patterns  
- Future sales forecasting using Holt-Winters method

All analysis is conducted using Python (Pandas, Matplotlib/Seaborn, statsmodels).

---

##  Contents

| Directory / File                | Description                                      |
|---------------------------------|--------------------------------------------------|
| `data/amazon_sale_report.csv`   | Original raw dataset                            |
| `notebooks/EDA.ipynb`           | Exploratory Data Analysis and visualizations     |
| `notebooks/forecasting.ipynb`   | Sales forecasting using moving average & models  |
| `scripts/`                      | Standalone Python `.py` scripts                  |
| `images/`                       | Generated charts and plots                       |
| `customer_rfm_analysis.csv`     | RFM segmentation results                         |
| `README.md`                     | Project overview and documentation               |

---

##  Analysis Workflow

### 1. Data Cleaning & Preparation
- Dropped duplicates and handled missing values  
- Normalized date formats, created `Year`, `Month`, and `YearMonth` features  
- Estimated profit from the `Amount` field

### 2. Exploratory Data Analysis (EDA)
- Trend analysis (daily, monthly, weekly)  
- Category and product-level performance  
- Customer behavior insights using RFM segmentation  
- Profit and return analysis by category and region

### 3. Forecasting
- Visualized trends with moving averages  
- Applied Holt-Winters smoothing to forecast the next 6 months

---

##  Key Insights

- Certain product categories dominate revenue but may not deliver optimal profit margins  
- Repeat customers contribute a significant share of sales (RFM analysis)  
- Seasonal peaks indicate demand surges (e.g., festival seasons/Q4)  
- Forecasts show continued growth, helping guide inventory and marketing planning  

---

##  How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/ronak171990/amazon-sales-analysis.git
   cd amazon-sales-analysis
