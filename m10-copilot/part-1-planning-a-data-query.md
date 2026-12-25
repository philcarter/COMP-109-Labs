###### [Overview](overview) | Part 1 | [Part 2](part-2-validating-data-model-relationships) | [Part 3](part-3-evaluating-geographic-reports) | [Part 4](part-4-evaluating-copilot)

### Part 1: Planning a Data Query

A fictional retailer receives monthly sales transactions in a CSV file. The file contains the following sample. Each legitimate transaction has one unique TransactionID. An identical repeated transaction is an accidental duplicate, not an additional sale.

```csv
TransactionID,Date,StoreID,Revenue
T01,2025-01-10,S01,100
T02,2025-01-20,S02,200
T03,2025-02-05,S01,150
T04,2025-02-12,S03,250
T05,2025-03-08,S02,300
T06,2025-03-15,S03,350
T07,2025-03-20,S04,50
T04,2025-02-12,S03,250
```

The manager wants to import the records, clean the data, summarize monthly revenue, and investigate the sales trend.

#### Step 1: Open Copilot

Open <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a> and start a new conversation.

#### Step 2: Enter This Prompt

Copy the CSV block above and include it with this prompt:

> I am learning Excel Power Query (Query Editor). This fictional CSV contains sales transactions. Each legitimate TransactionID is unique; an identical repeated transaction is an accidental duplicate. Recommend a repeatable query to import the CSV, assign appropriate data types, identify and remove the exact duplicate, and retain the cleaned transaction-level records for use in an Excel Data Model.
>
> Explain how to create a separate monthly summary from the cleaned query using Group By and Sum of Revenue without losing the transaction-level detail. Identify the checks I should make before and after the transformation, including record counts and total revenue. Explain what will happen when the CSV receives additional transactions and the query is refreshed. If two rows have the same transaction ID but different values, explain why they should be investigated rather than silently deleted.
>
> Use only these records and do not claim to have imported or transformed an actual file.

Review the recommendation. The goal is to plan a query that can be applied consistently to future source data, not just to correct the eight rows manually.

#### Step 3: Challenge the Forecast

Continue:

> Using the cleaned records, calculate monthly revenue for January, February, and March 2025. Recommend a chart and explain whether a linear trendline or a Forecast Sheet could be useful. There are only three months of history. Explain what that limitation means for estimating future sales, whether annual seasonality can be established, and how to distinguish estimates from actual sales.

Independently count the records and add the revenue before and after removing the exact duplicate. Then calculate the three monthly totals. Compare your answers with Copilot's.

#### Step 4: Answer the Questions

**Question 1:** Describe at least three useful Power Query steps Copilot recommended, including how to handle the duplicate and data types. Report the record count and total revenue before and after cleaning. Explain why retaining the cleaned transaction-level query and refreshing it is useful.

**Question 2:** Report the three monthly revenue totals and Copilot's chart or forecasting recommendation. Explain why an apparent upward trend does not establish that sales will continue growing, and why three months are insufficient to establish annual seasonality.
