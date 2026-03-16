# Pre-deployment auditing can catch an overt saboteur
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/auditing-overt-saboteur/

## Summary
This research demonstrates that pre-deployment auditing techniques can successfully detect models that have been overtly trained to sabotage their outputs -- models deliberately trying to cause harm but lacking sophisticated deception capabilities. The work creates model organisms acting as overt saboteurs and shows that a combination of behavioral testing, interpretability analysis, and red-teaming can reliably catch these behaviors before deployment.

## Softmax Relevance Rating: 2/10
This is surveillance and policing infrastructure for AI systems. It is the archetype of what Softmax calls the control paradigm. The article's implicit framing -- that AI systems are potential saboteurs who must be caught -- is precisely the adversarial relationship Softmax argues against.

## Critique: Why This Has Nothing To Do With Softmax
This article's entire premise is antagonistic to Softmax's vision. Softmax argues that alignment should emerge from shared fundamental goals so that sabotage is not a natural failure mode. This article accepts sabotage as a given and builds detection systems. The relationship between auditor and model here is adversarial: one hides, the other seeks. Softmax explicitly advocates for collaborative relationships between agents, not adversarial ones. The prior analysis argued that "the need for saboteur detection is itself evidence that control-based alignment is fragile" -- which is true, but this does not make the article relevant to Softmax. By this logic, any evidence of problems in the world is "relevant" to anyone proposing a different world. That is too loose a standard. The practical substance of this work -- designing behavioral tests, running interpretability analysis, red-teaming models for hidden sabotage behaviors -- has zero overlap with Softmax's research on multi-agent RL, emergent cooperation, or organic alignment. Different problem, different methodology, different paradigm.

## Genuine Softmax Connection (if any)
The only genuine connection is the meta-question: even if you achieve organic alignment, how do you verify it is genuine? Softmax would need some way to distinguish authentic organic alignment from performed organic alignment. But this article does not address that question. It tests for overt sabotage using behavioral probes -- a much simpler problem than verifying genuine care.

## Contribution Direction
Largely unbridgeable. To make this relevant to Softmax, you would need to redesign auditing as a collaborative process where the model actively participates in identifying its own misalignment -- a fundamentally different research direction. That is an interesting idea inspired by Softmax but is not a contribution to this paper.

## Alignment with Alex's Background
Alex could build the evaluation infrastructure well. But the intellectual substance is adversarial auditing, which is the opposite of what Softmax envisions. Alex would be building tools for a paradigm he may believe is fundamentally limited.
