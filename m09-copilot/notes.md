## Instructor Notes

**Module:** 9, Analyzing a Business Plan  
**Points:** 20  
**Estimated Time:** 30–35 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO4  
**Supporting SLO:** SLO3

### Alignment With Module 9

| Session | Excel Skills | Copilot Lab Connection |
|---|---|---|
| [9.1](https://philcarter.github.io/COMP-109-Lecture/pages/m09a) | Financial functions; amortization; interest and principal payments | Specify the payment frequency, periods, and cash flow signs; check the first amortization row |
| [9.2](https://philcarter.github.io/COMP-109-Lecture/pages/m09b) | Income statements; interpolation/extrapolation; depreciation | Distinguish assumptions from actual data; evaluate projected revenue, depreciation, interest, and principal |
| [9.3](https://philcarter.github.io/COMP-109-Lecture/pages/m09c) | Payback; NPV; IRR; formula auditing | Detect a plausible but incorrect formula; independently verify discounted cash flows and test the effect of the discount rate |

### SLO Alignment

**Primary outcome — SLO4:** Conduct data analysis using a range of Excel tools and techniques.

**Supporting outcome — SLO3:** Manipulate data by applying advanced formulas and data tools.

### AI Learning Progression

Module 8 emphasized the importance of including all business constraints in a model. Module 9 extends that competency to the interpretation and auditing of financial results. Students learn that an apparently valid formula can misrepresent the timing or direction of cash flows and that a projection must be distinguished from actual financial data.

Students write an original follow-up prompt, independently check financial arithmetic, and verify a small investment model in Excel. This activity supplements rather than duplicates the Cengage SAM exercises. Full amortization and depreciation schedules, and comprehensive income statements, remain part of the existing coursework.

### Expected Answers

#### Part 1: Checking Financial Functions

**Q1:** The monthly rate is 6% ÷ 12 = 0.5%. The total number of periods is 3 × 12 = 36. The first period is 1, and type defaults to 0 for end-of-period payments.

- PMT: `=PMT(B3/B5,B4*B5,B2)`
- IPMT: `=IPMT(B3/B5,1,B4*B5,B2)`
- PPMT: `=PPMT(B3/B5,1,B4*B5,B2)`

With positive loan proceeds, all three functions return negative payment cash flows from the borrower’s perspective. The incorrect formula `=PMT(B3,B4*B5,B2)` treats the annual rate as a monthly rate, even though it uses monthly periods. Accept equivalent correct formulas, including explicit optional arguments, or consistent opposite signs if students explain the presentation convention.

**Q2:**

| Measure | Expected Amount (positive magnitude) |
|---|---:|
| Monthly payment | $365.06 |
| First month's interest | $60.00 |
| First month's principal repayment | $305.06 |
| Closing loan balance | $11,694.94 |

Independent check: interest = 12,000 × 0.005 = 60; principal = 365.063249... − 60 = 305.063249...; new balance = 12,000 − 305.063249... = 11,694.936751.... Signed IPMT + PPMT equals signed PMT. In a full amortization schedule, interest and principal should sum to each payment, balances should reconcile from row to row, and the ending balance should be approximately zero. Preserve full precision for calculations and round for display.

#### Part 2: Evaluating Financial Assumptions

**Q3:** The linear increase per year is (26,000 − 20,000) ÷ 2 = $3,000. Year 2 revenue = $23,000 (interpolation); Year 4 revenue = $29,000 (extrapolation). Annual straight-line depreciation = (12,000 − 2,000) ÷ 5 = $2,000. Excel uses SLN(cost, salvage, life), with cell references when inputs are stored in a worksheet; `=SLN(12000,2000,5)` illustrates the given values.

Year 2 income before taxes = 23,000 − 9,000 − 2,000 − 600 = $11,400. Depreciation is a noncash expense; interest is an expense; principal repayment reduces the outstanding loan liability and is not an income-statement expense. Principal repayment nevertheless affects cash outflows.

**Q4:** Revised Year 2 revenue = 20,000 × 1.10 = $22,000. Revised income before taxes = 22,000 − 9,000 − 2,000 − 600 = $10,400. Both are $1,000 less than the original projection. The forecast depends on the assumed trend; neither assumption is proof of future revenue. Accept original prompts that accurately communicate the new assumption and ask for a meaningful comparison.

#### Part 3: Auditing Investment Calculations

**Q5:** Payback measures when the initial cost is recovered from undiscounted cash flows. Cumulative cash flow is -$10,000 at year 0, -$6,000 at the end of year 1, -$2,000 at the end of year 2, and $2,000 at the end of year 3. Recovery occurs at the end of year 3 under the given year-end timing. A 2.5-year interpolated estimate requires a separate assumption of evenly received cash during year 3; accept it with that qualification.

NPV expresses the net value of the modeled cash flows at the given discount rate. IRR is the periodic rate at which that net value is zero. The formula `=NPV(E2,B2:B5)` discounts the time-zero cost by one year and shifts the future flows by one period. Correct NPV: `=B2+NPV(E2,B3:B5)`. The original IRR formula, `=IRR(B2:B5)`, is correct because the values include the initial outflow.

**Q6:**

| Calculation | Expected Excel Result |
|---|---:|
| Original NPV at 8% | $285.54 |
| Corrected NPV at 8% | $308.39 |
| Corrected NPV at 12% | -$392.67 |
| IRR | 9.70% |
| NPV using IRR as discount rate | Approximately $0.00 |

Independent check at 8%: -10,000 + 4,000/1.08 + 4,000/1.08^2 + 4,000/1.08^3 = $308.387949... . At 12%, the discounted future inflows are worth less than the initial cost. The IRR of approximately 9.7010% is determined by the cash flows and remains unchanged when the evaluation discount rate changes. Use the unrounded IRR from E5 in E6. The sign change illustrates sensitivity to the discount rate, not a guarantee of actual investment performance.

Selecting a formula and inspecting referenced cells (or using Trace Precedents in desktop Excel) reveals the source data, but the student must still evaluate how the function interprets the timing. The faulty NPV produces a plausible positive result, so a lack of error messages is not evidence of correctness.

#### Part 4: Evaluating Copilot

**Q7:** A strong response identifies a benefit (such as explaining the rate and period arguments or finding a timing error), a limitation (such as an incorrect assumption or formula that returns a plausible value), and a concrete independent check using Excel, arithmetic, or formula auditing.

### Grading Rubric

| Question | Criteria | Points |
|---|---|---:|
| 1 | Appropriate formulas, periods, sign convention, and error identification | 3 |
| 2 | Correct loan amounts and independent reconciliation | 2 |
| 3 | Revenue estimates, depreciation, income, and account treatment | 3 |
| 4 | Original follow-up prompt, revised calculations, and interpretation | 3 |
| 5 | Financial measures, payback, and correct NPV formula | 3 |
| 6 | Excel test results, evidence of auditing, and interpretation | 3 |
| 7 | Benefit, limitation, and specific verification method | 3 |
| **Total** | | **20** |

### Grading Considerations

- Assess understanding and reasoning, not whether a particular AI returns the expected wording. Students who correct inaccurate AI outputs demonstrate the desired competency.
- Accept equivalent formulas using meaningful named ranges or consistent sign conventions.
- Allow reasonable rounding differences in reported financial values. Calculations should retain full precision.
- Students can inspect formulas using the Formula Bar if Trace Precedents is unavailable.
- The three parts use independent fictional examples. No real financial recommendation, tax treatment, or personal data is needed.
- Accept Copilot or ChatGPT under the course AI policy; no paid AI subscription is required.
- Do not require a workbook, screenshots, or full conversation transcript. Look for the student's reported calculations, original prompt, and evidence of independent verification.
