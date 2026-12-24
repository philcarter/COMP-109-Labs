###### [Overview](overview) | [Part 1](part-1-asking-copilot-to-recommend-a-chart) | [Part 2](part-2-refining-the-analytical-question) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Challenging Misleading Chart Advice

The Module 4 lectures discuss how chart design can affect the presentation of data. Choices such as axis limits and three-dimensional effects can change how readers perceive differences, even when the underlying numbers are correct.

#### Step 1: Start a New Copilot Conversation

Enter:

> I am preparing an Excel chart comparing the one-year returns of four fictional investments: Fund A: 6.0%; Fund B: 8.5%; Fund C: 5.5%; Fund D: 10.0%.
>
> Someone suggests using a 3-D column chart and setting the vertical axis minimum to 5% so the differences look more dramatic.
>
> Explain separately how the 3-D effect and the 5% axis minimum could affect a reader's interpretation. Are these choices appropriate for a fair comparison? Explain your reasoning.

Review the response. Consider whether Copilot has explained the effect of each design choice rather than merely telling you to avoid it.

#### Step 2: Challenge Copilot's Recommendation

Write your own follow-up prompt asking Copilot to recommend a more accurate and readable chart. Include the context and specific design requirements that are important to you.

For example, you may ask Copilot to:

- Compare the effects of starting the vertical axis at different values.
- Explain why a 2-D chart might communicate differences more clearly.
- Recommend a title, axis labels, and appropriate units.
- Explain when a narrower axis might be useful in a different type of chart and how it should be disclosed.

Write an original prompt rather than copying these suggestions word for word.

#### Step 3: Verify the Advice in Excel

Independently examine the effect of changing the vertical axis. Use the four investment names and returns from Part 1.

1. Enter the investment names in A1:A5 and the corresponding returns in B1:B5, including the headings in row 1. Enter the returns as percentages (for example, type 6.0%).
2. Select A1:B5 and insert a 2-D clustered column chart.
3. Give the chart a descriptive title and format the vertical axis as a percentage. Set its minimum to 0 and maximum to 0.12 (12%).
4. Copy the chart. Keep the same data source, chart type, size, and formatting. In the copy, change only the vertical axis minimum to 0.05 (5%). Keep the same maximum of 12%. Clearly identify this copy as the 5% minimum version.
5. Compare the two charts. Focus on the apparent height difference between Fund C (5.5%) and Fund D (10.0%).

To change the axis bounds, right-click the vertical axis, select **Format Axis**, and edit the **Bounds** under **Axis Options**.

Before viewing the second chart, predict whether Fund D will appear more or less different from Fund C. Check your prediction against what you observe.

Both versions contain the same four return values. Calculate the actual difference between Fund D and Fund C in percentage points. Compare that difference with the visual impression created by each chart.

#### Step 4: Answer the Questions

**Question 5:** Identify the two potentially misleading design choices in Step 1. Explain the effect of each on the reader's interpretation.

**Question 6:** Include your original follow-up prompt and briefly summarize Copilot's revised recommendation. Report the actual difference between Fund C and Fund D in percentage points and describe what you observed when you changed the vertical axis minimum from 0% to 5%. Which version would you use in the manager's report, and why?

You do not need to submit your practice workbook or chart images.
