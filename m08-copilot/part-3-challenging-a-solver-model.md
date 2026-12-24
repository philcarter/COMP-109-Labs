###### [Overview](overview) | [Part 1](part-1-selecting-a-what-if-tool) | [Part 2](part-2-comparing-business-scenarios) | Part 3 | [Part 4](part-4-evaluating-copilot)

### Part 3: Challenging a Solver Model

A different business manufactures two products. It has eight labor hours available for the period.

| Product | Contribution per Unit | Labor Hours per Unit |
|---|---:|---:|
| A | $30 | 2 |
| B | $20 | 1 |

Contribution is selling price minus variable cost. Assume fixed costs are unchanged regardless of the product mix, so maximizing total contribution also maximizes profit. Products must be produced in nonnegative whole units, and all units produced can be sold up to their demand limits.

#### Step 1: Start a New Conversation

Enter:

> I am learning Excel Solver. Product A contributes $30 per unit and requires 2 labor hours. Product B contributes $20 per unit and requires 1 labor hour. There are 8 labor hours available. Quantities must be nonnegative whole numbers. Fixed costs are constant. Initially assume there are no demand limits. Describe how to set up a Solver model to maximize total contribution. Specify the objective cell, changing variable cells, constraints, and suitable solving method. Give a candidate solution and explain the calculation. Do not claim you have run Excel Solver.

#### Step 2: Add a Business Constraint

Management discovers that it can sell at most three units of Product B during the period. Product A has no additional demand limit.

Enter:

> Revise the model to include the new demand limit of at most 3 units of Product B. Explain whether the previous solution is still feasible. Propose a revised product mix, show its contribution and labor usage, and explain how to check every constraint. Distinguish a feasible solution from an optimal solution. Do not claim you have run Excel Solver.

A feasible solution meets every constraint. An optimal solution is the feasible solution with the best objective value.

#### Step 3: Verify the Advice in Excel

Use a blank worksheet to test three proposed product mixes independently of Copilot.

Enter the following values in cells A1:B4:

| A: Units of A | B: Units of B |
|---:|---:|
| 0 | 8 |
| 4 | 0 |
| 3 | 2 |

Use the following headings and formulas:

| Cell | Heading or Formula |
|---|---|
| C1 | Total Contribution |
| D1 | Labor Hours Used |
| C2 | `=30*A2+20*B2` |
| D2 | `=2*A2+B2` |

Copy C2:D2 down through row 4 using AutoFill.

For each row, consult your calculated results and check all constraints: no more than eight labor hours, no more than three units of B, and nonnegative whole-unit quantities. If Copilot proposed a different mix, enter it in another row and copy the formulas to that row too.

Identify the highest-contribution feasible mix among the rows you tested. Testing a few candidates is not, by itself, proof of global optimality. In a complete Solver analysis, you would also inspect the model, solve it using the correct method and constraints, and verify the resulting objective value and the constraints.

You do not need to run Solver or submit this practice worksheet.

#### Step 4: Answer the Questions

**Question 5:** Identify the Solver objective and whether it should be maximized or minimized. Specify the changing variables, all revised constraints, and the solving method Copilot recommended. Is the original model with no demand limit still appropriate?

**Question 6:** Report contribution, hours used, and feasibility for each of the three required product mixes. Identify the best feasible mix among those tested. Did Copilot's revised recommendation agree with your verification? Explain why a high-contribution but infeasible mix is not an acceptable business recommendation, and why testing a few mixes is not sufficient to prove optimality.
