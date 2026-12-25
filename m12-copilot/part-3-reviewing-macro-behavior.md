###### [Overview](overview) | [Part 1](part-1-designing-an-entry-interface) | [Part 2](part-2-validating-and-protecting-inputs) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Reviewing Macro Behavior

The nonprofit wants a Reset Entry button to clear the three draft input cells when a volunteer starts a new entry.

The required behavior is specific:

- Clear only the three campaign count inputs in B2:B4 on the Entry worksheet.
- Preserve the formulas in B5:B6, the campaign label in B8, and every other cell and worksheet.
- Do not delete existing campaign records or change protection or security settings.
- Resetting is a deliberate user action. A production application should warn the user before discarding unsaved inputs.
- The reset action must leave the formula-based status and conversion displays ready to respond to the next inputs.

#### Step 1: Review a Proposed Macro

A colleague supplies this simple VBA macro. It may have been written manually or obtained by modifying a recorded macro.

```vb
Sub ResetEntry()
    Range("B2:B6").ClearContents
End Sub
```

**Do not run this macro.** Review it as text.

Start a new conversation with Copilot and enter:

> I am learning Excel macros and VBA. My workbook contains a sheet named Entry. B2:B4 are editable campaign input cells, B5:B6 are formulas, and B8 contains the fixed campaign label. The Reset Entry button should clear only B2:B4 on Entry and preserve every other cell and sheet.
>
> Review this VBA code as text: Sub ResetEntry(): Range("B2:B6").ClearContents: End Sub.
>
> Explain each line, identify any cells it could incorrectly modify, and explain what can happen if a different worksheet is active. Suggest the smallest correction that explicitly identifies the workbook containing the macro, the Entry worksheet, and the correct input range. Assume the macro is stored in the application workbook. Do not add unrelated automation, external connections, protection changes, or automatic execution. Do not claim to have run the code.

Review the response. An AI-generated macro can perform exactly what it was written to do, even if that differs from what the user intended.

#### Step 2: Ask About Recording, Editing, and Assigning a Macro

Enter:

> Explain how I could display the Developer tab in desktop Excel, record a simple reset macro using the Macro Recorder, inspect or edit the VBA in the editor, and assign the reviewed macro to a clearly labeled Reset Entry button or shape. Explain why a recorder may capture unnecessary selections or a range that is too large. What workbook file format would preserve the macro? What limitations or security checks should I consider before running it, including worksheet protection, a different active sheet, and the risk of discarding unsaved inputs?

You are evaluating the procedure, not performing it. Do not enable untrusted macros or change security settings.

#### Step 3: Plan Tests Without Executing Code

Imagine a disposable test copy with the example inputs (100, 60, 40), valid formulas in B5:B6, the campaign label in B8, and another worksheet containing unrelated data.

Complete the following test plan in your own words. Predict the intended result and identify a check that would confirm it. These are proposed tests, not results from an executed macro.

| Test Case | Expected Result and Verification |
|---|---|
| Reset a populated Entry form | |
| Reset an already empty Entry form | |
| Inspect B5 and B6 after reset | |
| Inspect B8 and other worksheets after reset | |
| Run the reviewed action with another worksheet active, in a controlled test copy | |
| Check protected worksheet with B2:B4 unlocked | |

In a real application, code should be understood and reviewed before running it in a disposable copy. A user should not click Reset Entry unintentionally, and stored campaign records should never be cleared by this operation. Macro actions are not generally recoverable using the ordinary Undo command.

#### Step 4: Answer the Questions

**Question 5:** Explain the two main problems with the supplied macro (its range and its worksheet reference). Include Copilot's corrected code as text and explain why it better matches the stated requirements. Describe how the Macro Recorder, VBA editor, and a labeled button could be used to implement the reviewed action.

**Question 6:** Include your completed test plan. Explain why testing a macro on a disposable copy is important, identify the file format required to preserve VBA macros, and describe one macro security practice. Clearly distinguish expected test results from actual execution.

Do not create or run either version of the macro for this AI lab.
