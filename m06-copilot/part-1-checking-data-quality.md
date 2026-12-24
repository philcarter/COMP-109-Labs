###### [Overview](overview) | Part 1 | [Part 2](part-2-refining-a-filter-request) | [Part 3](part-3-evaluating-a-dashboard) | [Part 4](part-4-evaluating-copilot)

### Part 1: Checking Data Quality

**Scenario**

A human resources manager wants to analyze employee salaries and staffing by department. The intended dataset contains one record per employee, with annual salary amounts in US dollars for the same reporting period.

Before calculating statistics or building a dashboard, you need to establish whether the data are reliable.

#### Step 1: Open Microsoft Copilot

Go to <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a> and start a new conversation.

#### Step 2: Enter This Prompt

> I am a beginning Excel student preparing to analyze fictional employee records. Each employee should appear once. Employee ID is the unique identifier. The fields are Employee ID, Employee Name, Department, Hire Date, and Annual Salary.
>
> Recommend five data-quality checks I should perform before sorting, filtering, or building a dashboard. Explain how I could investigate each issue using Excel tools such as conditional formatting, Find & Select, sorting, and Remove Duplicates.
>
> Distinguish repeated field values from duplicate records. Do not assume you have seen my workbook, and do not recommend deleting or inventing records without verifying them.

Review Copilot's recommendations and compare them with the Module 6 lectures.

#### Step 3: Evaluate a Data-Quality Problem

Suppose the manager discovers these three fictional records in a separate example:

| Employee ID | Employee Name | Department | Annual Salary |
| --- | --- | --- | ---: |
| E201 | Alex Morgan | Support | $58,000 |
| E202 | Alex Morgan | Sales | $72,000 |
| E201 | Alex Morgan | Support | $58,000 |

The manager confirms that the first and third rows represent the same employee and that the third row is an accidental duplicate. The second row represents a different employee who happens to have the same name.

Would removing duplicates based only on Employee Name preserve the correct records? Consider what would be appropriate if two records shared the same Employee ID but contained different salaries.

#### Step 4: Answer the Questions

**Question 1:** Identify three data-quality checks Copilot recommended. Briefly explain what each check would help you investigate.

**Question 2:** Explain which record should be removed from the confirmed duplicate example and why Employee Name alone is not a suitable duplicate criterion. What would you do if records with the same Employee ID contained conflicting salaries? Identify the data-quality check you would prioritize before calculating headcount and explain why.

The three-record example is separate from the clean six-record dataset in Part 2.
