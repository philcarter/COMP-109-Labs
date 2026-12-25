###### [Overview](overview) | [Part 1](part-1-designing-a-pivottable-summary) | Part 2 | [Part 3](part-3-validating-measures-and-retrieved-data) | [Part 4](part-4-evaluating-copilot)

### Part 2: Challenging PivotTable Calculations

The manager now wants to compare profitability using profit margin. The company defines profit for this lab as revenue minus the supplied cost.

There are two different calculations that may be labeled “average margin”:

- Average of transaction margins: each transaction's percentage receives equal weight.
- Overall profit margin: total profit divided by total revenue, so larger sales contribute more to the result.

The manager specifically wants overall profit margin.

#### Step 1: Challenge an AI Recommendation

Continue your conversation and enter:

> The manager wants overall profit margin by region and for the whole company. A colleague recommends adding the TransactionMargin column to Values in a standard PivotTable and choosing Average. Check whether this calculates the same result as (total revenue minus total cost) divided by total revenue. Using the six transactions, show both calculations for East, West, and the grand total. Explain when each calculation is meaningful.

Write your own follow-up prompt asking Copilot to justify which calculation matches the manager's stated definition and to explain how the grand total should be calculated. Ask it to identify a possible misleading interpretation if the two calculations are labeled identically.

Save your original prompt for Question 3.

#### Step 2: Verify Both Calculations in Excel

Return to the standard PivotTable from Part 1. Clear the Date filter.

1. Add TransactionMargin to Values. In Value Field Settings select Average and display it as a percentage.
2. Record the average transaction margin for each region and the grand total.
3. Using the Sum of Revenue and Sum of Cost totals visible in the PivotTable, independently calculate overall margin for East, West, and the grand total. Apply the formula `(Total Revenue - Total Cost) / Total Revenue` using references to the relevant summary cells in ordinary worksheet cells outside the PivotTable. Format as percentages with two decimal places.

Complete this table:

| Region | Average of Transaction Margins | Overall Profit Margin |
|---|---:|---:|
| East | | |
| West | | |
| Grand Total | | |

Compare the results. Do not average the two regional overall margins to obtain the company-wide margin; use the company's combined revenue and cost.

#### Step 3: Ask About Calculated Fields and Report Maintenance

Enter:

> For this standard PivotTable, recommend a calculated field for Profit using Revenue and Cost. Explain how a calculated field differs from a calculated item within a field such as Region, and whether a hypothetical calculated item combining East and West might interfere with interpreting totals if the original regions also remain visible. Explain how a PivotTable conditional format could highlight low margins without changing their values. If the source transactions change, explain why the PivotTable should be refreshed and what a shared PivotTable cache means for related standard PivotTables. Distinguish calculations and grouping that may be shared from independent reporting layouts and filters.

Review Copilot's advice. You do not need to insert a calculated field or item, create a conditional format, or change the cache for this lab.

#### Step 4: Answer the Questions

**Question 3:** Include your original follow-up prompt and completed margin comparison table. Explain why the results differ and which calculation matches management's definition. Explain how the company-wide margin must be calculated.

**Question 4:** Report Copilot's recommended calculated field for Profit and explain the difference between a calculated field and a calculated item. Identify one appropriate conditional formatting choice and one refresh or shared-cache consideration that would help maintain an accurate report.
