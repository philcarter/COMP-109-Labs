## Instructor Notes

**Module:** 7, Preparing a Social Media Marketing Report  
**Lab:** Using AI to Plan and Evaluate Social Media Data Analysis  
**Points:** 20  
**Estimated time:** approximately 25–30 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO4  
**AI access:** Microsoft Copilot recommended, with alternatives per course policy.  
**Excel requirement:** Six-record table, two conditional formulas, and one PivotTable; no workbook submission.

### Alignment With Module 7

| Lecture / Session | AI Lab Connection |
| --- | --- |
| [7.1: Summary IF Functions and VLOOKUP](https://philcarter.github.io/COMP-109-Lecture/pages/m07a) | Select COUNTIFS or SUMIFS for a specified question; verify multiple criteria and the threshold |
| [7.2: PivotTables](https://philcarter.github.io/COMP-109-Lecture/pages/m07b) | Plan Rows, Columns, Values, and Filters; distinguish Sum from Count; reconcile the grand total |
| [7.3: PivotCharts and Slicers](https://philcarter.github.io/COMP-109-Lecture/pages/m07c) | Plan a PivotChart, shared slicer, and timeline; verify date-filtered results and consistent filter connections |

The lab emphasizes choosing an appropriate analytical method rather than trying to cover every technical command. Approximate-match lookups, other logical and summary IF functions, formatting, and creation of full interactive reports remain part of lecture and SAM work.

### SLO Alignment

**Primary Outcome: SLO4** — Conduct data analysis using a range of Excel tools and techniques.

The lab supports SLO4 through selecting and comparing analytical methods, verifying conditional calculations, and interpreting PivotTable results. It also reinforces SLO3. SAM continues to assess hands-on Excel proficiency across the full module.

### Expected Student Learning

- The analytical question determines the metric and tool.
- COUNTIFS counts qualifying records, while SUMIFS adds the specified numeric values for qualifying records.
- A PivotTable's Values area must use the aggregation that answers the question.
- Valid dates and consistent filter connections are essential to interactive reports.
- A filtered result can change the conclusion even when the source records have not changed.
- AI-generated plans and recommendations are not evidence of accurate workbook calculations or valid source data.

### Expected Answers

**Q1:** The expected formulas on Media are:

- `=COUNTIFS(B2:B7,"Instagram",E2:E7,">100")`
- `=SUMIFS(E2:E7,B2:B7,"Instagram",E2:E7,">100")`

The qualifying records are P101 (120) and P103 (190). There are **2 qualifying posts** and **310 qualifying engagements**. The full Instagram dataset contains three posts, but P105 has 95 engagements and does not qualify.

**Q2:** COUNTIFS answers how many posts meet both criteria; SUMIFS answers how many engagements those posts generated. The threshold is strict: exactly 100 would not qualify. Verify by manually identifying records and adding 120 + 190. Counting all Instagram posts or summing all Instagram engagements would answer different questions.

**Q3:** Recommended PivotTable layout: Platform in Rows, Post Type in Columns, Sum of Engagements in Values, and Date in Filters when filtering is needed (initially all dates). A transposed layout is also defensible if it clearly answers the same comparison. Date must contain recognized Excel dates for reliable grouping, date filters, or a timeline.

**Q4:** Expected all-date totals:

| Platform | Image | Video | Grand Total |
| --- | ---: | ---: | ---: |
| Facebook | 140 | 85 | 225 |
| Instagram | 215 | 190 | 405 |
| LinkedIn | 60 | — | 60 |
| Grand Total | 415 | 275 | 690 |

LinkedIn has no video record; a blank or configured zero display is acceptable if interpreted correctly.

The sum of the six source engagement counts is 120 + 85 + 190 + 60 + 95 + 140 = **690**. Changing the Values aggregation to Count of Engagements produces **6** because all six records have a numeric, nonblank engagement count. Count is not a total of engagements. If an engagement count were blank, Count of Engagements would not necessarily equal the post count; use the complete Post ID field when counting posts.

For additional instructor context only, an all-date average engagements per post is 690/6 = 115; an engagement rate would require an explicitly defined denominator, such as impressions. Neither is the same as the total engagement metric used here.

**Q5:** A 2-D clustered column PivotChart with Platform as categories, Post Type as series, and Sum of Engagements as Values is defensible. A stacked column chart could also depict the contribution of post types to platform totals. A Platform slicer can filter compatible PivotTables, while a date timeline can restrict the report to a selected period. A shared slicer must be connected to each compatible PivotTable (typically sharing the same source/cache or data model); PivotCharts reflect the underlying PivotTables rather than accepting a slicer connection directly. Use Report Connections or PivotTable Connections to inspect the intended connections.

**Q6:** The May records are P105 (Instagram Image, 95) and P106 (Facebook Image, 140). Expected results:

| Measure | All Dates | Your Expected May Result | Actual Excel May Result |
| --- | ---: | ---: | ---: |
| Facebook total engagements | 225 | 140 | 140 |
| Instagram total engagements | 405 | 95 | 95 |
| LinkedIn total engagements | 60 | No matching posts | No matching posts |
| Grand total engagements | 690 | 235 | 235 |

Depending on PivotTable options, LinkedIn may be omitted or appear blank/zero after filtering; accept either when the student explains that it has no qualifying posts. Instagram leads in all-date engagements (405); Facebook leads in May (140). Clearing the filter restores 690.

Accept original follow-up prompts about date validity, refresh status, conflicting filter settings, aggregation methods, or shared slicer/timeline compatibility and connections. Look for a concrete verification method and a clear distinction between an absent record and a record with zero engagements.

**Q7:** Accept one specific benefit, limitation, and independent verification method supported by the student's experience. Examples: AI helps select a formula or layout but can confuse a count and sum; manually identify the included records, reconcile totals, verify Value Field Settings, inspect filter states, and refresh or check connections as appropriate.

### Grading Rubric

| Criteria | Points |
| --- | ---: |
| Q1 – Conditional formulas, matching IDs, and verified results | 3 |
| Q2 – Distinguish the measures and explain the threshold | 2 |
| Q3 – Identify and justify the PivotTable layout and aggregation | 3 |
| Q4 – Independently reconcile summary and compare Sum with Count | 4 |
| Q5 – Recommend and explain useful interactive report elements | 2 |
| Q6 – Original follow-up prompt, May filter verification, and connection requirements | 4 |
| Q7 – Evaluate benefits, limitations, and an independent verification method | 2 |
| **Total** | **20** |

Suggested Q6 allocation: 1 point for an original context-specific follow-up prompt and summary of AI response; 2 points for independently predicted and actual May results and the changed leading platform; 1 point for a meaningful consistency requirement or check.

Grade reasoning and verification rather than identical AI wording. Accept equivalent formulas and defensible layouts that answer the stated analytical question. Reward students who identify and correct AI errors. If a timeline is unavailable, the standard date filter is sufficient.

### Building AI Skills Across the Course

| Module | New AI Competency | Primary SLO Supported |
| --- | --- | --- |
| 1: Conference Expenses | Effective prompts and follow-up questions | SLO1 |
| 2: Sales Report | Constraints and comparing alternatives | SLO2 |
| 3: Call Center Staffing | Formula development and independent verification | SLO3 |
| 4: Investment Report | Honest and accurate visualizations | SLO2 |
| 5: Profit and Loss Statements | Auditing structural dependencies | SLO3 |
| 6: Employment Data | Validating records and filter-responsive metrics | SLO4 |
| 7: Social Media Marketing | Selecting the appropriate analytical method, reconciling aggregations, and verifying reporting context | SLO4 |

The new competency is recognizing that a valid summary calculation may answer the wrong question. Students select, implement, and test the appropriate analysis rather than simply relying on AI's recommendation.
