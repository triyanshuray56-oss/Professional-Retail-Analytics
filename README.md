# Retail Analytics & Customer Segmentation

## Project Overview

An end-to-end retail analytics project using Python to clean,
analyse, and extract business insights from a real-world
online retail transaction dataset.

The project includes sales analysis, customer purchasing
behaviour, product performance, country-wise performance,
and RFM-based customer segmentation.

## Dataset

- Source: UCI Machine Learning Repository
- Dataset: Online Retail
- Records: 541,909 original transactions
- Period: December 2010 – December 2011
- License: CC BY 4.0
- DOI: 10.24432/C5BW33

Source:
https://archive.ics.uci.edu/dataset/352/online+retail

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab
- Excel

## Project Workflow

1. Data loading and inspection
2. Missing-value analysis
3. Duplicate detection and removal
4. Transaction classification
5. Data cleaning and validation
6. Sales performance analysis
7. Country-wise sales analysis
8. Monthly sales analysis
9. Product performance analysis
10. Customer purchasing analysis
11. RFM scoring
12. Customer segmentation
13. Business insights and visualizations
14. Export of analytical results

## Key Results

| Metric | Result |
|---|---:|
| Original records | 541,909 |
| Cleaned records | 536,641 |
| Duplicate records removed | 5,268 |
| Filtered sales records | 524,877 |
| Filtered sales value | £10,631,048.74 |
| Unique invoices | 19,959 |
| Identified customers | 4,338 |

## Customer Segmentation

Six customer segments were created using rule-based RFM scoring:

- Best Customers
- Loyal Customers
- Potential Customers
- At Risk Customers
- Lost Customers
- Recent Customers

Best Customers generated approximately 36.7% of
identified-customer spending.

## Project Deliverables

- Cleaned transaction dataset
- Filtered sales dataset
- Customer RFM analysis
- Customer segment summary
- Country-wise sales analysis
- Monthly sales analysis
- Product sales analysis
- Excel analytical workbook
- Customer segmentation visualizations

## Important Data Limitations

- The dataset contains historical transactions from 2010–2011.
- Some records have missing CustomerID values.
- Missing CustomerID records are retained in overall sales
  analysis but excluded from customer-level RFM analysis.
- Negative-quantity and zero-price operational records
  are handled separately from the filtered sales dataset.
- Unusually large transactions are flagged for investigation,
  not automatically assumed to be errors.
- The filtered sales value is an analytical transaction total,
  not a verified accounting or profit figure.
- The December 2011 data ends on December 9 and is incomplete.

## Author

Developed as a professional data analytics portfolio project.

## License and Attribution

Dataset provided by the UCI Machine Learning Repository.

Chen, D. (2015). Online Retail [Dataset].
UCI Machine Learning Repository.
https://doi.org/10.24432/C5BW33

Dataset licensed under CC BY 4.0.