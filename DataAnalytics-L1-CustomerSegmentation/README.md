# Customer Segmentation Analysis

## Project Overview
This project performs customer segmentation using the Online Retail dataset. The objective is to identify groups of customers based on their purchasing behaviour using RFM analysis and K-Means clustering.

## Objectives
- Analyse customer purchasing behaviour.
- Calculate Recency, Frequency, and Monetary values.
- Apply K-Means clustering to identify customer segments.
- Visualize customer groups.
- Develop targeted marketing recommendations.

## Dataset
**Source:** UCI Machine Learning Repository – Online Retail

https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains retail transaction information, including invoice numbers, product details, quantities, prices, transaction dates, customer IDs, and countries.

Dataset license: CC BY 4.0. Please retain appropriate attribution when redistributing the dataset.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Dataset loading and exploration
2. Data quality assessment
3. Data cleaning and preprocessing
4. Customer purchase behaviour analysis
5. RFM analysis
6. Feature transformation and standardization
7. Optimal cluster selection using the Elbow Method
8. K-Means clustering
9. Customer segment visualization and profiling
10. Business insights and recommendations

## RFM Metrics
- **Recency:** Number of days since the customer's last purchase.
- **Frequency:** Number of distinct invoices associated with the customer.
- **Monetary:** Total historical purchase value of the customer.

## Output Files
- `customer_rfm_segments.csv` – Customer-level RFM metrics and cluster assignments.
- `cluster_summary.csv` – Summary of each customer segment.
- `cleaned_transactions.csv` – Cleaned transaction dataset.

## Conclusion
The project demonstrates how customer transaction data can be used to identify purchasing patterns and customer segments. The findings can support targeted marketing, customer retention, and data-driven business decisions.