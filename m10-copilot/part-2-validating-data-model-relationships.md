###### [Overview](overview) | [Part 1](part-1-planning-a-data-query) | Part 2 | [Part 3](part-3-evaluating-geographic-reports) | [Part 4](part-4-evaluating-copilot)

### Part 2: Validating Data Model Relationships

The retailer also has a separate store lookup table named Stores. Its data describes store locations. The cleaned sales transactions from Part 1 will be called Sales.

| StoreID | Country | State | City |
|---|---|---|---|
| S01 | United States | Georgia | Atlanta |
| S02 | United States | California | Sacramento |
| S03 | United States | Georgia | Savannah |

Notice that a store may have multiple transactions, whereas a store ID should appear only once in the Stores table.

#### Step 1: Continue Your Conversation

Provide the store table above with the following prompt:

> I want to use the cleaned Sales transactions from Part 1 and this Stores lookup table in an Excel Data Model. Explain which tables should be added, which fields should connect them, and which side of the relationship must contain unique values. Recommend a PivotTable layout showing total revenue by state and store, using fields from both tables. Identify any sales records that do not have a matching store. Explain how an unmatched record might appear in a Data Model PivotTable and how to avoid excluding its revenue from a reconciliation. Do not assume missing store information.

Review the recommendation.

#### Step 2: Challenge the Relationship

Write your own follow-up prompt asking Copilot what would happen if a new Stores record reused StoreID S03 but listed a different city. Ask it to explain how to check the lookup key, why a relationship might be invalid, and how to deal with the conflicting information without inventing a correct city.

Use your own wording and save your prompt for Question 3. This is a hypothetical change; keep the supplied Stores records unchanged for the verification exercise.

#### Step 3: Verify the Relationship in Excel

Use a blank worksheet. In A1:D8, enter the cleaned Sales records from Part 1 (one row per transaction, without the repeated T04). Use these headings: TransactionID, Date, StoreID, Revenue. Make sure revenue is numeric.

In G1:G4, enter the following headings and lookup keys:

| G: StoreID |
|---|
| S01 |
| S02 |
| S03 |

Use familiar Excel functions to check whether each sales record has exactly one store match and to reconcile total revenue by store. Enter:

| Cell | Heading or Formula |
|---|---|
| E1 | Store Matches |
| E2 | `=COUNTIF($G$2:$G$4,C2)` |
| H1 | Revenue by Store |
| H2 | `=SUMIF($C$2:$C$8,G2,$D$2:$D$8)` |
| J1 | Measure |
| K1 | Result |
| J2 | Total cleaned revenue |
| K2 | `=SUM(D2:D8)` |
| J3 | Total matched revenue |
| K3 | `=SUM(H2:H4)` |
| J4 | Unmatched revenue |
| K4 | `=SUMIF(E2:E8,0,D2:D8)` |

Copy E2 down through E8, and H2 down through H4. Check that the store lookup keys are unique. A zero in the Store Matches column indicates no matching store; a number greater than one would indicate a duplicated lookup key. The matched-total formula here assumes the supplied unique store keys.

Record the following results:

| Store or Measure | Excel Revenue |
|---|---:|
| S01 | |
| S02 | |
| S03 | |
| Unmatched revenue | |
| Total cleaned revenue | |

The sum of matched and unmatched revenue should equal the cleaned sales total. Identify the unmatched transaction and explain why it should not be silently removed or assigned a location.

This is an independent check of the expected relationship results. It does not create or verify an actual Data Model relationship. If you have access to Power Pivot, you may additionally compare the results with a Data Model PivotTable, but this is not required for the AI lab.

#### Step 4: Answer the Questions

**Question 3:** Identify the linking field, the one and many sides of the proposed relationship, and the fields you would place in the PivotTable Rows and Values areas. Include your original follow-up prompt about the conflicting S03 record and summarize the AI's explanation of how to resolve it.

**Question 4:** Include your completed Excel verification table and identify the unmatched transaction. Show that the matched and unmatched revenue reconciles to the cleaned sales total. Explain why the unmatched transaction must remain included in the overall revenue figure even though its geographic location is unknown.
