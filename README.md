# DATA ANALYTICS PORTFOLIO 

/*
===============================================================================
PROJECT: Acquiring Operations & Payments Performance Analysis
DATABASE: my_project
DIALECT: Microsoft SQL Server (T-SQL)

PURPOSE
Analyse payment transactions, merchant performance, payment channels,
operational case resolution and customer inactivity.

EXPECTED TABLES
    dbo.Transactions$
    dbo.Customers$
    dbo.Merchants$
    dbo.OperationalCases$

NOTES
- This script assumes the four tables have already been imported into my_project.
- The customer inactivity analysis uses 30 September 2026 as the reporting
  end date and treats customers with no transaction in the preceding 90 days
  as inactive.
- The final customer inactivity rate uses the Customers table as its
  denominator, including customers with no recorded transactions.
===============================================================================
*/

-- 1. DATABASE SETUP
IF DB_ID(N'my_project') IS NULL
BEGIN
    CREATE DATABASE my_project;
END;
GO

USE my_project;
GO


/*=============================================================================
  2. OVERALL TRANSACTION PERFORMANCE
=============================================================================*/

-- Total number of transactions
SELECT
    COUNT(*) AS Total_Number_Of_Transactions
FROM dbo.[Transactions$];


-- Approved transactions made by customers with a tenure of less than 6 months
-- Note: this counts transactions, not distinct customers.
SELECT
    COUNT(*) AS Approved_Transactions_New_Customers
FROM dbo.[Transactions$] AS T
INNER JOIN dbo.[Customers$] AS C
    ON T.CustomerID = C.CustomerID
WHERE T.TransactionStatus = 'Approved'
  AND C.TenureBand = '<6 months';


-- Failed and declined transactions made by customers with a tenure of less
-- than 6 months. Note: this counts transactions, not distinct customers.
SELECT
    COUNT(*) AS Failed_And_Declined_Transactions_New_Customers
FROM dbo.[Transactions$] AS T
INNER JOIN dbo.[Customers$] AS C
    ON T.CustomerID = C.CustomerID
WHERE T.TransactionStatus IN ('Failed', 'Declined')
  AND C.TenureBand = '<6 months';


/*=============================================================================
  3. MERCHANT PERFORMANCE
=============================================================================*/

-- Merchant with the lowest approval rate
SELECT TOP (1)
    M.MerchantID,
    M.MerchantName,
    M.Region,
    M.Industry,
    COUNT(*) AS Total_Transactions,
    SUM(CASE WHEN T.TransactionStatus = 'Approved' THEN 1 ELSE 0 END)
        AS Approved_Transactions,
    CAST(
        100.0 * SUM(CASE WHEN T.TransactionStatus = 'Approved' THEN 1 ELSE 0 END)
        / NULLIF(COUNT(*), 0)
        AS DECIMAL(10, 2)
    ) AS Approval_Rate_Percent
FROM dbo.[Merchants$] AS M
INNER JOIN dbo.[Transactions$] AS T
    ON M.MerchantID = T.MerchantID
GROUP BY
    M.MerchantID,
    M.MerchantName,
    M.Region,
    M.Industry
ORDER BY Approval_Rate_Percent ASC;







**Welcome to my data analytics portfolio.
This portfolio showcases a selection of projects demonstrating my ability to analyse data, identify trends and patterns, and translate insights into meaningful business recommendations. Using Excel, SQL, and Power BI, I have worked with data to develop reports and dashboards, investigate business performance, and support data-driven decision-making.
The projects highlight my strengths in data cleaning, analysis, visualisation, reporting, and problem-solving, with a focus on turning complex data into clear and actionable insights.**

# BANK OPERATIONS PROJECT

**Project Overview**

**Title:** [BANK OPERATIONS DATASET]https://github.com/Dennistheanalyst/dennisghartey.github.io/blob/main/BANK%20OPERATIONS%20DATASET.xlsx

**DATASET:** The project uses a synthetic card payment operations dataset containing transaction, customer, merchant, operational case, employee, complaint, service-level and date information.

The dataset covers a simulated operational period beginning in April 2025.

**Tools AND TECHNOLOGIES:** 

*Microsoft Excel:* Data profiling, quality assessment and initial data preparation  

*SQL SERVER:* Data cleaning, transformation, querying and analytical investigations

*POWER BI*

*GITHUB:* Project documentation, version control and portfolio presentation

**Project Description:** An end-to-end data analytics project investigating card payment performance, merchant activity, customer inactivity, transaction failures and operational efficiency using Excel, SQL Server and Power BI. The project focuses on transforming raw payment operations data into actionable business insights to support performance monitoring, service improvement and data-driven decision-making.

