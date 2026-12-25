## Instructor Notes

**Module:** 10, Presenting Sales and Revenue Data  
**Points:** 20  
**Estimated Time:** 30–35 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO4  
**Supporting SLOs:** SLO2, SLO3

### Alignment With Module 10

| Session | Excel Skills | Copilot Lab Connection |
|---|---|---|
| [10.1](https://philcarter.github.io/COMP-109-Lecture/pages/m10a) | Query Editor, query transformations, trends and forecasting | Plan repeatable transformations; validate completeness; challenge forecasts based on limited data |
| [10.2](https://philcarter.github.io/COMP-109-Lecture/pages/m10b) | Data Model, Power Pivot relationships, multi-table PivotTables | Validate keys and relationships; reconcile matched and unmatched records |
| [10.3](https://philcarter.github.io/COMP-109-Lecture/pages/m10c) | Hierarchies, Map Charts, 3D Maps | Design geographic reporting, check aggregation and location accuracy, and disclose missing geography |

The lab uses a single small fictional dataset across all three parts. Students plan the advanced Excel features through AI and verify the expected data and reporting results with familiar formulas. Existing Cengage SAM assignments remain responsible for hands-on operation of advanced query, model, and map features.

### SLO Alignment

**Primary — SLO4:** Conduct data analysis using a range of Excel tools and techniques.

**Supporting — SLO3:** Manipulate data by applying advanced formulas and data tools.

**Supporting — SLO2:** Enhance data presentation with lists, illustrations, charts, and other advanced formatting.

### AI Learning Progression

Module 9 reinforced auditing financial formulas and assumptions. Module 10 expands the scope to the information pipeline: source records, transformations, table relationships, and the visual report. Students learn that AI may describe a plausible reporting workflow without confirming the source data's completeness or the validity of relationships.

Students create an original follow-up prompt about conflicting store keys, independently reconcile totals in Excel, and use those verified results to critique a geographic report. This extends the data-quality and PivotTable skills from Modules 6 and 7.

### Expected Answers

#### Part 1: Planning a Data Query

**Q1:** Import the CSV with headers; assign text types to TransactionID and StoreID, date type to Date, and numeric (currency or decimal/whole number as appropriate) to Revenue. Check parsing errors and blank IDs. Remove only the confirmed exact duplicate T04; a duplicate ID with conflicting data requires investigation. Retain the cleaned transaction-level query, then reference it to create a separate monthly grouping by month and year (e.g., start-of-month date), summing Revenue rather than counting transactions. Refresh re-executes the recorded transformation steps against updated source data; validate results after each refresh. 

| Check | Raw | Cleaned |
|---|---:|---:|
| Rows | 8 | 7 |
| Revenue | $1,650 | $1,400 |

The $250 difference is the repeated T04 record. S04 must remain in the cleaned sales data; it is a legitimate transaction with an unmatched store ID, not a duplicate.

**Q2:**

| Month | Cleaned Revenue |
|---|---:|
| January 2025 | $300 |
| February 2025 | $400 |
| March 2025 | $700 |
| **Total** | **$1,400** |

A line chart is appropriate for showing the observed monthly trend. A linear trendline can illustrate the direction but is not a reliable guarantee of future sales. Three observations are insufficient to demonstrate yearly seasonality or evaluate forecast accuracy well; a seasonal Forecast Sheet recommendation should be treated cautiously. A forecast should disclose the limited history and separate estimated from recorded values. Accept other reasonable time-series chart recommendations with a clear justification. Do not require a numerical forecast.

#### Part 2: Validating Data Model Relationships

**Q3:** Add cleaned Sales and Stores to the Excel Data Model. Relate Stores[StoreID] (one side, unique ID) to Sales[StoreID] (many side, repeating ID). The linking fields should use consistent data types and valid keys. A model PivotTable may use Stores[State] and Stores[StoreID] in Rows, and Sum of Sales[Revenue] in Values. Country may also be included above State for geographic context.

The hypothetical second Stores record for S03 violates the uniqueness requirement on the lookup side of a standard one-to-many Excel Data Model relationship. Do not choose a city arbitrarily. Review the authoritative store record or obtain clarification, correct the conflicting key or location, and verify uniqueness before creating or refreshing the relationship. No many-to-many workaround is needed for this example.

**Q4:**

| Store or Measure | Revenue |
|---|---:|
| S01 | $250 |
| S02 | $500 |
| S03 | $600 |
| Unmatched revenue | $50 |
| Total cleaned revenue | $1,400 |

Matched revenue = $1,350. The unmatched record is T07, StoreID S04, with $50 of revenue. Its COUNTIF result is 0; the other six sales records each have exactly one match. Matched + unmatched revenue = 1,350 + 50 = 1,400.

A standard Data Model PivotTable can show unmatched sales against a blank lookup member; actual visibility depends on layout and filters. If a blank category is filtered or omitted, the displayed geographic or store breakdown may understate the full sales total. Reconcile the source total and report the unmatched amount explicitly. Avoid claiming the basic COUNTIF/SUMIF exercise created or verified a real relationship. It independently computes the expected matches and totals.

#### Part 3: Evaluating Geographic Reports

**Q5:** The meaningful geographic hierarchy is Country > State > City, built from the Stores table. A drill-down from State to City exposes the city-level contribution to a state total. A value map (filled regions shaded according to revenue) is appropriate for comparing numerical state totals; a category map answers a different question. A 3D Maps tour might include (1) a city-level bubble or column scene showing Sum of Revenue for the full period and (2) a scene using the Sales Date field to explore how city revenue changes over time, with comparable units and consistent visual scaling. Accept other valid scene types and explain that unknown records cannot be placed on a geographic map.

**Q6:**

| Geographic Reporting Measure | Revenue |
|---|---:|
| United States — Georgia | $850 |
| United States — California | $500 |
| Total with known locations | $1,350 |
| Unknown location | $50 |
| Total cleaned revenue | $1,400 |

Georgia = S01 ($250) + S03 ($600). California = S02 ($500). Use Country and State as separate, explicit geographic fields, check the map places Georgia in the United States, and verify the legend, totals, aggregation, filters, and represented locations. A descriptive note could state: “January–March 2025 revenue by known U.S. store location; $50 of $1,400 has no matched store and is excluded from the map only.” An unknown location is not evidence of zero sales there. Strong answers recognize that a map can mislead through missing locations, incorrect geocoding, inappropriate aggregation, or unreported filters.

#### Part 4: Evaluating Copilot

**Q7:** Strong answers identify a specific benefit (such as explaining query steps or relationships), a limitation (such as recommending an incorrect relationship, inventing a location, or failing to account for unmatched records), and a concrete independent verification (such as checking uniqueness and matches, reconciling totals, or validating geocoded locations).

### Grading Rubric

| Question | Criteria | Points |
|---|---|---:|
| 1 | Appropriate query steps, raw/cleaned totals, and refresh rationale | 3 |
| 2 | Correct monthly totals and interpretation of forecasting limitations | 2 |
| 3 | Relationship and PivotTable design; original prompt and handling of conflicting key | 4 |
| 4 | Excel reconciliation, unmatched record, and interpretation | 4 |
| 5 | Hierarchy, appropriate map, and meaningful scenes | 2 |
| 6 | Correct geographic totals, ambiguity, and disclosure | 2 |
| 7 | Benefit, limitation, and specific verification method | 3 |
| **Total** | | **20** |

### Grading Considerations

- Accept varied AI responses if students correctly interpret, challenge, and verify them.
- Do not reward silent exclusion of valid unmatched transactions, even if the resulting map or summary looks plausible.
- Accept equivalent Excel verification formulas and alternate PivotTable or map designs that answer the stated questions.
- Students should not claim that Copilot Chat has refreshed a query or checked an actual Data Model based solely on supplied text.
- Availability of Power Query, Power Pivot, Forecast Sheet, Map Charts, and 3D Maps varies with Excel platform and edition. The required Excel test uses standard formulas so students can complete the AI lab without those features.
- No additional workbook, map file, screenshots, or full AI transcript is required. Evaluate the submitted reasoning and verification results.
- Accept Copilot or ChatGPT under the course AI policy. No paid AI subscription is required.
