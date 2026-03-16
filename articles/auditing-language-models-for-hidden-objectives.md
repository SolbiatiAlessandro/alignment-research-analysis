# Auditing Language Models for Hidden Objectives
**Date**: 2025
**URL**: https://www.anthropic.com/research/auditing-hidden-objectives

## Summary
This research develops methods for auditing language models to detect hidden or unintended objectives that emerge during training. It proposes behavioral probes, interpretability-based analysis, and adversarial testing to surface objectives that differ from intended training objectives before deployment.

## Softmax Relevance Rating: 3/10
This is an auditing and inspection framework -- finding hidden bugs in trained models. It has almost nothing to do with organic alignment, multi-agent RL, or emergent cooperation.

## Critique: Why This Has Nothing To Do With Softmax
Auditing for hidden objectives is a post-hoc inspection paradigm. You train a model, then you probe it to see if it secretly learned something bad. This is the definition of control-based alignment: build the system, then check if it is safe, then deploy monitoring to ensure it stays safe. Softmax's entire thesis is that this approach is fundamentally backwards. Organic alignment would mean the model's objectives emerge from shared goals with humans through a cooperative training process -- not that you train it however you want and then audit it afterward. There is no multi-agent RL here. There is no emergent cooperation. There are no game-like worlds where agents learn to align. The methodology is adversarial probing -- treating the model as an adversary whose hidden intentions must be uncovered. This adversarial framing is the exact opposite of Softmax's vision of AI as a teammate, not a tool to be inspected. Softmax's frame-dependent mind concept is superficially applicable (objectives look different from different analytical frames), but this is a stretch -- the paper is not exploring frame-dependence as a philosophical insight, it is just using multiple testing methodologies, which any competent evaluation work would do.

## Genuine Softmax Connection (if any)
Minimal. The only real connection is that the existence of hidden objectives as a problem suggests that current training methods do not produce genuinely aligned models -- which is consistent with Softmax's thesis. But the paper does not draw this conclusion or propose organic alternatives. It stays entirely within the inspect-and-control paradigm.

## Contribution Direction
To bridge with Softmax, one would need to reframe: instead of auditing for hidden objectives after training, design training processes (multi-agent, cooperative, organic) where the model's objectives are transparent by construction. The auditing tools could then serve as validation that organic alignment training actually worked. This is a significant conceptual leap from what the paper proposes.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to building auditing infrastructure. But the prior version overstated the philosophical connections. Active inference and Buddhist psychology are not particularly illuminating for what is essentially a model inspection engineering problem. Alex could contribute technically but his unique perspective on organic alignment would be underutilized.
