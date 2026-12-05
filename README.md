# 🛒 Olist — Order Fulfillment & Customer Experience

> **Tools:** Python (Pandas) · Power BI  
> **Dataset:** Brazilian E-Commerce Public Dataset · ~99K Orders · 2016–2018

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Key Business Questions Explored](#-key-business-questions-explored)
- [Dataset](#-dataset)
- [Tools Used](#️-tools-used)
- [Screenshots](#-screenshots)
- [Key Findings](#-key-findings)
- [Business Recommendations](#-business-recommendations)
- [Project Structure](#-project-structure)
- [How to Run](#️-how-to-run)
- [Connect With Me](#-connect-with-me)

---

## 📌 Project Overview

This project analyzes the Brazilian E-Commerce Public Dataset from **Olist**, a Brazilian online marketplace, covering order activity from 2016 to 2018.

The analysis focuses on understanding marketplace performance, customer purchasing behaviour, order fulfillment efficiency, and seller performance.

Using **Python (Pandas)** for data cleaning and **Power BI** for data modeling and visualization, this project explores customer behaviour, payment preferences, delivery performance, and the relationship between delivery delays and customer satisfaction.

The goal is to identify operational challenges and uncover actionable insights that can help improve the overall customer experience.

---

## 📌 Business Problem

For an e-commerce marketplace, successful order fulfillment involves more than receiving orders. It also depends on efficient seller handovers, timely deliveries, and maintaining customer satisfaction.

However, delays in different stages of the fulfillment process can affect the customer experience and marketplace performance.

This project aims to understand how the marketplace performs across these areas, identify potential fulfillment bottlenecks, and highlight opportunities to improve customer retention and operational efficiency.

---

## ❓ Key Business Questions Explored

1. How has order activity changed over time?
2. Which cities have the highest number of customers and returning customers?
3. How do customers behave in terms of repeat purchases?
4. Which product categories generate the most sales?
5. Which payment methods contribute the most to total payment value?
6. How long does each stage of the order fulfillment process take?
7. How do delivery delays affect customer review scores?
8. Which sellers experience the highest average late handover delays?
9. How do delivery success and cancellation rates change over time?

---

## 📊 Dataset

| Property | Details |
|---|---|
| Source | [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |
| Marketplace | Brazil |
| Period | 2016–2018 |
| Total Orders | 99,441 |
| Order Items | 112,650 |
| Unique Customers | 96,096 |
| Dataset Files | 8 CSV files |

The dataset contains information about orders, customers, products, sellers, payments, reviews, and product category translations.

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Python (Pandas) | Data cleaning, preprocessing, and data preparation |
| Power BI Desktop | Data modeling, DAX calculations, and interactive dashboard development |
| GitHub | Project documentation and version control |

---

## 📁 Project Structure

```text
Olist-Order-Fulfillment-Customer-Experience/
│
├── README.md
│
├── dashboard/
│   └── Olist-Order-Fulfillment-Customer-Experience.pbix
│
├── dataset/
│   ├── olist_customers_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_orders_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   └── product_category_name_translation.csv
│
└── screenshots/
    ├── 01_Executive_Overview.png
    ├── 02_Customers_and_Products.png
    └── 03_Delivery_and_Seller_Performance.png
```

---

## 📸 Screenshots

### 📊 Page 1 — Executive Overview

![Executive Overview](screenshots/01_Executive_Overview.png)

### 👥 Page 2 — Customers & Products

![Customers and Products](screenshots/02_Customers_and_Products.png)

### 📦 Page 3 — Delivery & Seller Performance

![Delivery and Seller Performance](screenshots/03_Delivery_and_Seller_Performance.png)

---

## 🔍 Key Findings

- 📈 **Increasing Order Activity:** Monthly orders from January to August 2018 consistently exceeded the corresponding months in 2017, indicating increased marketplace activity.

- 🚚 **Improved Delivery Performance:** The delivery success rate increased from **96.29% in 2017** to **97.73% in the available 2018 period**.

- 🔄 **Low Repeat Purchase Activity:** Returning customers represent a relatively small share of the customer base. São Paulo has the highest number of returning customers (525), followed by Rio de Janeiro (247).

- 💳 **Credit Cards Dominate Payment Value:** Credit cards account for **73.92%** of total payment value, followed by Boleto at **19.04%**. This preference remained consistent across 2017 and 2018.

- ⭐ **Delivery Delays Affect Customer Satisfaction:** Average review scores decline as delivery delays increase, falling from **4.29** for early deliveries to **1.70** for orders delayed by 8+ days.

- ⚠️ **Seller Handover Delays:** Seller 2233 has the highest average late handover delay at **43 days**, followed by Seller 2036 at **30 days**, highlighting potential seller-side fulfillment bottlenecks.

*Note: The 2018 order activity comparison uses data available through August.*

---

## 💡 Business Recommendations

1. **Improve Customer Retention:** Introduce targeted follow-up offers or incentives to encourage first-time buyers to make repeat purchases.

2. **Monitor Seller Handover Performance:** Investigate sellers with higher late handover delays and identify opportunities to improve their order dispatch processes.

3. **Reduce Delivery Delays:** Focus on the fulfillment stages contributing to longer delivery times, especially for orders that are likely to arrive significantly later than estimated.

4. **Prioritize Customer Experience:** Pay closer attention to delayed orders, as longer delivery delays are associated with substantially lower review scores.

5. **Maintain Payment Convenience:** Continue supporting popular payment options such as credit cards and Boleto while monitoring changes in payment preferences.

6. **Monitor Order Fulfillment Trends:** Track delivery success and cancellation rates regularly to identify operational changes and potential problems.

---

## ▶️ How to Run

1. Clone this repository to your local machine.
2. Install or open **Power BI Desktop**.
3. Navigate to the `dashboard/` folder.
4. Open the `.pbix` file in Power BI Desktop.
5. Explore the three interactive dashboard pages.

The original dataset CSV files are available in the `dataset/` folder for reference.

---

## 📬 Connect With Me

**Rafat Khan**

- 💼 LinkedIn: [linkedin.com/in/rafat-khan-7215953a1](https://www.linkedin.com/in/rafat-khan-7215953a1/)
- 🐙 GitHub: [github.com/Rafat-khan10](https://github.com/Rafat-khan10)
