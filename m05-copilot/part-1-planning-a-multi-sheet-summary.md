###### [Overview](overview) | Part 1 | [Part 2](part-2-improving-the-prompt) | [Part 3](part-3-auditing-the-recommendation) | [Part 4](part-4-evaluating-copilot)

### Part 1: Planning a Multi-Sheet Summary

**Scenario**

A company prepares monthly profit-and-loss reports for three regions. The regional worksheets use the same layout, report the same period, and contain actual revenue and expenses in US dollars.

The worksheets are named **East**, **Central**, and **West**, in that order. They are next to one another in the same Excel workbook.

The example uses the following fictional data:

| Worksheet | Revenue in B8 | Expenses in B12 |
| --- | ---: | ---: |
| East | $82,000 | $61,000 |
| Central | $74,000 | $58,000 |
| West | $95,000 | $70,000 |

Your manager wants a **Summary** worksheet that shows total revenue, total expenses, and profit (total revenue minus total expenses) for these three regions only.

The worksheet tabs initially appear in this order:

**Summary | East | Central | West**

The Summary worksheet will contain:

| Cell | Contents |
| --- | --- |
| A2 | Total Revenue |
| A3 | Total Expenses |
| A4 | Profit |
| B2:B4 | Calculated summary results |

#### Step 1: Open Microsoft Copilot

- Go to <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a>.
- Start a new conversation.

Before asking Copilot, consider which type of reference from Session 5.1 could summarize the same cell across several worksheets.

#### Step 2: Enter This Prompt

> I am a college student learning Microsoft Excel. I have one workbook with four worksheets in this order: Summary, East, Central, and West. The three regional worksheets are adjacent and have identical layouts.
>
> Each regional worksheet contains revenue in B8 and expenses in B12 for the same reporting period, in US dollars.
>
> I need formulas on the Summary worksheet for total revenue in B2, total expenses in B3, and profit (revenue minus expenses) in B4. Only East, Central, and West should be included.
>
> Use the SUM function with 3-D references for revenue and expenses. Calculate profit using the totals on the Summary worksheet.
>
> Provide the three formulas, explain what each does, and identify assumptions that must be true for the formulas to produce a correct report.

Read Copilot's response and compare its explanation with the Module 5 lecture.

#### Step 3: Answer the Questions

**Question 1:** What formulas did Copilot recommend for total revenue, total expenses, and profit? Include the three formulas.

**Question 2:** Explain at least two assumptions that must be true for these formulas to produce a correct summary. Consider worksheet order, cell locations, and the reporting requirements.
