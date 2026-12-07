# 🛒 Olist Brazilian E-Commerce Executive Dashboard (Power BI)

An end-to-end Business Intelligence solution analyzing **99K+ orders** and **$15.84M in revenue** across Brazil. Designed as a 4-page executive report to diagnose revenue drivers, quantify the customer satisfaction cost of delivery delays, evaluate regional concentration, and analyze installment payment behavior.

---

## 📊 Dashboard Preview

### 1. Executive Overview
![Executive Overview](screenshots/01_executive_overview.png)
*Tracks top-level revenue ($15.84M), order volume (99K), Average Order Value ($160.58), monthly revenue trends, top-performing cities, and leading product categories.*

### 2. Logistics & Fulfillment Health
![Logistics & Fulfillment Health](screenshots/02_logistics_fulfillment.png)
*Evaluates delivery speed (12-day average transit), late delivery rates (6.62%), state-by-state freight costs, and the direct impact of delays on customer reviews.*

### 3. Customer & Regional Footprint
![Customer & Regional Footprint](screenshots/03_customer_regional.png)
*Maps geospatial revenue density using deduplicated ZIP-code coordinates alongside customer retention splits (96K unique buyers) and top revenue-generating cities.*

### 4. Operations & Commercials
![Operations & Commercials](screenshots/04_operations_commercials.png)
*Breaks down 104K items sold using a Category Pareto curve, payment method distribution, and category-level installment financing trends.*

---

## 💡 Key Business Insights & Recommendations

1. **The Real Cost of Late Deliveries**
   * **Finding:** While overall late deliveries account for **6.62%** of orders (with a 12-day average transit time), delayed shipments cause average review scores to plummet by **1.94 stars**—dropping from **4.21 ★** (on-time) to **2.27 ★** (late).
   * **Recommendation:** Audit carrier SLAs on high-delay routes and adjust promised delivery windows on long-haul shipments to prevent expectation gaps.

2. **Customer Retention Bottleneck**
   * **Finding:** Out of **96K unique buyers**, **97.09%** made only a single purchase, leaving a **2.91%** repeat customer rate.
   * **Recommendation:** Launch targeted 30-day post-purchase re-engagement campaigns and loyalty vouchers for top-performing categories.

3. **Geographic Revenue Concentration**
   * **Finding:** Sales volume is heavily concentrated in major metropolitan hubs led by **São Paulo, Rio de Janeiro, and Belo Horizonte**.
   * **Recommendation:** Prioritize regional fulfillment centers near São Paulo and Minas Gerais to reduce last-mile freight costs and transit times.

4. **Installment-Driven Purchasing Behavior**
   * **Finding:** Credit cards account for **78.34%** of total payment value (followed by Boleto at **17.32%**), with shoppers utilizing up to **24 monthly installments** on higher-ticket items.
   * **Recommendation:** Feature interest-free installment options prominently on higher-AOV product pages to lift conversion rates.

---

## 🛠️ Data Modeling & Technical Architecture

* **Star Schema Design:** Modeled 8 raw relational tables (`orders`, `order_items`, `order_payments`, `reviews`, `customers`, `products`, `sellers`, and `geolocation`) into a clean star schema with single-direction cross-filtering.
* **Geolocation Deduplication:** Aggregated raw ZIP-code prefixes by averaging latitude and longitude centroids to eliminate many-to-many join duplication on map visuals.
* **Custom DAX Engineering:** Built dynamic measures for review-drop callouts, cumulative Pareto revenue curves, repeat customer isolation, and installment analytics (see [`dax_measures.md`](dax_measures.md)).

---

## 📂 Repository Structure

```text
Olist-Ecommerce-PowerBI-Dashboard/
├── README.md                          # Project documentation & business insights
├── Olist_Executive_Dashboard.pbix     # Complete Power BI report file
├── dax_measures.md                    # Reference of all custom DAX formulas
├── .gitignore                         # Ignores temporary Windows & Power BI files
└── screenshots/                       # High-resolution exports of all 4 pages
    ├── 01_executive_overview.png
    ├── 02_logistics_fulfillment.png
    ├── 03_customer_regional.png
    └── 04_operations_commercials.png
```

---

## 🚀 How to View
1. Download `Olist_Executive_Dashboard.pbix` from this repository.
2. Open it in **Microsoft Power BI Desktop** (free).
3. Use the top slicers (`City`, `Month`, `Order Status`, `Year`) on Page 1 to interactively filter metrics across the report.