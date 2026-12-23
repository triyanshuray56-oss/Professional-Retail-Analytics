# Retail Analytics & Customer Segmentation

*A Python-based retail data analysis project exploring sales performance, customer behaviour, and purchasing patterns.*

## About the Project

I built this project to get hands-on experience working with a real-world retail dataset and understand how data can help a business make better decisions.

The project started with a simple question:

**What can we learn about a retail business by looking closely at its sales and customer data?**

To explore this, I worked with the Online Retail dataset from the UCI Machine Learning Repository. It contains more than 500,000 transaction records from an online retail business.

I used Python to clean the data, explore sales trends, identify important products and markets, and understand how customers interact with the business.

One of the most interesting parts of this project was using RFM analysis to group customers according to their purchasing behaviour.

This project helped me put Python, Pandas, data analysis, and visualization concepts into practice on a much larger dataset than the small examples I had worked with before.

## What I Worked On

Throughout this project, I explored several areas of retail analytics:

- **Data Cleaning:** Checked missing values, identified duplicate records, and investigated unusual transactions.
- **Sales Analysis:** Examined overall sales performance and purchasing patterns.
- **Product Analysis:** Identified products contributing the most to transaction value.
- **Country Analysis:** Compared sales performance across different countries.
- **Monthly Trends:** Explored how sales changed over the available months.
- **Customer Analysis:** Studied customer spending and repeat purchasing behaviour.
- **RFM Analysis:** Used Recency, Frequency, and Monetary values to understand customer behaviour.
- **Customer Segmentation:** Grouped customers into meaningful categories using RFM scores.

## A Look at the Data

Here are a few numbers from the analysis:

| Metric | Result |
|---|---:|
| Original records | 541,909 |
| Records after duplicate removal | 536,641 |
| Duplicate records removed | 5,268 |
| Filtered sales records | 524,877 |
| Unique invoices | 19,959 |
| Identified customers | 4,338 |
| Filtered sales transaction value | £10,631,048.74 |

The filtered sales value represents the transaction total from the analytical sales subset. It should not be interpreted as business profit.

## Understanding the Customers

I used RFM analysis to understand customers from three perspectives:

- **Recency:** How recently did a customer make a purchase?
- **Frequency:** How many orders did the customer place?
- **Monetary:** How much did the customer spend?

Based on these values, I created six customer segments:

| Customer Segment | Number of Customers |
|---|---:|
| Potential Customers | 1,172 |
| Lost Customers | 1,074 |
| Loyal Customers | 774 |
| At Risk Customers | 661 |
| Best Customers | 347 |
| Recent Customers | 310 |

### What I found interesting

The Best Customers segment contained only 347 customers, but it accounted for approximately 43.9% of spending among customers with identified IDs.

When Best and Loyal Customers were considered together, they contributed approximately 65.9% of identified-customer spending.

I found this particularly interesting because it showed that a relatively small group of customers accounted for a substantial share of historical spending.

These results also helped me understand why customer segmentation can be useful when planning retention and marketing strategies.

## Some Visual Insights

### Customer Segment Distribution

![Customer Segment Distribution](charts/customer_segment_distribution.png)

### Revenue Contribution by Customer Segment

![Revenue Contribution by Customer Segment](charts/revenue_by_customer_segment.png)

## Tools and Technologies

These are the tools I used while working on this project:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab
- Microsoft Excel
- Git and GitHub

## Project Files

| File | Description |
|---|---|
| `Project_02_Professional_Retail_Analytics.ipynb` | Main analysis notebook |
| `Executive_Summary.md` | Summary of the business findings |
| `Retail_Analytics_Report.xlsx` | Excel workbook containing analysis tables |
| `customer_rfm_segments.csv` | Customer-level RFM results |
| `customer_segment_summary.csv` | Customer segment statistics |
| `country_sales_analysis.csv` | Country-wise sales results |
| `monthly_sales_analysis.csv` | Monthly sales results |
| `product_sales_analysis.csv` | Product-wise sales results |
| `charts/` | Project visualizations |

The two large transaction CSV exports are kept in the local project package rather than uploaded to GitHub.

## How to Run the Project

If you want to explore the analysis yourself:

1. Download the original dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail).
2. Extract the `Online Retail.xlsx` file.
3. Open the notebook using Google Colab or Jupyter Notebook.
4. Upload the dataset when prompted by the notebook.
5. Run the cells in sequence to follow the analysis.

## A Few Things to Keep in Mind

This dataset contains historical transactions from December 2010 to December 2011, so the findings should not be treated as a picture of today's retail market.

Some transactions do not contain customer IDs. I kept these records for overall sales analysis but excluded them from customer-level RFM analysis.

I also investigated unusual quantities and transaction records instead of automatically treating every unusual value as an error.

The dataset ends on December 9, 2011, so the final month's data is incomplete.

## What I Learned

Working on this project gave me practical experience with:

- Handling and cleaning a large dataset using Pandas.
- Investigating missing values, duplicates, and unusual records.
- Performing exploratory data analysis.
- Creating meaningful charts from raw data.
- Analysing customer purchasing behaviour.
- Applying RFM scoring and customer segmentation.
- Turning analysis results into understandable business insights.
- Organising a project and publishing it using Git and GitHub.

I'm treating this project as an important step in my journey towards becoming a better data analyst and building stronger practical skills in Python.

## Dataset Credit

The dataset used in this project comes from:

**Online Retail — UCI Machine Learning Repository**

Chen, D. (2015). Online Retail.  
[Dataset page](https://archive.ics.uci.edu/dataset/352/online+retail)  
[DOI: 10.24432/C5BW33](https://doi.org/10.24432/C5BW33)

Licensed under CC BY 4.0.

---

**Thanks for taking the time to explore my project!**