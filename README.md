# Bank Churn Analysis 

## Table of Contents

-[Project Overview](#project-overview)

-[Data Sources](#data-sources)

-[Tools Used](#tools-used)

-[Data Cleaning and Preparation](#data-cleaning-and-preparation)

-[Business Questions](#business-questions)

-[Data Analysis & Dashboard](data-analysis-&-dashboard)

-[Results & Findings](results-&-findings)

-[Recommendations](#recommendations)


### Project Overview

This project focuses on analyzing customer churn in the banking across 3 regions using power BI.
The main objective is to understand customer behavior, identify patterns associated with  customer churn, and provide actionable business insights that can help the bank improve customer retention and reduce customer loss.

### Data Sources 

Churn Data: The primary dataset used for this analysis is the "Bank Customer Churn Prediction.csv" file, containing detailed information about customer profiles and banking behaviors, which will be used to identify key drivers of churn and segment at-risk customers.

### Tools Used

- Power Query - Data cleaning and transformation
- Power BI - Data visualization and interactive dashboard development.
- DAX - Creating  measures and calculating key performance indicators.

### Data Cleaning and Preparation

The dataset was prepared using power query through several data cleaning and transformation steps.
Key activities included:

1- Data Type Correction:
 Changed columns to their appropriate data types for accurate calculations and filtering.

2- Duplicate Check:
Checked for duplicate records to avoid misleading insights and ensure data integrity.

3- Activity Column Transformation:
Converted the Activity column from numeric to text to change its values (0 - 1) to (Active - Inactive) for clearer, more readable insights using Replace By feature.

4- Churn Status Transformation:
Converted the churn status column  from whole numbers to text also to change its value from (0 - 1) to (Churned - Not Churned).

5- Categorization:
Created categories for Age, Credit Score, and Balance using the conditional column feature to enable better analysis and segmentation.

6- Reference Tables for sorting:
Created separate reference tables for:( Age Groups - Balance Groups - Credit Groups). These Tables allow sorting categories in ascending/descending order, and their columns were ordered in a clear, logical way for reporting.

### Business Questions

The analysis aims to answer the following questions:

1- What is the overall customer churn rate?

2- How does churn vary across different age groups?

3- Is there a relationship between customer activity status and churn?

4- Does credit score have an association with customer churn?

5- How does account balance relate to customer churn?

6- Which countries have the highest customer churn rates?

7- Does credit card ownership influence customer retention?

8- How does the number of product owned relate to customer churn?

9- Are there noticeable differences in churn behavior between male and female customers?

### Data Analysis & Dashboard
Included some interesting DAX functions

```PowerBI
Customers = COUNT(Customer Data'[Customer ID])
Churn Rate = DIVIDE([Customer Lost], [Customers])
Customers Lost = CALCULATE(COUNT('Customer Data'[Churn Status]), 'Customer Data'[Churn Status] = "Churned")
Churned Not Owned & Inactive Customers = CALCULATE(COUNT('Customer Data'[Credit Card Status]), 'Customer Data'[Credit Card Status]="Not Owned", 'Customer Data'[Activity Status]= "Inactive", 'Customer Data'[Churn Status]="Churned")
New Churn Rate = 
   VAR TotalCustomers = [Customers]
   VAR CurrentChurned = [Customers Lost]
   VAR TargetChurned = [Not owened and inactive]
/// What if we convinced 50% of these customers 
   VAR SavedCustomers = TargetChurned * 0.50
   VAR NewChurnedTotal = CurrentChurned - SavedCustomers 
   RETURN DIVIDE(NewChurnedTotal, TotalCustomers)
```

The dashboard includes: 

- Customer Overview: Total customer count and customer distribution by gender, country, and other characteristics.
- Activity Analysis: Active and inactive customer distribution.
- Credit Card Analysis: Customer distribution based on credit card ownership.
- Product Analysis: Customer distribution by banking products.
- Churn Analysis: Churn rate across age groups, credit score ranges , and account balance categories.
- Interactive Filtering: Dynamic slicers to explore churned and non-churned customers and analyze different customer segments.

### Results & Findings 

The analysis results are summarized as follows:

1- Age Group Analysis: Customers aged between 51 and 60 exhibit the highest churn rate, indicating that this age segment may require targeted customer retention strategies.

2- Credit Score Analysis: Customers with lower credit scores tend to have higher churn rates compared to customers with higher credit scores.

3- Gender Analysis: Female customers demonstrate a higher churn rate than male customers.

4- Customer Activity Analysis: Inactive customers have a higher churn rate than active customers, highlighting the importance of customer engagement in retention.

5- Geographical Analysis: Germany records the highest customer churn rate among all analyzed countries, suggesting a need for further investigation into country-specific customer behavior.

6- High-Value Male Customer Segment: When filtering by gender, male customers with account balances exceeding 200K show the highest churn rate among male balance segments. This is a particularly important finding because it highlights potential customer loss within a high-balance segment.

7- Mid-Tier Female Customer Segment: When filtering by gender, female customers with account balances between 1K and 10K show the highest churn rate among female balance segments, identifying a specific customer group that may benefit from targeted retention initiatives.

### Recommendations

Based on the analysis the following actions are recommended:

1- The data reveals that Germany has the highest overall churn rate, which is particularly alarming among high-value customers (Balance: 100K - 200K). To prevent the loss if these high value deposits, the bank should introduce exclusive wealth management perks (e.g., higher interest rates on deposits or premium credit card benefits) tailored specifically for this segment in the German market.

2- The analysis identified a high-risk customer segment consisting of 360 customers(3.6% of the total customer base) who are inactive, do not own a credit card, and have already churned.


Proposed Strategy:

Implement a targeted Customer Reactivation Campaign focusing on these former customers through personalized credit card offers, incentives and engagement initiatives to encourage them to resume their banking relationship.


Scenario Analysis - 50% Reactivation Rate:

Assuming a successful reactivation rate of 50%, the campaign could potentially recover 180 customers.


Projected Business Impact:

- Current Total Customers: 10,000
- Current Churned Customers: 2,037
- Current Churn Rate: 20.37%
- Potentially Reactivated Customers: 180
- Projected Churned Customers: 1857
- Projected Churn Rate: 18.57%
  

Expected Outcome:

Successfully reactivating 180 customers could reduce the overall churn rate by 1.8 percentage points, from 20.37% to 18.57%, representing an 8.84% relative reduction in customer churn. 


Business Value:

This scenario demonstrates how targeted customer segmentation can help identify specific reactivation opportunities and support data-driven retention strategies with measurable potential business impact.

*Note: The 50% reactivation rate is a hypothetical assumption used for scenario analysis, not an actual campaign result*

3- Develop personalized retention strategies for customers aged 51-60.

4- Prioritize relationship management and personalized banking services for male customers with balances exceeding 200K. 

5- Design targeted retention campaigns for female customers with balances between 1K and 10K

6- Investigate the factors contributing to higher churn among customers with lower credit scores.

  













