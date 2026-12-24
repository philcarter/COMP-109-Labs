## Instructor Notes

**Module:** 8, Analyzing a Business Plan  
**Points:** 20  
**Estimated Time:** 25–30 minutes  
**Submission:** Canvas Text Entry  
**Primary SLO:** SLO4  
**Supporting SLO:** SLO3

### Alignment With Module 8

| Session | Excel Skills | Copilot Lab Connection |
|---|---|---|
| [8.1](https://philcarter.github.io/COMP-109-Lecture/pages/m08a) | Cost-volume-profit; one- and two-variable data tables | Match the tool to the analytical question; independently check break-even results |
| [8.2](https://philcarter.github.io/COMP-109-Lecture/pages/m08b) | Scenario Manager; scenario summary and PivotTable reports | Define inputs and results; question assumptions and interpret scenario outcomes |
| [8.3](https://philcarter.github.io/COMP-109-Lecture/pages/m08c) | Product mix; Solver objective, variables, constraints, saved models | Specify and challenge an optimization model; check feasibility and distinguish it from optimality |

The lab does not require students to create formal data tables, scenario reports, or run and save a Solver model. These operational skills remain assessed through the existing Cengage SAM work. The small Excel exercise reinforces independent verification using familiar formulas and AutoFill.

### SLO Alignment

**Primary outcome — SLO4:** Conduct data analysis using a range of Excel tools and techniques.

**Supporting outcome — SLO3:** Manipulate data by applying advanced formulas and data tools.

### AI Learning Progression

Module 7 focused on choosing analysis methods and validating summaries. Module 8 extends that process to business decision-making: specify the analytical objective, expose the assumptions, formulate constraints, and verify whether a proposed result is realistic. Students write one original follow-up prompt and test model output independently instead of relying on AI's self-check.

### Expected Answers

#### Part 1: Selecting a What-If Tool

**Q1:** One-variable data table for varying unit sales; two-variable data table for varying price and sales volume; Goal Seek to find the sales volume at which the existing profit formula returns zero. Goal Seek was introduced in Module 3. A data table compares specified inputs, whereas Goal Seek solves for one input to reach a target.

**Q2:** Profit = (price − variable cost per unit) × units − fixed costs. The contribution per unit is $20. Break-even volume = $2,000 ÷ $20 = 100 units.

| Units | Profit |
|---:|---:|
| 80 | -$400 |
| 100 | $0 |
| 120 | $400 |

The calculation assumes constant per-unit price and variable cost and fixed costs of $2,000.

#### Part 2: Comparing Business Scenarios

**Q3:** Changing cells are selling price, units sold, and variable cost per unit. Fixed costs stay $2,000. Profit is the result formula cell. Scenario Manager stores named input sets; a Scenario Summary compares inputs and results, and a Scenario PivotTable provides a rearrangeable view of scenario results. Descriptive names make reports easier to interpret.

| Scenario | Calculation | Profit |
|---|---|---:|
| Conservative | (48 − 32) × 80 − 2,000 | -$720 |
| Expected | (50 − 30) × 120 − 2,000 | $400 |
| Optimistic | (55 − 30) × 140 − 2,000 | $1,500 |

**Q4:** Additional scenario: (50 − 36) × 140 − 2,000 = -$40. Compared with Expected, profit declines by $440 despite sales increasing by 20 units. The lower contribution per unit outweighs the greater sales volume. Accept varied original prompts that communicate the additional assumptions and ask for a meaningful comparison. Generated scenario reports should be regenerated if underlying scenario definitions change.

#### Part 3: Challenging a Solver Model

**Q5:** Maximize total contribution, 30A + 20B; changing cells contain quantities A and B. Constraints: 2A + B ≤ 8, B ≤ 3, A and B ≥ 0, and both quantities must be integers. Use Simplex LP with integer constraints because the objective and constraints are linear. The original labor-only solution, A = 0 and B = 8, violates the new demand limit and must be revised.

**Q6:**

| Units A | Units B | Contribution | Labor Hours | Feasible? |
|---:|---:|---:|---:|---|
| 0 | 8 | $160 | 8 | No; B exceeds 3 |
| 4 | 0 | $120 | 8 | Yes |
| 3 | 2 | $130 | 8 | Yes |

The best feasible mix among these candidates is 3 units of A and 2 of B. This is also the global optimum for the stated whole-unit model: checking B = 0, 1, 2, and 3 yields best possible contributions of $120, $110, $130, and $120, respectively, since A must be no greater than the whole-number part of (8 − B)/2. Students are only required to identify the best tested feasible mix and understand that evaluating three candidates alone does not prove global optimality. A higher objective value does not justify ignoring constraints.

When discussing Solver results, retain all relevant business constraints, even those that are not binding at the current solution. If Solver is run in a separate demonstration, an Answer Report can help review results and a saved model can preserve the settings; neither substitutes for checking that the model represents the business correctly.

#### Part 4: Evaluating Copilot

**Q7:** Strong responses identify a specific benefit such as clarifying model structure, a limitation such as omitted constraints or incorrect calculations, and one concrete verification action such as recomputing profit or checking labor usage and demand limits from an actual proposed mix.

### Grading Rubric

| Question | Criteria | Points |
|---|---|---:|
| 1 | Appropriate tools and reasons | 3 |
| 2 | Correct break-even and three verified profit values | 2 |
| 3 | Correct scenario structure, results, and report purpose | 4 |
| 4 | Original prompt, independent calculation, and interpretation | 3 |
| 5 | Objective, variables, constraints, and appropriate method | 2 |
| 6 | Checked mixes, best feasible candidate, and interpretation | 3 |
| 7 | Benefit, limitation, and specific verification method | 3 |
| **Total** | | **20** |

### Grading Considerations

- Assess the student's reasoning rather than whether a particular AI produced the expected wording.
- Accept Copilot or ChatGPT under the course AI policy. No paid subscription is needed for the described activity.
- Students should identify and correct inaccurate AI responses rather than lose points merely because the AI responded incorrectly.
- Do not require a screenshot, conversation transcript, or Excel workbook submission.
- Look for a clear account of the student’s Part 3 Excel verification rather than an unexamined AI claim.
- Allow a well-explained alternative Solver method if the model constraints are correctly represented, although Simplex LP is the natural choice here.
