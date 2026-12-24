###### [Overview](overview) | [Part 1](part-1-choosing-an-analysis-method) | Part 2 | [Part 3](part-3-planning-an-interactive-report) | [Part 4](part-4-evaluating-copilot)

### Part 2: Designing a PivotTable

A PivotTable can summarize the same dataset in different ways. Your manager now wants to compare **total engagements by platform and post type** for all six posts, not just the qualifying Instagram posts from Part 1.

#### Step 1: Continue Your Conversation

Enter:

> Use the fictional dataset from Part 1, with these additional field values:
>
> - P101, Instagram, Image, 4/3/2025, 120
> - P102, Facebook, Video, 4/5/2025, 85
> - P103, Instagram, Video, 4/12/2025, 190
> - P104, LinkedIn, Image, 4/14/2025, 60
> - P105, Instagram, Image, 5/2/2025, 95
> - P106, Facebook, Image, 5/9/2025, 140
>
> Design an Excel PivotTable to compare total engagements by Platform and Post Type, using all records initially. Specify exactly which fields belong in Rows, Columns, Values, and Filters.
>
> Explain why the Engagements field should use Sum rather than Count for this question. Explain how the Date field could support a month-specific report and how to verify the totals. Do not claim to have created or inspected a PivotTable.

Review Copilot's recommendation against the Module 7 lectures.

#### Step 2: Independently Verify the PivotTable

Calculate the totals for each platform and post type from the source records before checking Excel's results.

Convert A1:E7 to an Excel table named MediaPosts. Do not include the separate formula verification cells in G:H.

Create a PivotTable from MediaPosts on a new worksheet:

- Put Platform in Rows.
- Put Post Type in Columns.
- Put Engagements in Values, summarized by Sum.
- Initially leave all dates included. You will apply the date filter in Part 3.

Complete this table using the actual PivotTable results:

| Platform | Image | Video | Grand Total |
| --- | ---: | ---: | ---: |
| Facebook | | | |
| Instagram | | | |
| LinkedIn | | | |
| Grand Total | | | |

A blank cell for a platform and post-type combination with no matching records is acceptable. A blank is not evidence of a recorded post with zero engagements.

Compare the PivotTable grand total with the sum of the six individual engagement counts.

Temporarily change the Values field from Sum to Count using Value Field Settings. Record the grand total and explain why it is different. Return the Values field to Sum before continuing.

#### Step 3: Answer the Questions

**Question 3:** Identify Copilot's recommended Rows, Columns, Values, and Filters fields. Explain why the selected summary function is appropriate and how you would use Date to restrict the reporting period.

**Question 4:** Include your completed all-date PivotTable results. Compare the grand total using Sum of Engagements with the grand total using Count of Engagements. Which answers the manager's question, and why? Explain how you reconciled the correct result with the source data.
