###### [Overview](#overview) | [Part 1](#part-1-planning-a-multi-sheet-summary) | [Part 2](#part-2-improving-the-prompt) | Part 3 | [Part 4](#part-4-evaluating-copilot)

### Part 3: Auditing the Recommendation

A formula may return a number without confirming that all source data is current, complete, or comparable.

#### Step 1: Start a New Copilot Conversation

Enter:

> I need to check a consolidated Excel profit-and-loss report. East has revenue $82,000 and expenses $61,000; Central has revenue $74,000 and expenses $58,000; West has revenue $95,000 and expenses $70,000. The report combines three worksheets. Create a concise audit checklist for verifying the total revenue, total expenses, and profit. Include checks for consistent layouts, missing sheets, changed sheet order, and external workbook links. Do not claim to have inspected my workbook.

#### Step 2: Ask for a Worked Check

Enter:

> Using only the figures I provided, calculate the expected consolidated revenue, expenses, and profit. Show the arithmetic so I can compare it with the formulas in Excel. Explain what these calculations cannot verify about the underlying workbooks.

#### Step 3: Answer the Questions

**Question 5:** Identify three useful verification checks Copilot recommended.  
**Question 6:** Which check would you perform first before trusting the summary, and why?
