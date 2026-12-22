## Instructor Notes

**Module:** 5, Summarizing Profit and Loss Statements  
**Points:** 20  
**Estimated time:** 20–25 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO3

### Alignment With Module 5

The activity supports the following topics from the three Module 5 lectures:

| Lecture Topic | Copilot Lab Connection |
|---|---|
| Multiple Worksheets and 3-D References | Requesting a consolidated profit-and-loss summary |
| Worksheet Groups | Recognizing unintended changes to grouped sheets |
| External Workbook Links | Assessing broken, stale, or inaccessible sources |
| Named Ranges | Asking for understandable, maintainable formulas |
| Workbook Templates | Standardizing reports from multiple departments |

Students use Copilot Chat to specify, critique, and audit a reporting approach. Cengage SAM continues to assess workbook operations.

### SLO Alignment

**Primary Outcome: SLO3**  
Manipulate data by applying advanced formulas and data tools.

### Expected Student Learning

Students should recognize that:
- AI needs the workbook structure, sheet names, cell locations, and business rules before recommending reliable formulas.
- A 3-D SUM can consolidate matching cells across adjacent sheets, but its results depend on sheet order and consistent layouts.
- External links can be unavailable or out of date; Copilot Chat cannot verify actual workbook links without access to the files.
- Named ranges and templates improve readability and consistency but do not guarantee correct data.
- AI can propose an audit checklist; humans must inspect actual source workbooks and reconcile totals.

### Expected Answers

**Part 1:** `=SUM(East:West!B8)` is appropriate only when East, Central, and West are consecutive sheets, B8 represents the same measure on each sheet, and no unrelated sheets are included between endpoints. Alternatively, `=SUM(East!B8,Central!B8,West!B8)` explicitly names all three sheets.

**Part 2:** Reordering or inserting sheets can change what a 3-D reference includes. A clear prompt should request assumptions, source-sheet checks, and a safer alternative when sheet order might change.

**Part 3:** A plausible audit includes checking identical templates, correct periods and units, source values, external link status, sheet order, named-range definitions, and reconciling the consolidated amount to individual figures.

**Part 4:** Strong reflections distinguish Copilot's useful planning assistance from its inability to independently inspect files not provided to it.

### Grading Rubric

| Criteria | Points |
|---|---:|
| Part 1: Requesting a multi-sheet summary | 5 |
| Part 2: Improving the prompt with constraints and risks | 7 |
| Part 3: Developing a verification checklist | 5 |
| Part 4: Evaluating Copilot's limitations | 3 |
| **Total** | **20** |

### Grading Considerations

- Grade students' reasoning, not identical Copilot wording.
- Accept either explicit-sheet formulas or correctly qualified 3-D formulas.
- Look for the crucial distinction between a proposed formula and a verified financial report.
- Students do not need to upload files or build another workbook.

---
