## Instructor Notes

**Module:** 8, Analyzing a Business Plan  
**Points:** 20  
**Estimated Time:** 20–25 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO4

### Alignment With Module 8

The supplied objectives align with the Module 8 lecture sequence on what-if analysis, scenarios, and Solver. The three URLs in the request point to Module 7, so this lab uses the corresponding Module 8 lectures (m08a, m08b, m08c) and the explicitly supplied Module 8 objectives.

| Session | Excel Skills | Copilot Lab Connection |
|---|---|---|
| 8.1 | Cost-volume-profit; one- and two-variable data tables | Choosing an analysis tool based on changing inputs |
| 8.2 | Scenario Manager; scenario summary and PivotTable reports | Comparing assumptions and asking AI to explain results |
| 8.3 | Product mix; Solver objective, variables, constraints, saved models | Critiquing AI-proposed optimization models |

### SLO Alignment

**Primary Outcome: SLO4**  
Conduct data analysis using a range of Excel tools and techniques.

### Expected Student Learning

- A one-variable data table varies one input, a two-variable table varies two, and Scenario Manager compares named sets of assumptions.
- Solver is for optimizing an objective subject to constraints; it is not interchangeable with a data table.
- AI must distinguish fixed costs, contribution margin, and profit.
- A proposed Solver solution must respect resource limits, nonnegativity, and any whole-unit requirement.
- Copilot Chat can help formulate and critique a model but cannot claim to have run Excel Solver.

### Expected Answers

**Part 1:** Profit = (selling price − variable cost per unit) × units − fixed cost. With price $50, variable cost $30, fixed cost $2,000, break-even is 100 units. One-variable data table for units; two-variable data table for price and units.

**Part 2:** Scenarios may vary price, volume, and variable cost together. A summary should compare assumptions and profit. Higher sales do not guarantee higher profit if costs also rise.

**Part 3:** Maximize total contribution/profit subject to labor-hour and material limits, nonnegative quantities, and integer quantities if units cannot be fractional. A valid result must satisfy every constraint. For a simple example with A profit $30, labor 2h; B profit $20, labor 1h; available labor 8h, a labor-only model is incomplete if additional limits or demand requirements are relevant.

**Part 4:** Strong responses recognize the difference between AI recommendations and Excel-verified scenario or Solver output.

### Grading Rubric

| Criteria | Points |
|---|---:|
| Part 1: Selecting an appropriate what-if tool | 5 |
| Part 2: Comparing scenarios and assumptions | 7 |
| Part 3: Evaluating an optimization model | 5 |
| Part 4: Evaluating Copilot and verification | 3 |
| **Total** | **20** |

### Grading Considerations

- Accept well-justified alternative approaches that match the number of inputs and the business question.
- Look for explicit identification of the Solver objective, changing cells, and constraints.
- Do not grade an unverified AI-generated optimum as if Solver actually ran.
- No additional workbook submission is required; SAM assesses hands-on Excel tools.
