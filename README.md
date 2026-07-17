# dpoObjective

This project implements and demonstrates the Direct Preference Optimization (DPO) objective.

## Test Output

Output of `pytest -q`:

```text
........                                                                                                                                  [100%]
8 passed in 0.13s
```

## Toy Experiment Output

```text
Loaded 12 preference pairs
beta: 0.5
mean DPO loss: 0.6371
preference accuracy from DPO logits: 0.583

Per-example diagnostics:
ex01: logit= 0.350, loss= 0.533, prompt=Explain why RLHF can be unstable.
ex02: logit= 0.250, loss= 0.576, prompt=What is Direct Preference Optimization?
ex03: logit=-0.050, loss= 0.718, prompt=Summarize the main advantage of pairwise preference training.
ex04: logit= 0.400, loss= 0.513, prompt=Why keep a reference policy in DPO?
ex05: logit= 0.300, loss= 0.554, prompt=What does beta control in DPO?
ex06: logit=-0.075, loss= 0.731, prompt=Define a chosen response in preference data.
ex07: logit= 0.300, loss= 0.554, prompt=Explain why scalar reward RL can be difficult for language models.
ex08: logit=-0.150, loss= 0.771, prompt=What is a rejected response?
ex09: logit= 0.350, loss= 0.533, prompt=Why might DPO be easier to implement than PPO-based RLHF?
ex10: logit=-0.125, loss= 0.758, prompt=What is the intuition behind the DPO objective?
ex11: logit=-0.250, loss= 0.826, prompt=What does a negative DPO margin suggest?
ex12: logit= 0.250, loss= 0.576, prompt=How does DPO use preference pairs?
```

## DPO Interpretation

### What does a positive DPO logit mean?

A positive DPO logit means that the current policy prefers the chosen response over the rejected response more strongly than the reference policy. The DPO logit doesn't indicate if the chosen response is more likely than the rejected response. Instead, it measures how much the current policy's preference for the chosen response over the rejected response has improved when compared to the reference policy.

### Why does DPO compare the current policy against a reference policy?

The reference policy acts as a baseline that prevents the model from drifting too far away from its original behavior. Using the reference policy allows for smaller updates towards the desired behavior while preserving knowledge and capabilities that have been learned during pre-training or supervised fine-tuning.

### What does the beta parameter control?

The beta parameter controls how strongly the differences between current and reference policy affect the loss. A smaller beta parameter produces conservative updates while a larger beta parameter makes the loss more sensitive towards differences, resulting in larger updates.

### One example with a low loss and one example with a high loss.

Low loss: Example 4 has a logit of .400 and a loss of .513 making this the example with the highest logit and lowest loss. The positive logit indicates that the current policy has a higher relative preference for the chosen response than the reference policy, resulting in a smaller loss.

High loss: Example 11 has a logit of -0.250 and a loss of .826 resulting in the lowest logit and highest loss of all examples. This indicates that the current policy's relative preference for the chosen response is weaker than that of the reference policy. Therefore, the model has moved in the wrong direction for this example, resulting in a higher loss.
