###### [Overview](overview) | [Part 1](part-1-checking-data-quality) | [Part 2](part-2-refining-a-filter-request) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Evaluating a Dashboard

Your manager wants a simple interactive dashboard that summarizes the selected workforce population without displaying individual salaries.

A dashboard may contain summary statistics, charts, and slicers. These elements should answer relevant questions and consistently reflect the selected records.

#### Step 1: Ask for a Dashboard Design

Continue the conversation from Part 2 and enter:

> Imagine a larger Excel table named Employees, with one record per employee and the fields Employee ID, Department, and Annual Salary. Recommend a simple HR dashboard with no more than three metrics or charts and one useful slicer or filter.
>
> Explain the business question each element answers. Include headcount and average annual salary for the currently visible employees. Recommend Excel formulas using SUBTOTAL and structured references so these two metrics respond when the table is filtered.
>
> Keep the design readable. Do not display individual employee salaries in the dashboard. Use only the fictional data already supplied for any examples.

Review Copilot's response.

#### Step 2: Challenge the Recommendation

Write your own follow-up prompt asking Copilot to critique its proposed dashboard. Consider:

- Whether the denominator for average salary is the entire workforce or only the filtered employees.
- Whether comparing departments with different job types could mislead the reader.
- Whether a filter that produces a group of one or very few employees could expose private salary information.
- Whether the dashboard clearly identifies the current selection.

Ask for a specific improvement. Write an original prompt instead of copying these suggestions word for word.

#### Step 3: Independently Verify the Dashboard Metrics

Use the Employees table from Part 2. Create a small summary area on a separate worksheet named Dashboard, so the summary remains visible when rows in the Employees table are filtered.

In A1:B5, enter the following labels and formulas:

| Cell | Contents |
| --- | --- |
| A1 | Metric |
| B1 | Result |
| A2 | All-Record Headcount |
| B2 | `=COUNTA(Employees[Employee ID])` |
| A3 | Visible Headcount |
| B3 | `=SUBTOTAL(103,Employees[Employee ID])` |
| A4 | All-Record Average Salary |
| B4 | `=AVERAGE(Employees[Annual Salary])` |
| A5 | Visible Average Salary |
| B5 | `=SUBTOTAL(101,Employees[Annual Salary])` |

Format the two salary results as Currency with two decimal places.

The formulas in this exercise are an independent reference against which you can compare Copilot's recommendations. COUNTA counts nonempty IDs; SUBTOTAL with 103 counts nonempty IDs in visible rows. SUBTOTAL with 101 calculates the average of numeric values in visible rows. The ordinary COUNTA and AVERAGE formulas still include filtered-out records.

Before checking the formulas, calculate the expected headcount and average salary from the fictional source records for both of these filter states:

- **All employees:** Clear the Department and Annual Salary filters.
- **Filtered employees:** Apply Department = Support AND Annual Salary > $60,000, as in Part 2.

Record the actual Excel results for each state in this table:

| Filter State | Your Expected Visible Headcount | Your Expected Visible Average Salary | Excel COUNTA | Excel SUBTOTAL(103) | Excel AVERAGE | Excel SUBTOTAL(101) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| All employees | | | | | | |
| Support AND salary > $60,000 | | | | | | |

You can use normal Excel Table filter buttons for this test. A Department slicer is a useful optional interface for the department filter, but it is not required for the lab. A full graphical dashboard is also not required.

#### Step 4: Answer the Questions

**Question 5:** Identify two useful dashboard elements from Copilot's recommendation. For each, explain which business question it answers.

**Question 6:** Include your original follow-up prompt, the completed test table, and one improvement you would make to the dashboard after reviewing Copilot's advice. Explain why a filtered dashboard should use the appropriate filter-responsive calculation rather than accidentally presenting an all-record statistic. Consider whether displaying a salary statistic for a very small group could create a privacy problem.

You do not need to submit your practice workbook.
