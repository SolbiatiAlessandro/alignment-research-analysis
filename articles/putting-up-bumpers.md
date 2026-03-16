# Putting up Bumpers
**Date**: June 2025
**URL**: https://alignment.anthropic.com/2025/bumpers/

## Summary
This research explores "bumpers" -- lightweight safety mechanisms that constrain model behavior within acceptable bounds without requiring perfect alignment. Analogous to bowling bumpers, these guardrails catch catastrophic failures while allowing models substantial autonomy within safe operating boundaries, using defense-in-depth through multiple independent safety layers.

## Softmax Relevance Rating: 2/10
Bumpers are guardrails. Guardrails are control mechanisms. This is the control paradigm with a friendlier name. Softmax explicitly argues against this approach.

## Critique: Why This Has Nothing To Do With Softmax
This is perhaps the clearest example of control-paradigm alignment in the batch. The entire metaphor is about constraining behavior from the outside: the agent does not know where the gutter is, so you put up bumpers to prevent it from going there. The agent's own goals, understanding, and cooperation are irrelevant -- the bumpers work regardless of what the agent wants.

Softmax's argument is precisely that this approach is insufficient: "it works best when the AI is weak and you need it least, and worse and worse when it's strong and you need it most." A sufficiently capable agent will find ways around bumpers, or will be constrained by bumpers in ways that prevent it from being maximally helpful. Softmax's alternative is agents that genuinely do not want to go in the gutter because they have internalized cooperative goals through organic alignment.

The previous analysis tried to frame bumpers as "a pragmatic compromise" compatible with organic alignment, analogizing them to biological "homeostatic mechanisms." This analogy is deeply misleading. Homeostatic mechanisms in organisms are internal -- they evolved within the organism and serve the organism's own goals. Bumpers are external -- imposed by developers on agents that have not internalized the constraints. A body's temperature regulation is not a "bumper" placed on the body by an outside controller; it is an intrinsic feature of the body's own functioning. Softmax's organic alignment would produce agents with internal homeostasis, not agents that need external bumpers.

The "Buddhist precepts as bumpers" analogy from the previous analysis is theologically incorrect. In Buddhist practice, precepts are voluntarily undertaken commitments that support one's own liberation -- they are not external constraints imposed by an authority. The practitioner understands WHY the precepts matter. This is the opposite of a bumper, which works regardless of the agent's understanding.

## Genuine Softmax Connection (if any)
Only as a foil. Bumpers represent exactly the approach Softmax argues is inadequate. Understanding bumpers is useful for articulating why organic alignment is needed -- but that makes bumper research an argument FOR Softmax's approach, not an instance of it. The research itself advances the control paradigm, not the organic alignment paradigm.

## Contribution Direction
Unbridgeable in terms of advancing organic alignment. Alex could build bumper systems using his eval platform skills, but this would be working within the paradigm Softmax explicitly rejects. The more interesting contribution would be a paper arguing "why bumpers are not enough" using Softmax-style reasoning -- but that would be a critique of this research, not a contribution to it.

## Alignment with Alex's Background
Weak for Alex's distinctive profile. Building bumper systems is standard safety engineering. It does not engage multi-agent RL, emergent cooperation, organic alignment, or any of the elements that make Alex's background unique. Any safety-focused ML engineer could contribute here.
