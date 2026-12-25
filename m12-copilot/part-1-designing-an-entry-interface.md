###### [Overview](overview) | Part 1 | [Part 2](part-2-validating-and-protecting-inputs) | [Part 3](part-3-reviewing-macro-behavior) | [Part 4](part-4-evaluating-copilot)

### Part 1: Designing an Entry Interface

A fictional nonprofit organization wants a small Excel application that campaign volunteers can use to enter three counts and view an automatically calculated conversion rate.

The stages are sequential: everyone who pledged was first contacted, and everyone who donated was counted among those who pledged. Therefore, the counts cannot increase as the campaign moves through the stages. The application accepts whole numbers from 0 through 1,000, inclusive. Volunteers may leave cells blank while preparing a draft, but all three inputs are required before the figures are considered valid.

The proposed worksheet, named Entry, contains these fields:

| Cell | Field | Example Value |
|---|---|---:|
| B2 | People contacted | 100 |
| B3 | People who pledged | 60 |
| B4 | People who donated | 40 |
| B5 | Conversion rate | Calculated |
| B6 | Input status | Calculated |
| B8 | Campaign label | Spring Campaign |

Conversion rate is defined as people who donated divided by people contacted.

#### Step 1: Open Copilot

Open <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a> and start a new conversation.

#### Step 2: Enter This Prompt

> I am designing a small Excel campaign-entry application for volunteers who are not Excel experts. On a worksheet named Entry, B2 contains the number of people contacted, B3 contains the number who pledged, and B4 contains the number who donated. B5 calculates the conversion rate (donated divided by contacted), B6 will display input status, and B8 identifies the campaign.
>
> The three counts must be whole numbers between 0 and 1,000, with contacted greater than or equal to pledged and pledged greater than or equal to donated. All three counts must be entered before the data is considered valid. Zero is a legitimate count. Recommend a simple interface, including a meaningful WordArt heading, an indication of editable and calculated cells, and a funnel chart showing the three stages. Explain the expected shape of the funnel and how it relates to the business rules. Do not add unnecessary features or invent data.

Review the recommendation. The design should help a volunteer perform the intended task without requiring detailed knowledge of Excel.

#### Step 3: Test an Error-Handling Recommendation

A colleague proposes the following formula for conversion rate:

`=IFERROR(B4/B2,0)`

Enter:

> Review this conversion-rate formula: =IFERROR(B4/B2,0). Explain what happens when 100 people were contacted and none donated, when all three counts are zero, or when the donated count is blank. Are these situations equivalent? Recommend a more informative approach that distinguishes real zero conversion, incomplete inputs, and an undefined conversion rate. Explain why IFERROR alone does not enforce our campaign's business rules.

Use a blank Excel worksheet named Entry. Enter the labels from the table in A2:A6 and A8. Enter the example counts in B2:B4 and Spring Campaign in B8.

Enter the colleague's proposed formula in B5 and format it as a percentage. Try these cases by changing the three inputs. Leave B4 genuinely empty in the last case.

| Contacted | Pledged | Donated | Displayed Conversion Rate |
|---:|---:|---:|---|
| 100 | 60 | 40 | |
| 100 | 60 | 0 | |
| 0 | 0 | 0 | |
| 100 | 60 | *(blank)* | |

Record the displayed results. Restore the example values of 100, 60, and 40 before starting Part 2.

#### Step 4: Answer the Questions

**Question 1:** Describe Copilot's recommended interface, the purpose of the WordArt heading, and why a funnel chart is suitable for these campaign stages. Identify the cells that should accept data and those that should calculate results.

**Question 2:** Include your completed test table. Explain why the same displayed conversion rate can represent three different situations and why IFERROR alone cannot guarantee correct or complete inputs.
