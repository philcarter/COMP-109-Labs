###### [Overview](overview) | [Part 1](part-1-planning-a-data-query) | [Part 2](part-2-validating-data-model-relationships) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Evaluating Geographic Reports

The manager now wants to present geographic sales results using a hierarchy, a Map Chart, and a 3D Maps presentation.

The Stores lookup table identifies three locations in the United States. Not all sales records match a known store, so total geographic revenue may differ from total company revenue.

#### Step 1: Ask for a Reporting Recommendation

Continue your conversation with Copilot:

> Using the cleaned Sales data and related Stores table from this lab, recommend a geographic hierarchy using Country, State, and City. Explain how drilling from state to city changes the level of detail. Recommend either a value map or a category map to compare total revenue by state, and describe two possible 3D Maps scenes that show sales by city and by period. Identify which fields, aggregation, and time field would be used. Explain how to report sales with missing store locations. Do not invent any store data or claim to have created an actual map.

Review the response.

#### Step 2: Challenge the Geographic Interpretation

Enter:

> One state is named Georgia. Explain why a map might confuse the U.S. state of Georgia with the country of Georgia and how including a separate Country field helps. Explain how to check that California and Georgia have been mapped to the correct places and that no unknown or filtered sales are silently represented as having zero revenue. Suggest a clear report title or note that communicates the actual reporting scope.

Pay attention to the difference between no matching geographic information and a known location with zero revenue.

#### Step 3: Verify the Geographic Report

Use the store revenue totals you calculated in Excel in Part 2. Match each verified store total with its location in the Stores table.

Calculate the combined revenue for Georgia (S01 and S03) and for California (S02). You may use arithmetic or Excel formulas referencing your Part 2 results.

Complete this table:

| Geographic Reporting Measure | Verified Revenue |
|---|---:|
| United States — Georgia | |
| United States — California | |
| Total with known locations | |
| Unknown location | |
| Total cleaned revenue | |

Compare the two state totals with Copilot's recommendation and check that adding known and unknown revenue gives the cleaned sales total.

If the dashboard shows only states with known locations, it should disclose how much revenue is excluded from the geographic view. An unknown store should not be assigned an arbitrary location or treated as zero revenue.

You are not required to create a Map Chart or a 3D Maps tour in this AI lab. Instead, you are evaluating whether Copilot's suggested report would be accurate and meaningful.

#### Step 4: Answer the Questions

**Question 5:** Describe the recommended geographic hierarchy, the type of Map Chart, and the two suggested 3D Maps scenes. Explain what the manager could learn by drilling down and viewing sales over time.

**Question 6:** Include your completed geographic verification table. Explain how you would prevent confusion between the two places named Georgia and how you would disclose the unknown-location revenue in the report. Identify one reason why an attractive map might still present misleading sales information.
