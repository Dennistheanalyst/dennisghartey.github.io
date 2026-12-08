# DATA ANALYTICS PORTFOLIO 

**Welcome to my data analytics portfolio.**

This portfolio showcases a selection of projects demonstrating my ability to analyse data, identify trends and patterns, and translate insights into meaningful business recommendations. Using Excel, SQL, and Power BI, I have worked with data to develop reports and dashboards, investigate business performance, and support data-driven decision-making.
The projects highlight my strengths in data cleaning, analysis, visualisation, reporting, and problem-solving, with a focus on turning complex data into clear and actionable insights.

# BANK PERFORMANCE AND OPERATIONS PROJECT

**Project Overview**

**Title:** [BANK OPERATIONS DATASET](https://github.com/Dennistheanalyst/dennisghartey.github.io/blob/main/BANK%20OPERATIONS%20DATASET.xlsx)

**DATASET:** The project uses a synthetic card payment operations dataset containing transaction, customer, merchant, operational case, employee, complaint, service-level and date information.

The dataset covers a simulated operational period beginning in April 2025.

**Tools AND TECHNOLOGIES:** 

- *Microsoft Excel:* Data analysis using Excel.

- *SQL SERVER:* Data querying and manipulation using SQL.

- *POWER BI:* Business intelligence and dashboard development using Power BI.

- *GITHUB:* Project documentation, version control and portfolio presentation

**Project Description:** An end-to-end data analytics project investigating card payment performance, merchant activity, customer inactivity, transaction failures and operational efficiency using Excel, SQL Server and Power BI. The project focuses on transforming raw payment operations data into actionable business insights to support performance monitoring, service improvement and data-driven decision-making.

**BUSINESS OBJECTIVES**: 

- *Payment Performance*: What proportion of transactions are approved, declined or failed, and how does performance vary over time?
- *Transaction Failures*: Which payment channels, merchant industries and transaction categories experience the highest failure rates?
- *Merchant Performance*: Which merchants demonstrate the strongest and weakest payment performance?
- *Customer Activity*: How many customers have become inactive, and what patterns can be identified in their transaction behaviour?
- *Operational Efficiency*: How effectively are operational cases managed and resolved against their expected service-level targets?
- *Customer Experience*: What are the main drivers of customer complaints, and how efficiently are complaints resolved?

**EXPECTED BUSINESS OUTCOMES**: 
- Improve payment approval performance.
- Identify payment channels and merchant segments requiring attention.
- Detect potential customer inactivity and retention risks.
- Improve operational case management and SLA compliance.
- Identify recurring customer complaints and service improvement opportunities.
- Strengthen data quality and operational performance monitoring.

## ANALYTICAL APPROACH:

**Data Quality Assessment: Excel**

The first stage focuses on understanding the structure, reliability and completeness of the raw dataset.
Activities include:
- *Assessing data completeness and consistency.*
- *Identifying duplicate transaction records.*
- *Investigating missing values and invalid transaction amounts.*
- *Identifying inconsistent transaction statuses and complaint categories.*
- *Investigating future-dated transactions.*
- *Documenting data quality issues and corrective actions.*

**Data Exploration & Analysis – SQL Server and Excel**

Microsoft Excel was used to explore the dataset and identify important patterns in customer transactions and payment performance.
Using Pivot Tables, I investigated the following areas:

### Payment Method Analysis
- *Identified the most frequently used payment methods.*
- *Compared customer usage across different payment methods.*
- *Examined customer preferences in payment channels.*

### Transaction Status & Failure Analysis
- *Analysed the number of customers associated with each transaction status.*
- *Examined the distribution of successful, declined and failed transactions.*
- *Investigated the reasons recorded for unsuccessful transactions.*

### Regional Performance
- *Compared transaction statuses across geographical regions.*
- *Identified regional differences in payment outcomes.*
- *Examined where unsuccessful transactions were more prevalent.*

### Customer Type Analysis
- *Examined transaction activity across different customer types.*
- *Compared customer transaction behaviour between segments.*
- *Identified differences in transaction distribution across customer categories.*

### Customer Label & Transaction Rate Analysis
- *Analysed transaction rates across different customer labels.*
- *Compared transaction activity between customer categories.*
- *Investigated variations in payment activity across customer segments.*



## KEY FINDINGS - EXCEL ANALYSIS
**Payment Method Performance**
- Debit cards represent the highest proportion of customer payment methods, accounting for 38.1% of payment method usage.
- Debit card transactions demonstrate a strong approval performance of 92%, indicating that the vast majority of these transactions are successfully authorised.
- However, 7.83% of debit card transactions were unsuccessful, highlighting an opportunity to improve payment conversion and reduce transaction failures.

**Transaction Failure Analysis**
- Insufficient funds emerged as the leading reason for unsuccessful transactions.
- User unavailability was identified as the second-largest contributing factor to both declined and failed transactions, accounting for 0.82 and 0.62 respectively, based on the analysis.
- This suggests that customer availability and payment completion may be important areas for further investigation and potential service improvements.

**Regional Transaction Performance**
- The North West recorded the highest levels of declined and failed transactions among the regions analysed.
- This identifies a potential regional performance concern that warrants further investigation to understand the underlying causes and determine whether targeted interventions are required.

**Customer Type Analysis**
- Individual customers account for 91.02% of transactions, compared with 8.98% for business customers.
- This indicates that individual customers represent the dominant segment of transaction activity.


**SQL Server Data Analysis**

SQL Server was used to conduct deeper investigations into payment performance, merchant-level performance, transaction failures, customer activity and operational efficiency.
The analysis focused on identifying performance gaps, understanding potential revenue exposure and investigating areas that could benefit from operational improvements.

### CODE
create database my_project;

--Total number of Transactions
```SQL
SELECT COUNT(*)
FROM [dbo].[Transactions$] Total_Number_Transactions
```

--Total number of Approved Transactions by new customers
```SQL
SELECT COUNT(*) AS Approved_Customers
FROM[dbo].[Transactions$] T
LEFT JOIN [dbo].[Customers$] C
ON T.[CustomerID] = C.[CustomerID]
WHERE [TransactionStatus] = 'Approved' AND [TenureBand] = '<6 months'
```

```SQL
SELECT COUNT(*) AS Failed_Customers_Status
FROM[dbo].[Transactions$] T
LEFT JOIN [dbo].[Customers$] C
ON T.[CustomerID] = C.[CustomerID]
WHERE [TransactionStatus] IN ('Failed', 'Declined') AND [TenureBand] = '<6 months'
```

--which merchants have the lowest approval rate
```SQL
SELECT TOP(1)M.[MerchantID], COUNT(*) AS Tota_Transactions,M.[MerchantName],M.[Region], M.[Industry],
SUM(CASE WHEN [TransactionStatus] = 'Approved' then 1 ELSE 0 END) AS Approved_Transactions,
ROUND(100*SUM(CASE WHEN [TransactionStatus] = 'Approved' then 1 ELSE 0 END)/COUNT(*),2) AS Approved_rate
FROM [dbo].[Merchants$] M
LEFT JOIN [dbo].[Transactions$] T
ON M.[MerchantID] = T.[MerchantID]
GROUP BY M.[MerchantID],M.[MerchantName],M.[Region], M.[Industry]
ORDER BY Approved_rate ASC
```

-- Which Merchant have the highest failure rate
```SQL
SELECT TOP(1)M. [MerchantID], COUNT(*) AS Total_Transactons,M.[MerchantName],M.[Region], M.[Industry],
SUM(CASE WHEN [TransactionStatus] = 'Failed' THEN 1 ELSE 0 END) AS Faild_Transactons,
ROUND(100*SUM(CASE WHEN [TransactionStatus] = 'Failed' THEN 1 ELSE 0 END)/NULLIF(COUNT(*),0),2) AS Faild_Rate
FROM [dbo].[Merchants$] M
LEFT JOIN [dbo].[Transactions$] T
ON M.[MerchantID] = T.[MerchantID]
GROUP BY M. [MerchantID],M.[MerchantName],M.[Region], M.[Industry]
ORDER BY Faild_Rate DESC
```

--Which Merchant may be loosing most Revenue
```SQL
SELECT TOP(1)M. [MerchantID], COUNT(*) AS Total_Transactions,M.[MerchantName],M.[Region], M.[Industry],
SUM(CASE WHEN [TransactionStatus] ='Failed' THEN 1 ELSE 0 END) AS Failed_Transactions,
ROUND(SUM(CASE WHEN [TransactionStatus] ='Failed' THEN [Amount] ELSE 0  END),2) 
AS failed_transaction_value,
ROUND(AVG(CASE WHEN [TransactionStatus] ='Failed' THEN [Amount] END),2) AS avg_failed_transaction_value
FROM [dbo].[Merchants$] M
LEFT JOIN [dbo].[Transactions$] T
ON M.[MerchantID] = T.[MerchantID]
GROUP BY M.[MerchantID],M.[MerchantName],M.[Region], M.[Industry]
ORDER BY M.[MerchantID] DESC
```

--Is user unavailability affecting a particular merchant?
```SQL
SELECT TOP(9)M.[MerchantID], COUNT(*) AS Total_Transactions,M.[MerchantName],
SUM(CASE WHEN [FailureReason] = 'Issuer Unavailable' THEN 1 END) AS Issuer_Unavailability_Reason,
SUM(CASE WHEN  [TransactionStatus]= 'Failed' THEN 1 ELSE 0 END) AS Total_Failures,
ROUND(100*SUM(CASE WHEN [FailureReason] = 'Issuer Unavailable' THEN 1 ELSE 0 END)/COUNT(*),2) 
AS Issuer_unavailability_Rate,
NULLIF(SUM(CASE WHEN  [TransactionStatus]= 'Failed' THEN 1 ELSE 0 END),0) 
AS Issuer_Unavailability_Share_of_failures
FROM [dbo].[Merchants$] M
LEFT JOIN [dbo].[Transactions$] T
ON M.[MerchantID] = T.[MerchantID]
GROUP BY M.[MerchantID], M.[MerchantName]
ORDER BY Issuer_Unavailability_Reason DESC
```

--Which payment channels are experiencing the most unsuccessful transactions
```SQL
SELECT [Channel],
COUNT(*) AS Total_Transactions,
SUM(CASE WHEN [TransactionStatus] = 'Approved' THEN 1 ELSE 0 END) AS Successful_Transactions,
SUM(CASE WHEN [TransactionStatus] IN ('Declined' , 'Failed') THEN 1 ELSE 0 END) AS Unsuccessful_Transactions
FROM [dbo].[Transactions$]
GROUP BY [Channel]
ORDER BY Unsuccessful_Transactions
```

--Which Regions are experiencing the most unsuccessful transactions
```SQL
SELECT M.[Region], count(M.[Industry]) AS Total_Transactions,
SUM(CASE WHEN [TransactionStatus] = 'Approved' THEN 1 ELSE 0 END) AS Approved_Transactions,
SUM(CASE WHEN [TransactionStatus] IN ('Declined','Failed') THEN 1 ELSE 0 END) AS Unsuccesful_Transactions
FROM [dbo].[Merchants$] M
LEFT JOIN [dbo].[Transactions$] T
ON M.[MerchantID] = T.[MerchantID]
GROUP BY M.[Region]
ORDER BY Unsuccesful_Transactions DESC
```

--number of operational cases that do not get resolved within 24 hours
```SQL
SELECT COUNT(*) Untimely_Resolution
FROM [dbo].[OperationalCases$]
WHERE [CaseStatus] = 'Resolved'
AND [ResolutionDate] > DATEADD(HOUR, 24, [CaseDate])
```

--number of operational cases
```SQL
select Count(*) as number_of_operational_case
from [dbo].[OperationalCases$]
```

### CUSTOMER CHURN
--The last Transaction date for each customer
```SQL
SELECT C.[CustomerID],
MAX(T.[TransactionDate]) AS Last_Transaction_Date
FROM [dbo].[Customers$] C
LEFT JOIN [dbo].[Transactions$] T
ON C.[CustomerID] = T.[CustomerID]
GROUP BY C.[CustomerID];
```

--Find customers who have been inactive for a while given that their last transaction date is less than
--'2026-07-02'

```SQL
WITH Customer_Activity AS 
(SELECT C.[CustomerID],
MAX(T.[TransactionDate]) AS Last_Transaction_Date
FROM [dbo].[Customers$] C
LEFT JOIN [dbo].[Transactions$] T
ON C.[CustomerID] = T.[CustomerID]
GROUP BY C.[CustomerID])

SELECT *
FROM Customer_Activity
WHERE Last_Transaction_Date < '2026-07-02';
```

### Calculate the customer chhurn rate

--number of inactive customers for the past 90days given that my reporting end date is '30-09-2026'
--number of inactive customers for the past 90days 
```SQL
WITH Customer_Activity AS (

SELECT [CustomerID], MAX([TransactionDate]) AS Last_Transaction_Date
FROM [dbo].[Transactions$]
GROUP BY [CustomerID]
)
SELECT COUNT(*) AS Total_inactive_Customers
FROM Customer_Activity
WHERE Last_Transaction_Date < '2026-07-02'
```

--Calculate Customer Churn Rate
```SQL
WITH Customer_Activity AS (

SELECT [CustomerID], MAX([TransactionDate]) AS Last_Transaction_Date
FROM [dbo].[Transactions$]
GROUP BY [CustomerID]
)
SELECT COUNT(*) AS Total_Customer,
SUM(CASE WHEN Last_Transaction_Date < '2026-07-02'
THEN 1 ELSE 0 END) AS Inactive_Customers,
CAST(
100*SUM(CASE WHEN Last_Transaction_Date < '2026-07-02'
THEN 1 ELSE 0 END)/COUNT(*) AS DECIMAL(10,2)) AS Inactivity_Rate
FROM Customer_Activity
```

## Key Findings – SQL Server Analysis
**New Customer Payment Performance**
- Investigated approved, declined and failed transactions among customers with less than six months of tenure.
- The analysis provides a basis for assessing whether newer customers experience different payment outcomes compared with more established customers.
- This could help identify opportunities to improve the payment experience and onboarding journey for new customers.

###  Merchant Payment Performance
- Investigated merchants with the lowest transaction approval rates.
- Identified the need to monitor merchant-level payment performance to detect businesses experiencing consistently lower approval rates.
- Examined merchant failure rates to identify potential areas requiring further investigation.

### Failed Transaction Value and Revenue Exposure
- Analysed the financial value associated with failed transactions across merchants.
- Investigated the average value of unsuccessful payments to understand the potential financial exposure associated with payment failures.
- This provides an opportunity to prioritise merchants and transaction categories based on the financial significance of unsuccessful payments.

### Payment Channel Performance
- Compared transaction volumes, successful payments and unsuccessful payments across different payment channels.
- The analysis provides insight into which channels contribute most to unsuccessful transaction volumes.
- This can help prioritise payment channel monitoring and identify areas for service improvement.

### Merchant Industry Performance
- Examined transaction outcomes across different merchant industries.
- Compared approved transactions against declined and failed transactions.
- This provides a basis for identifying industries experiencing weaker payment performance and investigating possible contributing factors.

### Operational Efficiency
- Investigated the number of operational cases that remained unresolved beyond 24 hours before resolution.
- Compared the number of delayed resolutions against total operational cases.
- This analysis provides an initial indication of operational turnaround performance and highlights the importance of monitoring resolution times.

### Customer Inactivity Analysis
- Calculated the most recent transaction date for individual customers.
- Identified customers whose last recorded transaction occurred before 2 July 2026, using 30 September 2026 as the reporting end date and a 90-day inactivity threshold.
- Calculated the proportion of customers meeting the inactivity definition to establish a customer inactivity indicator.
- This analysis can support customer retention investigations and help identify potential opportunities to re-engage inactive customers.

### Overall Business Implications
The SQL analysis extends the initial Excel investigation by examining payment performance at merchant, industry, channel and customer levels. It also introduces financial and operational considerations, including failed transaction value, issuer unavailability, delayed case resolution and customer inactivity. These areas provide a foundation for developing targeted recommendations to improve payment authorisation, operational efficiency and customer retention.


### Data Visualisation – Excel and Power BI
Excel and Power BI is used to develop interactive dashboards to communicate key performance indicators, trends and business insights.
Planned dashboard sections:
- *Executive Performance Overview.*
- *Payment Method & Transaction Performance.*
- *Regional & Customer Segment Analysis.*
- *Customer Activity & Inactivity.*
- *Operational Efficiency & SLA Performance.*
- *Customer Complaints & Experience.*


## RECOMMENDATIONS
- Improve debit card approval performance, currently at 92%.
- Investigate user unavailability, contributing 0.82% of declined and 0.62% of failed transactions.
- Investigate insufficient funds, the leading reason for unsuccessful transactions.
- Review North West payment performance, which recorded the highest levels of declined and failed transactions.
- Strengthen in-store payment monitoring, as in-store transactions are the dominant transaction type.
- Develop targeted customer engagement strategies, considering individuals account for 91.02% of transactions.
- Review payment methods to address the 7.83% unsuccessful debit card transaction rate.


## CONCLUSION
This project analysed card payment performance, customer behaviour, merchant activity and operational efficiency using Excel and SQL Server. The findings highlighted opportunities to improve payment approval rates, reduce unsuccessful transactions, address issuer unavailability, strengthen regional and merchant performance, and improve customer retention.
Overall, the project demonstrates how data analytics can transform raw data into actionable business insights, supporting informed decision-making, improved operational efficiency and better customer experiences. The next stage will involve developing Power BI dashboards to monitor key performance indicators and communicate the findings effectively.

**Dashboard Overview:** 
![BANK_OPERATIONS](BANK_OPERATIONS_DASHBOARD.png)




