# Olist E-Commerce: Customer Retention & Delivery Analysis

An end-to-end analysis of 96,211 delivered orders (BRL 15.4M) from Olist, a Brazilian e-commerce marketplace. I used SQL, Python, machine learning and Tableau to find out why customers don't come back and how late deliveries affect reviews.

**[View the full notebook on Kaggle](https://www.kaggle.com/code/affankhan66/olist-customer-retention-delivery-analysis)**

![Olist Tableau dashboard](Dashboard.png)

## Business questions
1. How did sales grow between 2017 and 2018?
2. Do customers come back and buy again?
3. How does delivery performance affect customer satisfaction?
4. Which customers, products and regions bring in the most value?
5. Can we predict which orders will get a bad review, so Olist can step in first?

## Key findings
| Question | Answer |
|---|---|
| Sales growth | Revenue grew ~9x through 2017, peaked on Black Friday (BRL 1.15M), then levelled off at ~BRL 1.0–1.1M a month in 2018. Growth came from more orders, not bigger baskets. |
| Retention | Only 3% of customers ever return, and no monthly cohort keeps more than 0.7% in any later month. |
| Delivery & satisfaction | Late orders average 2.27 stars vs 4.29 on time, and 62% get a bad review vs 9%. Scores fall with every extra day late. But satisfaction barely changes return rates, so delivery protects ratings without explaining low retention. |
| What drives value | São Paulo brings in 37% of revenue. Rio de Janeiro is the #2 market, but 12% of its orders are late. "At risk" customers (high spenders who haven't returned) hold 37% of revenue. |
| Predicting bad reviews | A Random Forest (ROC-AUC 0.75) catches 50% of bad reviews; flagged orders are 3.3x more likely to be bad. Delivery features drive ~70% of predictions. |

## Recommendations
1. Fix Rio de Janeiro logistics first, since it has the most revenue at risk from late deliveries.
2. Use the bad-review model: when a flagged order arrives late, send an apology or voucher before the customer reviews.
3. Run a win-back campaign for "At risk" customers (23% of customers, 37% of revenue).
4. Treat retention separately from delivery: post-purchase engagement and repeat-purchase categories.

## Tableau dashboard
I exported the cleaned SQL tables from the notebook into one order-level file (Section 9 of the notebook) and built the dashboard in Tableau. It shows the four main findings on one page: late vs on-time bad review rates, revenue by state, customer segments and monthly revenue.

Download the workbook: [Olist_Dashboard.twbx](Olist_Dashboard.twbx) (opens in the free Tableau Desktop Public Edition)

## Approach
- **Data quality checks (SQL):** real customers vs per-order IDs, order status mix, incomplete months, missing dates, duplicate reviews, untranslated categories.
- **Cleaning & modelling (SQL):** delivered orders, Jan 2017 – Aug 2018; `customer_unique_id` for customers; latest review per order with `ROW_NUMBER()`; revenue = price + freight; built `fact_orders` and `fact_items` tables.
- **Analysis:** monthly trends, year-on-year comparison, cohort retention heatmap, delivery lateness vs reviews, category and state performance, RFM segmentation (`NTILE`).
- **Model:** Logistic Regression and Random Forest with class weighting, evaluated on ROC-AUC, precision and recall, plus feature importance.
- **Dashboard (Tableau):** KPI strip, calculated fields for late and bad-review rates, highlight colours to guide the eye to the key finding in each chart.

## Limitations
- There's no data on marketing, pricing or competitors, so the reasons for low retention are inferred, not proven.
- RFM groups are based on quartiles, so they describe customers relative to each other, not against fixed targets.
- The model uses delivery data that only exists once an order arrives; predicting earlier would need seller-level history.

## Files
| File | What it is |
|---|---|
| `Dashboard.png` | Image of the Tableau dashboard |
| `Olist_Dashboard.twbx` | Tableau workbook (includes the data) |
| `olist_cover.png` | Headline chart: review score by days late |
| `Olist Customer Retention Delivery Analysis.ipynb` | Full notebook: SQL cleaning, analysis, model and Tableau export |

## Tools
SQL (SQLite) · Python (pandas, matplotlib, seaborn, scikit-learn) · Tableau · Kaggle Notebooks

## Data
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): 9 linked tables, ~99K orders, 2016–2018.

## Author
**Affan Ahmad Khan** · MSc Data Analytics (Distinction) · [LinkedIn](https://www.linkedin.com/in/affanahmad66/) · [Kaggle](https://www.kaggle.com/affankhan66) · [Other projects](https://github.com/affanahmad66)
