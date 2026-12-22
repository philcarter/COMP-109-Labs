## Instructor Notes

**Module:** 6, Analyzing Employment Data  
**Points:** 20  
**Estimated Time:** 20–25 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO4

### Alignment With Module 6

| Lecture Topic | Copilot Lab Connection |
|---|---|
| Data ranges and duplicate records | Asking AI to identify data-quality risks before analysis |
| Sorting and filtering | Translating a management question into precise filter criteria |
| Excel tables and structured references | Recommending maintainable data organization |
| Slicers and dashboards | Choosing meaningful HR metrics and interactive controls |

### SLO Alignment

**Primary Outcome: SLO4**  
Conduct data analysis using a range of Excel tools and techniques.

### Expected Student Learning

- A request for "high-paid employees" is ambiguous without a threshold and population.
- Duplicate employee IDs may represent erroneous duplicate records; identical names alone do not establish duplication.
- Multiple filter criteria require clear AND/OR logic.
- Dashboard recommendations must account for audience, denominator, privacy, and possible misleading summaries.
- Copilot Chat can suggest an analysis but cannot inspect a workbook that has not been supplied.

### Expected Answers

**Part 1:** Useful questions include missing values, duplicate employee IDs, inconsistent department labels, and whether salary figures refer to the same period. Do not automatically remove duplicate names.

**Part 2:** With the supplied fictional records, the criteria Department = Support AND Salary > $60,000 match **E102** and **E105**. The employee with $60,000 exactly is excluded. Students should identify how explicit criteria improve the prompt.

**Part 3:** A reasonable dashboard includes headcount by department, average salary by department, and a department slicer or filter. Students should question whether salary comparisons are meaningful across job types and whether small groups create privacy risks.

**Part 4:** Strong responses distinguish proposed analyses from verified workbook results and explain how to check counts and filters in Excel.

### Grading Rubric

| Criteria | Points |
|---|---:|
| Part 1: Identifying data-quality questions | 5 |
| Part 2: Specifying precise filter criteria | 7 |
| Part 3: Evaluating dashboard recommendations | 5 |
| Part 4: Evaluating Copilot and verification | 3 |
| **Total** | **20** |

### Grading Considerations

- Grade students' reasoning, not identical Copilot wording.
- For Part 2, check that students recognize the strict greater-than boundary.
- Do not require students to submit a workbook; Cengage SAM covers Excel operations.
- The data are fictional; students should not enter actual employee information into Copilot.

---
