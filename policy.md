# Policy
- a **Policy** is something like an **action plan** for an agent in an **Environment**

## deterministic policy
- is a mapping from states to actions: 
```
Policy: States -> Actions
Policy(State) = Action

PI(S) = A
```

## stochastic policy
- is a mapping from states to a probability distribution of actions: 

```
Policy: States -> Distribution of Actions with probabilities
Policy(State) = list(action: action_probability)

PI(S) = [(A1, Prob_for_A1),
         ...
         (Ak, Prob_for_Ak)]
``` 

## Stochastic Policy includes Deterministic Policy
- every deterministic policy can be expressed as stochstic policy: one action has probability 1, and the others have 0!

## Evaluating a Policy with the Value Function
```
ValueFunction for a Policy: State -> Expected Total Reward under a Policy

V_PI(S) = Expected_Total_Return_following_PI
```