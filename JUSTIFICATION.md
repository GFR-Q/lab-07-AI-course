# JUSTIFICATION — which route, and why

All numbers below come from my own notebook run (and `results.json`): the lecture shop (fee 0) and the shop with a delivery fee of K = 200 tenge, γ = 0.95, ten seeds (0 to 9), Q-learning with 100,000 days unless I say otherwise.

## 1. What was held identical

I wrote `bellman_backup`, `epsilon_greedy` and `q_update`. The shop, the drivers, the scoring and the comparison were supplied. `check_bellman_backup` (three small cases, one computed from the shop's own day rules) and `check_q_learning` both passed. They test the formulas on small cases; they do not test whether learning converges or how fast.

The same for all three routes: the shop, γ = 0.95, the scoring rule (`score_policy`, exact expected discounted return from stock 5 in an endless shop) and seeds 0 to 9 (Part 3 and 4b tables). Not the same: the days used. In Part 3 and 4b the sweep used 33,000 days, value iteration 0, Q-learning 100,000. Only Part 4c gives them equal days. I kept Q-learning's step size and ε at the defaults (α = 0.5 decaying, ε = 0.2).

## 2. Why each route behaves as it does

**Order-up-to sweep.** It searches inside a small family of rules ("top up to S"), so it can only be as good as the best rule in that family. With no fee the best rule (S = 4) is optimal: regret 0.0, as expected. With K = 200 the optimum is "order up to 6 when stock ≤ 2" (it orders rarely but more), which is not an order-up-to rule, so the sweep still picks level 4 and keeps a regret of 983.3 however many days it gets (983.3 at 30,000 and 100,000 days). Its principle stops applying whenever the best policy is outside the family.

**Value iteration.** The Bellman optimality backup is repeated until V settles; it converges to the one optimal value, so the policy is exactly optimal for the model it is given. The run agrees: regret 0.0 on both shops, in 386 sweeps (25,476 backups) at fee 0 and 24,882 backups at K = 200, with no days. It stops applying when the table P is not available or is wrong.

**Q-learning.** It uses the same Bellman idea but from sampled days, with no model. It is expected to approach the optimum when every order is tried often and the step size decays; the noise of single days is why runs differ. The run shows that: mean regret 86.2 (sd 108.2, max 373.9) at K = 200, against 0.0 for value iteration. It also shows the limit: at 30,000 days the mean regret is 46.2, at 100,000 it is 86.2, so more days did not help by itself.

## 3. What was measured

Fee K = 200 was chosen because in Part 4a the best order-up-to rule loses 983.3 tenge there (the optimum is 6,065.5, so about 16 %), clearly but not extremely; at K = 100 the loss is only 352.1.

| route (K = 200) | score mean | sd | regret mean | days | backups |
|---|---|---|---|---|---|
| order-up-to sweep | 5,082.2 | 0.0 | 983.3 | 33,000 | 0 |
| value iteration | 6,065.5 | 0.0 | 0.0 | 0 | 24,882 |
| Q-learning | 5,979.3 | 108.2 | 86.2 | 100,000 | 100,000 |

Equal days (Part 4c, regret): at 1,000 days Q-learning 641.8 against the sweep's 1,004.2 (2,200 days used); at 10,000 days 204.6 against 1,004.2; at 30,000 days 46.2 against 983.3. I compared regret, not score, because with a fee the scores are not comparable as percentages and regret is measured against the same optimum. The same seeds make the routes differ only in the route.

## 4. The choice, and what would reverse it

I recommend **value iteration for a shop manager who has, or can estimate, the demand distribution and the costs** (a table of seven demand probabilities is something a manager can build from sales records). It had zero regret on both shops with no days of experience and about 0.03 s of compute, while the sweep lost 983.3 with a fee and Q-learning needed tens of thousands of days to get within 46.2 to 86.2. A day costs a day: 100,000 days is about 274 years of a real shop, and even 30,000 days is about 82 years, so Q-learning's days cannot be bought in practice, only simulated.

It would change if the manager has no model and cannot estimate one: then Q-learning is the only route that learns from what happens, though the real days it needs are the price. The sweep is the choice when no fee exists (regret 0.0 at fee 0) and the manager wants the simplest rule. A wrong demand table would also change it.

## 5. What this comparison cannot settle

It is one invented shop, two fees (0 and 200 in the tables), ten seeds and one setting of Q-learning (α, ε unchanged). The difference between Q-learning at 30,000 days (46.2, sd 40.5) and at 100,000 days (86.2, sd 108.2) is within the spread of seeds, so it is a warning, not a finding. Value iteration was given the exact model; I did not measure what happens if the table is estimated from a few days. Next I would vary the step size and ε, use more seeds, and give value iteration a table estimated from a limited number of days. This tempers section 4: the recommendation holds only if the table can be estimated well enough.

## 6. AI-use declaration

I used the AI ​​"Claude AI Astra 5.5" to understand the task and to translate text between English and Russian while writing my report. The AI ​​also helped me ensure my writing was free of errors and enabled me to correctly grasp the requirements so that I could deliver exactly what was expected of me.
