# Policy
- a policy is something like an action plan for an agent in an environment

## deterministic policy
- is a mapping from states to actions: 
```
Policy: states -> actions
policy(state) = action
```

## stochastic policy
- is a mapping from states to a probability distribution of actions: `pi(state) = list(action: action_probability)` 