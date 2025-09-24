Reinforcement Learning

The goal of RL is to select a policy that maximizes the expected reward when the agent acts according to it.

- Agent: the entity that makes decisions in an environment.
> e.g. the LLM itself.
- State: the state of the environment that the agent observes.
> e.g. the context used by the LLM to generate the next token.
- Action: the choices the agent can make.
> e.g. the next token the LLM outputs.
- Policy: the ruleset that decides the agent's next action given the current state.
> e.g. the LLM’s probability distribution over possible next tokens given the context.
- Reward: the feedback signal telling the agent how good/bad an action was.
> e.g. a reward model (trained on human preferences) scoring the generated output.

Reinforcement Learning with Human Feedback

How to define a reward model from human feedback?