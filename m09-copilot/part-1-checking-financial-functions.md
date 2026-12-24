###### [Overview](overview) | Part 1 | [Part 2](part-2-evaluating-financial-assumptions) | [Part 3](part-3-auditing-investment-calculations) | [Part 4](part-4-evaluating-copilot)

### Part 1: Checking Financial Functions

A small business borrows $12,000 at a fixed annual nominal interest rate of 6%, compounded monthly. The loan will be repaid through equal monthly payments over three years. Payments occur at the end of each month. Assume no fees, extra payments, or remaining balance at the end of the loan.

The manager wants to calculate the monthly payment and understand how much of the first payment goes toward interest and principal.

#### Step 1: Open Copilot

Open <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a> and start a new conversation.

#### Step 2: Enter This Prompt

> I am learning Excel financial functions. My worksheet contains a loan amount of $12,000 in B2, an annual nominal interest rate of 6% in B3, a loan term of 3 years in B4, and 12 payments per year in B5. Payments are monthly, at the end of each month; interest compounds monthly, and the loan is fully repaid with no fees or additional payments.
>
> Recommend formulas that reference these cells to calculate the regular monthly payment with PMT and the first month's interest and principal portions with IPMT and PPMT. Use the borrower's cash flow perspective, with the loan proceeds positive and payments negative. Explain the rate, number of periods, payment period, and signs. Show the expected numerical results.

Review the formulas. Confirm that the annual interest rate is converted to a monthly rate and the loan term is expressed in months.

#### Step 3: Challenge a Possible Formula Error

Enter:

> A colleague suggested =PMT(B3,B4*B5,B2). Excel accepts this formula. Explain what is wrong with it, even though it returns a number. Then show how the correct PMT, IPMT, and PPMT results relate to each other and how the first month's closing loan balance can be calculated.

Independently calculate the first month's interest using the original loan balance and monthly rate. Using the payment amount from the AI's corrected recommendation, check whether the principal portion equals the payment amount minus the interest amount, and whether the closing balance equals the original balance minus the principal repayment. Treat these amounts as positive magnitudes when performing the checks.

#### Step 4: Answer the Questions

**Question 1:** Report the recommended PMT formula and the first-month IPMT and PPMT formulas. Explain the monthly interest rate, the total number of periods, and why these functions return negative values under the stated sign convention. Identify the error in the colleague's formula.

**Question 2:** Report the monthly payment, first month's interest, principal repayment, and closing balance, rounded to cents. Show your independent arithmetic for checking the interest, principal, and closing balance. Explain how these checks could help when reviewing a full amortization schedule.
