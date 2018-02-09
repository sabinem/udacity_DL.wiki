# Policy
- a **Policy** is something like an **action plan** for an agent in an **Environment**

## deterministic policy
- is a mapping from states to actions: 
```
Policy: States -> Actions
Policy(State) = Action
```

## stochastic policy
- is a mapping from states to a probability distribution of actions: 

```
Policy: States -> Distribution of Actions with probabilities
Policy(State) = list(action: action_probability)
``` 