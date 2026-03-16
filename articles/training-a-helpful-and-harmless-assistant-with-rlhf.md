# Training a Helpful and Harmless Assistant with RLHF
**Date**: 2022
**URL**: https://www.anthropic.com/research/training-a-helpful-and-harmless-assistant-with-reinforcement-learning-from-human-feedback

## Summary
This foundational paper presents Anthropic's approach to training AI assistants using Reinforcement Learning from Human Feedback to be both helpful and harmless. It covers human preference collection, reward model training, and RL fine-tuning. Key findings include tension between helpfulness and harmlessness, alignment improving with scale, and RLHF generalizing safety behaviors beyond training distribution.

## Softmax Relevance Rating: 3/10
RLHF is the canonical control-paradigm alignment technique. Softmax defines its research program largely in opposition to this approach. Understanding it is necessary context, but the connection is adversarial rather than synergistic.

## Critique: Why This Has Nothing To Do With Softmax
The previous article scored this 7/10. That rating is far too generous for the paper that embodies the paradigm Softmax explicitly rejects.

RLHF works as follows: humans provide preference rankings, a reward model learns to predict human preferences, and RL trains the model to maximize the learned reward. At every step, alignment is imposed from outside through human judgment. This is textbook hierarchical control.

Softmax's "Reimagining Alignment" blog post is essentially a manifesto against this approach. They argue that:
- Rule-based alignment (which includes learned reward models) is fragile
- External control "works best when the AI is weak and you need it least"
- True alignment requires shared goals through co-evolution, not preference optimization
- The model should become "more capable of aligning itself" as it grows stronger, not more dependent on human feedback

RLHF has none of these properties. As models become more capable, RLHF becomes harder (reward hacking, distributional shift, human evaluator limitations). The model does not align itself -- it is aligned by external reward signals. There are no shared goals -- there is an optimization target derived from human preferences.

The paper's finding that "alignment improves with scale" seems to support Softmax's thesis that capable agents can develop genuine understanding. But look closely: the alignment that improves with scale is compliance with human preferences, not development of organic shared goals. A more capable model is better at predicting what humans want, which is sophisticated obedience, not organic alignment.

The paper uses reinforcement learning, which overlaps terminologically with Softmax's multi-agent RL work. But single-agent RLHF with human-provided rewards is a completely different research paradigm from multi-agent RL with emergent cooperation. They share the acronym "RL" and diverge on everything else.

## Genuine Softmax Connection (if any)
The tension between helpfulness and harmlessness that RLHF reveals is genuinely interesting from Softmax's perspective. Softmax could argue that this tension exists because RLHF treats alignment as constraint satisfaction (follow rules that limit harm) rather than genuine goal-sharing (care about the human's wellbeing). An organically aligned agent might navigate this tradeoff more gracefully because it would have internalized the human's actual interests rather than following proxy rules. But this is Softmax's interpretation, not the paper's conclusion.

Also: the paper demonstrates that RL can shape model behavior in alignment-relevant ways. Even though RLHF is not multi-agent RL, the basic finding that RL training modifies behavioral alignment is foundational to any RL-based alignment approach, including Softmax's.

## Contribution Direction
The bridge is Softmax's core research question: "What if instead of RL from human feedback, we use RL from multi-agent cooperation?" Can agents develop alignment through interaction with each other rather than through human preference signals? This paper provides the baseline (RLHF works but has limitations) that Softmax's alternative approach would need to surpass.

## Alignment with Alex's Background
Alex's RL background and eval platform experience make RLHF technically accessible. Understanding RLHF deeply is table stakes for working at Anthropic. But this paper represents the paradigm that Softmax (and by extension Alex's organic alignment interests) aims to supplement or replace.
