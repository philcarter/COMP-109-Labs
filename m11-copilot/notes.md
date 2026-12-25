## Instructor Notes

**Module:** 11, Summarizing Sales and Revenue Data  
**Points:** 20  
**Estimated Time:** 30–35 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO4  
**Supporting SLOs:** SLO2, SLO3

### Alignment With Module 11

| Session | Excel Skills | Copilot Lab Connection |
|---|---|---|
| [11.1](https://philcarter.github.io/COMP-109-Lecture/pages/m11a) | Layouts, grand totals, subtotals, sorting, filters, grouping | Plan the reporting structure and independently verify the effect of a date filter |
| [11.2](https://philcarter.github.io/COMP-109-Lecture/pages/m11b) | PivotTable calculations, conditional formats, cache, calculated fields and items | Distinguish competing definitions of margin; question formatting, refresh, and shared-cache behavior |
| [11.3](https://philcarter.github.io/COMP-109-Lecture/pages/m11c) | Data Model PivotTables, DAX measures, GETPIVOTDATA, database functions | Evaluate a ratio measure in context and reconcile a retrieved PivotTable total with the source |

### SLO Alignment

**Primary — SLO4:** Conduct data analysis using a range of Excel tools and techniques.

**Supporting — SLO3:** Manipulate data by applying advanced formulas and data tools.

**Supporting — SLO2:** Enhance data presentation with lists, illustrations, charts, and other advanced formatting.

### AI Learning Progression

Module 10 focused on verifying data across connected tables and ensuring that reporting totals reflect the original records. Module 11 adds semantic accuracy: does the calculation measure what the manager intended, and is it evaluated over the correct group of records?

The central example is a distinction between the unweighted average of transaction-level percentages and the overall margin calculated from aggregated revenue and cost. Both are mathematically valid but answer different business questions. Students challenge AI with an original prompt and verify the results in Excel. They also compare a standard calculated field with a proposed DAX measure and retrieve a standard PivotTable value for reconciliation.

The lab deliberately avoids requiring manual date grouping, Power Pivot, or actual calculated items/measures. Students describe those features and perform a small standard PivotTable test. Cengage SAM assesses the full operational skills.

### Expected Answers

#### Part 1: Designing a PivotTable Summary

**Q1:** A reasonable design uses Region in Rows, month/year in Columns or Filters, and Sum of Revenue and Sum of Cost in Values. Grouping real dates by month and year supports chronological comparison; a value sort can rank regions by revenue. Compact layout uses less space; Tabular layout puts row fields in separate columns and can improve readability. Subtotals are useful for nested groupings; a grand total summarizes the displayed scope. Hiding totals is a presentation change rather than a filter. The small required test uses Date in Filters, rather than requiring students to create grouped fields.

**Q2:**

| Revenue Measure | All Dates | January Expected | January Excel |
|---|---:|---:|---:|
| East | $1,000 | $100 | $100 |
| West | $1,200 | $900 | $900 |
| Grand Total | $2,200 | $1,000 | $1,000 |

All-date revenue is higher in West. The January date filter includes only the two January transactions and the displayed grand total reflects that selected scope. Clearing the filter restores the all-date total. Source cost totals for reference: East $710, West $1,020, overall $1,730. January costs: East $50, West $810, overall $860.

#### Part 2: Challenging PivotTable Calculations

**Q3:**

| Region | Average of Transaction Margins | Overall Profit Margin |
|---|---:|---:|
| East | 33.33% | 29.00% |
| West | 25.00% | 15.00% |
| Grand Total | 29.17% | 21.36% |

Transaction percentages:
- East: 50%, 20%, 30%; simple average = 33.333...%.
- West: 10%, 40%, 25%; simple average = 25%.
- All six: simple average = 29.166...%.

Regional overall profit and margin:
- East: ($1,000 − $710) / $1,000 = 29%.
- West: ($1,200 − $1,020) / $1,200 = 15%.
- Grand total: ($2,200 − $1,730) / $2,200 = 21.3636...%.

Management's definition requires total profit divided by total revenue. It weights each transaction margin by revenue rather than assigning equal importance to each transaction. Averaging the regional overall margins gives 22%, not the company-wide margin. Accept an original prompt that clearly asks for the manager's definition and a meaningful explanation of the grand total. 

The Average of TransactionMargin is not itself an error; describing it as overall profit margin is incorrect. Use descriptive labels so reports distinguish these calculations.

**Q4:** Standard PivotTable calculated field Profit: `=Revenue-Cost`. A calculated field uses source fields, whereas a calculated item performs calculations among items within a field (e.g., East and West in Region). Adding a calculated item that combines the two regions while retaining the original items can cause totals to count overlapping contributions. A grand total should reflect the intended measure and transaction scope, not add overlapping items.

A suitable conditional format might highlight overall margins below a clearly specified target or apply a color scale to comparable regional margins, without applying a misleading rule to the grand total. Explain that the formatting scope should follow the intended PivotTable value field rather than fixed cells alone when the PivotTable expands or changes.

A standard PivotTable should be refreshed after source changes to reflect new values. If the source is a fixed cell range, appended records outside that range require updating the source or using a growing Excel table. Sharing a cache can share refresh, grouping, and calculated field/item definitions. Separate report layouts and filters need not change together merely because they use the same cache; shared slicers may synchronize filters when connected. No cache changes are required.

#### Part 3: Validating Measures and Retrieved Data

**Q5:** A suitable explicit DAX measure, with the name Profit Margin specified separately from its formula, is:

```dax
Profit Margin := DIVIDE(SUM(Sales[Revenue]) - SUM(Sales[Cost]), SUM(Sales[Revenue]))
```

In Excel's New Measure dialog, enter Profit Margin as the name and the expression beginning with `=DIVIDE(...)` in the formula area. DIVIDE returns BLANK by default when the denominator is zero. Accept an equivalent measure using separate Total Revenue and Total Profit measures, or equivalent zero-denominator handling explained by the student.

The filter context determines the rows contributing to the sums. East (all dates) = 29.00%; the all-date grand total = 21.36%; January-only grand total would be ($1,000 − $860)/$1,000 = 14.00%. The grand total is recalculated from the combined amounts in its context, not calculated as the average of regional displayed margins.

A standard PivotTable supports calculated fields. A Data Model PivotTable does not support traditional calculated fields/items and instead uses measures such as explicit DAX calculations. There is no requirement to build a real Data Model for this activity.

**Q6:** Both GETPIVOTDATA and DSUM should return $1,000 for East across all dates.

Example GETPIVOTDATA (assuming A3 is inside the PivotTable): `=GETPIVOTDATA("Sum of Revenue",$A$3,"Region","East")`. Actual anchor and value-field caption depend on the student's layout; accept the generated equivalent.

DSUM on the source sheet: `=DSUM(A1:F7,"Revenue",H1:H2)`, where H1 = Region and H2 = East. It retrieves the source sum using a separate criteria range. Sorting the rows does not change the requested metric or East's revenue, so GETPIVOTDATA should still return $1,000 while the specified item remains visible and the anchor remains valid. If the PivotTable is filtered to January, GETPIVOTDATA returns East's January revenue ($100) while DSUM still returns $1,000 unless a matching date condition is included. This discrepancy reflects different reporting scopes, not necessarily an incorrect formula. If the requested item becomes unavailable, GETPIVOTDATA can return an error rather than zero.

#### Part 4: Evaluating Copilot

**Q7:** Strong responses identify a benefit (such as explaining DAX aggregation or choosing a useful layout), a limitation (such as recommending the wrong definition of profit margin, misunderstanding the cache, or comparing results with different filters), and a specific independent check.

### Grading Rubric

| Question | Criteria | Points |
|---|---|---:|
| 1 | Layout, grouping, sorting, totals, and reporting rationale | 2 |
| 2 | Correct all-date and filtered results and interpretation | 3 |
| 3 | Original prompt, verified margin table, and reasoning about aggregation | 4 |
| 4 | Calculated field/item distinction, conditional formatting and refresh/cache checks | 3 |
| 5 | Appropriate DAX measure and filter-context explanation | 3 |
| 6 | GETPIVOTDATA and DSUM reconciliation, sorting and filter scope | 2 |
| 7 | Benefit, limitation, and independent verification method | 3 |
| **Total** | | **20** |

### Grading Considerations

- Accept varied AI wording and equivalent correct formulas. Assess the student's understanding of the intended calculation rather than requiring a verbatim AI answer.
- Students may use equivalent PivotTable layouts and region sorting approaches. A direct cell reference alone does not demonstrate the requested GETPIVOTDATA skill.
- Allow reasonable percentage rounding.
- The exercise does not require manual grouping, actual Power Pivot measures, or inserting calculated items. This keeps the verification manageable and avoids platform-dependent advanced features.
- Do not require a workbook, screenshots, or full conversation transcript. Look for the student's calculations, original follow-up prompt, formulas, and explanation of verification.
- Accept Copilot or ChatGPT under the course AI policy. No paid subscription is required.
