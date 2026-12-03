# Customer Data Analysis – Istanbul Shopping Malls

## Project Overview

This project analyses customer shopping behaviour across 10 shopping malls in Istanbul, Turkey, from 2021 to 2023.

The objective is to understand customer purchasing patterns based on gender, age group, product categories and payment methods, and to generate meaningful business insights and recommendations.

The analysis was performed using Power BI Desktop, with data preparation in Power Query and calculations using DAX.

## Project Objectives

- Analyse shopping distribution by gender.
- Identify which gender purchases more products and generates higher revenue.
- Understand customer purchasing behaviour across different age groups.
- Identify the most popular product categories.
- Analyse payment method preferences.
- Examine relationships between payment methods, gender, age groups, product categories and shopping malls.
- Provide actionable business recommendations based on the findings.

## Dataset Information

| Description | Details |
|---|---|
| Dataset | Customer Shopping Transactions |
| Total Records | 99,457 |
| Total Columns | 10 |
| Shopping Malls | 10 |
| Time Period | 2021–2023 |
| Location | Istanbul, Turkey |
| Database | MySQL |
| Database Name | project_customer_segmentation |
| Table Name | customer |

### Dataset Columns

- invoice_no
- customer_id
- gender
- age
- category
- quantity
- price
- payment_method
- invoice_date
- shopping_mall

## Tools and Technologies

- **MySQL:** Source database used to access customer transaction data through the Power BI MySQL connector.
- **Power Query:** Data cleaning, transformation and preparation.
- **DAX:** Creation of calculated measures for business analysis.
- **Power BI Desktop:** Interactive dashboard development and data visualization.

## Data Preparation

The following data preparation activities were performed:

1. Connected Power BI Desktop to the MySQL database.
2. Imported the customer transaction table.
3. Checked for missing values and data errors.
4. Verified invoice numbers for duplicate transactions.
5. Converted the invoice_date column from text to date format using the English (India) locale.
6. Created age groups:
   - 18–25
   - 26–35
   - 36–45
   - 46–55
   - 56+
7. Created Year, Month_Number and Month_Name columns.
8. Prepared the revenue field based on the price column, treating price as the transaction line total to avoid counting quantity twice.

## DAX Measures

The following measures were created:

- **Total Revenue:** Calculates the total revenue.
- **Total Quantity:** Calculates the total number of units sold.
- **Transactions:** Calculates the distinct count of invoice numbers.

## Dashboard Overview

The interactive Power BI dashboard contains:

- 3 KPI cards.
- 13 charts and visualizations.

The dashboard covers:

1. Gender-based shopping analysis.
2. Age-group purchasing analysis.
3. Product category distribution.
4. Category analysis by gender.
5. Category analysis by age group.
6. Payment method distribution.
7. Payment method comparison across gender, age group, product category and shopping malls.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Revenue | 68.55 Million TL |
| Total Quantity | 299K Units |
| Total Transactions | 99K |

## Key Findings and Insights

### 1. Gender Analysis

- Female customers account for 59.81% of transactions.
- Male customers account for 40.19%.
- Female customers purchased approximately 179K units compared with 120K units for male customers.
- Female customers generated approximately 41M TL in revenue, compared with 28M TL for male customers.

**Insight:** Female customers contribute more transactions, units sold and revenue.

### 2. Age Group Analysis

- The 56+ age group recorded the highest transactions, units sold and revenue.
- This group generated approximately 18.2M TL in revenue and purchased around 80K units.
- The 18–25 age group recorded the lowest values.
- The 26–35, 36–45 and 46–55 age groups showed relatively similar purchasing patterns.

**Insight:** The 56+ group is the largest customer segment by total purchasing activity, while younger customers represent an opportunity for further engagement.

### 3. Product Category Analysis

- Clothing is the leading product category, accounting for approximately 35% of transactions.
- Cosmetics and Food & Beverage are the next major categories.
- The category ranking remains similar across gender and age groups.

**Insight:** Clothing is the strongest product category across customer segments.

### 4. Payment Method Analysis

| Payment Method | Transaction Share |
|---|---:|
| Cash | 44.69% |
| Credit Card | 35.12% |
| Debit Card | 20.19% |

**Insight:** Cash is the most frequently used payment method, followed by credit cards and debit cards. Payment preferences remain broadly consistent across gender, age groups, categories and shopping malls.

## Business Recommendations

Based on the analysis, the following recommendations were identified:

1. **Customer Marketing:** Focus campaigns on female customers while introducing targeted offers to increase male customer engagement.
2. **Age-Based Marketing:** Support the 56+ customer segment through loyalty programmes and improve engagement among younger customers through suitable offers.
3. **Product Category Strategy:** Maintain sufficient inventory and promotional space for Clothing, the leading product category.
4. **Category Growth:** Explore targeted promotions and product bundles for Souvenir, Technology and Books.
5. **Payment Strategy:** Maintain a balanced cash and card payment infrastructure.
6. **Consistent Payment Promotions:** Use a common payment strategy across customer segments because payment preferences show no meaningful differences.

## Conclusion

This project demonstrates how customer transaction data can be transformed into meaningful business insights using Power Query, DAX and Power BI.

The analysis identified important purchasing patterns across gender, age groups, product categories and payment methods.

The findings can help businesses understand customer behaviour, improve marketing strategies, optimize product placement and make data-driven business decisions.

## Project Deliverables

The repository includes the following project deliverables:

- Project Analysis Report (PDF)
- Power BI Dashboard File (.pbix)
- Dashboard Screenshot (PNG)
- Project Presentation (PPTX)

## Project Information

**Project Name:** Customer Data Analysis – Istanbul Shopping Malls

**Project Code:** PRDA-05

**Program:** Certified Data Analyst (CDA)

**Tools:** MySQL Connector, Power Query, DAX and Power BI

**Author:** Gopalakrishnan V