**BUSINESS OBJECTIVES**: 
*Payment Performance*: What proportion of transactions are approved, declined or failed, and how does performance vary over time?
*Transaction Failures*: Which payment channels, merchant industries and transaction categories experience the highest failure rates?
*Merchant Performance*: Which merchants demonstrate the strongest and weakest payment performance?
*Customer Activity*: How many customers have become inactive, and what patterns can be identified in their transaction behaviour?
*Operational Efficiency*: How effectively are operational cases managed and resolved against their expected service-level targets?
*Customer Experienc*e: What are the main drivers of customer complaints, and how efficiently are complaints resolved?

# ANALYTICAL APPROACH:
**Data Quality Assessment: Excel**
The first stage focuses on understanding the structure, reliability and completeness of the raw dataset.
Activities include:
*Assessing data completeness and consistency.*
*Identifying duplicate transaction records.*
*Investigating missing values and invalid transaction amounts.*
*Identifying inconsistent transaction statuses and complaint categories.*
*Investigating future-dated transactions.*
*Documenting data quality issues and corrective actions.*

**Data Exploration & Analysis – SQL Server and Excel**
**SQL Server Data Analysis**
SQL Server is used to conduct investigations and develop more detailed analytical insights.
Planned analytical areas include:
*Transaction volumes and payment approval rates.*
*Declined and failed payment investigations.*
*Payment method and regional performance.*
*Merchant performance analysis.*
*Customer inactivity and transaction recency.*
*Operational case resolution and SLA performance.*
*Customer complaint patterns and resolution outcomes.*

**CODE**
create database my_project;
--Total number of Transactions
SELECT COUNT(*)
FROM [dbo].[Transactions$] Total_Number_Transactions

--Total number of Approved Transactions by new customers
SELECT COUNT(*) AS Approved_Customers
FROM[dbo].[Transactions$] T
LEFT JOIN [dbo].[Customers$] C
ON T.[CustomerID] = C.[CustomerID]
WHERE [TransactionStatus] = 'Approved' AND [TenureBand] = '<6 months'

SELECT COUNT(*) AS Failed_Customers_Status
FROM[dbo].[Transactions$] T
LEFT JOIN [dbo].[Customers$] C
ON T.[CustomerID] = C.[CustomerID]
WHERE [TransactionStatus] IN ('Failed', 'Declined') AND [TenureBand] = '<6 months'


--which merchants have the lowest approval rate
SELECT TOP(1)M.[MerchantID], COUNT(*) AS Tota_Transactions,M.[MerchantName],M.[Region], M.[Industry],
SUM(CASE WHEN [TransactionStatus] = 'Approved' then 1 ELSE 0 END) AS Approved_Transactions,
ROUND(100*SUM(CASE WHEN [TransactionStatus] = 'Approved' then 1 ELSE 0 END)/COUNT(*),2) AS Approved_rate
FROM [dbo].[Merchants$] M
LEFT JOIN [dbo].[Transactions$] T
ON M.[MerchantID] = T.[MerchantID]
GROUP BY M.[MerchantID],M.[MerchantName],M.[Region], M.[Industry]
ORDER BY Approved_rate ASC

-- Which Merchant have the highest failure rate
SELECT TOP(1)M. [MerchantID], COUNT(*) AS Total_Transactons,M.[MerchantName],M.[Region], M.[Industry],
SUM(CASE WHEN [TransactionStatus] = 'Failed' THEN 1 ELSE 0 END) AS Faild_Transactons,
ROUND(100*SUM(CASE WHEN [TransactionStatus] = 'Failed' THEN 1 ELSE 0 END)/COUNT(*),2) AS Faild_Rate
FROM [dbo].[Merchants$] M
LEFT JOIN [dbo].[Transactions$] T
ON M.[MerchantID] = T.[MerchantID]
GROUP BY M. [MerchantID],M.[MerchantName],M.[Region], M.[Industry]
ORDER BY Faild_Rate DESC

--Which Merchant may be loosing most Revenue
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

--Is user unavailability affecting a particular merchant?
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


--Which payment channels are experiencing the most unsuccessful transactions
SELECT [Channel],
COUNT(*) AS Total_Transactions,
SUM(CASE WHEN [TransactionStatus] = 'Approved' THEN 1 ELSE 0 END) AS Successful_Transactions,
SUM(CASE WHEN [TransactionStatus] IN ('Declined' , 'Failed') THEN 1 ELSE 0 END) AS Unsuccessful_Transactions
FROM [dbo].[Transactions$]
GROUP BY [Channel]
ORDER BY Total_Transactions

