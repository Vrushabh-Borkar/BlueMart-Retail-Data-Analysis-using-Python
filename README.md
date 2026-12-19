# BlueMart Retail Data Analysis using Python

An end-to-end retail analytics project in Python. It turns 640K+ sales transactions from a 50-store retail chain into clear business findings on sales, profit, products, stores, channels and inventory, and presents them in an interactive executive dashboard.

---

## Project Overview

BlueMart is a retail chain with 50 stores across three cities (Dubai, Abu Dhabi and Sharjah), selling 200 products in 7 categories through stores, a website, a mobile app and online marketplaces.

This project cleans and combines four datasets (sales, products, stores and inventory), answers five core business questions, and adds three ad hoc analyses on inventory risk and product profitability. The results are also built into a single-file HTML dashboard for management.

**Reporting period:** January 2021 to October 2025 (2025 is a partial year)

---

## Objectives

- Track how sales change over time.
- Find the categories and products that earn the most sales and profit.
- Compare store and city performance.
- Understand which sales channels bring the most revenue.
- Check inventory for stockout risk and reorder-point breaches.
- Find products that sell well but earn low profit.

---

## Technologies Used

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning, merging and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Charts and visualization |
| Jupyter Notebook | Analysis environment |
| HTML, CSS, JavaScript (Chart.js) | Interactive executive dashboard |

---

## Dataset

| File | Rows | Description |
|---|---|---|
| `bm_sales.csv` | 641,843 | One row per sales transaction: date, store, SKU, customer, quantity, unit price, total value, channel, discount % |
| `bm_skus.csv` | 200 | Product details: SKU name, category, subcategory, unit price, cost price, brand |
| `bm_stores.csv` | 50 | Store details: name, city, store type, opening date |
| `bm_inventory.csv` | 8,735 | Stock snapshot per store and product: stock on hand, reorder point, safety stock, last restock date, snapshot date |

**How the tables connect**

```text
bm_sales ──(sku_id)──▶ bm_skus
bm_sales ──(store_id)─▶ bm_stores
bm_inventory ──(sku_id, store_id)──▶ bm_skus, bm_stores
```

Sales and inventory are kept separate. They are connected only through shared SKU and store IDs, which avoids duplicating values.

---

## Repository Structure

```text
BlueMart-Retail-Data-Analysis-using-Python/
│
├── data/
│   ├── bm_sales.csv
│   ├── bm_skus.csv
│   ├── bm_stores.csv
│   └── bm_inventory.csv
│
├── images/
│   └── dashboard_preview.png
│
├── Retail_Analysis.ipynb 
│
├── retail_dashboard.html
│
├── requirements.txt
│
└── README.md
```

---

## Key Results

| Metric | Value |
|---|---|
| Total sales | 73.21M |
| Total profit | 21.10M |
| Profit margin | 28.8% |
| Transactions | 641,798 |
| Stores | 50 |
| Products (SKUs) | 200 |
| Categories | 7 |
| Cities | 3 |

---

## Step 1: Import Libraries and Load Data

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

sdf  = pd.read_csv('../data/bm_sales.csv')       # sales transactions
pdf  = pd.read_csv('../data/bm_skus.csv')        # products
stdf = pd.read_csv('../data/bm_stores.csv')      # stores
```

Quick look at the data:

```python
sdf.head(7)
sdf.info()
sdf.describe()
pdf.shape      # (200, 7)
stdf.shape     # (50, 5)
```

---

## Step 2: Data Quality Checks

```python
# Missing values
sdf.isnull().sum()
pdf.isnull().sum()
stdf.isnull().sum()

# Duplicate rows
sdf.duplicated().sum()     # 45
pdf.duplicated().sum()     # 0
stdf.duplicated().sum()    # 0
```

**What was found**
- `customer_id` is blank for 159,821 sales rows (transactions without a customer record). These rows are kept because they are still valid sales.
- 45 duplicate sales rows were found.

Check that every store and product in sales exists in the lookup tables:

```python
sdf['store_id'].isin(stdf['store_id']).all()    # True
sdf['sku_id'].isin(pdf['sku_id']).all()         # True
```

---

## Step 3: Data Cleaning

```python
# Convert date columns
sdf['date'] = pd.to_datetime(sdf['date'])
stdf['opening_date'] = pd.to_datetime(stdf['opening_date'])

# Remove duplicates (641,843 rows -> 641,798 rows)
sdf = sdf.drop_duplicates()
sdf.duplicated().sum()     # 0

# Check categories
pdf['category'].unique()
```

---

## Step 4: Join the Tables

```python
# Sales + Products
df = pd.merge(sdf, pdf, on='sku_id', how='left')

# + Stores
df = pd.merge(df, stdf, on='store_id', how='left')

