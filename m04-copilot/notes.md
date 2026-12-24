## Instructor Notes

**Module:** 4, Preparing an Investment Report  
**Lab:** Using AI to Evaluate Financial Charts  
**Points:** 20  
**Estimated time:** approximately 25–30 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO2  
**AI access:** Free web-based Microsoft Copilot recommended; ChatGPT is an alternative. No paid AI subscription is required.  
**Excel requirement:** Compare two small practice charts; no workbook or chart image submission.

### Alignment With Module 4

| Lecture Topic | AI Lab Connection |
| --- | --- |
| [Session 4.1](https://philcarter.github.io/COMP-109-Lecture/pages/m04a): Pie, Column, Bar, and Line Charts | Select a chart appropriate for a comparison of investment returns |
| Working with Chart Elements | Request meaningful titles, labels, and readable formatting |
| Communicating Effectively with Charts | Prioritize the analytical message rather than decoration |
| Combination Charts and Axis Scales | Recognize that scales affect interpretation |
| [Session 4.2](https://philcarter.github.io/COMP-109-Lecture/pages/m04b): Scatter Charts | Examine paired return and volatility values |
| Editing a Chart Data Source | Specify numeric X and Y ranges and identify a plotted point |
| Honesty in Charting | Challenge misleading axis limits and 3-D effects; independently compare charts |

The activity focuses on chart selection, accurate data representation, and evaluating AI advice. Combination charts, data callouts, shapes, icons, data bars, and sparklines remain part of the lecture and SAM work; students are not required to create those items in this AI lab.

### SLO Alignment

**Primary Outcome: SLO2** — Enhance data presentation with lists, illustrations, charts, and other advanced formatting.

The lab reinforces SLO2 through chart selection, formatting, and evaluation. The scatter chart discussion also reinforces analytical reasoning, but SLO2 remains the primary outcome. Cengage SAM continues to provide direct evidence of hands-on chart creation and formatting skills.

### Expected Student Learning

Students should recognize that:

- The analytical question determines which chart is appropriate.
- Category comparison, trends over time, part-to-whole comparison, and relationships between numeric variables are different tasks.
- Giving AI specific data ranges and identifying each variable helps prevent misrepresentation.
- A scatter chart can illustrate an association but cannot establish causation or guarantee future results.
- Axis scales and 3-D effects can visually exaggerate or minimize differences without changing the source values.
- Independent comparison in Excel is more meaningful than asking AI to confirm its own recommendation.

### Expected Answers

**Q1:** A 2-D column or bar chart is a strong choice for comparing four investments by one-year return. A pie chart is inappropriate for these data because the four rates are individual returns, not parts of one meaningful total. A line chart could incorrectly suggest a sequential trend when these are unordered categories.

**Q2:** Accept a defensible recommendation supported by the lecture. A useful explanation identifies the comparison purpose, readability of column heights or bar lengths, and the importance of labeling the units.

**Q3:** An XY scatter chart is the expected recommendation.

- Horizontal (X) axis: Annualized volatility, C2:C5.
- Vertical (Y) axis: One-year return, B2:B5.
- Fund B coordinates (X, Y): (13.0%, 8.5%).

Each point represents one fund. The data ranges exclude column headings; the fund names can be used as individual point labels. Both numeric axes should be identified and formatted as percentages.

**Q4:** A column or bar chart compares returns across categories; a scatter chart shows how paired numeric observations relate. These fictional observations show that higher volatility accompanies higher return in this small example. They do not establish that volatility causes returns to increase or that higher future returns are guaranteed.

**Q5:** A 3-D effect can distort apparent sizes through perspective. A 5% vertical-axis minimum on a column chart truncates the baseline, exaggerating proportional differences in column heights.

**Q6:** Accept original prompts that ask for meaningful chart improvements and show that the student compared the two charts independently.

| Fund | Actual return | Column height above 0% baseline (percentage points) | Column height above 5% baseline (percentage points) |
| --- | ---: | ---: | ---: |
| Fund C | 5.5% | 5.5 | 0.5 |
| Fund D | 10.0% | 10.0 | 5.0 |

The actual difference is 10.0% minus 5.5% = **4.5 percentage points**. The difference in the numbers does not change. With a 0% minimum, Fund D's column is approximately 1.82 times as tall as Fund C's. With a 5% minimum, its displayed length above the baseline is 10 times as tall. Because both charts have the same maximum, the narrower scale also enlarges the absolute visual separation between the tops of the columns.

For this comparison, a 2-D column or bar chart with a zero baseline is the preferred design. A narrower clearly labeled scale can sometimes aid examination of small changes in a line or scatter chart; this does not justify truncating a column baseline to exaggerate differences.

**Q7:** Accept reasoned answers supported by the student's experience. Independent checks could include inspecting the selected data ranges, checking data labels against source figures, verifying numeric axis units and bounds, and comparing different designs using the same values.

### Grading Rubric

| Criteria | Points |
| --- | ---: |
| Q1 – Identify the initial chart recommendation and explain its purpose | 2 |
| Q2 – Evaluate the recommendation using chart-selection principles | 2 |
| Q3 – Identify the revised chart, axes, data ranges, and point coordinates | 3 |
| Q4 – Explain the analytical purpose and limitations | 3 |
| Q5 – Identify and explain both misleading design choices | 3 |
| Q6 – Develop a follow-up prompt and verify the effect of chart scaling in Excel | 5 |
| Q7 – Evaluate AI's usefulness, limitations, and a specific verification method | 2 |
| **Total** | **20** |

For Q6, suggested allocation: 1 point for an original follow-up prompt; 1 point for summarizing the revised recommendation; 1 point for the correct percentage-point difference; 1 point for describing the observed difference between the charts; and 1 point for justifying the final chart selection.

Grade students on their understanding and reasoning, rather than whether they receive identical AI responses. If an AI response is inaccurate, reward the student for identifying and correcting the issue with evidence. Accept alternative chart types if they satisfy the analytical purpose and are responsibly justified.

### Building AI Skills Across the Course

| Module | New AI Competency | Primary SLO Supported |
| --- | --- | --- |
| 1: Conference Expenses | Effective prompts and original follow-up questions | SLO1 |
| 2: Sales Report | Constraints, alternative recommendations, and informed decisions | SLO2 |
| 3: Call Center Staffing | Translating business rules, troubleshooting formulas, and independently verifying results | SLO3 |
| 4: Investment Report | Refining analytical questions and evaluating the honesty of AI-recommended visualizations | SLO2 |

The new competency is not simply asking AI how to create a chart. It is learning to direct AI according to the analytical question, identify potentially misleading visual choices, and verify their effects in Excel.

### Instructor References

- [Module 4, Session 4.1 – Chart Elements](https://philcarter.github.io/COMP-109-Lecture/pages/m04a)
- [Module 4, Session 4.2 – Scatter Charts, Data Bars, and Sparklines](https://philcarter.github.io/COMP-109-Lecture/pages/m04b)
