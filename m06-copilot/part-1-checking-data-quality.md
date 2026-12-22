###### [Overview](overview) | Part 1 | [Part 2: Refining a Filter Request](part-2-refining-a-filter-request) | [Part 3: Evaluating a Dashboard](part-3-evaluating-a-dashboard) | [Part 4: Evaluating Copilot](part-4-evaluating-copilot)

### Part 1: Checking Data Quality

**Scenario**

A human resources manager wants to analyze employee salaries and staffing by department. Before calculating anything, you want to know whether the records are reliable.

#### Step 1: Open Microsoft Copilot

Go to <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a> and start a new conversation.

#### Step 2: Enter This Prompt

> I am a beginning Excel student preparing to analyze employee records with fields Employee ID, Employee Name, Department, Hire Date, and Annual Salary. Before sorting, filtering, or building a dashboard, recommend five data-quality checks I should perform. Explain how I could investigate each issue using Excel 365/2021. Do not assume you have seen my workbook.

#### Step 3: Answer the Questions

**Question 1:** Identify three data-quality checks Copilot recommended.  
**Question 2:** Which check is most important to perform before analyzing the data, and why?

---

###### [Overview](overview) | [Part 1: Checking Data Quality](part-1-checking-data-quality) | Part 2: Refining a Filter Request | [Part 3: Evaluating a Dashboard](part-3-evaluating-a-dashboard) | [Part 4: Evaluating Copilot](part-4-evaluating-copilot)

### Part 2: Refining a Filter Request

Consider this **fictional** employment dataset:

| Employee ID | Department | Annual Salary |
|---|---|---:|
| E101 | Support | $58,000 |
| E102 | Support | $64,000 |
| E103 | Sales | $72,000 |
| E104 | Support | $60,000 |
| E105 | Support | $67,000 |
| E106 | Sales | $59,000 |

#### Step 1: Ask a Vague Question

Start a new conversation and enter:

> Which employees are highly paid?

Notice what information Copilot needs to answer accurately.

#### Step 2: Improve the Prompt

Enter:

> Use only this fictional dataset: E101 Support $58,000; E102 Support $64,000; E103 Sales $72,000; E104 Support $60,000; E105 Support $67,000; E106 Sales $59,000. Identify employees in the Support department whose annual salary is **greater than** $60,000. Treat the department and salary requirements as an AND condition. List the matching employee IDs and explain why a salary of exactly $60,000 is excluded. Do not invent missing information.

#### Step 3: Answer the Questions

**Question 3:** Which employee IDs did Copilot identify? Did they meet both conditions?  
**Question 4:** How did the specific department, threshold, and AND requirement improve the second prompt?
