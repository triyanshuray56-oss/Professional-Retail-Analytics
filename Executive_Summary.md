# Executive Business Summary
## Retail Analytics & Customer Segmentation

### 1. Project Overview

This project analyses the UCI Online Retail dataset,
containing 541,909 original transaction records from
December 2010 to December 2011.

The objective was to understand sales performance,
product trends, customer purchasing behaviour and
customer value through RFM analysis.

### 2. Data Preparation

| Metric | Result |
|---|---:|
| Original records | 541,909 |
| Cleaned records | 536,641 |
| Duplicate records removed | 5,268 |
| Filtered sales records | 524,877 |
| Unique invoices | 19,959 |
| Identified customers | 4,338 |

Duplicate transactions were removed. Missing customer
identifiers were retained for overall sales analysis
but excluded from customer-level segmentation.

### 3. Sales Performance

- Filtered sales transaction value: £10,631,048.74
- United Kingdom was the largest sales market.
- November 2011 recorded the highest monthly sales.
- February 2011 recorded the lowest monthly sales.
- December 2011 is incomplete because the dataset ends
  on December 9, 2011.

### 4. Customer Analysis

The customer-level analysis identified 4,338 customers.

- Repeat customers: 2,845 (65.58%)
- One-time customers: 1,493 (34.42%)
- Repeat customers contributed approximately 93.1%
  of identified-customer spending.

These figures describe observed historical purchasing
behaviour, not guaranteed future retention.

### 5. RFM Customer Segmentation

RFM analysis used Recency, Frequency and Monetary values
to create six rule-based customer segments.

| Segment | Customers | Spending (£) |
|---|---:|---:|
| Best Customers | 347 | 3,896,691.14 |
| Loyal Customers | 774 | 1,961,107.79 |
| Potential Customers | 1,172 | 1,539,454.80 |
| At Risk Customers | 661 | 823,912.44 |
| Lost Customers | 1,074 | 523,803.28 |
| Recent Customers | 310 | 142,239.44 |

Best Customers represent 8.00% of identified customers
and contribute approximately 43.9% of identified-customer
spending.

Best and Loyal Customers together contribute approximately
65.9% of identified-customer spending.

### 6. Business Recommendations

1. Retain Best Customers through personalised service
   and relevant loyalty initiatives.
2. Encourage Loyal Customers to continue repeat purchasing.
3. Convert Potential Customers through targeted offers
   and product recommendations.
4. Consider re-engagement campaigns for At Risk Customers.
5. Test win-back campaigns for Lost Customers.
6. Monitor Recent Customers and encourage a second purchase.

These are recommendations based on historical patterns;
their effectiveness should be tested.

### 7. Important Limitations

- The dataset is historical and covers 2010–2011.
- Some transactions have no CustomerID.
- Customer segmentation only covers identifiable customers.
- Unusually large quantities were flagged for review,
  not automatically removed.
- Filtered sales value is not verified profit or
  an accounting statement.
- The final month of the dataset is incomplete.

### 8. Conclusion

The project demonstrates a complete retail analytics
workflow, including data cleaning, exploratory analysis,
sales reporting, customer-level analysis, RFM scoring
and business-oriented customer segmentation.

The results provide a structured view of historical
retail performance and demonstrate practical Python,
Pandas and data visualization skills.

### Dataset Attribution

Chen, D. (2015). Online Retail.
UCI Machine Learning Repository.
https://doi.org/10.24432/C5BW33

Dataset license: CC BY 4.0.