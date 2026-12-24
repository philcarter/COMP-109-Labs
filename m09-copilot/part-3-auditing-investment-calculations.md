###### [Overview](overview) | [Part 1](part-1-checking-financial-functions) | [Part 2](part-2-evaluating-financial-assumptions) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Auditing Investment Calculations

A fictional business is evaluating an equipment project with an initial cost of $10,000, followed by estimated net cash inflows of $4,000 at the end of each of the next three years. Use an annual discount rate of 8%. Assume no other cash flows.

| Year | Net Cash Flow |
|---:|---:|
| 0 (today) | -$10,000 |
| 1 | $4,000 |
| 2 | $4,000 |
| 3 | $4,000 |

The manager uses payback period, net present value (NPV), and internal rate of return (IRR) to evaluate the project. Each measure answers a different financial question.

#### Step 1: Ask Copilot to Review the Model

Start a new conversation and enter:

> I am learning Excel financial analysis. My worksheet has years 0 through 3 in A2:A5 and their net cash flows of -10000, 4000, 4000, and 4000 in B2:B5. Year 0 is today; the three future inflows occur at year-end. The annual discount rate is 8% in E2.
>
> Explain what payback period, NPV, and IRR each measure. A colleague entered =NPV(E2,B2:B5) for NPV and =IRR(B2:B5) for IRR. Review both formulas. Identify any timing or cell-range error, explain why Excel might return a plausible number even when a formula is wrong, and recommend corrections where necessary. Show how to use IRR as a check on NPV. Do not claim to have inspected my workbook.

Review Copilot's response. In particular, identify when Excel assumes that the first cash flow passed into its NPV function occurs.

#### Step 2: Test the Financial Calculations in Excel

Use a blank worksheet and enter these values:

| Cell | Value |
|---|---|
| A1 | Year |
| B1 | Net Cash Flow |
| A2 | 0 |
| B2 | -10000 |
| A3 | 1 |
| B3 | 4000 |
| A4 | 2 |
| B4 | 4000 |
| A5 | 3 |
| B5 | 4000 |
| D2 | Discount rate |
| E2 | 8% |

Enter the following labels and calculations:

| Cell | Label or Formula |
|---|---|
| D3 | Original NPV |
| E3 | `=NPV(E2,B2:B5)` |
| D4 | Corrected NPV |
| E4 | Enter the corrected NPV formula after evaluating Copilot's advice. |
| D5 | IRR |
| E5 | `=IRR(B2:B5)` |

Format the NPV results as currency and the IRR as a percentage with at least two decimal places.

Audit the original and corrected NPV formulas by selecting each result cell and examining the Formula Bar. On desktop Excel, you can also use **Formulas > Trace Precedents**. Identify where the initial cost and the later cash flows are referenced and how the formulas treat their timing. A formula error can be a logic error even when Excel displays no error code.

Independently calculate the discounted value of each future cash flow using the formula:

`Present value = Future cash flow / (1 + discount rate)^year`

Add the discounted future cash flows and subtract the original $10,000 cost. Compare that result with your corrected Excel NPV.

#### Step 3: Perform Two Additional Checks

1. Change the discount rate in E2 to **12%**. Record the corrected NPV and compare it with the value at 8%. Did the NPV change sign? Did IRR change?
2. Restore E2 to 8%. Then type `=B2+NPV(E5,B3:B5)` in E6 to verify the NPV using the full-precision IRR as the discount rate. Record the result. A tiny rounding difference from zero is acceptable.

Complete this table using your Excel results:

| Calculation | Actual Excel Result |
|---|---:|
| Original NPV at 8% | |
| Corrected NPV at 8% | |
| Corrected NPV at 12% | |
| IRR | |
| NPV using IRR as discount rate | |

For simple payback, identify the first year-end at which the undiscounted cumulative cash flow is nonnegative. A fractional estimate is possible only if you assume that cash is received throughout the year; the stated project uses year-end cash flows.

#### Step 4: Answer the Questions

**Question 5:** Explain what payback period, NPV, and IRR measure. At which year-end is the initial cost recovered? Identify the erroneous NPV formula, explain how it mishandles the initial investment, and state the corrected formula.

**Question 6:** Include your completed Excel test table. Explain how you identified the timing error by examining formula references and how the independent discounted cash flow calculation confirmed your corrected NPV. What does the change from 8% to 12% illustrate about financial assumptions, and why should NPV be approximately zero when the discount rate equals the IRR?

You do not need to submit your practice workbook.
