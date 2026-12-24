###### [Overview](overview) | [Part 1](part-1-developing-a-formula) | [Part 2](part-2-improving-formula-recommendations) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Troubleshooting Errors

Not every spreadsheet problem produces an error message. A formula may calculate successfully but produce an incorrect result. This is a logic error.

As discussed in the Module 3 lecture, an effective way to identify logic errors is to test a formula using values for which you already know the expected results.

#### Step 1: Investigate the Problem

Start a new Copilot conversation and enter:

> I am troubleshooting an Excel formula used to classify weekly hours in a call center staffing worksheet.
>
> B2 contains hours worked and E2 contains an overtime threshold of 40. Hours greater than the threshold should display "Overtime"; hours equal to or below the threshold should display "Regular".
>
> My formula is `=IF(B2>$E$2,"Regular","Overtime")`. Excel accepts it, but I think the results are incorrect.
>
> Identify the logic error, explain why Excel does not display an error message, and provide the corrected formula. The formula must work when copied down column C.

#### Step 2: Predict and Test the Results

Before asking Copilot to verify the formula, determine the expected classifications yourself based on the business rule.

Create a small practice worksheet in Excel using the layout from Part 1, with these test values in B2:B4:

- 38 hours (below the threshold)
- 40 hours (exactly at the threshold)
- 45 hours (above the threshold)

Enter 40 in E2. Enter the corrected AI-generated formula in C2 and use AutoFill to copy it to C3 and C4.

Compare Excel's actual results with your predicted results. If they differ, investigate and correct the formula before continuing.

| Hours Worked | Your Predicted Result | Actual Excel Result |
| ---: | --- | --- |
| 38 | | |
| 40 | | |
| 45 | | |

#### Step 3: Ask a Follow-Up Question

Write your own follow-up prompt asking Copilot to test the formula with these inputs and explain why the exact threshold matters. Include the business rule, the test values, and the formula you want tested if needed.

Compare Copilot's response with your independent Excel results.

Then perform a simple what-if analysis: predict what will happen when E2 changes from 40 to 38, change only E2, and observe the results in C2:C4. Do not edit the individual formulas. (The threshold change is hypothetical for the purpose of testing the workbook.)

#### Step 4: Answer the Questions

**Question 5:** What was wrong with the original formula? Explain why Excel accepted it, and include Copilot's corrected formula.

**Question 6:** Include your completed test table, your original follow-up prompt, and a brief comparison of Copilot's response with your Excel results. What did you observe after changing E2 to 38? Explain why testing values below, at, and above a threshold is important.

You do not need to submit your practice workbook.
