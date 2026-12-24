###### [Overview](overview) | [Part 1](part-1-choosing-an-analysis-method) | [Part 2](part-2-designing-a-pivottable) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Planning an Interactive Report

The marketing manager wants a report that can be explored without rebuilding the analysis each time. Interactive controls are useful only if the charts and summaries reflect the intended selection.

#### Step 1: Ask for an Interactive Report

Continue the conversation and enter:

> I have an Excel table named MediaPosts containing Post ID, Platform, Post Type, Date, and Engagements. My PivotTable shows total engagements by platform and post type.
>
> Recommend a PivotChart that communicates this comparison, a slicer that could filter multiple compatible PivotTables, and a timeline that could restrict the analysis to a selected date range.
>
> Explain what each control would help a manager investigate. Explain how to check that the related PivotTables and charts use the same filters. Keep the chart titles and metric labels clear so the manager does not confuse total engagements with the number of posts.

Review the recommendation.

#### Step 2: Challenge the Recommendation

Write your own follow-up prompt asking Copilot to explain a technical limitation or possible reporting error and recommend a specific check.

You might ask how to verify that:

- A shared slicer controls all the intended compatible PivotTables.
- The timeline uses an actual Excel date field rather than text.
- A PivotChart reflects the filters on its underlying PivotTable.
- A report does not mix May-only data with all-date results.
- PivotTables reflect updated source data.

Write an original prompt rather than copying the suggestions word for word.

#### Step 3: Verify a Change in Reporting Period

Before filtering your PivotTable, determine which posts occurred in May 2025 and calculate their total engagements independently.

Use your existing PivotTable from Part 2 and add Date to the Filters area. Select the two May dates (5/2/2025 and 5/9/2025). If Excel groups dates automatically, select May using the grouped month field. Alternatively, use a timeline set to May 2025 if it is available.

Check that the Values field still uses Sum. Complete the following table:

| Measure | All Dates | Your Expected May Result | Actual Excel May Result |
| --- | ---: | ---: | ---: |
| Facebook total engagements | | | |
| Instagram total engagements | | | |
| LinkedIn total engagements | | | |
| Grand total engagements | | | |

If a platform does not appear after filtering, record it as "no matching posts" rather than assuming that a post with zero engagements occurred.

Clear the filter and verify that the original all-date grand total returns.

The small PivotTable test is required, but you do not need to create a full dashboard, additional PivotTables, a PivotChart, or a slicer/timeline for this lab. You are evaluating and verifying the recommended reporting approach.

#### Step 4: Answer the Questions

**Question 5:** Describe Copilot's recommended PivotChart, slicer, and timeline. Explain what each would help the manager investigate.

**Question 6:** Include your original follow-up prompt and briefly summarize Copilot's response. Include your completed reporting-period test table, identify how the leading platform changes when only May posts are selected, and explain one important requirement or verification step for ensuring that multiple PivotTables and PivotCharts show consistent results.
