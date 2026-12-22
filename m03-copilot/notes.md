## Instructor Notes

**Module:** 3, Staffing a Call Center  
**Points:** 20  
**Estimated time:** 20–25 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO3

### Alignment With Module 3

The activity supports the following topics from the Module 3 lectures:

| Lecture Topic | Copilot Lab Connection |
|---|---|
| Applying Excel Functions | Developing an IF formula |
| Exploring Cell References | Using relative references when copying formulas |
| Entering Absolute Cell References | Keeping the overtime threshold fixed |
| Working with the IF Logical Function | Classifying regular and overtime hours |
| Interpreting Error Values | Distinguishing syntax errors from logic errors |
| Designing a Workbook for Calculations | Documenting assumptions and checking calculations |

Students learn to direct Copilot Chat to generate, revise, troubleshoot, and test formulas. Their hands-on Excel proficiency remains assessed through Cengage SAM.

### SLO Alignment

**Primary Outcome: SLO3**  
Manipulate data by applying advanced formulas and data tools.

### Expected Student Learning

Students should recognize that:
- Specific cell references and business rules improve formula recommendations.
- A relative reference changes when a formula is copied; an absolute reference remains fixed.
- A valid Excel formula can still contain a logic error.
- Asking Copilot to test boundary cases is helpful, but its explanations are not independent proof.
- Formulas used for important decisions should be checked in Excel with known results.

### Expected Answers

**Part 1:** `=IF(B2>40,"Overtime","Regular")`. The condition tests whether hours exceed 40; exactly 40 is Regular.

**Part 2:** `=IF(B2>$E$2,"Overtime","Regular")`. When copied to C3, it becomes `=IF(B3>$E$2,"Overtime","Regular")`. B2 changes because it is relative; $E$2 remains fixed.

**Part 3:** `=IF(B2>$E$2,"Regular","Overtime")` has its true and false outputs reversed. The corrected formula is `=IF(B2>$E$2,"Overtime","Regular")`.

| Hours Worked | Expected Result |
|---:|---|
| 38 | Regular |
| 40 | Regular |
| 45 | Overtime |

This is a logic error, not a syntax error. The three tests cover below, at, and above the threshold.

### Grading Rubric

| Criteria | Points |
|---|---:|
| Part 1: Developing and explaining formulas | 5 |
| Part 2: Improving formulas using cell references | 7 |
| Part 3: Troubleshooting and verifying formulas | 5 |
| Part 4: Evaluating Copilot's usefulness and limitations | 3 |
| **Total** | **20** |

### Grading Considerations

- Copilot's wording may vary; grade understanding rather than identical phrasing.
- Look for correct formulas, explanations of reference behavior, and recognition of the reversed IF outputs.
- For Question 6, strong answers explain why testing 38, 40, and 45 hours is useful.
- For Question 7, students should distinguish Copilot's suggested tests from independently verifying results in Excel.

---
