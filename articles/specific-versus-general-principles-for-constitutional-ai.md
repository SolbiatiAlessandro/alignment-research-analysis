# Specific versus General Principles for Constitutional AI
**Date**: 2023
**URL**: https://www.anthropic.com/research/specific-versus-general-principles-for-constitutional-ai

## Summary
This paper investigates whether Constitutional AI works better with specific, detailed principles or shorter, more general ones. The finding is that shorter, more general constitutions can perform comparably or better than highly specific ones, suggesting LLMs can internalize broad ethical guidelines and apply them flexibly.

## Softmax Relevance Rating: 3/10
Superficial connection at best. This paper optimizes the knobs on a control-paradigm system. Whether the constitution has 5 rules or 50 rules, it is still a constitution -- a set of externally imposed constraints that the model must follow. Softmax's thesis is that this entire paradigm is wrong.

## Critique: Why This Has Nothing To Do With Softmax
This paper is entirely about tuning the control mechanism. Constitutional AI is the textbook example of what Softmax explicitly rejects: hierarchical, rule-based alignment imposed from the outside. The paper asks "which rules work best?" -- Softmax asks "why are you using rules at all?"

The finding that general principles work as well as specific ones does NOT validate organic alignment. A model following the general instruction "be ethical" is still following an instruction. It has not developed alignment through shared goals, mutual interdependence, or evolutionary pressure toward cooperation. There is no multi-agent dynamic, no emergent cooperation, no self-organizing alignment process. The model is a single agent being told what to do by human-written rules, and the paper measures how well it obeys.

Softmax's critique is explicit: control-based alignment "works best when the AI is weak and you need it least, and worse and worse when it's strong and you need it most." This paper does not address that fundamental objection. It just makes the control lever slightly more elegant.

The argument that "general principles are more organic" confuses abstraction with emergence. A general rule is still a rule. Organic alignment in Softmax's framework arises from agents co-evolving in shared environments, not from a human writing a shorter list of dos and don'ts.

## Genuine Softmax Connection (if any)
Minimal. One could argue that the success of general principles hints that models have some capacity for flexible ethical reasoning, which is a precondition for organic alignment. But this is several leaps of inference away from anything Softmax actually studies. Softmax works on multi-agent RL in game-like worlds. This paper works on single-model instruction-following with constitutions. The research paradigms share almost nothing methodologically.

## Contribution Direction
The gap between this work and Softmax is wide. To bridge it, one would need to ask: "What if instead of writing principles for models to follow, we created multi-agent environments where models develop their own principles through interaction?" That is a completely different research program from what this paper pursues, and it is not clear this paper's findings inform that program at all.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to measuring constitutional AI effectiveness, but this is standard Anthropic work, not Softmax-adjacent work. The connection to Buddhism (general wisdom vs. specific rules) is a literary analogy, not a research connection.
