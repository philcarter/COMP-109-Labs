###### [Overview](overview) | Part 1 | [Part 2](part-2-designing-a-pivottable) | [Part 3](part-3-planning-an-interactive-report) | [Part 4](part-4-evaluating-copilot)

### Part 1: Choosing an Analysis Method

**Scenario**

A marketing manager wants to understand how social media posts perform. The following data are fictional:

| Post ID | Platform | Post Type | Date | Engagements |
|---|---|---|---|---:|
| P101 | Instagram | Image | 4/3/2025 | 120 |
| P102 | Facebook | Video | 4/5/2025 | 85 |
| P103 | Instagram | Video | 4/12/2025 | 190 |
| P104 | LinkedIn | Image | 4/14/2025 | 60 |
| P105 | Instagram | Image | 5/2/2025 | 95 |
| P106 | Facebook | Image | 5/9/2025 | 140 |

#### Step 1: Open Microsoft Copilot

Open <a href="https://copilot.cloud.microsoft/home" target="_blank" rel="noopener noreferrer">Microsoft Copilot</a> and start a new conversation.

#### Step 2: Enter This Prompt

> I am learning Excel 365/2021. A marketing manager asks how many Instagram posts received more than 100 engagements. Assume Platform is in B2:B7 and Engagements is in E2:E7. Recommend an Excel function and formula, explain why it is appropriate, and distinguish it from a function that would calculate the total number of engagements. Here are the six records: Instagram 120; Facebook 85; Instagram 190; LinkedIn 60; Instagram 95; Facebook 140. Do not invent additional data.

#### Step 3: Ask Copilot to Check Its Answer

> List the individual records that satisfy both conditions and compare your count with the formula's expected result. Explain how I could verify it manually.

#### Step 4: Answer the Questions

**Question 1:** What function and formula did Copilot recommend, and what result did it calculate?  
**Question 2:** How did you determine whether Copilot answered the correct question rather than calculating a different metric?
