###### [Overview](overview) | Part 1 | [Part 2](part-2-challenging-pivottable-calculations) | [Part 3](part-3-validating-measures-and-retrieved-data) | [Part 4](part-4-evaluating-copilot)

### Part 1: Designing a PivotTable Summary

A fictional retailer has six sales transactions. Each record represents one transaction and contains its revenue and associated cost.

| OrderID | Date | Region | Revenue | Cost |
|---|---|---|---:|---:|
| O01 | 1/10/2025 | East | 100 | 50 |
| O02 | 1/10/2025 | West | 900 | 810 |
| O03 | 2/10/2025 | East | 300 | 240 |
| O04 | 2/10/2025 | West | 100 | 60 |
| O05 | 3/10/2025 | East | 600 | 420 |
| O06 | 3/10/2025 | West | 200 | 150 |

The sales manager wants to compare regional revenue, costs, and profitability.

#### Step 1: Open Copilot

Open <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a> and start a new conversation.

#### Step 2: Enter This Prompt

Copy the sales table above and include it with this prompt:

> I am learning standard Excel PivotTables. Using these six fictional sales transactions, recommend a PivotTable layout for comparing revenue and cost by region and month. Identify the Rows, Columns, Values, and Filters areas that would be appropriate for the manager's question. Explain how date grouping, sorting by total revenue, grand totals, and subtotals could improve the report. Explain when I might choose Compact or Tabular layout.
>
> Calculate total revenue for East and West across all three months, and then for January only. Explain what a filtered grand total represents and why displaying or hiding a grand total is different from filtering out records. Do not claim to have created my PivotTable.

Review the recommendation. A manager should know whether a displayed total represents all transactions or only the selected period.

#### Step 3: Verify the Recommendation in Excel

Enter the sales table into A1:E7 on a blank worksheet. Enter real Excel dates, not date strings formatted as text, and enter revenue and cost as numbers.

In F1 enter TransactionMargin. In F2 enter:

`=(D2-E2)/D2`

Copy the formula down through F7 and format the results as percentages. These values will be used in Part 2. All supplied transactions have positive revenue.

1. Select A1:F7 and insert a standard PivotTable on a new worksheet. Do not choose the option to add the data to the Data Model.
2. Put Region in Rows and Revenue and Cost in Values. Check that both values are summarized by Sum.
3. Put Date in Filters. Keep the grand total visible. Make sure all dates are selected.
4. Record revenue for each region and the grand total.
5. Filter Date to January 10, 2025. This includes all January transactions in this sample. If Excel has automatically grouped dates, select January 2025 using the relevant date or month field instead.
6. Record the filtered results, then clear the filter and confirm that the original grand total returns.

Before applying the January filter, independently calculate the expected January revenue from the source table.

| Revenue Measure | All Dates (Excel) | January Only (Expected) | January Only (Excel) |
|---|---:|---:|---:|
| East | | | |
| West | | | |
| Grand Total | | | |

Keep the PivotTable and its source worksheet for the remaining parts of this lab.

#### Step 4: Answer the Questions

**Question 1:** Summarize Copilot's recommended PivotTable design. Explain how grouping dates, sorting by revenue, and showing or hiding totals can help the manager interpret the report.

**Question 2:** Include your completed revenue table. Explain why the grand total changes when January is selected and how clearing the filter helps verify the original result. State which region has the greater revenue across all dates.
