###### [Overview](overview) | Part 1 | [Part 2](part-2-improving-formula-recommendations) | [Part 3](part-3-troubleshooting-errors) | [Part 4](part-4-evaluating-copilot)

### Part 1: Developing a Formula

**Scenario**

You are helping a company determine whether call center employees worked overtime. For this fictional staffing worksheet, an employee who works more than 40 hours per week is classified as **Overtime**. An employee who works 40 hours or less is classified as **Regular**.

The classification is a simplified business rule for this exercise, not a calculation of overtime pay.

| Row | Column A | Column B | Column C |
| --- | --- | ---: | --- |
| 1 | Employee | Hours Worked | Status |
| 2 | Employee 1 | 42 | |
| 3 | Employee 2 | 38 | |
| 4 | Employee 3 | 45 | |

Before asking Copilot, consider which Excel function from Module 3 could be used to make this decision.

#### Step 1: Open Microsoft Copilot

- Go to <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a>.
- Start a new conversation.

#### Step 2: Enter This Prompt

> I am a college student learning Microsoft Excel. I am creating a staffing worksheet for a customer service call center.
>
> Column B contains weekly hours worked as numbers. The first employee's hours are in B2.
>
> I need a formula in C2 that displays "Overtime" when the employee worked more than 40 hours and "Regular" when the employee worked 40 hours or less.
>
> Use the IF function. Provide the formula and explain its logical test and the two possible results in beginner-friendly terms.

Read Copilot's response. Compare the formula to the business rule.

#### Step 3: Answer the Questions

**Question 1:** What formula did Copilot recommend?

**Question 2:** Explain in your own words how the formula works. What is the logical test, what happens when the test is true or false, and what result should an employee who worked exactly 40 hours receive?
