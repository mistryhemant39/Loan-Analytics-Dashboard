# Bank Loan Analytics Dashboard

An interactive Power BI dashboard that analyzes the performance of 38,576 loans issued in 2021.

**Tools:** Power BI, Power Query, DAX, Excel

<!-- Add screenshots: upload overview.png and summary.png to the repository, then remove these comment markers.
## Dashboard preview

![Overview page](overview.png)
![Summary page](summary.png)
-->

## Problem statement

- Analyze loan portfolio performance and lending operations
- Track good and bad loans
- Monitor funded amount, repayments, interest rate and debt-to-income (DTI) ratio
- Build an interactive dashboard that provides portfolio insights

## Process

1. Loaded the Excel data into Power BI.
2. Set data types and standardized the loan purpose text in Power Query.
3. Added a conditional column to classify each loan:
   - **Good:** Fully Paid or Current
   - **Bad:** all other statuses (Charged Off in this data)
4. Wrote DAX measures for the KPIs and the good and bad loan percentages.
5. Built the report pages with slicers and a reset button.

Example measure:

```DAX
Bad Loan % = DIVIDE([Bad Loan Application], [Total Loan Application])
```

## Dashboard

The report has two pages, **Overview** and **Summary**, with filters for grade and purpose.

| Visual | Shows |
|---|---|
| KPI cards | Key portfolio figures |
| Line chart | Monthly loan applications |
| Donut charts | Loan term, good and bad loans |
| Bar chart | Home ownership |
| Treemap | Loan purpose |
| Column charts | Comparison by loan status |

## Key figures

| KPI | Value |
|---|---|
| Total loan applications | 38,576 |
| Total funded amount | $435.8M |
| Total amount received | $473.1M |
| Average interest rate | 12.05% |
| Average DTI ratio | 13.33% |
| Good loans | 86.18% (33,243) |
| Bad loans | 13.82% (5,333) |

## Insights

- Monthly applications grew 85% from January to December, and monthly funded amount grew 116%.
- Charged-off loans were funded with $65.5M and repaid $37.3M, a gap of $28.2M.
- 60-month loans had a charge-off rate of 22.3%, compared with 10.7% for 36-month loans.
- Charge-off rate rose with each grade, from 5.7% (A) to 31.3% (G).
- Debt consolidation was the most common purpose (47% of loans).
- Small business loans had the highest charge-off rate by purpose (25.6%).
- Renters (48%) and mortgage holders (45%) made up most borrowers.

## Recommendations

- Review approval criteria for 60-month and lower-grade loans.
- Apply additional checks to small business loans.
- Monitor charge-off rate by segment as well as for the whole portfolio.

## Limitations

- The data contains issued loans only, so approval and rejection rates cannot be measured.
- Amount received minus amount funded is not profit, as it excludes the lender's costs.
- Current loans are counted as good but could still default.

## How to open

Download `Bank Loan Analytics Dashboard.pbix` and open it in Power BI Desktop.

