# DECOMPOSITION

## 1. The subproblems

I separate the task into six parts: shop configuration, three independent policy-generation routes, common evaluation and experimental interpretation.

- Shop configuration: define the inventory environment, legal orders, rewards, discount and experiment settings.
- Order-up-to sweep: simulate candidate target stocks and select the best estimated target.
- Value iteration: use the transition and reward model to compute an optimal stationary policy.
- Q-learning: learn action values from sampled days and extract a greedy policy.
- Common evaluation: validate and score each returned policy using the same exact discounted-return rule.
- Experimental interpretation: compare baseline, changed delivery fee and matched sampling budgets; save results and defend a recommendation.

The three routes are independent producers of policies. Evaluation does not train or select actions for them. Interpretation consumes measurements rather than modifying the algorithms. Together these parts cover configuration, all three routes, measurement, sensitivity and the final recommendation.

## 2. Inputs, outputs and data flow

Let N be the number of stock states and A the number of possible order quantities.

| Subproblem | Inputs | Outputs |
|---|---|---|
| Configuration | Shop parameters, fee K (float), discount gamma (float), seeds (list of integers), budgets (integers) | Simulator, legal-action sets, transition/reward model for model-based operations |
| Sweep | Simulator, candidate targets (integers), seed, day budget | Policy mapping each stock state to a legal order (integer vector of length N), sample count |
| Value iteration | Transition and reward tables indexed by state/action (and next state for transitions), legal actions, gamma, convergence tolerance | Value vector (N), action values (N by A), greedy policy (N), backup count |
| Q-learning | Sampled transitions (state, action, reward, next state), legal actions, seed, day budget, learning and exploration settings | Q table (N by A), greedy policy (N), sample and update counts |
| Evaluation | Policies, common scoring model, starting stock, gamma, cost counters | Exact scores, regret relative to value iteration, seed summaries, runtime |
| Interpretation | Baseline and fee experiment tables, matched-budget table, assumptions | results.json and written recommendation |

Configuration feeds each route with only the information it is allowed to use. Each route passes its policy and cost counters to evaluation. Evaluation passes comparable measurements to interpretation. Repeat the pipeline after changing only the delivery fee and then vary the sampling budget.

Reject illegal actions, invalid probability distributions or incompatible array dimensions. If a policy is invalid or iteration fails to converge, flag the run instead of treating its score as valid. Keep failed checks visible and correct the implementation before collecting evidence.

## 3. Constraints, assumptions and justification of the split

The sweep may use simulation but searches only the order-up-to family. Value iteration requires a known transition model. Q-learning must not use that model for learning; it observes sampled transitions. The exact model used by the evaluator is separate from the information available to each learner. All comparisons must use the same discount, starting stock and scoring rule, with the same ten seeds for stochastic routes. Keep the supplied hyperparameters unless a change is explicitly documented. A calendar cutoff is not a terminal shop state.

I assume the synthetic shop is stationary and morning inventory is sufficient to describe its state. I also assume the simulator and exact evaluation model describe the same dynamics. The main sensitivity experiment changes the delivery fee alone. The matched-day comparison measures sample use, not equal computational work or equal access to information.

An alternative was to organize everything into one independent pipeline per algorithm, including its own scoring. I rejected this because duplicated scoring could introduce inconsistent objectives and make the comparison misleading. Keeping policy generation separate from shared evaluation makes the interfaces testable and the comparison fair. The most damaging assumption would be that the model and simulator represent the same shop: otherwise even an exact optimal policy could optimize the wrong environment.

This decomposition was drafted with ChatGPT assistance before notebook implementation.
