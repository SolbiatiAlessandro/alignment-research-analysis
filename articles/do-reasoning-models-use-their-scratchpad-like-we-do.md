# Do Reasoning Models Use Their Scratchpad Like We Do?
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/distill-paraphrases/

## Summary
This research investigates whether reasoning models' chain-of-thought scratchpads faithfully represent internal computation, or whether they are post-hoc rationalizations. Using distillation and paraphrase techniques, the team finds significant divergence between scratchpad content and actual model reasoning, with implications for monitoring and verification approaches.

## Softmax Relevance Rating: 3/10
This is interpretability and monitoring research -- can we trust what the model says it is thinking? It is about verifying model transparency, not about organic alignment, emergent cooperation, or multi-agent RL.

## Critique: Why This Has Nothing To Do With Softmax
This paper asks: can we monitor model reasoning by reading its scratchpad? This is pure control-paradigm thinking. The assumption is that we need to verify the model's internal reasoning to ensure it is safe -- surveillance of thought. Softmax would note that this entire research direction exists because the model was not organically aligned in the first place. If a model genuinely shared human goals through organic alignment, whether its scratchpad faithfully represents its reasoning would be far less critical, because its goals would be aligned regardless of how it reasons.

The paper has nothing to do with multi-agent RL, cooperative game environments, emergent alignment, or any of Softmax's actual technical agenda. It does not involve multiple agents. It does not study cooperation. It does not explore how alignment emerges from interaction. It is a single-model interpretability study about whether chain-of-thought is trustworthy as a monitoring signal.

The prior version's connection to Rheomode (claiming that unfaithful scratchpads validate Bohm's insight about language obscuring reality) is a stretch. Bohm was making a philosophical claim about how linguistic framing shapes perception. The paper is making an empirical claim about whether chain-of-thought text matches internal computation. These are different questions.

## Genuine Softmax Connection (if any)
The finding that scratchpad reasoning is unfaithful does weakly support Softmax's skepticism about monitoring-based alignment. If you cannot trust a model's self-reported reasoning, then monitoring approaches are less reliable, which strengthens the case for alignment that does not depend on monitoring. But this is an indirect implication the paper does not draw, and Softmax's alternative (organic alignment through multi-agent RL) is not advanced by this finding in any direct way.

## Contribution Direction
To bridge with Softmax, one might ask: in multi-agent RL settings where agents must communicate to cooperate, does communication become more faithful because the agents have genuine shared goals? This would test whether organic alignment produces more trustworthy communication than control-based alignment. But this experiment is not in the paper.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to building scratchpad analysis infrastructure. The Buddhist meditation connection (gap between discursive thought and actual cognition) is philosophically interesting but does not translate into concrete technical contributions to this line of work. Alex could contribute as an engineer but his unique background does not add distinctive value here.
