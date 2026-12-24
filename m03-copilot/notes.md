## Instructor Notes

**Module:** 3, Staffing a Call Center  
**Points:** 20  
**Estimated time:** approximately 25–30 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO3  
**AI access:** Free web-based Microsoft Copilot recommended; ChatGPT is an alternative. No paid subscription is required.  
**Excel requirement:** A small practice worksheet is used for testing; no workbook submission.

### Alignment With Module 3

| Lecture Topic | AI Lab Connection |
| --- | --- |
| [Session 3.1](https://philcarter.github.io/COMP-109-Lecture/pages/m03a): Designing a Workbook for Calculations | Document the business rule and keep the threshold in an input cell |
| Applying Excel Functions | Translate a business rule into an IF formula |
| AutoFilling Formulas and Data Patterns | Copy formulas and check how cell references change |
| Interpreting Error Values | Distinguish a formula Excel rejects from an accepted formula with incorrect logic |
| [Session 3.2](https://philcarter.github.io/COMP-109-Lecture/pages/m03b): Exploring Cell References | Use relative and absolute cell references |
| Working with the IF Logical Function | Check the comparison operator and both possible outputs |
| What-If Analyses with Formulas and Functions | Change a single input and observe the results without editing copied formulas |

The activity intentionally focuses on logical functions, cell references, and verification instead of covering every Module 3 tool. Dates and times, statistical functions, lookup tables, Quick Analysis, and Goal Seek remain part of the lecture and SAM assignments. The input-change test is a simple what-if analysis, not a Goal Seek activity.

### SLO Alignment

**Primary Outcome: SLO3** — Manipulate data by applying advanced formulas and data tools.

The lab supports SLO3 through formula development, troubleshooting, and testing. Students report their Excel results in Canvas, but the lab is not a substitute for direct assessment of Excel proficiency through SAM.

### Expected Student Learning

Students should recognize that:

- Precise worksheet layouts, cell references, and business rules improve formula recommendations.
- Each comparison operator has a specific meaning; equality is important at a threshold.
- Relative references change when formulas are copied, whereas absolute references remain fixed.
- Storing a shared input in a separate cell avoids repetitive edits.
- A formula that Excel accepts can still have a logic error.
- Predicting results independently and comparing them with actual Excel output provides stronger evidence than asking AI to verify its own answer.

### Expected Answers

**Q1:** `=IF(B2>40,"Overtime","Regular")`.

**Q2:** The test checks whether the weekly hours exceed 40. The true result is Overtime; the false result is Regular. Exactly 40 hours is Regular.

**Q3:** C2: `=IF(B2>$E$2,"Overtime","Regular")`. C3: `=IF(B3>$E$2,"Overtime","Regular")`.

**Q4:** B2 changes to B3 so each formula evaluates the appropriate employee. $E$2 remains fixed so every employee is compared to the same threshold. Changing E2 updates all classifications without editing each formula. E$2 also works for copying vertically, but the fully absolute reference best expresses the stated requirement that E2 stay fixed.

**Q5:** The original formula `=IF(B2>$E$2,"Regular","Overtime")` reverses the true and false outputs. Excel accepts it because it is structurally valid. Corrected formula: `=IF(B2>$E$2,"Overtime","Regular")`.

**Q6:** Expected results for the corrected formula:

| Hours Worked | E2 = 40 | E2 = 38 |
| ---: | --- | --- |
| 38 | Regular | Regular |
| 40 | Regular | Overtime |
| 45 | Overtime | Overtime |

The initial tests check below, at, and above the boundary; the second set checks whether all copied formulas respond to a single input change. These are tests for the given business rule and inputs, not proof that the formula handles every possible real-world value (such as missing or nonnumeric data). Accept students' documented initial discrepancies if they diagnose and correct them.

**Q7:** Accept specific reflections supported by the student's experience. For example, AI may explain a formula quickly but can misinterpret the condition or recommend an incorrect reference. Independent checks include hand-calculating expected classifications, examining the copied formulas, or testing boundary values in Excel.

Accept equivalent Excel formulas with a sound explanation when they meet the business rule and the stated referencing constraints.

### Grading Rubric

| Criteria | Points |
| --- | ---: |
| Q1 – Identify the recommended formula | 2 |
| Q2 – Explain the IF function and exact threshold | 2 |
| Q3 – Provide the revised formulas for C2 and C3 | 3 |
| Q4 – Explain reference behavior and maintainability | 3 |
| Q5 – Identify and correct the logic error | 3 |
| Q6 – Original follow-up prompt, independent predictions, actual Excel tests, and evaluation | 5 |
| Q7 – Evaluate advantages, limitations, and verification | 2 |
| **Total** | **20** |

For Q6, suggested allocation: 1 point for the original follow-up prompt, 2 for the predicted and actual test results at 40, 1 for the test with E2 changed to 38, and 1 for explaining the comparison and importance of boundary values. Grade student understanding and independently reported checks rather than identical AI wording.

### Building AI Skills Across the Course

| Module | New AI Competency | Primary SLO Supported |
| --- | --- | --- |
| 1: Conference Expenses | Effective prompts and original follow-up questions | SLO1 |
| 2: Sales Report | Constraints, alternative recommendations, and informed decisions | SLO2 |
| 3: Call Center Staffing | Translating business rules, troubleshooting formulas, and independently verifying results | SLO3 |

The key advancement in Module 3 is the move from evaluating AI advice to implementing and independently testing a working formula. The four-part structure, seven questions, and 20-point total remain consistent with the earlier labs.
