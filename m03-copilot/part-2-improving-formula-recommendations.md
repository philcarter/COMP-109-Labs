###### [Overview](#overview) | [Part 1](#part-1-developing-a-formula) | Part 2 | [Part 3](#part-3-troubleshooting-errors) | [Part 4](#part-4-evaluating-copilot)

### Part 2: Improving Formula Recommendations

Good prompts include the cell references and explain how a formula will be used.

#### Step 1: Continue Your Conversation

Enter:

> I need to copy this formula down column C for 100 employees. Explain whether it should use relative or absolute cell references. Show the formulas for C2 and C3 and explain what happens to the references when I copy the formula down.

#### Step 2: Introduce a New Requirement

The manager wants the overtime threshold stored in **E2**, which contains **40**, rather than entered directly into every formula.

Enter:

> The overtime threshold is now stored in cell E2. Modify the formula so it references E2 instead of using the number 40 directly. The formula must work correctly when copied down column C. Explain which references should be relative and which should be absolute.

#### Step 3: Answer the Questions

**Question 3:** How did Copilot modify the formula when you introduced E2? Include the formula.  
**Question 4:** Why is using an absolute reference important in this situation?

---
