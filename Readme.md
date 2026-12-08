# E-Commerce Customer Segmentation Using RFM Analysis and K-Means Clustering

## Project Overview
This project performs end-to-end customer segmentation on an e-commerce transaction dataset (`kz.csv`) using **RFM (Recency, Frequency, Monetary)** analysis combined with **K-Means Clustering**. The goal is to uncover distinct customer purchasing behaviors, evaluate cluster quality quantitatively, and translate segmentation results into actionable business strategies and Business Intelligence (BI) dashboard outputs.

## Project Objectives
- Clean and validate raw e-commerce transaction logs into a reliable customer-level dataset.
- Engineer customer-level **Recency**, **Frequency**, and **Monetary** metrics.
- Address right-skewed distributions using logarithmic transformation (`log1p`) and Z-score standardization.
- Determine the optimal number of clusters ($k$) using the Elbow Method, Silhouette Score, and Davies-Bouldin Index.
- Profile each customer segment and provide targeted business recommendations.
- Export structured segmentation data and interactive visual assets for BI reporting.

## Dataset Description
- **Source File:** `kz.csv` (excluded from repository due to file size; 298.6 MB)
- **Raw Volume:** 2,633,521 transaction item rows across 8 attributes (`event_time`, `order_id`, `product_id`, `category_id`, `category_code`, `brand`, `price`, `user_id`).
- **Cleaned Volume:** 562,149 valid item rows representing **399,728 unique orders** and **233,566 unique customers** (date range: `2020-01-05` to `2020-11-21` UTC, total spend: `117,212,030.82`).

## Tools and Technologies
- **Language:** Python 3
- **Data Manipulation:** `pandas`, `numpy`
- **Machine Learning & Metrics:** `scikit-learn` (`StandardScaler`, `DecisionTreeClassifier`, `train_test_split`, `confusion_matrix`), `scipy` (`cdist`)
- **Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook

## Project Workflow
1. **Data Loading & EDA:** Schema inspection, data dictionary creation, missing value profiling, duplicate detection, and timestamp anomaly checks.
2. **Data Cleaning:** Sequential filtering of missing `user_id`, exact duplicates, non-positive/missing `price`, and pre-2020 Unix Epoch timestamp errors.
3. **Data Preparation:** Aggregation from item-level to order-level (`orders_summary.csv`) and customer-level (`customer_transactions.csv`).
4. **RFM Analysis:** Calculation of Recency (reference date `2020-11-22`), Frequency, and Monetary per customer.
5. **Data Transformation:** `log1p` transformation followed by Z-score standardization (`StandardScaler`).
6. **K-Means Clustering & Evaluation:** K-Means++ initialization for $k=2..9$ (`n_init=10`, `random_state=42`), evaluated via Inertia, Silhouette Score, and Davies-Bouldin Index.
7. **Segmentation & Separability Validation:** Cluster profiling on original RFM values and separability check using a Decision Tree Confusion Matrix.
8. **BI Dashboard Preparation:** Exporting final segmented customer data (`customer_segmentation_dashboard.csv`).

## Data Preprocessing
Sequential cleaning steps reduced 2,633,521 raw rows to 562,149 clean rows:
- Removed rows with missing `user_id` (78.58% of raw logs).
- Removed 675 exact duplicate rows.
- Removed rows with missing or non-positive `price` (`<= 0`).
- Removed 19,631 rows with invalid timestamps prior to `2020-01-01`.

## Exploratory Data Analysis
- **One-time Buyers:** 159,392 customers (68.24%).
- **Repeat Buyers:** 74,174 customers (31.76%).
- **RFM Skewness (Original):** Recency (`0.9158`), Frequency (`16.8648`), Monetary (`14.5317`).

## RFM Analysis
- **Recency:** Mean `92.58` days, Median `83.00` days (Min `1`, Max `322`).
- **Frequency:** Mean `1.71` orders, Median `1.00` order (Max `177`).
- **Monetary:** Mean `501.84`, Median `208.31` (Max `68,035.60`).

## K-Means Clustering
K-Means was executed across $k=2$ to $k=9$ (`n_init=10`, `random_state=42`) on standardized RFM features (`Recency_scaled`, `Frequency_scaled`, `Monetary_scaled`). Based on the Elbow curve, Silhouette Score (sampled at $n=15,000$), and Davies-Bouldin Index, **$k=4$** was selected as the optimal number of clusters.

## Model Evaluation
- **Inertia ($k=4$):** `257,131.60`
- **Silhouette Score ($k=4$, $n=15,000$):** `0.3378`
- **Davies-Bouldin Index ($k=4$):** `0.9468`
- **Confusion Matrix Separability Check:** A `DecisionTreeClassifier(max_depth=5, random_state=42)` trained on an 80:20 stratified split ($n=46,714$ test samples) achieved **97.84% accuracy**, confirming well-separated cluster boundaries.

## Customer Segmentation Results
The 233,566 customers were segmented into 4 distinct clusters:
- **Cluster 0 – Mid-Value Dormant Customers**
- **Cluster 1 – Recent / Active Buyers**
- **Cluster 2 – High-Value Frequent Customers**
- **Cluster 3 – Low-Value Inactive Customers**

*(Detailed cluster metrics are stored in `output/cluster_profiling_raw.csv` and visualized in `output/figures/perbandingan_karakteristik_rfm.png`.)*

## Business Insights and Recommendations
- **Cluster 2 (High-Value Frequent Customers):** Implement VIP loyalty programs, exclusive bundling, and priority support to maximize retention.
- **Cluster 1 (Recent / Active Buyers):** Drive second-purchase conversion through personalized product recommendations and cross-selling campaigns.
- **Cluster 0 (Mid-Value Dormant Customers):** Launch time-limited re-engagement promotions via email or push notifications.
- **Cluster 3 (Low-Value Inactive Customers):** Use low-cost automated reactivation workflows without heavy promotional spend.

## Project Structure
```text
RSI-Project/
├── output/
│   ├── figures/                  # Generated charts (PNG, 200 DPI)
│   ├── cleaning_log.csv          # Step-by-step data cleaning log
│   ├── cluster_profiling_raw.csv # Cluster summary statistics
│   ├── data_dictionary.csv       # Dataset schema documentation
│   ├── davies_bouldin_metrics.csv
│   ├── kmeans_evaluation_metrics.csv
│   ├── kmeans_model_k4.json      # Final K-Means model metadata
│   └── dashboard_segmentasi_bi.html
├── Analisis_Segmentasi_Pelanggan.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run
1. Clone this repository and navigate to the project directory.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Place the raw dataset `kz.csv` in the project root directory.
4. Open and run all cells in `Analisis_Segmentasi_Pelanggan.ipynb`.

## Author
Data Analyst Portfolio Project — E-Commerce Customer Segmentation.
