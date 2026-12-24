###### [Overview](overview) | [Part 1](part-1-checking-data-quality) | Part 2 | [Part 3](part-3-evaluating-a-dashboard) | [Part 4](part-4-evaluating-copilot)

### Part 2: Refining a Filter Request

The manager has supplied the following clean, fictional employment dataset. Each Employee ID represents a different employee, and each salary is a numeric annual amount in US dollars.

| Employee ID | Department | Annual Salary |
| --- | --- | ---: |
| E101 | Support | $58,000 |
| E102 | Support | $64,000 |
| E103 | Sales | $72,000 |
| E104 | Support | $60,000 |
| E105 | Support | $67,000 |
| E106 | Sales | $59,000 |

#### Step 1: Ask a Vague Question

Start a new Copilot conversation and enter:

> Which employees are highly paid?

Notice what information Copilot needs to provide a meaningful answer. A term such as "highly paid" does not identify a specific threshold or population.

#### Step 2: Improve the Prompt

Enter:

> Use only the following fictional employment dataset:
>
> - E101, Support, $58,000
> - E102, Support, $64,000
> - E103, Sales, $72,000
> - E104, Support, $60,000
> - E105, Support, $67,000
> - E106, Sales, $59,000
>
> Identify employees in the Support department whose annual salary is strictly greater than $60,000. An employee must meet both conditions (AND).
>
> List the matching employee IDs, explain why exactly $60,000 is excluded, and describe how I could apply the two filters to an Excel table. Do not invent additional records.

Read Copilot's response carefully.

#### Step 3: Verify the Filter in Excel

Before applying the filter, determine the matching IDs yourself from the six supplied records.

Create a blank worksheet and enter the six records with their headings in A1:C7. Enter salary amounts as numbers (for example, 58000) and apply Currency formatting.

1. Select A1:C7 and use **Insert > Table**. Make sure the table has headers.
2. On the Table Design tab, name the table **Employees**.
3. Filter the Department column to Support.
4. Apply a Number Filter to Annual Salary: **Greater Than** 60000.
5. Record the visible employee IDs and their count. Compare them with your own prediction and Copilot's answer.

Do not delete the filtered-out records. Filtering changes the displayed population, not the underlying data.

#### Step 4: Change the Analytical Requirement

The manager now asks a different question: which employees are in Support **OR** earn more than $60,000? Either condition is sufficient.

Enter:

> Change the previous AND condition to OR: an employee qualifies if they are in Support or earn more than $60,000, including employees who meet both conditions. List the employee IDs once each. Show how I could represent these two alternatives in an Excel Advanced Filter criteria range.

Examine the response and identify the matching IDs yourself. Ordinary filters applied to two different columns together impose AND logic. In an Advanced Filter criteria range, conditions on different rows represent alternatives (OR). You do not need to create the Advanced Filter in Excel for this lab.

Keep the original AND filter on your Employees table for Part 3.

#### Step 5: Answer the Questions

**Question 3:** Which employee IDs did Copilot identify for the AND condition? Report the IDs and count you independently verified in Excel. Did the results agree? Explain any discrepancy.

**Question 4:** Explain how specifying the department, threshold, and logical condition improved the original vague prompt. Which employee IDs satisfy the OR condition, and why is E104 excluded by the AND condition but included by the OR condition?
