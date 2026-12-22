###### [Overview](#overview) | [Part 1](#part-1-developing-a-formula) | [Part 2](#part-2-improving-formula-recommendations) | Part 3 | [Part 4](#part-4-evaluating-copilot)

### Part 3: Troubleshooting Errors

Not every spreadsheet problem produces an error message. A formula may calculate successfully but return the wrong classification.

#### Step 1: Start a New Copilot Conversation

Enter:

> I am troubleshooting an Excel formula used to identify overtime in a call center staffing worksheet. B2 contains hours worked and E2 contains the overtime threshold of 40. My formula is `=IF(B2>$E$2,"Regular","Overtime")`. Excel accepts it without displaying an error, but I think the results are incorrect. Identify the problem, explain why Excel does not display an error, and provide the corrected formula.

#### Step 2: Ask Copilot to Verify Its Answer

Enter:

> Test your corrected formula using employees who worked 38, 40, and 45 hours. Show the expected result for each in a table. Explain how these cases test the formula.

#### Step 3: Answer the Questions

**Question 5:** What was wrong with the original formula, and how did Copilot correct it?  
**Question 6:** Did Copilot's test results demonstrate that the corrected formula works for these cases? Explain why testing different values is important.

---
