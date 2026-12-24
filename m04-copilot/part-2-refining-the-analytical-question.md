###### [Overview](overview) | [Part 1](part-1-asking-copilot-to-recommend-a-chart) | Part 2 | [Part 3](part-3-challenging-misleading-chart-advice) | [Part 4](part-4-evaluating-copilot)

### Part 2: Refining the Analytical Question

The same dataset can answer different business questions. A chart that is appropriate for one question may not be the best choice for another.

Your manager now wants to **examine the relationship between one-year return and annualized volatility**, instead of simply comparing returns.

Suppose the data from Part 1 are entered in these worksheet cells:

| Cell range | Contents |
| --- | --- |
| A1:A5 | Investment names and heading |
| B1:B5 | One-year returns and heading |
| C1:C5 | Annualized volatility and heading |

#### Step 1: Continue Your Conversation

Enter:

> My manager has changed the question. We now want to examine the relationship between one-year return and annualized volatility.
>
> The worksheet contains these fictional figures:
> - Fund A: 6.0% return, 8.0% volatility
> - Fund B: 8.5% return, 13.0% volatility
> - Fund C: 5.5% return, 6.0% volatility
> - Fund D: 10.0% return, 19.0% volatility
>
> Investment names are in A2:A5, one-year returns are in B2:B5, and annualized volatility is in C2:C5. Row 1 contains the headings.
>
> Recommend an Excel chart type for examining the relationship between the two numeric variables. Treat volatility as the explanatory variable and return as the variable being examined.
>
> Specify the horizontal and vertical axes, the corresponding numeric cell ranges, and how each investment should be identified. Explain why your chart is better suited to this question than your original recommendation.
>
> Do not assume that a relationship proves causation or predicts future investment returns.

Read Copilot's response.

#### Step 2: Check the Recommendation

Use the Module 4 lecture and the original dataset to evaluate Copilot's chart selection and assigned axes. Identify where Fund B should appear on the chart by writing its horizontal and vertical coordinates.

Consider whether the chart would allow you to examine a relationship without implying that one variable necessarily causes the other.

#### Step 3: Answer the Questions

**Question 3:** What chart did Copilot recommend? Identify the horizontal and vertical variables, their worksheet ranges, and Fund B's coordinates.

**Question 4:** Why is the chart in Part 2 more appropriate for the new business question than the chart in Part 1? Explain what the chart can help the manager understand and identify one conclusion that cannot be established from these four observations.
