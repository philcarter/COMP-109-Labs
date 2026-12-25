## Instructor Notes

**Module:** 12, Creating a Data Entry App  
**Points:** 20  
**Estimated Time:** 35–40 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO3  
**Supporting SLOs:** SLO1, SLO2, SLO4

### Alignment With Module 12

| Session | Excel Skills | Copilot Lab Connection |
|---|---|---|
| [12.1](https://philcarter.github.io/COMP-109-Lecture/pages/m12a) | Planning an application, WordArt, funnel charts, IFERROR | Plan a focused interface and distinguish valid zero values from missing or undefined results |
| [12.2](https://philcarter.github.io/COMP-109-Lecture/pages/m12b) | Validation, hiding, worksheet/workbook protection, locked/unlocked cells | Communicate business rules; test boundary cases and cross-field errors; protect formulas while allowing input |
| [12.3](https://philcarter.github.io/COMP-109-Lecture/pages/m12c) | Developer tab, recording and running macros, assigning macros, editing VBA | Review and clarify automation requirements; design tests and establish safe macro practices |

### SLO Alignment

**Primary — SLO3:** Manipulate data by applying advanced formulas and data tools.

**Supporting — SLO1:** Demonstrate fundamentals of creating and managing worksheets, ranges, formulas, charts, and objects.

**Supporting — SLO2:** Enhance data presentation with lists, illustrations, charts, and other advanced formatting.

**Supporting — SLO4:** Conduct data analysis using a range of Excel tools and techniques.

### AI Learning Progression

Module 11 reinforced the distinction between a valid calculation and the intended business metric. Module 12 extends that principle to an application used by others: correctness includes the interface, validation, protected formulas, and any automated changes to the workbook.

The final lab brings together earlier AI competencies: clearly describe requirements, ask for recommendations, challenge incomplete assumptions, independently test behavior, and evaluate limitations. It adds reviewing proposed VBA before execution and a final reflection on how students' use of AI has evolved since Module 1.

Students should not be expected to write a full VBA application or develop unfamiliar programming concepts. The macro review is intentionally a short, readable example. Cengage SAM remains responsible for actual macro recording, running, editing, and assigning controls, as well as chart and application design skills. No AI-generated VBA execution is required.

### Expected Answers

#### Part 1: Designing an Entry Interface

**Q1:** A simple interface could use the heading "Campaign Entry" in legible WordArt, clearly labeled input cells B2:B4, a distinct calculation area B5:B6, and a fixed campaign label in B8. Use readable formatting, a consistent input-cell fill, and clear field labels. A funnel chart can display the three nested stages (100 contacted, 60 pledged, 40 donated); descending or equal stage counts are consistent with the supplied business rules. The conversion rate represents donated divided by contacted. A chart is not a validator and should not present invalid values as approved data.

**Q2:** The original IFERROR formula is syntactically valid but can give ambiguous results:

| Contacted | Pledged | Donated | Original B5 Display |
|---:|---:|---:|---:|
| 100 | 60 | 40 | 40% |
| 100 | 60 | 0 | 0% |
| 0 | 0 | 0 | 0% (IFERROR replaces division by zero) |
| 100 | 60 | Blank | 0% (empty numerator treated as zero in division) |

Only the second case necessarily represents a real zero conversion rate. The third is undefined and the fourth is incomplete. IFERROR catches errors; it does not detect every invalid or missing input or validate the relationships between stage counts.

#### Part 2: Validating and Protecting Inputs

**Q3:** Whole-number validation, between 0 and 1000 inclusive, with a helpful input message and enabled Stop error alert. Blanks are allowed during input but must prevent the set of counts from being marked valid. Individual validation does not detect inconsistency between independently allowed values: reducing B2 to 50 while B3 is 60 and B4 is 40 makes the funnel invalid. Pasting and some other changes can circumvent validation, so the independent status formula checks the whole set.

Accept an original follow-up prompt that communicates the changed input and asks for a specific cross-field or incomplete-data check.

Unlock B2:B4 before protecting the sheet; keep B5:B6 and B8 locked. The Locked property only takes effect when the worksheet is protected. Protect Workbook (Structure) controls adding, deleting, renaming, hiding, and similar sheet-structure changes, not individual cell editing. Hiding worksheet content does not secure sensitive data. Worksheet and workbook structure protection are safeguards against unwanted changes, not substitutes for appropriate file access controls or encryption.

**Q4:** Directly typed -1, 1001, and 2.5 should be rejected with the Stop alert; 0 and 1000 should be accepted individually. Entries can be overwritten or cleared after a test. Do not require students to defeat their validation rules by pasting invalid data. The status formula independently checks pasted values and incomplete or inconsistent counts.

| Contacted | Pledged | Donated | Status | Conversion Display |
|---:|---:|---:|---|---|
| 100 | 60 | 40 | Valid | 40% |
| 100 | 60 | 0 | Valid | 0% |
| 0 | 0 | 0 | Valid | No contacts |
| 50 | 60 | 40 | Check inputs | Check inputs |
| 100 | 60 | 61 | Check inputs | Check inputs |
| 100 | 60 | Blank | Check inputs | Check inputs |
| 1000 | 1000 | 1000 | Valid | 100% |

The status formula uses COUNT to require exactly three numeric cells, AND to enforce the order and endpoint bounds, and INT comparisons to require whole numbers. Because B2 ≥ B3 ≥ B4, the checks B2 ≤ 1000 and B4 ≥ 0 effectively constrain all three stage counts to the allowed range. Accept other logically equivalent formulas that handle blank, nonnumeric, fractional, and inconsistent inputs. The conversion formula uses the status to avoid displaying a number for invalid inputs and an informative message for the valid all-zero case. The two messages have distinct meanings.

Worksheet protection test: B2:B4 are editable; B5 cannot be overwritten when the sheet is protected. B6 and B8 should also remain locked. Students should restore sample inputs and unprotect the password-free practice sheet after testing. If the student's platform lacks the relevant protection or validation feature, accept a clearly labeled explanation of expected behavior and the completed formula tests rather than a false claim of testing.

#### Part 3: Reviewing Macro Behavior

**Q5:** The provided code:
- Uses B2:B6, which includes both calculated cells. With an unprotected active worksheet it would clear their formulas as well as the inputs.
- Uses an unqualified Range, which in this ordinary standard-module macro resolves to the active worksheet. Thus, it could clear the wrong worksheet. On a protected sheet it may fail rather than perform the intended operation.

A minimal corrected version, assuming the macro is stored in the application workbook:

```vb
Sub ResetEntry()
    ThisWorkbook.Worksheets("Entry").Range("B2:B4").ClearContents
End Sub
```

ThisWorkbook refers to the workbook containing the macro code, the Entry worksheet is specified by name, and ClearContents removes values/formulas from the specified range while leaving formatting and existing validation rules intact. It does not modify B5, B6, B8, or other worksheets. A complete production version may also use a user confirmation and appropriate error handling. Accept a safe equivalent explicitly scoped to the correct workbook, worksheet, and range, but do not require any additional VBA implementation.

Desktop Excel: the Developer tab provides access to the Macro Recorder and VBA editor. Record only the intended action; stop recording; inspect code in the editor; test in a disposable copy before assigning the reviewed macro to a labeled shape or button. Assigning a macro to a button improves convenience but does not establish correctness or safety. A macro recorder can include unnecessary selections or wrong references; reviewing the recorded code is important. No real code execution is required or desired for this AI lab.

**Q6:** Expected dry-run test plan (students may respond with equivalent checks):

| Test Case | Expected Result and Verification |
|---|---|
| Populated Entry form | Only B2:B4 become blank; check all other cells remain intact |
| Already empty form | Inputs remain blank; no new values or unintended changes |
| B5/B6 after reset | Both formulas still exist; displays are "Check inputs" because required counts are blank |
| B8 and other worksheets | Fixed campaign label and unrelated data unchanged |
| Another worksheet active | Explicit references target Entry in the workbook containing the macro, not the active sheet; no unrelated cells cleared |
| Protected sheet, inputs unlocked | Given normal permissions for unlocked cells, the reset should clear only B2:B4; verify formulas remain protected and protection stays enabled; if the macro fails under particular protection settings, stop and investigate rather than turning protection off automatically |

The reset discards draft inputs; a production implementation should include a user confirmation or other mechanism to prevent accidental loss. Macro actions generally clear Excel's normal Undo history. Test with a backup or disposable copy, inspect code first, verify the source, and do not enable untrusted code or lower global macro security settings. VBA macros can be preserved in a macro-enabled workbook (.xlsm), not an ordinary .xlsx file. Excel for the web does not run or edit VBA macros. This exercise is text review only and does not require desktop VBA access.

Do not ask for macro screenshots, evidence of execution, or an .xlsm file. The student reports expected behavior, not fictitious actual execution results.

#### Part 4: Evaluating Copilot

**Q7:** Strong responses connect a specific AI benefit (planning the interface, explaining the formula, or reviewing code) with a specific limitation (ambiguous IFERROR fallback, missing validation, or destructive or unqualified macro range) and a practical independent check. The additional Module 1 reflection should demonstrate progression, e.g., from asking general questions to providing precise requirements, reviewing recommendations, testing edge cases, and rejecting unreliable suggestions.

### Grading Rubric

| Question | Criteria | Points |
|---|---|---:|
| 1 | Clear interface, appropriate funnel chart, and separation of inputs and outputs | 2 |
| 2 | Verified original formula results and interpretation of ambiguous zero values | 3 |
| 3 | Original prompt, validation and protection design, cross-field reasoning | 3 |
| 4 | Excel test results, boundary checks, protection test, and interpretation | 4 |
| 5 | Macro review, scoped correction, and recording/editing/assignment explanation | 3 |
| 6 | Meaningful dry-run test plan, file format, safe testing and security | 3 |
| 7 | Benefit, limitation, verification step, and final course reflection | 2 |
| **Total** | | **20** |

### Grading Considerations

- Grade the student's reasoning, not whether Copilot or ChatGPT returned the expected wording.
- Accept equivalent formulas and clear descriptions of validation and protection settings.
- Distinguish direct-entry validation from separate formula-based checks. A Stop alert does not guarantee perfect data integrity.
- Encourage students to report actual worksheet test results and explicitly identify any platform limitations.
- Do not reward running unreviewed code or disabling macro security. This lab does not require macro execution or a complete application.
- Accept Copilot or ChatGPT under the course AI policy; no paid subscription is required.
- Do not require workbook submission, screenshots, or a complete AI transcript.
