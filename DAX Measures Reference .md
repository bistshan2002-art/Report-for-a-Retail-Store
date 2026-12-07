# 📐 Key DAX Measures Reference

### 1. Executive KPIs
```dax
Total Revenue = SUM('order_items'[price])

Total Orders = DISTINCTCOUNT('orders'[order_id])

Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)

Total Items Sold = COUNT('order_items'[order_item_id])
```

### 2. Logistics & Review Impact
```dax
Avg Delivery Days = 
AVERAGEX(
    FILTER('orders', NOT(ISBLANK('orders'[order_delivered_customer_date]))),
    DATEDIFF('orders'[order_purchase_timestamp], 'orders'[order_delivered_customer_date], DAY)
)

Late Delivery Rate % = 
VAR LateOrders = 
    CALCULATE(
        [Total Orders],
        'orders'[order_delivered_customer_date] > 'orders'[order_estimated_delivery_date]
    )
RETURN DIVIDE(LateOrders, [Total Orders], 0)

Avg Review Score (On-Time) = 
CALCULATE(
    AVERAGE('reviews'[review_score]),
    'orders'[order_delivered_customer_date] <= 'orders'[order_estimated_delivery_date]
)

Avg Review Score (Late) = 
CALCULATE(
    AVERAGE('reviews'[review_score]),
    'orders'[order_delivered_customer_date] > 'orders'[order_estimated_delivery_date]
)

Review Drop Callout = 
VAR ScoreDrop = [Avg Review Score (On-Time)] - [Avg Review Score (Late)]
RETURN "Late deliveries drop review scores by " & FORMAT(ScoreDrop, "0.00") & " stars"

Avg Freight Cost = DIVIDE(SUM('order_items'[freight_value]), [Total Orders], 0)

Avg Review Score = AVERAGE('reviews'[review_score])
```

### 3. Customer Retention & Geographic Insights
```dax
Unique Customers = DISTINCTCOUNT('customers'[customer_unique_id])

Repeat Customers = 
COUNTROWS(
    FILTER(
        VALUES('customers'[customer_unique_id]),
        CALCULATE([Total Orders]) > 1
    )
)

One-Time Customers = [Unique Customers] - [Repeat Customers]

Repeat Customer Rate % = DIVIDE([Repeat Customers], [Unique Customers], 0)
```

### 4. Operations, Pareto & Commercials
```dax
Category Revenue = SUM('order_items'[price])

Running Total Revenue = 
VAR CurrentCatRev = [Category Revenue]
RETURN
CALCULATE(
    [Category Revenue],
    FILTER(
        ALLSELECTED('products'[product_category_english]),
        [Category Revenue] >= CurrentCatRev
    )
)

Cumulative Revenue % = 
DIVIDE(
    [Running Total Revenue],
    CALCULATE([Category Revenue], ALL('products'[product_category_english])),
    0
)

Payment Type Revenue = SUM('order_payments'[payment_value])

Max Installment Peak = MAX('order_payments'[payment_installments])

Avg Installments = AVERAGE('order_payments'[payment_installments])
```