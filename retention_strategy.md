# Retention Strategy
## D2C Customer Churn Intelligence & Retention API — Part 2

## 1. Objective

The objective of this part is to create customer segments using RFM analysis and additional behavioral/support signals. The segmentation helps the business prioritize retention actions without blindly giving discounts to every customer.

The segmentation uses:

- Recency: days since last order
- Frequency: number of orders
- Monetary value: total customer spend
- Support-ticket count
- Return rate
- Average discount usage
- Average delivery days
- Average rating
- Category diversity

---

## 2. Segment Summary

| segment_name                 |   customer_count |   avg_recency |   avg_frequency |   avg_monetary |   avg_support_tickets |   avg_return_rate |   avg_discount_pct |   avg_rating |   avg_category_diversity |   churn_rate |
|:-----------------------------|-----------------:|--------------:|----------------:|---------------:|----------------------:|------------------:|-------------------:|-------------:|-------------------------:|-------------:|
| At-Risk High Value           |              127 |        252.8  |            4.43 |        3316.71 |                  1    |              5.38 |               0.27 |         3.86 |                     2.98 |       100    |
| Dormant Customers            |              372 |        259.75 |            1.85 |        1226.04 |                  0.4  |              4.86 |               0.28 |         3.85 |                     1.63 |       100    |
| New Customers                |              180 |        121.03 |            1    |         668.9  |                  0.37 |             17.22 |               0.29 |         3.98 |                     1    |       100    |
| Discount-Sensitive Customers |               87 |         81.72 |            4.31 |        2535.87 |                  0.74 |              6.9  |               0.37 |         3.91 |                     3.18 |        32.18 |
| Needs Nurture                |              901 |         56.92 |            3.15 |        2217.94 |                  0.52 |              7.09 |               0.26 |         3.88 |                     2.5  |        27.97 |
| High-Value But Unhappy       |              600 |         67.93 |            7.53 |        6254.62 |                  1.49 |              6.6  |               0.26 |         3.88 |                     4.09 |        24    |
| Loyal Customers              |              133 |         45.53 |            6.37 |        3580.52 |                  1.11 |              7.12 |               0.31 |         3.93 |                     3.74 |        18.05 |

---

## 3. Segment Definitions and Recommended Retention Actions

### Champions

**Behavior:**  
Champions are recent, frequent, and high-spending customers.

**Recommended action:**  
Do not over-discount this group. Use loyalty rewards, early access to new products, referral benefits, and premium bundles.

**Expected business value:**  
This segment can drive repeat purchases, referrals, and high lifetime value.

---

### Loyal Customers

**Behavior:**  
Loyal customers purchase frequently and are reasonably active.

**Recommended action:**  
Use subscription offers, personalized bundles, replenishment reminders, and loyalty-point boosters.

**Expected business value:**  
This group is already engaged, so the goal is to increase retention and basket size.

---

### High-Value But Unhappy

**Behavior:**  
These customers have high monetary value but also show negative signals such as support tickets or returns.

**Recommended action:**  
Prioritize support recovery before offering discounts. Assign customer-support follow-up, resolve issues, and then offer personalized recovery benefits.

**Expected business value:**  
These customers are valuable but vulnerable. Fixing the service issue can prevent revenue loss.

---

### At-Risk High Value

**Behavior:**  
These customers have meaningful spend but have not purchased recently.

**Recommended action:**  
Use win-back campaigns, personalized product recommendations, replenishment reminders, and limited-time offers.

**Expected business value:**  
This group should be prioritized because losing them can create larger revenue loss.

---

### Discount-Sensitive Customers

**Behavior:**  
These customers show higher discount usage and may respond strongly to promotions.

**Recommended action:**  
Use controlled discounting, bundle-based offers, and minimum-order-value coupons instead of blanket discounts.

**Expected business value:**  
This helps retain price-sensitive customers while protecting margins.

---

### Dormant Customers

**Behavior:**  
Dormant customers have high recency and low frequency.

**Recommended action:**  
Use low-cost win-back emails, product education, and limited retargeting. Avoid expensive discounts unless customer value justifies it.

**Expected business value:**  
This group may have lower recovery probability, so campaign cost should be controlled.

---

### New Customers

**Behavior:**  
New customers have only one order and are still early in their lifecycle.

**Recommended action:**  
Use onboarding flows, second-purchase nudges, product usage education, and welcome-series campaigns.

**Expected business value:**  
Early lifecycle engagement can convert one-time buyers into repeat customers.

---

### Needs Nurture

**Behavior:**  
This group does not strongly fit the other segments.

**Recommended action:**  
Use personalized recommendations, educational content, replenishment reminders, and light-touch engagement.

**Expected business value:**  
This segment should be monitored and moved into more specific action groups as behavior becomes clearer.

---

## 4. Campaign Budget Prioritization

Because the company wants to avoid blindly discounting every customer, the retention campaign should prioritize customers based on value and risk.

Recommended priority order:

| Priority | Segment | Reason |
|---:|---|---|
| 1 | High-Value But Unhappy | High revenue value and visible dissatisfaction signals |
| 2 | At-Risk High Value | High potential revenue loss if they churn |
| 3 | Champions | Retain and grow high-value advocates without heavy discounts |
| 4 | Loyal Customers | Maintain repeat purchase behavior |
| 5 | New Customers | Build second-purchase habit early |
| 6 | Discount-Sensitive Customers | Use controlled offers to protect margins |
| 7 | Dormant Customers | Use low-cost win-back only |
| 8 | Needs Nurture | Monitor and personalize lightly |

---

## 5. Limited Budget Recommendation

If the campaign budget is limited, the first focus should be:

1. High-Value But Unhappy customers  
2. At-Risk High Value customers  
3. New customers with early churn-risk signals  

This prioritization balances revenue protection, recovery potential, and campaign cost.

The company should avoid giving discounts to all customers because some customers need service recovery, some need education, and some are already loyal without needing a price incentive.

---

## 6. Business Conclusion

The RFM segmentation shows that retention should not be a single campaign for everyone. Customers differ by purchase recency, order frequency, total spend, support issues, return behavior, discount sensitivity, and product engagement.

The best retention strategy is to match each customer segment with the correct action:

- Support recovery for unhappy high-value customers
- Win-back campaigns for inactive high-value customers
- Loyalty benefits for champions
- Onboarding for new customers
- Controlled promotions for discount-sensitive customers
