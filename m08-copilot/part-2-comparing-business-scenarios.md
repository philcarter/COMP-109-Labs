###### [Overview](overview) | [Part 1](part-1-selecting-a-what-if-tool) | Part 2 | [Part 3](part-3-challenging-a-solver-model) | [Part 4](part-4-evaluating-copilot)

### Part 2: Comparing Business Scenarios

Management now wants to compare three named sets of assumptions. Unlike the one- or two-variable data tables in Part 1, these scenarios may change three inputs together.

| Scenario | Selling Price per Unit | Units Sold | Variable Cost per Unit |
|---|---:|---:|---:|
| Conservative | $48 | 80 | $32 |
| Expected | $50 | 120 | $30 |
| Optimistic | $55 | 140 | $30 |

Fixed costs remain $2,000 for every scenario. These figures are fictional assumptions, not forecasts.

#### Step 1: Continue Your Conversation

Enter:

> Use these three fictional business scenarios. Conservative: price $48, 80 units sold, variable cost $32 per unit. Expected: price $50, 120 units sold, variable cost $30 per unit. Optimistic: price $55, 140 units sold, variable cost $30 per unit. Fixed costs remain $2,000 in every scenario. Explain how to organize these inputs in Excel Scenario Manager, which cells would be changing cells and which would be the formula result cell, and how meaningful defined names could help. Show estimated profit for each scenario. Explain how a Scenario Summary report and a Scenario PivotTable report would help management compare the outcomes.

Review the response. Confirm that the same profit formula and the same fixed costs were used in all three cases.

#### Step 2: Challenge the Assumptions

Write your own follow-up prompt asking Copilot to evaluate this additional scenario:

- Selling price remains $50 per unit.
- Sales increase to 140 units.
- Variable cost increases to $36 per unit.
- Fixed costs remain $2,000.

Ask Copilot to compare the new result with the Expected scenario and explain the business implications. Use your own wording, not a copy of the original prompt. Save your prompt for Question 4.

Before accepting the answer, calculate the profit under the new assumptions yourself. The scenario with the highest sales volume is not necessarily the scenario with the highest profit.

#### Step 3: Answer the Questions

**Question 3:** Identify the changing inputs, the fixed assumption, and the result cell. Report the profit for each of the three named scenarios and explain how Scenario Manager's reports could help the manager compare them.

**Question 4:** Include your original follow-up prompt and summarize Copilot's response. What profit did you independently calculate for the additional scenario? Compare it with Expected and explain why higher sales volume does not necessarily mean higher profit.
