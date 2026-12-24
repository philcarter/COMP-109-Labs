###### [Overview](overview) | [Part 1](part-1-checking-financial-functions) | Part 2 | [Part 3](part-3-auditing-investment-calculations) | [Part 4](part-4-evaluating-copilot)

### Part 2: Evaluating Financial Assumptions

A different fictional business is preparing an income statement. It has the following information:

| Item | Amount |
|---|---:|
| Year 1 sales revenue | $20,000 |
| Year 3 projected sales revenue | $26,000 |
| Year 2 total cash operating expenses | $9,000 |
| Equipment purchase cost | $12,000 |
| Equipment salvage value | $2,000 |
| Equipment useful life | 5 years |
| Year 2 loan interest expense | $600 |
| Year 2 principal repayment | $3,000 |

Assume straight-line depreciation for a full year, no additional expenses, no taxes, and a linear revenue trend between Year 1 and Year 3 for the initial projection. The loan figures are supplied for this example; do not use the loan from Part 1.

#### Step 1: Start a New Conversation

Enter:

> I am preparing a fictional Excel income statement. Year 1 sales revenue is $20,000 and Year 3 projected revenue is $26,000. Assume a linear trend between these values. Year 2 cash operating expenses are $9,000. Equipment costs $12,000, has a $2,000 salvage value, and a useful life of 5 years. Use straight-line depreciation for a full year. Year 2 loan interest expense is $600, and principal repayment is $3,000. Ignore taxes and assume no other expenses.
>
> Explain how to estimate Year 2 revenue using linear interpolation and Year 4 revenue by extending the same linear trend. Recommend an Excel function for annual straight-line depreciation. Calculate Year 2 income before taxes and explain whether depreciation, loan interest, and loan principal repayment belong on the income statement. Clearly identify assumptions rather than treating projections as actual results.

Review Copilot's recommendation. Pay attention to the distinction between expenses that reduce reported income and cash payments that reduce a loan balance.

#### Step 2: Challenge the Assumptions

Management now wants to test a different assumption: sales in Year 2 grow by 10% from Year 1 rather than following the original linear interpolation. Keep the other Year 2 figures unchanged. This is a separate scenario, not a requirement to reach the earlier Year 3 projection.

Write your own follow-up prompt asking Copilot to compare Year 2 revenue and income under the two assumptions, and to explain why one estimate should not be presented as a guaranteed forecast.

Save your original prompt for Question 4. Calculate the revised revenue and income yourself before accepting Copilot's answer.

#### Step 3: Answer the Questions

**Question 3:** Report estimated revenue for Years 2 and 4 under the original linear trend, annual depreciation, and Year 2 income before taxes. Include the Excel depreciation function and explain why loan principal repayment and depreciation are treated differently on an income statement.

**Question 4:** Include your original follow-up prompt and summarize Copilot's response. Report your own calculations for Year 2 revenue and income under the 10% growth assumption. Explain how the change in assumptions affects the financial projection and why the projected values should be labeled as estimates.
