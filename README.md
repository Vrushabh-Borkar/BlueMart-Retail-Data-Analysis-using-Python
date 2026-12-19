# BlueMart Retail Data Analysis (Python)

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

```
bm_sales ──(sku_id)──▶ bm_skus
bm_sales ──(store_id)─▶ bm_stores
bm_inventory ──(sku_id, store_id)──▶ bm_skus, bm_stores
```

Sales and inventory are kept separate. They are connected only through shared SKU and store IDs, which avoids duplicating values.

---

## Data Cleaning and Preparation

- Checked all four tables for missing values and duplicates.
- Removed **45 duplicate sales rows**, leaving **641,798 transactions**.
- `customer_id` is blank for 159,821 rows (transactions without a customer record). These rows were kept because they are still valid sales.
- Confirmed that every `store_id` and `sku_id` in sales exists in the stores and products tables.
- Converted `date` and `opening_date` to datetime format.
- Merged sales with products and stores to build the analysis table.
- Calculated profit as: `profit = total_value − (quantity × cost_price)`

---

## Repository Structure

```
Bluemart-Retail-Data-Analysis/
│
├── data/
│   ├── bm_sales.csv
│   ├── bm_skus.csv
│   ├── bm_stores.csv
│   └── bm_inventory.csv
│
├── notebook/
│   └── Retail_Analysis.ipynb
│
├── dashboard/
│   └── retail_dashboard.html
│
├── images/
│   └── dashboard_preview.png
│
├── requirements.txt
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

## Business Questions and Findings

### 1. How are sales changing over time?
Monthly sales were grouped and plotted as a trend line.

- Sales are highest in January and February, and drop in September every year.
- The best month was **January 2024 (2.19M)**.
- The weakest month in the period was **September 2023 (about 0.72M)**.

**Business meaning:** Sales follow a regular yearly pattern, so stock and staffing can be planned around it.

### 2. Which categories generate the highest sales and profit?

| Category | Sales | Profit |
|---|---|---|
| Electronics | 40.79M | 11.85M |
| Household | 8.19M | 2.36M |
| Personal Care | 8.18M | 2.12M |
| Grocery | 5.56M | 1.66M |
| Snacks | 4.32M | 1.30M |
| Dairy | 4.24M | 1.24M |
| Beverages | 1.92M | 0.57M |

- Electronics brings about **56%** of total sales and profit.

**Business meaning:** One category carries more than half of the business.

### 3. Which products are the most profitable?
The top four subcategories by profit are all in Electronics:

| Subcategory | Sales | Profit |
|---|---|---|
| Batteries | 12.53M | 3.96M |
| Cables | 11.49M | 3.39M |
| Chargers | 9.23M | 2.31M |
| Mobile Accessories | 7.54M | 2.18M |

**Business meaning:** Electronics accessories are the main profit drivers.

### 4. Which stores and cities are performing best?

- The top 10 stores have very similar sales, from about 1.48M to 1.50M. **Store 41** leads with 1.50M.
- **Dubai** earns the most profit (11.83M, about 56% of the total), followed by Abu Dhabi (5.91M) and Sharjah (3.36M).

**Business meaning:** No single store stands out among the leaders, while Dubai is the main profit source.

### 5. Which sales channel contributes the most revenue?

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

### 1. Which high-selling products are at risk of stockout?
Total units sold per SKU were merged with inventory. Records for above-median sellers with stock below the median units sold were flagged.

- **4,327** store–product records were flagged.

### 2. Which products have fallen below their reorder point?
- **0** records are below their reorder point in the inventory snapshot.

### 3. Which products have high sales but low profit?
Eight products have above-median sales but below-median profit:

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

- **Grocery_Rice_1121** has the lowest margin of the eight, at about **14%**.

**Business meaning:** These products sell well but add less profit. Pricing or cost may need a review.

---

## Dashboard

An interactive executive dashboard built from these results is in [`dashboard/retail_dashboard.html`](dashboard/retail_dashboard.html).

- KPI cards, executive summary and charts for every finding above.
- Year filter that updates the sales KPIs and monthly trend.
- Hover tooltips and a Reset Filters button.
- Works offline in any browser. Just download and double-click the file.

![Dashboard preview](images/dashboard_preview.png)

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Bluemart-Retail-Data-Analysis.git
   cd Bluemart-Retail-Data-Analysis
   ```
2. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Start Jupyter and open `notebook/Retail_Analysis.ipynb`:
   ```bash
   jupyter notebook
   ```
4. Make sure the file paths in the notebook point to the `data/` folder, for example `pd.read_csv('../data/bm_sales.csv')`.
5. Run all cells from top to bottom.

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
- Exploratory analysis and visualization
- Inventory risk analysis
- Dashboard design for executive reporting

---

## Author

**Vrushabh Borkar**
[GitHub](https://github.com/Vrushabh-Borkar)
