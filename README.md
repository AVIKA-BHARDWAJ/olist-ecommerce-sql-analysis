# Olist E-Commerce SQL Analysis

SQL analysis of 100,000+ real Brazilian e-commerce orders across 7 
relational tables using MySQL — covering revenue, delivery performance, 
customer satisfaction, and payment behaviour.

**Dataset:** Olist Brazilian E-Commerce Public Dataset (Kaggle)  
**Tools:** MySQL, MySQL Workbench  
**Tables Used:** orders, customers, order_items, products, sellers, 
payments, reviews, category_translation

---

## Database Schema

7 tables connected via foreign keys:
- `orders` → central table (links to customers, items, reviews, payments)
- `customers` → 99,441 unique customers
- `order_items` → product-level detail per order
- `products` + `category_translation` → product info in English
- `sellers` → seller location data
- `payments` → payment method and value
- `reviews` → customer satisfaction scores

---

## Key Findings

**Q1 — Top Revenue Categories**
- Health & Beauty = #1 (R$1.25M, 8,836 orders)
- Watches & Gifts = #2 (R$1.2M, but only 5,624 orders — higher avg order value)
- Bed, Bath & Table = #3 (R$1.03M, 9,417 orders)

**Q2 — Delivery Time vs Review Score by State**
- SP (São Paulo) = fastest delivery at 8.2 days, avg review 4.34
- Longer delivery states tend to have lower review scores
- CE had only 14.5 day delivery but lowest review score (3.00) — anomaly worth investigating

**Q3 — Payment Methods**
- Credit card dominates: 76,505 orders (avg R$163 per order)
- Boleto: 19,784 orders (avg R$145)
- Voucher users spend least (avg R$65.70)
- 3 orders with "not_defined" payment type and R$0 value — data quality flag

**Q4 — Top Sellers**
- Top 10 sellers by revenue identified with city and state breakdown

**Q5 — Order Status**
- 99.99% of orders delivered (96,455 out of 96,461)
- Only 6 cancellations (0.01%) — likely dataset is pre-filtered for completed orders

**Q6 — Review Score by Category**
- Garden Tools = highest rated (4.47/5, 11 reviews)
- Computers & Accessories = 4.43/5
- Housewares = lowest rated (3.55/5)
- Note: initial query returned misleading 5.0 scores from single-review 
  categories — added HAVING filter for statistical reliability

**Q7 — Monthly Order Trends**
- Business grew from 1 order (Sep 2016) to 7,288 orders (Nov 2017)
- Peak month: November 2017 — 7,288 orders, R$987,648 revenue 
  (likely Black Friday effect)
- Consistent growth trajectory throughout 2017–2018

---

## SQL Techniques Used

- INNER JOINs across up to 4 tables simultaneously
- GROUP BY with aggregate functions (COUNT, SUM, AVG, ROUND)
- HAVING clause for post-aggregation filtering
- Subquery for percentage calculation (Query 5)
- DATE_FORMAT for time-series grouping (Query 7)
- IS NOT NULL filtering for data quality
- Table aliasing throughout for readability

---

## What I Learned

- Ambiguous column names across joined tables cause errors — 
  always prefix with table alias (e.g. `o.order_id` not just `order_id`)
- Aggregating without a minimum count threshold produces misleading 
  results — a category with 1 five-star review looks better than one 
  with 1,000 reviews averaging 4.5. Added HAVING filter to fix this.
- Real datasets have data quality issues — 3 orders with undefined 
  payment type, near-zero cancellation rate suggesting pre-filtering. 
  Always question results that look too clean.


  <img width="1280" height="728" alt="image" src="https://github.com/user-attachments/assets/9240476e-9ee4-4723-b561-12a3cac1e2cc" />

<img width="1280" height="736" alt="image" src="https://github.com/user-attachments/assets/290d28c2-e99b-47cc-8a2f-1e0446a859d4" />

Dataset link - https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
