# Olist E-Commerce: Customer Retention & Delivery Analysis

An end-to-end analysis of **96,211 delivered orders (BRL 15.4M)** from Olist, a Brazilian e-commerce marketplace, using **SQL, Python and machine learning** to explain why customers don't come back and how late deliveries drive bad reviews.

**[View the full notebook on Kaggle](https://www.kaggle.com/code/affankhan66/olist-customer-retention-delivery-analysis)**

![Late deliveries kill customer satisfaction](olist_cover.png)

## Business questions
1. How did sales grow between 2017 and 2018?
2. Do customers come back and buy again?
3. How does delivery performance affect customer satisfaction?
4. Which customers, products and regions drive the most value?
5. Can we predict which orders will receive a bad review, so Olist can act before it happens?

## Key findings
| Question | Answer |
|---|---|
| **Sales growth** | Revenue grew ~9x through 2017, peaked at Black Friday (BRL 1.15M), then plateaued at ~BRL 1.0–1.1M/month in 2018. Growth came from more orders, not bigger baskets. |
| **Retention** | **Only 3% of customers ever return**, and no monthly cohort retains more than 0.7% in any later month. |
| **Delivery & satisfaction** | Late orders average **2.27 stars vs 4.29** on time; **62% get a bad review vs 9%**. Scores fall with every extra day late. Satisfaction barely changes return rates, so delivery protects ratings but does not explain low retention. |
| **What drives value** | São Paulo = 37% of revenue. Rio de Janeiro is the #2 market but 12% of its orders are late. "At-risk" lapsed high-value customers hold **37% of revenue**. |
| **Predicting bad reviews** | A Random Forest (**ROC-AUC 0.75**) catches 50% of bad reviews; flagged orders are **3.3x more likely** to be bad. Delivery features drive ~70% of predictions. |

## Recommendations
1. **Fix Rio de Janeiro logistics first**: the largest revenue at risk from late deliveries.
2. **Deploy the bad-review model**: when a flagged order arrives late, send a proactive apology or voucher before the customer reviews.
3. **Win back "At risk" customers** (23% of customers, 37% of revenue).
4. **Build retention separately from delivery**: post-purchase engagement and repeat-purchase categories.

## Approach
- **Data quality checks (SQL):** real customers vs per-order IDs, order status mix, incomplete months, missing dates, duplicate reviews, untranslated categories.
- **Cleaning & modelling (SQL):** delivered orders, Jan 2017 – Aug 2018; `customer_unique_id` for customers; latest review per order with `ROW_NUMBER()`; revenue = price + freight; built `fact_orders` and `fact_items` tables.
- **Analysis:** monthly trends, year-on-year comparison, cohort retention heatmap, delivery lateness vs reviews, category and state performance, RFM segmentation (`NTILE`).
- **Model:** Logistic Regression and Random Forest with class weighting, evaluated on ROC-AUC, precision and recall, plus feature importance.

## Tools
SQL (SQLite) · Python (pandas, matplotlib, seaborn, scikit-learn) · Kaggle Notebooks

## Data
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): 9 linked tables, ~99K orders, 2016–2018.

## Author
**Affan Ahmad Khan** · MSc Data Analytics (Distinction) · [LinkedIn](https://www.linkedin.com/in/affanahmad66/) · [Kaggle](https://www.kaggle.com/affankhan66) · [Other projects](https://github.com/affanahmad66)
