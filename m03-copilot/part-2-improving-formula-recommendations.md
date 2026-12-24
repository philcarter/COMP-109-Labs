###### [Overview](overview) | [Part 1](part-1-developing-a-formula) | Part 2 | [Part 3](part-3-troubleshooting-errors) | [Part 4](part-4-evaluating-copilot)

### Part 2: Improving Formula Recommendations

In Module 2, you learned that AI needs specific requirements. When developing Excel formulas, you must also communicate how the formula will be used.

A formula that works in one cell may not work correctly when copied to other cells. Relative and absolute cell references help us control this behavior.

#### Step 1: Continue Your Conversation

Enter:

> I need to copy this formula from C2 down column C for 100 employees using AutoFill. Explain whether the hours-worked reference should be relative or absolute. Show the formulas in C2 and C3 and explain what happens to the references when the formula is copied.

#### Step 2: Introduce a New Requirement

The manager wants to store the overtime threshold in one input cell rather than hard-code the number 40 into every formula.

Cell E1 contains the label **Overtime Threshold (Hours)**, and cell E2 contains **40**.

Enter:

> The overtime threshold is now stored in cell E2. Modify the formula so it references E2 instead of using the number 40 directly.
>
> The hours-worked reference must update for each employee, but the threshold must always refer to E2 when the formula is copied. Use the IF function and keep the same business rule.
>
> Show the formulas for C2 and C3 and explain why each reference is relative or absolute.

Compare the recommendations with the formula from Part 1.

#### Step 3: Answer the Questions

**Question 3:** How did Copilot modify the formula after you introduced E2? Include the formulas for C2 and C3.

**Question 4:** Explain why the hours-worked reference should change when the formula is copied, while the threshold reference should remain fixed. How does storing the threshold in one cell make the worksheet easier to maintain or use for what-if analysis?
