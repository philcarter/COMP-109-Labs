###### [Overview](#overview) | Part 1 | [Part 2](#part-2-improving-the-prompt) | [Part 3](#part-3-auditing-the-recommendation) | [Part 4](#part-4-evaluating-copilot)

### Part 1: Planning a Multi-Sheet Summary

**Scenario**

A company has three regional profit-and-loss worksheets in one Excel workbook. The worksheets are named **East**, **Central**, and **West**, in that order, and are next to one another. Each uses the same layout.

| Worksheet | Revenue in B8 | Expenses in B12 |
|---|---:|---:|
| East | $82,000 | $61,000 |
| Central | $74,000 | $58,000 |
| West | $95,000 | $70,000 |

Your manager wants a **Summary** worksheet showing total revenue, total expenses, and profit (revenue minus expenses) for all three regions.

#### Step 1: Open Microsoft Copilot

- Go to <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a>.
- Start a new conversation.

#### Step 2: Enter This Prompt

> I am a college student learning Excel 365/2021. I have three adjacent worksheets named East, Central, and West. Each has revenue in B8 and expenses in B12. Recommend Excel formulas for a Summary worksheet that calculates total revenue, total expenses, and profit across all three regions. Explain your formulas and any assumptions they require.

#### Step 3: Answer the Questions

**Question 1:** What formula or method did Copilot recommend for combining the worksheets?  
**Question 2:** What assumptions must be true for its recommendation to work correctly?
