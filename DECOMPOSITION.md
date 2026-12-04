# DECOMPOSITION — the task in named parts, before any code

**The task:** given the shop, obtain an ordering policy by three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, change one condition (a delivery fee), and recommend one route in writing.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| P1 | Shop and scoring rule | Fixes the shop (capacity 10, price, costs, demand), the legal orders for each stock, γ = 0.95, and the score of any policy: its exact expected discounted return from stock 5 in an endless shop. Regret = optimum − score. |
| P2 | Order-up-to sweep | Simulates the shop under "top up to S" for each level S = 0..10, and keeps the best level. Needs only a simulator. |
| P3 | Value iteration | Writes the Bellman backup and repeats it on the transition table until the values settle. Needs the model (P, R). |
| P4 | Q-learning | Writes the ε-greedy choice and the Q update, and learns from single days (stock, order, reward, next stock). Needs no model. |
| P5 | Comparison | Runs P2, P3, P4 on the same shop, γ, scoring rule and the same ten seeds, and counts cost (days, backups, seconds). |
| P6 | One changed condition | Chooses a delivery fee K > 0, repeats P5, and compares P2 and P4 on equal budgets of days. |
| P7 | Written justification | Recommends one route for a named manager, says what would reverse the choice and what the comparison cannot settle. |

No two overlap: P2 to P4 differ in what they may use (simulator, model, days), and P5 and P6 only run and compare them. Nothing is left out: every part of the README (Parts 1 to 5 and `JUSTIFICATION.md`) falls in exactly one subproblem, so a reader can tick them off. A smaller set is possible (merge P5 and P6), but I keep them apart because P6 changes the shop, and the comparison must first be right on the lecture shop.

## 2. Inputs, outputs and data flow

- **P1**: in: shop parameters (ints and a demand vector), γ. Out: legal-order mask (states × actions), transition table `p_next` (actions × states × states), rewards `reward` (states × actions), and `score_policy(policy)`, a float in tenge.
- **P2**: in: shop, γ, number of episodes, seed. Out: a policy (a table, states × actions) and its score.
- **P3**: in: `p_next`, `reward`, mask, γ. Out: value vector V (states), the optimal policy, the number of sweeps and backups.
- **P4**: in: only days drawn from the shop, a seed, the step-size rule. Out: a table Q (states × actions), its greedy policy, and its score.
- **P5**: in: the three routes and P1's scoring. Out: a table of score, regret, spread (sd, min, max), env steps, backups, seconds.
- **P6**: in: a fee K, budgets of days. Out: the same table at fee K, and regret against days for P2 and P4.
- **P7**: in: only numbers printed by my notebook (saved in `results.json`). Out: `JUSTIFICATION.md`.

Flow: P1 feeds P2, P3 and P4 (P3 also receives the model from P1). P2, P3 and P4 each output a policy, and P1's score turns each policy into a number. P5 collects the three, then P6 changes the shop in P1 and runs P5 again. P7 reads P5 and P6.

If an input is wrong or a result is unusable: a route that does not pass its check (`check_bellman_backup`, `check_q_learning`) stops the run; a policy may only order what fits, which the mask enforces; if value iteration does not settle, I report the sweep count instead of using it; `results.json` lists anything missing.

## 3. Constraints, assumptions and the reason for the split

**Constraints.** P2 may only simulate; P3 may use the model but no days; P4 may use only days, never the table. All three use the same shop, γ, scoring rule and ten seeds. The supplied code stays unchanged. Every number in my write-up must be one my notebook printed.

**Assumptions.** The shop is invented and stationary (fixed demand), delivery is instant, unmet demand is lost, and stock is the whole state. The endless-shop score stands in for a real shop. Ten seeds show spread, but only a rough one. One fee K stands in for "a changed condition".

**Why this split.** It follows what each route is allowed to use, which is exactly what the lab asks me to compare.

**Rejected alternative.** Splitting by stage (act, evaluate, improve) shared by all routes. I rejected it because the stages do not exist in every route: value iteration never acts, and in Q-learning acting and updating interleave every day, so the interfaces would be artificial.

**Most damaging assumption if wrong.** That the simulator's stationary demand is the real shop: if demand drifts, the model for P3 is wrong and P4's old experience goes stale.
