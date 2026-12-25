###### [Overview](overview) | [Part 1](part-1-designing-an-entry-interface) | Part 2 | [Part 3](part-3-reviewing-macro-behavior) | [Part 4](part-4-evaluating-copilot)

### Part 2: Validating and Protecting Inputs

The nonprofit wants to prevent accidental data-entry errors and protect its calculations while still allowing volunteers to enter campaign figures.

#### Step 1: Ask Copilot to Recommend Validation and Protection

Continue your conversation:

> In my Entry worksheet, B2:B4 are editable campaign counts, B5 calculates conversion rate, B6 displays input status, and B8 contains a fixed campaign label. Each count must be a whole number from 0 through 1,000. Contacted must be at least pledged, and pledged must be at least donated. All three count cells must be filled before the values are considered valid.
>
> Recommend appropriate Excel Data Validation settings, an input message, and an error alert style. Explain the difference between individually valid numbers and a valid set of counts. Recommend which cells should be unlocked, which should remain locked, when worksheet protection takes effect, and how protecting workbook structure differs from worksheet protection. Explain how hiding supporting information differs from securing confidential data.

#### Step 2: Challenge the Recommendation

Write your own follow-up prompt asking Copilot to investigate what happens if all three counts are initially valid but a volunteer later decreases the contacted count below the existing pledged count.

Ask for a specific check that would detect this cross-field error, including cases where data are pasted or an input remains blank. Save your original prompt for Question 3.

#### Step 3: Build and Test a Small Validation Example

Use the Entry worksheet from Part 1.

1. Select B2:B4 and open **Data > Data Validation**.
2. On the Settings tab, choose **Whole number**, **between**, minimum 0 and maximum 1000. Allow blank cells while preparing the form (Ignore blank may remain checked).
3. Add a short input message such as "Enter a whole number from 0 to 1,000."
4. Enable the error alert and select the **Stop** style. Enter a clear message explaining the acceptable range.
5. Try typing -1, 1001, and 2.5 directly into one of the count cells, pressing Enter after each attempt. Cancel or correct each rejected entry. Record the observed behavior. Also check that 0 and 1000 can be entered.

This rule checks each individual entry but does not guarantee that the three counts are consistent with one another. It also does not reliably prevent every invalid value introduced by pasting or other mechanisms.

Create a separate status calculation. In B6, enter:

```excel
=IF(COUNT(B2:B4)<>3,"Check inputs",IF(AND(B2>=B3,B3>=B4,B4>=0,B2<=1000,B2=INT(B2),B3=INT(B3),B4=INT(B4)),"Valid","Check inputs"))
```

The status formula checks that all three inputs are numeric and that they satisfy the whole-number, range, and sequential-stage rules.

Replace the original B5 formula with:

```excel
=IF(B6<>"Valid","Check inputs",IFERROR(B4/B2,"No contacts"))
```

Keep B5 formatted as a percentage. When the status is invalid, the conversion rate displays an informative message instead of a potentially misleading number. When the inputs are valid and no one has been contacted, conversion is undefined.

Before entering each test case below, predict the expected status and conversion display. Enter the values directly. For the missing value, use Delete or Clear Contents to leave B4 empty.

| Contacted | Pledged | Donated | Expected Status | Actual Excel Status | Actual Conversion Display |
|---:|---:|---:|---|---|---|
| 100 | 60 | 40 | | | |
| 100 | 60 | 0 | | | |
| 0 | 0 | 0 | | | |
| 50 | 60 | 40 | | | |
| 100 | 60 | 61 | | | |
| 100 | 60 | *(blank)* | | | |
| 1000 | 1000 | 1000 | | | |

Restore the example values 100, 60, and 40 afterward.

#### Step 4: Test Worksheet Protection

Unlock B2:B4 using Format Cells > Protection (clear Locked). Keep B5, B6, and the campaign label B8 locked. Turn on Protect Sheet without setting a password for this practice exercise.

Try editing one count and then attempt to replace the formula in B5. Confirm whether the input remains editable and the calculated cell is protected. Restore the example inputs and unprotect the practice sheet when finished.

Worksheet protection helps prevent accidental edits. It is not a confidentiality or access-control system. No password or workbook structure protection is required for this test.

#### Step 5: Answer the Questions

**Question 3:** Describe the validation and protection settings Copilot recommended. Include your original follow-up prompt and explain why individual validation does not guarantee consistent campaign counts. Distinguish worksheet protection, workbook structure protection, and hiding rows, columns, or sheets.

**Question 4:** Include your completed validation test table and report what happened when you typed the three prohibited values and the two permitted boundary values. Did protecting the worksheet allow you to edit an input but prevent changing the formula? Explain how the status calculation and informative conversion message improve the original IFERROR formula.

You do not need to submit your practice workbook.
