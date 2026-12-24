###### [Overview](overview) | [Part 1](part-1-planning-a-multi-sheet-summary) | [Part 2](part-2-improving-the-prompt) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Auditing the Recommendation

A formula can calculate successfully without confirming that the source figures are complete, current, or even intended for the report.

As in Module 3, you will independently establish expected results and compare them with the actual results in Excel. This time, you will also test whether a change to the workbook structure affects the summary.

#### Step 1: Develop an Audit Checklist

Continue the conversation from Part 2. Write your own follow-up prompt asking Copilot to develop a concise audit checklist for the company's report.

Supply the relevant worksheet names, cell locations, and the requirement that the report include actual results only. Ask Copilot to identify what you would need to inspect yourself rather than claiming to have inspected a workbook it cannot see.

For example, you might ask about:

- Whether the correct worksheets are included in the calculation.
- Whether the same cells, reporting periods, and units are used across the regional sheets.
- Whether the summarized amounts reconcile with source data.
- Whether an external source could be missing or outdated if the future reporting arrangement is adopted.
- Whether names refer to the correct cells and have the intended scope.

Write an original prompt rather than copying the suggestions word for word.

#### Step 2: Calculate Expected Results Independently

Before using Excel or asking AI to calculate the totals, add the regional revenue figures and expenses from Part 1 yourself. Subtract total expenses from total revenue to calculate profit.

Record the three expected totals. These are your independent answers for the actual-results report.

#### Step 3: Create a Small Practice Workbook

Create a blank workbook. Name four worksheets **Summary**, **East**, **Central**, and **West**, in that order.

- On East, Central, and West, enter the label Revenue in A8 and Expenses in A12. Enter the corresponding numeric amounts from Part 1 in B8 and B12.
- To save time, you may copy the first regional worksheet to create the remaining sheets. Make sure any worksheet grouping has been removed before entering different regional amounts.
- On Summary, enter the row labels Total Revenue, Total Expenses, and Profit in A2:A4.
- Enter the heading **3-D References** in B1 and **Explicit References** in C1.
- In B2 and B3, enter the 3-D SUM formulas from Part 1. In B4, subtract B3 from B2.
- In C2 and C3, enter the explicit-sheet SUM formulas from Part 2. In C4, subtract C3 from C2.

Check the six calculated amounts against your independent totals. If the results differ, investigate the worksheet names, cell values, or formulas and correct the discrepancy before continuing.

#### Step 4: Test a Change to the Workbook Structure

Predict what will happen to each summary approach if an unrelated Forecast worksheet is inserted inside the 3-D reference.

Insert a new worksheet named **Forecast** directly between Central and West so the tabs are now:

**Summary | East | Central | Forecast | West**

On Forecast, enter Revenue in A8 and Expenses in A12. Enter 10000 in B8 and 4000 in B12. These are fictional forecast amounts for the test, not additional actual regional amounts.

Return to Summary and observe both sets of results. Do not edit either set of summary formulas.

Record the results in this table:

| Measure | Independently Expected Actual Total | 3-D: Before | Explicit: Before | 3-D: After | Explicit: After |
| --- | ---: | ---: | ---: | ---: | ---: |
| Revenue | | | | | |
| Expenses | | | | | |
| Profit | | | | | |

Remember that the intended actual results have not changed. Explain whether either formula approach now includes data that should not be in the report.

Use the practice workbook only. You do not need to create external links or change security settings.

#### Step 5: Answer the Questions

**Question 5:** Include your original follow-up prompt. Identify three useful audit checks Copilot recommended, and explain which check you would perform first and why.

**Question 6:** Include your completed test table. Compare the two approaches before and after the insertion. Which approach continues to meet the requirement to include only the three regions' actual results? Explain why the other approach can produce a plausible but incorrect financial summary without an Excel error message.

You do not need to submit your practice workbook.
