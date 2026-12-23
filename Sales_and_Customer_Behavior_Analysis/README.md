# Report for Customer Behavior Analysis

## Project Summary

An interactive dashboard has been developed for a non-store retail business to help the marketing team to monitor customer behaviour, evaluate business performance, and make data-driven decisions. The project involved analysing a large dataset containing over 250,000 records to identify key business trends and customer behaviours. The dashboard provides a comprehensive overview of order growth, revenue fluctuations, average customer value, customer segmentation, and customer performance based on segments. These insights enable the stakeholder to track key performance indicators(KPIs), identify growth opportunities, and develop more effective marketing strategies.

## Business Questions

1. **KPIs:**
   - Total Customers
   - Total Revenue
   - Average Customer Value
   - Churned Rate %

2. Who are our most valuable customers, and how much revenue do they actually contribute to the business?
3. Which customers have gone quiet and are at risk of churning entirely?
4. How do customer value and retention trend over time, month over month and year over year?
5. How do customer value and churn risk differ across the geographic markets we serve?
6. What specific, concrete actions should the business take for each customer segment identified?

## Tools

1. **SQL:** Data import, exploratory analysis, duplicate and missing data findings
2. **Python:** Detect inconsistent data, identify outliers and anomalies, RFM calculation, segmentation, and churn flagging.
3. **Power BI:** Creating measures and building an interactive dashboard

## Project workflow

The project has been completed by following an ETL pipeline.
**Step 1:** Collect a dataset from Kaggle
**Step 2:** Understand business requirements and define project scope
**Step 3:** Perform EDA with SQL
**Step 4:** Transform data using Python
**Step 5:** Build an interactive dashboard
**Step 6:** Write a report with workflows and findings

## Dataset

The dataset is a single CSV file collected from Kaggle. It contains 250,000 sales records with 21 columns. It includes relevant information about customer purchases, order dates, sales quantities, discount amounts, revenue, order status, and customer information. The dataset provides valuable insights into purchasing patterns, sales trends, customer behaviour, and overall business performance. Before conducting any analysis, the dataset was reviewed and prepared to ensure consistency, accuracy, and reliability.

## EDA

As the dataset is large, an initial investigation was conducted using SQL. At this stage, the number of rows and columns, duplicate records, and missing values were investigated. Then, inconsistent data, outliers, and anomalies were examined using Python. Based on the EDA, it was found that there was no need for further data cleaning.

## Transformation

Based on the business requirements, the dataset needed some transformations. In this step, several new columns were added to represent business needs. The steps performed are described below:

1. First, an analysis date was assigned based on the last purchase date in the dataset.
2. A new table was created containing Recency, Frequency, and Monetary (RFM) columns.
3. After that, new columns were added to store the calculated R Score, F Score, and M Score.
4. Then, all customers were divided into six segments: Champion, Loyal, At Risk, New, Need Attention, and Lost. Another column named Segment was added to identify which segment each customer belongs to.
5. Another column named 'IsChurned' was added to the new table to identify whether a customer had churned or not. This was defined based on recency. If a customer's recency was more than 90 days, the customer was considered churned (Value = True). On the other hand, if the recency was less than 90 days, the customer was considered active(value = False).
6. Lastly, the new table was merged with the original table, and the modified dataset was exported for loading into Power BI.

## Dashboard Structure

**Page 1:** The first page represents the business overview. It contains total customers, total revenue, average customer values, and churn rate KPIs along with segment breakdowns, customers/ revenue toggle, and monthly, quarterly, and yearly trend views. Each page of the Power BI report has filtering options,

**Page 2:** This page represents RFM analysis based on customer segments. It also exhibits a customer performance summary based on regions.

## Dashboard

![Business Overview 1](image.png)
![Business Overview 2](image-1.png)
![RFM 1](image-2.png)
![RFM 2](image-3.png)

**Video:** <video controls src="Customer_behaviour_2.wmv" title="Title"></video>

## Note

The dataset contains a large amount of sales-related information, which can be used to generate various business insights. However, to address the predefined business questions effectively, only the relevant columns required for the analysis have been selected and used.
