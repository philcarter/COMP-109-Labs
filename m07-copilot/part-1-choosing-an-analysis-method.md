###### [Overview](overview) | Part 1 | [Part 2](part-2-designing-a-pivottable) | [Part 3](part-3-planning-an-interactive-report) | [Part 4](part-4-evaluating-copilot)

### Part 1: Choosing an Analysis Method

**Scenario**

A marketing manager wants to understand how social media posts perform. The following data are fictional. Each row represents one post, and Engagements is a numeric count of interactions.

| Post ID | Platform | Post Type | Date | Engagements |
| --- | --- | --- | --- | ---: |
| P101 | Instagram | Image | 4/3/2025 | 120 |
| P102 | Facebook | Video | 4/5/2025 | 85 |
| P103 | Instagram | Video | 4/12/2025 | 190 |
| P104 | LinkedIn | Image | 4/14/2025 | 60 |
| P105 | Instagram | Image | 5/2/2025 | 95 |
| P106 | Facebook | Image | 5/9/2025 | 140 |

The manager first wants to know how many Instagram posts received **more than 100 engagements**.

#### Step 1: Open Microsoft Copilot

Open <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a> and start a new conversation.

Before asking Copilot, determine which individual posts meet both conditions.

#### Step 2: Enter This Prompt

> I am learning Microsoft Excel. A marketing manager asks how many Instagram posts received strictly more than 100 engagements.
>
> Platform is in B2:B7 and Engagements is in E2:E7. The records are P101 Instagram 120; P102 Facebook 85; P103 Instagram 190; P104 LinkedIn 60; P105 Instagram 95; and P106 Facebook 140.
>
> Recommend an Excel summary IF function and formula to count the qualifying posts. Both criteria must be satisfied. Then recommend a formula to sum the engagements for those same qualifying posts.
>
> Explain the difference between the two functions and show which post IDs each formula includes. Do not invent additional records.

Read Copilot's response and compare it with your own selection.

#### Step 3: Independently Verify the Formulas

Create a small worksheet named Media. Enter the dataset and headings in A1:E7. Enter dates as actual Excel dates and the engagement counts as numbers, not text.

In G2:G3, enter the two labels Qualifying Post Count and Qualifying Engagement Total. Enter Copilot's corresponding formulas in H2:H3 and compare the results with your independent calculations.

If the formulas produce an unexpected result, check the ranges, criteria, and calculation method before proceeding. Leave your original data unchanged.

#### Step 4: Answer the Questions

**Question 1:** Include Copilot's conditional count and conditional sum formulas, the qualifying post IDs, and the actual Excel results for both formulas.

**Question 2:** Explain how you determined that the conditional count answers the original question and the conditional sum answers a different question. Would an Instagram post with exactly 100 engagements qualify? Why or why not?