# Profit = sales value - (quantity x cost price)
df['profit'] = df['total_value'] - (df['quantity'] * df['cost_price'])
```

---

## Business Questions and Findings

### 1. How are sales changing over time?

```python
monthly_sales = df.groupby(df['date'].dt.to_period('M'))['total_value'].sum()
monthly_sales.index = monthly_sales.index.astype(str)
monthly_sales
```

```python
plt.figure(figsize=(14, 5))
plt.plot(monthly_sales.index, monthly_sales.values, marker='o', color='blue')
plt.title('Monthly Sales Trend')
plt.xlabel('Months')
plt.ylabel('Total Sales')
plt.xticks(rotation=90)
plt.show()
```
![Monthly Sales Trend](Images/monthly_sales_trend.png)


**Finding**
- Sales are highest in January and February, and drop in September every year.
- The best month was **January 2024 (2.19M)**. The weakest was **September 2023 (about 0.72M)**.

**Business meaning:** Sales follow a regular yearly pattern, so stock and staffing can be planned around it.

---

### 2. Which categories generate the highest sales and profit?

```python
category_perf = (df.groupby('category')
                   .agg(total_sales=('total_value', 'sum'),
                        total_profit=('profit', 'sum'))
                   .sort_values('total_sales', ascending=False))
category_perf
```

```python
x = np.arange(len(category_perf))
width = 0.35

plt.figure(figsize=(12, 5))
plt.bar(x - width/2, category_perf['total_sales'].values, width=width, label='Total Sales', color='blue')
plt.bar(x + width/2, category_perf['total_profit'].values, width=width, label='Total Profit', color='red')
plt.xticks(x, category_perf.index, rotation=90)
plt.xlabel('Category')
plt.ylabel('Amount')
plt.title('Category Wise Sales vs Profit')
plt.legend()
plt.tight_layout()
plt.show()
```
![Category Sales vs Profit](Images/category_sales_vs_profit.png)

**Result**

| Category | Sales | Profit |
|---|---|---|
| Electronics | 40.79M | 11.85M |
| Household | 8.19M | 2.36M |
| Personal Care | 8.18M | 2.12M |
| Grocery | 5.56M | 1.66M |
| Snacks | 4.32M | 1.30M |
| Dairy | 4.24M | 1.24M |
| Beverages | 1.92M | 0.57M |

**Finding:** Electronics brings about **56%** of total sales and profit.

**Business meaning:** One category carries more than half of the business.

---

### 3. Which products are the most profitable?

```python
profitable_prod = (df.groupby('subcategory')
                     .agg(total_sales=('total_value', 'sum'),
                          total_profit=('profit', 'sum'))
                     .sort_values('total_profit', ascending=False))

top10 = profitable_prod.head(10)
top10
```

```python
plt.figure(figsize=(12, 5))
plt.bar(top10.index, top10['total_profit'], label='Total Profit', color='green')
plt.xticks(rotation=90)
plt.xlabel('Products')
plt.ylabel('Total Profit')
plt.title('Top 10 Most Profitable Products')
plt.show()
```
![Channel Wise Sales](Images/channel_sales.png)

**Result (top 4 subcategories)**

| Subcategory | Sales | Profit |
|---|---|---|
| Batteries | 12.53M | 3.96M |
| Cables | 11.49M | 3.39M |
| Chargers | 9.23M | 2.31M |
| Mobile Accessories | 7.54M | 2.18M |

**Finding:** The four most profitable subcategories all belong to Electronics.

**Business meaning:** Electronics accessories are the main profit drivers.

---

### 4. Which stores and cities are performing best?

```python
# Top stores by sales
best_stores = (df.groupby('store_name')['total_value']
                 .sum()
                 .sort_values(ascending=False))
best_stores.head(10)
```

```python
plt.figure(figsize=(14, 5))
plt.bar(best_stores.index, best_stores.values, label='Total Value', color='blue')
plt.xticks(rotation=90)
plt.title('Store Wise Sales Performance')
plt.xlabel('Store Names')
plt.ylabel('Total Sales')
plt.show()
```

```python
# Cities by profit
best_cities = (df.groupby('city')['profit']
                 .sum()
                 .sort_values(ascending=False))
best_cities
```

```python
plt.bar(best_cities.index, best_cities.values, label='profit', color='green')
plt.xlabel('Cities')
plt.ylabel('Total Profit')
plt.title('City Wise Profit Performance')
plt.show()
```
![Store wise Sales Performance](Images/stores_performance.png)

**Result**
- The top 10 stores have very similar sales, from about 1.48M to 1.50M. **Store 41** leads with 1.50M.
- **Dubai** earns the most profit (11.83M, about 56% of the total), followed by Abu Dhabi (5.91M) and Sharjah (3.36M).

**Business meaning:** No single store stands out among the leaders, while Dubai is the main profit source.

---

### 5. Which sales channel contributes the most revenue?

```python
channel_perf = (df.groupby('channel')['total_value']
                  .sum()
                  .sort_values(ascending=False))