--Which Regions are experiencing the most unsuccessful transactions
SELECT M.[Industry], count(M.[Industry]) AS Total_Transactions,
SUM(CASE WHEN [TransactionStatus] = 'Approved' THEN 1 ELSE 0 END) AS Approved_Transactions,
SUM(CASE WHEN [TransactionStatus] IN ('Declined','Failed') THEN 1 ELSE 0 END) AS Unsuccesful_Transactions
FROM [dbo].[Merchants$] M
INNER JOIN [dbo].[Transactions$] T
ON M.[MerchantID] = T.[MerchantID]
GROUP BY M.[Industry]
ORDER BY Unsuccesful_Transactions DESC


--number of operational cases that do not get resolved within 24 hours
SELECT COUNT(*) Untimely_Resolution
FROM [dbo].[OperationalCases$]
WHERE [CaseStatus] = 'Resolved'
AND [ResolutionDate] > DATEADD(HOUR, 24, [CaseDate])

--number of operational cases
select Count(*) as number_of_operational_case
from [dbo].[OperationalCases$]

--CUSTOMER CHHURN
--The last Transaction date for each customer
SELECT C.[CustomerID],
MAX(T.[TransactionDate]) AS Last_Transaction_Date
FROM [dbo].[Customers$] C
INNER JOIN [dbo].[Transactions$] T
ON C.[CustomerID] = T.[CustomerID]
GROUP BY C.[CustomerID];

--Find customers who have been inactive for a while given that their last transaction date is less than
--'2026-07-02'

WITH Customer_Activity AS 
(SELECT C.[CustomerID],
MAX(T.[TransactionDate]) AS Last_Transaction_Date
FROM [dbo].[Customers$] C
INNER JOIN [dbo].[Transactions$] T
ON C.[CustomerID] = T.[CustomerID]
GROUP BY C.[CustomerID])

SELECT *
FROM Customer_Activity
WHERE Last_Transaction_Date < '2026-07-02';

--Calculate the customer chhurn rate

--number of inactive customers for the past 90days given that my reporting end date is '30-09-2026'
--number of inactive customers for the past 90days 
WITH Customer_Activity AS (

SELECT [CustomerID], MAX([TransactionDate]) AS Last_Transaction_Date
FROM [dbo].[Transactions$]
GROUP BY [CustomerID]
)
SELECT COUNT(*) AS Total_inactive_Customers
FROM Customer_Activity
WHERE Last_Transaction_Date < '2026-07-02'


--Calculate Customer Churn Rate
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

Microsoft Excel was used to explore the dataset and identify important patterns in customer transactions and payment performance.
Using Pivot Tables, I investigated the following areas:
**Payment Method Analysis**
*Identified the most frequently used payment methods.*
*Compared customer usage across different payment methods.*
*Examined customer preferences in payment channels.*
**Transaction Status & Failure Analysis**
*Analysed the number of customers associated with each transaction status.*
*Examined the distribution of successful, declined and failed transactions.*
*Investigated the reasons recorded for unsuccessful transactions.*
**Regional Performance**
*Compared transaction statuses across geographical regions.*
*Identified regional differences in payment outcomes.*
*Examined where unsuccessful transactions were more prevalent.*
**Customer Type Analysis**
*Examined transaction activity across different customer types.*
*Compared customer transaction behaviour between segments.*
*Identified differences in transaction distribution across customer categories.*
**Customer Label & Transaction Rate Analysis**
*Analysed transaction rates across different customer labels.*
*Compared transaction activity between customer categories.*
*Investigated variations in payment activity across customer segments.*

**Data Visualisation – Excel and Power BI**
Excel and Power BI is used to develop interactive dashboards to communicate key performance indicators, trends and business insights.
Planned dashboard sections:
*Executive Performance Overview.*
*Payment Method & Transaction Performance.*
*Regional & Customer Segment Analysis.*
*Customer Activity & Inactivity.*
*Operational Efficiency & SLA Performance.*
*Customer Complaints & Experience.*

**EXPECTED BUSINESS OUTCOMES**: 
Improve payment approval performance.
Identify payment channels and merchant segments requiring attention.
Detect potential customer inactivity and retention risks.
Improve operational case management and SLA compliance.
Identify recurring customer complaints and service improvement opportunities.
Strengthen data quality and operational performance monitoring.


**Dashboard Overview:** 
![BANK_OPERATIONS](BANK_OPERATIONS_DASHBOARD.png)




