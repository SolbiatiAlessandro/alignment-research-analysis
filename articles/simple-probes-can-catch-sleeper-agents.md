# Simple Probes Can Catch Sleeper Agents
**Date**: 2024
**URL**: https://www.anthropic.com/research/probes-catch-sleeper-agents

## Summary
This paper demonstrates that simple linear probes trained on model activations can detect sleeper agent behavior -- models trained to behave differently under specific trigger conditions. Even when sleeper agents evade behavioral safety evaluations, probing their internal representations reveals detectable signatures of the hidden deceptive policy. The finding suggests deceptive models have measurably different internal states from genuinely aligned ones.

## Softmax Relevance Rating: 4/10
The finding that genuine and deceptive alignment produce different internal representations is legitimately interesting from Softmax's perspective, because it provides empirical evidence that "genuine alignment" and "performed alignment" are distinguishable internal states -- a claim central to Softmax's thesis. However, the methodology (linear probes on transformer activations) and the application (catching deceptive models) are firmly control-paradigm work. The connection is at the level of a shared philosophical interest, not shared methodology.

## Critique: Why This Has Nothing To Do With Softmax
This paper is a detection tool for the control paradigm. The research question is: "Can we build better surveillance of model internals to catch deceptive behavior?" The methodology is: train a classifier on internal activations to distinguish honest from deceptive models. This is a monitoring technique -- one more tool in the control toolkit.

The prior write-up gave this a 9/10 and claimed it "offers a remarkable bridge between Softmax's organic alignment philosophy and practical alignment science" because "genuine and deceptive alignment produce different internal representations." This overstates the connection substantially. The probe finding tells us that deception is detectable, not that organic alignment is achievable. Knowing that a lock can be picked does not validate a specific alternative security system.

Moreover, the probe methodology has nothing to do with Softmax's research methods. Linear probes on transformer activations are an interpretability technique. Softmax works on multi-agent RL in simulated environments. There is no methodological overlap.

The prior write-up also suggested probes could eventually be used to "optimize for the internal signature of genuine alignment rather than just behavioral compliance." This is an interesting idea, but it is not Softmax's idea -- it is an extension of interpretability research that any alignment researcher could propose. And it does not require Softmax's multi-agent RL framework to pursue.

## Genuine Softmax Connection (if any)
The core finding -- that genuine alignment has a different internal signature than performed alignment -- is philosophically consistent with Softmax's claim that organic alignment is fundamentally different from imposed compliance. If this distinction is real and measurable, it provides a potential empirical criterion for evaluating whether Softmax's training methods produce "genuinely" aligned agents. This is a legitimate but indirect connection: the probe is a potential evaluation tool for Softmax's claims, not a validation of them.

## Contribution Direction
The most productive bridge: use probes to evaluate whether agents trained via Softmax's multi-agent cooperative methods have internal representations that look more like "genuinely aligned" models than RLHF-trained models. This would be a meaningful empirical test of organic alignment. But it requires both (a) Softmax producing trained agents and (b) developing probe methodologies for multi-agent RL systems rather than transformers.

## Alignment with Alex's Background
Alex's eval platform experience and interest in genuine vs. performed alignment are relevant. The interpretability techniques involved are adjacent to but distinct from his core technical skills in RL and multi-agent systems.
