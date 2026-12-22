
---

###### [Overview](overview) | [Part 1: Checking Data Quality](part-1-checking-data-quality) | Part 2 | [Part 3: Evaluating a Dashboard](part-3-evaluating-a-dashboard) | [Part 4: Evaluating Copilot](part-4-evaluating-copilot)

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
