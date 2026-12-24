## Instructor Notes

**Module:** 5, Summarizing Profit and Loss Statements  
**Lab:** Using AI to Plan and Audit Financial Summaries  
**Points:** 20  
**Estimated time:** approximately 30–35 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO3  
**AI access:** Free web-based Microsoft Copilot recommended; ChatGPT is an alternative. No paid AI subscription is required.  
**Excel requirement:** Small practice workbook; no workbook submission.

### Alignment With Module 5

| Lecture Topic | AI Lab Connection |
| --- | --- |
| [Session 5.1](https://philcarter.github.io/COMP-109-Lecture/pages/m05a): Multiple Worksheets and 3-D References | Specify sheet order and matching cell locations; summarize regional amounts |
| Copying and Grouping Worksheets | Use a consistent regional layout; avoid unintended edits to multiple sheets |
| Managing 3-D Group References | Test the inclusion of an unintended worksheet between reference endpoints |
| [Session 5.2](https://philcarter.github.io/COMP-109-Lecture/pages/m05b): External References and Links | Consider separate workbooks, source availability, update status, and trusted access |
| [Session 5.3](https://philcarter.github.io/COMP-109-Lecture/pages/m05c): Named Ranges and Scope | Improve formula readability and check name definitions and scope |
| Workbook Templates | Establish a shared reporting layout, period, units, and formula structure |

The main practical exercise is the comparison of multi-worksheet formulas. Separate workbook links, named ranges, and templates are planning and auditing topics rather than additional hands-on requirements. Multiple workbook windows, hyperlinks, email links, and template-file creation are left to the lecture and SAM assignments. No changes to Trust Center settings are required.

### SLO Alignment

**Primary Outcome: SLO3** — Manipulate data by applying advanced formulas and data tools.

The lab supports SLO3 through formula comparison, multi-sheet calculations, and independent reconciliation. Students report Excel results in Canvas; Cengage SAM continues to provide direct assessment of workbook operations.

### Expected Student Learning

Students should recognize that:

- AI must be given worksheet names, order, cell locations, and explicit inclusion requirements to recommend appropriate formulas.
- A 3-D SUM includes cells on all worksheets between its named sheet endpoints, including those endpoints.
- A 3-D reference is concise but can produce a logic error after a change in worksheet structure or layout.
- Explicit references to individual worksheets are suitable when the membership is deliberately fixed, even if tab positions change.
- Named ranges can make formulas easier to understand, but incorrect name definitions or scope can still cause errors.
- Templates promote consistent structure but do not ensure the accuracy or completeness of the data entered.
- An external workbook link requires an accessible, trusted, current source; a hyperlink used for navigation is not the same as a formula link.
- An AI audit checklist is not proof that source data or workbook formulas have been verified.

### Expected Answers

**Q1:** On Summary:

| Cell | Formula |
| --- | --- |
| B2 | `=SUM(East:West!B8)` |
| B3 | `=SUM(East:West!B12)` |
| B4 | `=B2-B3` |

Equivalent Excel-generated syntax is acceptable if it meets the requirements.

**Q2:** Expected assumptions include:

- East, Central, and West are the only worksheets in the range from East through West.
- Each sheet uses B8 for actual revenue and B12 for actual expenses.
- Each region reports the same period, currency, and accounting definitions.
- Data are numeric, complete, and not duplicated.
- Expenses are recorded as positive amounts and subtracted from revenue.

**Q3:** On Summary:

| Cell | Formula |
| --- | --- |
| C2 | `=SUM(East!B8,Central!B8,West!B8)` |
| C3 | `=SUM(East!B12,Central!B12,West!B12)` |
| C4 | `=C2-C3` |

Explicit worksheet references identify the three included regions independently of their tab order. A newly inserted Forecast worksheet will not be included automatically. This is desirable for the stated report. The limitation is that if the company intentionally expands the actual-results report to include a new region, the formula must be updated and verified. A 3-D SUM can be convenient when the endpoints and layout are intentionally controlled.

**Q4:** A shared template can standardize labels, cell positions, periods, formatting, and calculations. Names such as Revenue and Expenses can improve readability. A workbook-scoped name is available throughout that workbook; a worksheet-scoped name allows the same name to have different definitions on different sheets. Check which scope and cell each name refers to. External references can pull values from separate departmental workbooks, but the report must be updated from trusted, available sources. Verify the source file, reporting period, defined name or reference, and link status. Do not award credit for advice to bypass security controls.

**Q5:** Accept an original context-specific prompt and three relevant audit checks. Examples: compare expected sheet membership with actual tabs; verify matching values, periods, and currency; independently reconcile totals; inspect Name Manager definitions and scopes; check external workbook source and update status. Accept any well-justified priority. In this scenario, confirming source membership and the actual-versus-forecast distinction is particularly important.

**Q6:** Independent arithmetic:

- Revenue: 82,000 + 74,000 + 95,000 = 251,000.
- Expenses: 61,000 + 58,000 + 70,000 = 189,000.
- Profit: 251,000 - 189,000 = 62,000.

Expected Excel results:

| Measure | Independently Expected Actual Total | 3-D: Before | Explicit: Before | 3-D: After | Explicit: After |
| --- | ---: | ---: | ---: | ---: | ---: |
| Revenue | $251,000 | $251,000 | $251,000 | $261,000 | $251,000 |
| Expenses | $189,000 | $189,000 | $189,000 | $193,000 | $189,000 |
| Profit | $62,000 | $62,000 | $62,000 | $68,000 | $62,000 |

After inserting Forecast between Central and West, the 3-D reference includes Forecast's $10,000 revenue and $4,000 expenses. Reported profit increases by $6,000 even though actual results did not change. The formulas are structurally valid, so Excel does not display an error. The explicit formulas continue to include only East, Central, and West.

This test establishes behavior under the stated conditions, not proof that every workbook with explicit references is accurate. A missing, deleted, duplicated, or incorrectly entered source must still be investigated.

**Q7:** Accept a specific benefit, limitation, and independent verification step. For example, AI can identify candidate formulas and audit risks, but it cannot confirm the actual sheet layout or underlying source values in a standalone conversation without the relevant workbook information. Inspect the formula references and reconcile the totals to each intended source before sharing the report.

### Grading Rubric

| Criteria | Points |
| --- | ---: |
| Q1 – Identify the three summary formulas | 2 |
| Q2 – Explain the assumptions underlying the 3-D formulas | 2 |
| Q3 – Compare explicit references and 3-D references, including a limitation | 3 |
| Q4 – Explain templates, names, external references, and associated risks | 3 |
| Q5 – Develop an original follow-up prompt and justify audit checks | 3 |
| Q6 – Reconcile totals and independently test worksheet insertion | 5 |
| Q7 – Evaluate benefits, limitations, and a specific verification method | 2 |
| **Total** | **20** |

Suggested Q6 allocation: 1 point for independently calculated actual totals; 1 for both sets of baseline Excel results; 1 for the 3-D results after insertion; 1 for the explicit-reference results after insertion; and 1 for an explanation of the logic error and why membership matters.

Grade reasoning and documented independent checks rather than identical AI responses. If the AI recommends incorrect syntax or an inappropriate approach, reward students who recognize and correct the issue. Accept equivalent formulas that fulfill the explicit requirements. Students should not be penalized for correctly identifying an error in an AI response.

### Building AI Skills Across the Course

| Module | New AI Competency | Primary SLO Supported |
| --- | --- | --- |
| 1: Conference Expenses | Effective prompts and original follow-up questions | SLO1 |
| 2: Sales Report | Constraints, alternatives, and informed decisions | SLO2 |
| 3: Call Center Staffing | Translating business rules, troubleshooting formulas, and independently verifying results | SLO3 |
| 4: Investment Report | Refining analytical questions and evaluating the honesty of visualizations | SLO2 |
| 5: Profit and Loss Statements | Communicating structural dependencies, auditing source inclusion, and testing the effect of workbook changes | SLO3 |

The new competency in Module 5 is evaluating whether an AI-generated solution remains correct when the structure and dependencies of a workbook change. The seven-question format and 20-point total remain consistent with the previous labs.

### Instructor References

- [Module 5, Session 5.1 – Worksheet Groups and 3-D References](https://philcarter.github.io/COMP-109-Lecture/pages/m05a)
- [Module 5, Session 5.2 – External References and Links](https://philcarter.github.io/COMP-109-Lecture/pages/m05b)
- [Module 5, Session 5.3 – Named Ranges and Templates](https://philcarter.github.io/COMP-109-Lecture/pages/m05c)
