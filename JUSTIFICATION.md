# JUSTIFICATION — which route, and why

## 1. What was held identical

The supplied notebook contains the simulator, the sweep, the iteration and learning drivers, and the exact scorer. With ChatGPT assistance, the Bellman backup, epsilon-greedy action selection and in-place Q-learning update were implemented. Both supplied checks passed. They verify expected-value calculations, legal exploration, greedy selection and a sample update; they do not prove that every learned policy is optimal.

Within each comparison the shop, discount (0.95), initial stock, endless-shop discounted-return objective and exact evaluation were shared. Both stochastic routes used the same ten seeds. Value iteration is deterministic and needs no sampled days. The standard comparison gave the sweep 33,000 days and Q-learning 100,000 days per run; the budget experiment controls this difference approximately.

## 2. Why each route behaves as it does

The sweep is simulation-based search over a restricted family. It estimates returns for candidate stock targets rather than optimizing over all state-dependent actions. On the baseline it found the optimal target of 4, with zero regret. A fixed delivery charge changes the economics: waiting until stock is low and placing larger orders can save repeated fees. The restricted policy family cannot express that waiting threshold separately from its target. More simulation can reduce estimation error but cannot remove this structural limitation.

Value iteration uses dynamic programming. The Bellman backup adds the expected immediate reward to the discounted probability-weighted value of future states. Maximizing over legal orders and repeating gives the optimal value for the finite discounted model because the Bellman operator is a contraction. This explains its zero regret in both shops. Its advantage requires an accurate transition and reward model; an inaccurate model may optimize the wrong problem. Large state spaces can also make the table expensive.

Q-learning uses temporal-difference learning. It updates only the visited state-action entry toward the observed reward plus the discounted maximum future action value. Epsilon-greedy exploration gives alternative legal actions a chance to be tried. Unlike the sweep it can represent a separate replenishment threshold and target. However, sampled rewards and next states introduce variability. The calendar cutoff is truncation, not termination, so future value must still be included. Finite experience and incomplete exploration do not guarantee an optimal policy.

## 3. What was measured

All scores below are exact expected discounted returns in tenge, rounded as printed by the executed notebook. Stochastic results use ten seeds. The supplied learning settings were unchanged: initial alpha 0.5, decay alpha/(1+n/50), epsilon 0.2.

| Fee | Route | Mean score | SD | Min | Max | Mean regret | Days/run | Backups/run | Seconds/run |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | Sweep | 8460.2 | 0.0 | 8460.2 | 8460.2 | 0.0 | 33000 | 0 | 0.60 |
| 0 | Value iteration | 8460.2 | 0.0 | 8460.2 | 8460.2 | 0.0 | 0 | 25476 | 0.02 |
| 0 | Q-learning | 8421.0 | 41.5 | 8341.5 | 8460.2 | 39.2 | 100000 | 100000 | 4.38 |
| 200 | Sweep | 5082.2 | 0.0 | 5082.2 | 5082.2 | 983.3 | 33000 | 0 | 0.85 |
| 200 | Value iteration | 6065.5 | 0.0 | 6065.5 | 6065.5 | 0.0 | 0 | 24882 | 0.01 |
| 200 | Q-learning | 5979.3 | 108.2 | 5691.6 | 6044.3 | 86.2 | 100000 | 100000 | 4.36 |

The fee of 200 tenge was selected with AI assistance to test a substantial fixed ordering cost without changing other shop parameters. The fee scan confirmed that the best order-up-to policy loses 983.3 tenge at this fee. The optimal policy orders up to 6 when stock is at most 2, whereas the sweep still picks target 4.

The following budget comparison uses the fee of 200 and the same ten seeds:

