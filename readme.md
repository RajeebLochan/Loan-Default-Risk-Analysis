# Loan Default Risk Analysis Report

## Executive Summary

This report presents a comprehensive analysis of loan default patterns across various borrower demographics and financial profiles. The analysis covers loan data from 2013 to 2018, examining relationships between credit scores, employment types, education levels, and default rates to identify key risk factors and trends.

![Loan Default and Overview](Loan%20Default%20and%20Overview.png)

## Table of Contents
- [Executive Summary](#executive-summary)
- [Dataset Overview](#dataset-overview)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Detailed Analysis](#detailed-analysis)
- [Risk Metrics](#risk-metrics)
- [Recommendations](#recommendations)
- [Technical Implementation](#technical-implementation)
- [Conclusion](#conclusion)

## Dataset Overview

### Data Characteristics
- **Time Period**: 2013 - 2018
- **Total Records**: ~255,000 loan applications
- **Key Variables**: 18 attributes including financial, demographic, and loan-specific features
- **Target Variable**: Default (Binary: Yes/No)

### Data Dictionary

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| LoanID | String | Unique identifier for each loan |
| Age | Integer | Borrower's age at loan origination |
| Income | Numeric | Annual income in USD |
| LoanAmount | Numeric | Total loan amount requested/approved |
| CreditScore | Integer | Credit score (300-850 range) |
| MonthsEmployed | Integer | Months at current employment |
| NumCreditLines | Integer | Number of active credit lines |
| InterestRate | Decimal | Annual percentage rate (APR) |
| LoanTerm | Integer | Loan duration in months |
| DTIRatio | Decimal | Debt-to-Income ratio |
| Education | Categorical | Highest education level completed |
| EmploymentType | Categorical | Employment classification |
| MaritalStatus | Categorical | Marital status |
| HasMortgage | Boolean | Existing mortgage indicator |
| HasDependents | Boolean | Dependents indicator |
| LoanPurpose | Categorical | Primary loan purpose |
| HasCoSigner | Boolean | Co-signer presence indicator |
| Default | Boolean | Loan default indicator |
| LoanDate | Date | Loan origination date |

## Methodology

### Data Processing Pipeline
1. **Data Ingestion**: Raw CSV files imported into Microsoft SQL Server Management Studio
2. **Initial Analysis**: SQL queries for exploratory data analysis
3. **Data Integration**: Connection to Power BI via on-premises data gateway
4. **Data Transformation**: Dataflow creation with type validation and cleaning
5. **Feature Engineering**: Creation of derived columns and calculated measures
6. **Visualization**: Dashboard development in Power BI

### Statistical Approach
- Descriptive statistics for demographic profiling
- Time series analysis for trend identification
- Segmentation analysis by credit risk categories
- Correlation analysis between features and default rates

## Key Findings

### 1. Credit Score Impact
- **Median loan amounts barely change across credit score categories (about $127K-$128K)**
  - High Credit Score: $127,149
  - Medium Credit Score: $127,764
  - Low Credit Score: $128,397
  - Very Low Credit Score: $127,515

### 2. Employment Type Risk Profile
Default rates by employment type reveal significant variations:
- **Unemployed**: 3.39% (highest risk)
- **Full-time**: 2.36% (lowest risk)
- **Part-time**: 3.01%
- **Self-employed**: 2.86%

### 3. Educational Segmentation
Loan distribution by education level:
- **Bachelor's Degree**: 64,366 loans (highest volume)
- **High School**: 63,903 loans
- **Master's Degree**: 63,541 loans
- **PhD**: 63,537 loans

### 4. Temporal Trends
Year-over-year analysis reveals:
- **2016**: Peak default rate at 11.748%
- **2014**: Lowest default rate at 11.502% (2017 close behind at 11.504%)
- **2018**: Recovery with 11.595% default rate

## Detailed Analysis

### Demographic Risk Profiling

![Applicant Demographic & Financial Profile](Applicant%20Demographic%20%26%20Financial%20Profile.png)

#### Age Group Analysis
Average loan amounts by age segment:
- **Adults (20-39)**: $127,901
- **Middle Age Adults (40-59)**: $127,459
- **Senior Citizens (60-69)**: $127,355
- **Teen (18-19)**: $126,674

The inverse relationship between age and loan amount suggests younger borrowers receive slightly higher loan amounts, possibly due to longer repayment horizons.

#### Marital Status Correlation
Analysis indicates minimal variation in average loan amounts across marital status categories, with all segments receiving loans between $127,000-$128,000, suggesting marital status is not a primary factor in loan amount determination.

### Financial Risk Indicators

![Financial Risk Matrix](Financial%20Risk%20Matrix.png)

#### Debt-to-Income Ratio Analysis
The DTI ratio serves as a critical risk indicator, with higher ratios correlating with increased default probability. Implementation of DTI thresholds in underwriting processes recommended.

#### Income Bracket Distribution
- **High Income (>$60,000)**: $22 billion total exposure
- **Medium Income ($30,000-$60,000)**: $7 billion total exposure  
- **Low Income (<$30,000)**: $4 billion total exposure

### Loan Purpose Segmentation
Primary loan purposes identified:
- **Home Purchase**: $6,545M (largest segment)
- **Business**: $6,522M
- **Education**: $6,511M
- **Auto**: $6,501M
- **Other**: $6,498M

## Risk Metrics

### Portfolio Risk Indicators
1. **Overall Default Rate**: 11.6% (2018)
2. **Average Loan Amount**: $127,579
3. **Credit Score Distribution**: Balanced across risk categories
4. **Employment Mix**: 25% full-time employed borrowers (the four employment types are near-equal in size)

### Year-over-Year Performance Metrics
| Year | YoY Loan Amount Change | YoY Default Change | Total Volume |
|------|------------------------|-------------------|--------------|
| 2014 | -1.53% | -2.6% | - |
| 2015 | +1.30% | +2.7% | - |
| 2016 | -0.01% | +0.8% | - |
| 2017 | -1.08% | -2.8% | - |
| 2018 | +1.73% | +1.9% | - |

## Recommendations

### Risk Management Strategies

#### 1. Enhanced Underwriting Criteria
- Implement stricter DTI ratio thresholds (maximum 40%)
- Require minimum employment duration of 12 months
- Adjust credit score requirements based on loan purpose

#### 2. Pricing Optimization
- Risk-based pricing model implementation
- Interest rate adjustments based on composite risk scores
- Premium pricing for high-risk segments (unemployed, low credit scores)

#### 3. Portfolio Diversification
- Maintain balanced exposure across income segments
- Limit concentration in high-risk employment categories
- Geographic diversification to mitigate regional economic risks

### Operational Improvements

#### 1. Early Warning System Development
- Monthly monitoring of payment delays
- Predictive default models using machine learning
- Proactive intervention for at-risk accounts

#### 2. Data Quality Enhancement
- Implement real-time data validation
- Regular credit bureau data refreshes
- Employment verification processes

#### 3. Reporting and Analytics
- Automated risk dashboards for stakeholders
- Monthly cohort performance tracking
- Stress testing scenarios for economic downturns

## Technical Implementation

### Data Architecture
```
Source System (CSV) 
    → SQL Server (Staging)
    → Power BI Gateway (ETL)
    → Power BI Dataflows (Transformation)
    → Power BI Dataset (Modeling)
    → Power BI Reports (Visualization)
```

### Key DAX Measures Implemented

#### Default Rate Calculation
```dax
Default Rate by Year = 
VAR total_loans = CALCULATE(
    COUNTROWS(Loan_default),
    ALLEXCEPT(Loan_default,Loan_default[Year])
)
VAR default = CALCULATE(
    COUNTROWS(FILTER(Loan_default,Loan_default[Default] = TRUE())),
    ALLEXCEPT('Loan_default',Loan_default[Year])
)
RETURN DIVIDE(default,total_loans)*100
```

#### Risk-Adjusted Metrics
```dax
YOY Default Loans Change (%) = 
VAR CurrentYear = YEAR(MAX(Loan_default[Loan_Date_DD_MM_YYYY]))
VAR CurrentYearDefaults = 
    CALCULATE(
        COUNTROWS(Loan_default),
        Loan_default[Default] = TRUE(),
        Loan_default[Year] = CurrentYear
    )
VAR PreviousYearDefaults = 
    CALCULATE(
        COUNTROWS(Loan_default),
        Loan_default[Default] = TRUE(),
        Loan_default[Year] = CurrentYear - 1
    )
RETURN
DIVIDE(
    CurrentYearDefaults - PreviousYearDefaults,
    PreviousYearDefaults,
    0
) * 100
```

### Performance Optimization
- Incremental refresh configuration for large datasets
- Aggregation tables for commonly used metrics
- Query folding optimization in Power Query
- Star schema implementation for efficient modeling

## Conclusion

The analysis reveals several critical insights for loan portfolio management:

1. **Credit score remains the strongest predictor of default risk**, with clear segmentation patterns across score ranges

2. **Employment stability significantly impacts default probability**, with unemployed borrowers presenting 40% higher risk than full-time employees

3. **Temporal patterns indicate cyclical default behavior**, requiring dynamic risk management strategies

4. **Educational background shows limited correlation with default rates**, suggesting other factors drive repayment behavior

### Strategic Implications
Organizations should focus on:
- Implementing dynamic risk-based pricing models
- Enhancing employment verification processes
- Developing predictive default models
- Maintaining disciplined underwriting standards during growth phases

### Future Research Directions
- Machine learning model development for default prediction
- Behavioral analysis of payment patterns
- Economic scenario stress testing
- Customer lifetime value optimization

---

