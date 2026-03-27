# Customer Segmentation Analysis

## Project Overview

This project analyzes customer purchasing behavior using transaction data.
The goal is to segment customers based on their activity and spending.

## Dataset

The dataset consists of three tables:

* customers
* orders
* order_items

## Analysis Steps

* Calculated recency (days since last purchase)
* Calculated total spending per customer
* Segmented customers into:

  * Active (≤ 30 days)
  * Inactive (> 30 days)

## Key Findings

* Active customers generate the majority of revenue
* Revenue is concentrated in the active segment

## Business Insight

* Retaining active customers is critical for revenue stability
* Inactive customers may represent a reactivation opportunity

## Tools Used

* Python
* Pandas
* Matplotlib

## Visualization

![Revenue by Segment](revenue_by_segment.png)

## Conclusion

Active customers contribute significantly more to revenue both in total and per customer basis.  
This suggests that retention strategies should be prioritized, while inactive customers represent a potential opportunity for re-engagement.