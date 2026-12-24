###### [Overview](overview) | [Part 1](part-1-selecting-a-what-if-tool) | [Part 2](part-2-comparing-business-scenarios) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Challenging a Solver Model

A business produces two products and wants to choose quantities that maximize contribution to profit. The following fictional information is available:

| Product | Contribution per Unit | Labor Hours per Unit |
|---|---:|---:|
| A | $30 | 2 |
| B | $20 | 1 |

Only **8 labor hours** are available. The company cannot produce negative quantities or fractional units.

#### Step 1: Start a New Conversation

Enter:

> I am learning Excel Solver. A company makes Product A (contribution $30 per unit, 2 labor hours) and Product B (contribution $20 per unit, 1 labor hour). There are 8 labor hours available. Quantities must be nonnegative whole numbers. Explain how to formulate a Solver model: objective cell, changing cells, and constraints. Do not claim to have run Solver or found a verified optimum.

#### Step 2: Challenge the Model

Enter:

> Before a manager uses this model, identify at least three additional business assumptions or constraints we should investigate, such as demand limits, material availability, or minimum production requirements. Explain how missing constraints could make a mathematically optimal result impractical. Suggest how to verify a Solver result and save the model for later use.

#### Step 3: Answer the Questions

**Question 5:** What objective, changing cells, and constraints did Copilot recommend?  
**Question 6:** Identify one important missing or questionable assumption and explain how it could affect the recommended product mix.
