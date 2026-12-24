## Instructor Notes

**Module:** 6, Analyzing Employment Data  
**Lab:** Using AI to Analyze Employment Data  
**Points:** 20  
**Estimated time:** approximately 30–35 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO4  
**AI access:** Free web-based Microsoft Copilot recommended; ChatGPT is an alternative. No paid subscription is required.  
**Excel requirement:** A six-record table and four summary formulas; no workbook submission.

### Alignment With Module 6

| Lecture Topic | AI Lab Connection |
| --- | --- |
| [Session 6.1](https://philcarter.github.io/COMP-109-Lecture/pages/m06a): Data Ranges and Data Entry | Define record grain, fields, and unique identifiers; investigate data quality |
| Locating Duplicate Records | Distinguish duplicate employee records from repeated names |
| Sorting Records | Investigate conflicting data without separating associated fields |
| [Session 6.2](https://philcarter.github.io/COMP-109-Lecture/pages/m06b): Filtering Data | Translate a management question into explicit filter criteria and test the results |
| Advanced Filters | Compare AND/OR logic and recognize the different criteria-range structure |
| Creating an Excel Table | Build a small table and use structured references |
| [Session 6.3](https://philcarter.github.io/COMP-109-Lecture/pages/m06c): Slicers and Dashboards | Recommend audience-appropriate dashboard elements and selection controls |
| SUBTOTAL | Verify whether dashboard metrics change correctly as records are filtered |

The hands-on work focuses on table filters and filter-responsive summary metrics. Split panes, full sorting/subtotal outlines, actual Advanced Filter execution, slicer creation, full dashboard formatting, and print settings remain part of the lecture and SAM assignments.

### SLO Alignment

**Primary Outcome: SLO4** — Conduct data analysis using a range of Excel tools and techniques.

The lab supports SLO4 through data-quality assessment, precise analytical criteria, filtering, interpretation, and metric verification. Table creation and structured references also reinforce earlier outcomes. SAM continues to provide direct evidence of students' hands-on technical proficiency.

### Expected Student Learning

Students should recognize that:

- Good analysis starts by defining what each record represents, which fields are required, and what makes a record unique.
- Repeated names, department labels, and salaries may be legitimate; duplicate records need to be investigated before removal.
- A vague request such as "highly paid" needs an explicit population, salary threshold, and comparison operator.
- AND requires both conditions; OR requires at least one. Exactly $60,000 is not greater than $60,000.
- Filtering hides nonmatching records without removing them.
- Headcount counts employees, not salaries. In this lab, IDs are complete and unique and each row represents one employee.
- Ordinary COUNTA and AVERAGE include filtered-out rows, while the specified SUBTOTAL formulas exclude them.
- Dashboard statistics must reflect the intended selection, use meaningful denominators, and respect privacy. Averages for very small groups can reveal individual salary information.
- AI-generated recommendations must be checked against source records and actual spreadsheet results.

### Expected Answers

**Q1:** Accept three relevant checks with explanations: duplicate IDs, missing IDs or salaries, invalid dates, nonnumeric salary values, inconsistent department labels, mismatched reporting periods, or inconsistent currency/units. Students can suggest conditional formatting, sorting, Find & Select, and inspection of source records.

**Q2:** Remove the confirmed accidental third row (the duplicate E201), not the separate employee E202, even though both employees share the same name. The confirmed duplicate can be removed using a correctly selected duplicate criterion; retain or document a copy of the original data. If matching IDs have conflicting salaries, investigate the authoritative source and correct the records before deleting anything. For headcount, validating the one-record-per-employee assumption and complete unique IDs is especially important.

**Q3:** Department = Support AND Annual Salary > 60000 matches E102 ($64,000) and E105 ($67,000). The count is 2. E104 earns exactly $60,000 and does not pass the strict greater-than condition. E103 exceeds $60,000 but is in Sales. Students should confirm the result using the two Excel Table filters, not simply repeat AI's output.

**Q4:** Explicit criteria resolve ambiguity about which employees and which threshold to use. OR matches E101, E102, E103, E104, and E105; count = 5. E104 qualifies under OR because the employee belongs to Support, even though the salary does not exceed $60,000. E106 meets neither condition. An employee meeting both conditions is counted only once.

For instructor reference, these Advanced Filter criteria ranges express the two conditions (the headings must match those in the source data):

AND — criteria on the same row:

| Department | Annual Salary |
| --- | --- |
| Support | >60000 |

OR — criteria on separate rows:

| Department | Annual Salary |
| --- | --- |
| Support | |
| | >60000 |

Students do not need to execute the Advanced Filter.

**Q5:** Accept appropriate dashboard elements with a clear purpose: visible headcount answers how many employees are in the selected population; visible average salary summarizes the selected salary values; a Department slicer makes department selection accessible; a headcount chart can compare departments when its grouping and current filters are clear.

**Q6:** Expected test results:

| Filter State | Expected Visible Headcount | Expected Visible Average Salary | Excel COUNTA | Excel SUBTOTAL(103) | Excel AVERAGE | Excel SUBTOTAL(101) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| All employees | 6 | $63,333.33 | 6 | 6 | $63,333.33 | $63,333.33 |
| Support AND salary > $60,000 | 2 | $65,500.00 | 6 | 2 | $63,333.33 | $65,500.00 |

Calculations:

- All-record salary total = 58,000 + 64,000 + 72,000 + 60,000 + 67,000 + 59,000 = $380,000. Average = 380,000 / 6 = $63,333.33 (rounded).
- Filtered salary total = 64,000 + 67,000 = $131,000. Average = 131,000 / 2 = $65,500.00.

The ordinary functions summarize the original table regardless of filtering. SUBTOTAL responds to the filtered population. Function numbers 103 and 101 also exclude manually hidden rows; 3 and 1 would exclude filtered-out rows but include manually hidden rows. The test uses valid, complete numeric salary values and nonempty, unique employee IDs.

The two-person filtered group is intentionally small because this is a fictional learning example. A real dashboard could disclose individual pay when a group contains one employee, and small or overlapping groups can permit further inferences. Appropriate safeguards could include suppressing small-group salary statistics according to the organization's privacy policy, restricting access, using approved aggregates, and preventing users from drilling down to employee-level salary records. No universal group-size threshold is assumed. Accept reasonable improvements that identify a specific risk and explain the mitigation.

**Q7:** Accept a specific benefit, risk, and independent verification example. AI may help specify filter criteria or suggest SUBTOTAL, but it cannot establish that actual data are correct or that a user's filter is properly applied without inspecting relevant evidence. Students should describe checking selected IDs, comparing source totals with calculated metrics, or testing changes in filters.

### Grading Rubric

| Criteria | Points |
| --- | ---: |
| Q1 – Identify and explain three data-quality checks | 2 |
| Q2 – Distinguish duplicate records from repeated values and justify the priority check | 3 |
| Q3 – Identify and independently verify the AND filter results | 3 |
| Q4 – Explain precise criteria, OR logic, and boundary behavior | 3 |
| Q5 – Identify useful dashboard elements and their purpose | 2 |
| Q6 – Original follow-up prompt, verified metric results, and dashboard evaluation | 5 |
| Q7 – Evaluate benefits, limitations, and a specific verification method | 2 |
| **Total** | **20** |

Suggested Q6 allocation: 1 point for an original follow-up prompt; 2 points for the independently predicted and actual summary results for both states; 1 point for explaining the ordinary-function versus SUBTOTAL behavior; and 1 point for a justified dashboard improvement that considers privacy.

Grade students' understanding rather than identical AI wording. If AI identifies incorrect filter results or formulas, reward a student who independently discovers and explains the problem. Equivalent Excel formulas that satisfy the stated requirements are acceptable.

### Building AI Skills Across the Course

| Module | New AI Competency | Primary SLO Supported |
| --- | --- | --- |
| 1: Conference Expenses | Effective prompts and original follow-up questions | SLO1 |
| 2: Sales Report | Constraints, alternatives, and informed decisions | SLO2 |
| 3: Call Center Staffing | Translating business rules, troubleshooting formulas, and independently verifying results | SLO3 |
| 4: Investment Report | Refining analytical questions and evaluating the honesty of visualizations | SLO2 |
| 5: Profit and Loss Statements | Communicating structural dependencies, auditing source inclusion, and testing workbook changes | SLO3 |
| 6: Employment Data | Defining the analytical population, validating records, and verifying filter-responsive metrics | SLO4 |

The main advancement in Module 6 is learning to communicate which records belong in an analysis and verify that reported dashboard metrics actually reflect those selected records.

### Instructor References

- [Module 6, Session 6.1 – Data Ranges, Workbook Panes, and Subtotals](https://philcarter.github.io/COMP-109-Lecture/pages/m06a)
- [Module 6, Session 6.2 – Filters and Excel Tables](https://philcarter.github.io/COMP-109-Lecture/pages/m06b)
- [Module 6, Session 6.3 – Slicers and Dashboard](https://philcarter.github.io/COMP-109-Lecture/pages/m06c)
- [Microsoft Support – SUBTOTAL Function](https://support.microsoft.com/en-us/excel/functions/subtotal-function)
