###### [Overview](overview) | [Part 1](part-1-designing-a-pivottable-summary) | [Part 2](part-2-challenging-pivottable-calculations) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Validating Measures and Retrieved Data

The manager may eventually move the sales data into an Excel Data Model. While standard PivotTables support calculated fields, Data Model PivotTables can use explicit DAX measures instead.

The manager also wants to retrieve a particular regional total in a separate worksheet calculation without depending on the position of the result within a PivotTable.

#### Step 1: Ask Copilot to Compare the Tools

Continue the conversation:

> Suppose the six sales transactions are loaded into an Excel Data Model as a table called Sales, with numeric Revenue and Cost columns. Recommend an explicit DAX measure called Profit Margin that calculates total profit divided by total revenue in the current filter context and safely handles a denominator of zero. Explain why this measure behaves differently from averaging a column of transaction margins. Explain what happens when Region is filtered to East, and what the measure calculates at the grand total.
>
> Distinguish a DAX measure in a Data Model PivotTable from a calculated field in a standard PivotTable. Then explain when GETPIVOTDATA and DSUM would be appropriate to retrieve or independently verify the total revenue for East. Keep the explanation within the supplied data and do not claim to have created or tested my Data Model.

Review the recommendation. A measure uses the records included in its current filter context; a grand total is calculated in its own broader context.

#### Step 2: Retrieve and Verify a PivotTable Result

Use your existing standard PivotTable with all dates and both regions visible.

On the PivotTable worksheet, select an empty cell outside the PivotTable. Type an equals sign, then click the East revenue total in the PivotTable and press Enter. Excel can generate a GETPIVOTDATA formula automatically if Generate GetPivotData is enabled.

If Excel generates only a direct cell reference, enter GETPIVOTDATA manually using this pattern:

`=GETPIVOTDATA("Sum of Revenue", anchor_cell,"Region","East")`

Replace anchor_cell with an actual cell reference inside your PivotTable (for example, $A$3 if A3 is inside it). Use the actual displayed Revenue value-field name if it differs from Sum of Revenue.

Record the formula and the value it returns. GETPIVOTDATA retrieves a particular summary from a PivotTable using field and item names rather than relying only on the current location of the displayed number.

Next, go to the source worksheet. Enter the following criteria range:

| Cell | Value |
|---|---|
| H1 | Region |
| H2 | East |

In H4, enter:

`=DSUM(A1:F7,"Revenue",H1:H2)`

Confirm that the criteria heading matches the source header exactly. This database function sums revenue for records meeting the criteria without relying on the PivotTable.

Record and compare the results:

| Verification | East Revenue |
|---|---:|
| GETPIVOTDATA from the all-date PivotTable | |
| DSUM from the original source table | |

Now sort the PivotTable regions by revenue, from largest to smallest. Confirm that GETPIVOTDATA still retrieves the East total as long as East remains available in the PivotTable and the reference points inside it.

Finally, consider what would happen if you filtered the PivotTable to January only without changing the DSUM criteria. Would the functions still answer the same question? You may test this by repeating the January filter from Part 1. Clear the filter afterward.

#### Step 3: Answer the Questions

**Question 5:** Report the recommended DAX measure and explain how it uses aggregated revenue and cost. State what its result should be for East and the grand total using all dates (use Part 2 to check). Explain why a Data Model measure is different from a standard calculated field. You do not need to create a measure in Excel.

**Question 6:** Include your GETPIVOTDATA formula, the completed verification table, and what happened after sorting the PivotTable. Explain why GETPIVOTDATA and DSUM could produce different answers if a date filter were applied to the PivotTable but not included in the DSUM criteria.

You do not need to submit your practice workbook.