channel_perf
```

```python
plt.figure(figsize=(12, 5))
plt.bar(channel_perf.index, channel_perf.values, label='Total Value', color='blue')
plt.title('Channel Wise Sales Performance')
plt.xlabel('Channels')
plt.ylabel('Total Sales')
plt.tight_layout()
plt.show()
```
![Channel Wise Sales](Images/channel_sales.png)

**Result**

| Channel | Sales |
|---|---|
| Store | 30.23M |
| Website | 20.30M |
| MobileApp | 13.10M |
| Amazon.ae | 6.47M |
| Noon | 3.11M |

**Business meaning:** Stores are the largest single channel, but website, app and marketplaces together bring about 59% of sales.

---

## Ad Hoc Analysis

The inventory file is loaded separately and kept apart from the sales table.

```python
idf = pd.read_csv('../data/bm_inventory.csv')
idf.head(12)
idf.info()     # 8,735 rows
```

### 1. Which high-selling products are at risk of stockout?

```python
# Total units sold per product
product_sales = df.groupby('sku_id')['quantity'].sum().reset_index()

# Add inventory for each product
risk_df = product_sales.merge(idf, on='sku_id', how='left')

# High sales + low stock = potential stockout risk
high_sales_low_stock = risk_df[(risk_df['quantity'] > risk_df['quantity'].median()) &
                               (risk_df['stock_on_hand'] < risk_df['quantity'].median())]
high_sales_low_stock
```

**Result:** **4,327** store-product records were flagged.

---

### 2. Which products have fallen below their reorder point?

```python
low_stock = idf[idf['stock_on_hand'] < idf['reorder_point']]
low_stock.count()
```

**Result:** **0** records are below their reorder point in the inventory snapshot.

---

### 3. Which products have high sales but low profit?

```python
products_summ = df.groupby('sku_name').agg(total_sales=('total_value', 'sum'),
                                           total_profit=('profit', 'sum'))

high_sales_low_profit = products_summ.loc[
    (products_summ['total_sales']  > products_summ['total_sales'].median()) &
    (products_summ['total_profit'] < products_summ['total_profit'].median())
]
high_sales_low_profit = high_sales_low_profit.sort_values('total_sales', ascending=False)
high_sales_low_profit
```

```python
x = np.arange(len(high_sales_low_profit))
width = 0.4

plt.figure(figsize=(12, 6))
plt.bar(x - width/2, high_sales_low_profit['total_sales'], width, label='Total Sales', color='blue')
plt.bar(x + width/2, high_sales_low_profit['total_profit'], width, label='Total Profit', color='orange')
plt.xticks(x, high_sales_low_profit.index, rotation=40, ha='right')
plt.xlabel('SKU Name')
plt.ylabel('Value')
plt.title('High Sales, Low Profit Products')
plt.legend()
plt.tight_layout()
plt.show()
```

**Result**

| Product | Sales | Profit |
|---|---|---|
| Household_Paper Products_1028 | 321,556 | 58,348 |
| Personal Care_Soap_1156 | 279,936 | 53,766 |
| Grocery_Rice_1121 | 252,179 | 36,237 |
| Grocery_Pasta_1196 | 240,534 | 56,562 |
| Household_Cleaning Supplies_1179 | 225,473 | 59,049 |
| Grocery_Canned Goods_1029 | 221,386 | 53,296 |
| Dairy_Cream_1015 | 216,990 | 53,024 |
| Grocery_Spices_1128 | 210,567 | 53,687 |

**Finding:** **Grocery_Rice_1121** has the lowest margin of the eight, at about **14%**.

**Business meaning:** These products sell well but add less profit. Pricing or cost may need a review.

---

## Dashboard

An interactive executive dashboard built from these results is in [`dashboard/retail_dashboard.html`](dashboard/retail_dashboard.html).

- KPI cards, executive summary and charts for every finding above.
- Year filter that updates the sales KPIs and monthly trend.
- Hover tooltips and a Reset Filters button.
- Works offline in any browser. Download the file and double-click it.

![Dashboard preview](images/dashboard_preview.png)

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Vrushabh-Borkar/BlueMart-Retail-Data-Analysis-using-Python.git
   cd BlueMart-Retail-Data-Analysis-using-Python
   ```
2. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Start Jupyter and open `notebook/Retail_Analysis.ipynb`:
   ```bash
   jupyter notebook
   ```
4. Run all cells from top to bottom. The notebook reads the data from the `data/` folder using paths like `../data/bm_sales.csv`.

---

## Limitations and Next Steps

- **Stockout check:** the notebook compares one store's stock with total units sold across all stores. A per-store comparison (stock against average monthly sales per store) would give a stricter stockout list.
- **Store view:** the analysis covers the top 10 stores by sales. A full ranking of all 50 stores would add detail.
- **Quantity and customers:** total quantity sold and customer-level analysis (repeat buyers, customer value) are not part of this version.

---

## Skills Demonstrated

- Data cleaning and validation with Pandas
- Merging multiple relational tables
- Business KPI and profit calculation
- Exploratory analysis and visualization with Matplotlib
- Inventory risk analysis
- Dashboard design for executive reporting

---

## Author

**Vrushabh Borkar**
[GitHub](https://github.com/Vrushabh-Borkar)
