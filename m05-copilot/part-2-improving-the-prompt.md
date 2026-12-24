###### [Overview](overview) | [Part 1](part-1-planning-a-multi-sheet-summary) | Part 2 | [Part 3](part-3-auditing-the-recommendation) | [Part 4](part-4-evaluating-copilot)

### Part 2: Improving the Prompt

In previous labs, you learned that AI needs specific requirements. For a multi-sheet report, the requirements should describe not only the current workbook structure but also how the workbook may change.

The manager may add a **Forecast** worksheet between Central and West or rearrange regional worksheets. The Forecast worksheet contains estimates, not actual results from another region. The current report must still include only the actual results from East, Central, and West.

#### Step 1: Continue Your Conversation

Enter:

> The manager may insert a worksheet named Forecast between Central and West. It uses the same cell positions, but contains forecast amounts that must NOT be included in the actual profit-and-loss summary. The manager may also rearrange worksheet tabs.
>
> Explain what would happen to the 3-D SUM references when a new sheet is inserted between the endpoint sheets or an existing interior sheet is moved outside them.
>
> Recommend an alternative using SUM with explicit references to East, Central, and West. Provide formulas for total revenue and total expenses, and compare the benefits and limitations of the two approaches.
>
> Explain whether the alternative automatically includes a new legitimate region and whether that behavior is desirable for this reporting requirement.

Review Copilot's answer. A formula that is appropriate when sheet order is stable may be less appropriate when the intended membership and the sheet order can change independently.

#### Step 2: Add a Reporting Requirement

The manager may eventually ask each regional department to maintain a separate workbook.

Enter:

> Each department may eventually maintain its own Excel workbook. All regions must submit actual revenue and expenses for the same period using a common layout.
>
> Explain how these three Module 5 concepts could support reporting: a workbook template, named ranges, and external workbook references. Explain how workbook-level and worksheet-level name scope can matter when the same name is reused.
>
> Identify practical risks that would still need to be checked, including unavailable or outdated external sources and incorrectly defined names. Do not suggest disabling Excel security protections.
>
> Keep your explanation appropriate for a beginning Excel student. Clearly distinguish recommendations for the current single-workbook arrangement from recommendations for the future separate-workbook arrangement.

Read the response. Consider whether a shared template is enough to guarantee that all submitted data are correct.

#### Step 3: Answer the Questions

**Question 3:** What alternative formulas did Copilot recommend for revenue and expenses? Explain why explicitly naming the three worksheets may be preferable for the current reporting requirement, and identify one limitation of this approach.

**Question 4:** Describe how a common template, named ranges, and external workbook references could help the manager if departments maintain separate workbooks. Identify at least two specific checks needed to ensure the summary remains accurate, including one related to external links or named-range scope.