| Q-learning days | Q mean regret | Q SD | Q max regret | Sweep actual days | Sweep mean regret | Sweep max regret |
|---:|---:|---:|---:|---:|---:|---:|
| 1000 | 641.8 | 355.3 | 1424.8 | 2200 | 1004.2 | 1192.5 |
| 3000 | 351.4 | 221.3 | 747.6 | 2200 | 1004.2 | 1192.5 |
| 10000 | 204.6 | 203.2 | 687.3 | 9900 | 1004.2 | 1192.5 |
| 30000 | 46.2 | 40.5 | 135.5 | 29700 | 983.3 | 983.3 |
| 100000 | 86.2 | 108.2 | 373.9 | 99000 | 983.3 | 983.3 |

Regret measures the shortfall from the optimum under each shop's own conditions, avoiding misleading percentages when returns are negative. Matching seeds makes the stochastic comparison more controlled. The smallest budget is not genuinely matched because the sweep requires a minimum number of episodes. Other sweep budgets are rounded down to whole episodes.

## 4. The choice, and what would reverse it

For a manager with an accurate transition and reward table, I recommend value iteration. At the fee of 200 its score of 6065.5 exceeds the sweep and Q-learning means, whose regrets are respectively 983.3 and 86.2. It uses no sampled days and its measured runtime is lower. Expected backups and sampled updates are not identical units of computational work, and obtaining the model is not included in the runtime.

For a manager who has only a reliable simulator and no delivery fee, the sweep is attractive: it achieved zero regret across seeds with 33,000 days, fewer than Q-learning's 100,000. The rule is simple to communicate and implement. With the delivery fee, the restricted family becomes a poor choice. If a simulator is available but the transition table is not, Q-learning becomes attractive: at 30,000 days its mean regret was 46.2 and its worst observed regret was 135.5, against the sweep's 983.3 at 29,700 days.

For a manager learning only from actual trading days, these simulated budgets may be impractical. The worst Q-learning run at 1,000 days had regret 1424.8, worse than the sweep's observed maximum of 1192.5, although the sweep used more days. Such a manager should prefer an auditable simple policy or build a reliable model rather than explore freely in live operations. The recommendation changes with model availability, delivery costs, acceptable risk and experience budget.

## 5. What this comparison cannot settle

The experiments use a synthetic stationary shop, ten seeds for the stochastic routes, and one learning configuration. They do not establish performance in a larger shop, changing demand, delivery delays or an inaccurate model. The exact scorer itself has access to information that a model-free manager may not possess.

The mean Q-learning regret increases from 46.2 at 30,000 days to 86.2 at 100,000 days. This difference is smaller than the latter seed SD of 108.2, so it is not sufficient evidence that additional experience systematically harms learning. Likewise the baseline Q-learning mean regret of 39.2 is smaller than its SD of 41.5. The fee-shop sweep disadvantage is structural and much larger than the observed Q-learning spread. Zero sweep SD does not establish that the restricted family is universally optimal.

I would repeat the experiment with additional seeds, alternative learning-rate and exploration schedules, other demand distributions and model errors, reporting uncertainty and actual sample costs. The recorded wall-clock times are specific to the execution environment. These limitations make the recommendation conditional rather than universal.

## 6. AI-use declaration

I used OpenAI ChatGPT extensively to assist with this assignment. It drafted the decomposition, organized the subproblems and committed the decomposition to my GitHub fork before modifying the notebook. It then supplied the Bellman backup, epsilon-greedy selection and Q-learning update code and selected the delivery fee of 200 tenge. It also helped explain the computational principles and the distinction between a restricted policy search, model-based dynamic programming and model-free learning.

I ran the notebook in Google Colab and downloaded the executed notebook and results.json. I provided these files to ChatGPT, which inspected the saved outputs and drafted this justification using the actual measurements. The numerical results are from the executed notebook, not invented by the AI. ChatGPT also assisted with GitHub commits. The supplied simulator, drivers, scoring rule and checks came from the instructor's repository. The AI did not independently execute my Colab session. The assignment's conclusions and code should be reviewed by me before submission; passing the supplied tests does not itself demonstrate my personal understanding. This declaration records substantial AI assistance rather than claiming that the implementation or written analysis was produced independently.
