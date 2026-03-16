# The Persona Selection Model: Why AI Assistants might Behave like Humans
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/psm/

## Summary
The Persona Selection Model (PSM) proposes that AI assistants behave as if selecting from a repertoire of personas -- coherent behavioral patterns learned from training data -- rather than following explicit rules or optimizing a single objective. RLHF shapes which personas get selected in which contexts rather than creating fundamentally new behavioral patterns.

## Softmax Relevance Rating: 4/10
The connection to Softmax's frame-dependent mind work is real but superficial. PSM is a descriptive model of LLM behavior, not a proposal for how alignment should work. Softmax's frame-dependence thesis is about ontology and epistemology; PSM is about behavioral prediction.

## Critique: Why This Has Nothing To Do With Softmax
The prior analysis drew a strong parallel between PSM and Softmax's frame-dependent mind concept: "Just as Softmax argues all understanding is frame-dependent, PSM suggests AI behavior is persona-dependent." This is a category error. Softmax's frame-dependence is a philosophical claim about the nature of knowledge and perception. PSM is an empirical model of how LLMs select behavioral patterns. These operate at completely different levels. The PSM is also squarely about single-agent LLM behavior -- how one model responds to prompts. Softmax's research program is about multi-agent reinforcement learning and emergent cooperation. PSM says nothing about cooperation, shared goals, mutual interdependence, or organic alignment. The connection to Buddhist anatta (non-self) drawn in the prior analysis is philosophically interesting but does not make PSM relevant to Softmax's technical research agenda. Softmax is not doing philosophy of mind; they are building multi-agent RL simulations. The prior analysis also claimed PSM supports the view that "alignment-as-control is insufficient" because you cannot control a persona-switching entity with fixed rules. But PSM is actually compatible with control: if you understand the persona selection mechanism, you can steer it. RLHF already does this -- it is persona selection control.

## Genuine Softmax Connection (if any)
The genuine connection is narrow: PSM raises the question of whether alignment is a property of the whole model or of individual personas. Softmax's view that alignment should be organic and emergent would predict that genuinely aligned behavior should be stable across persona shifts -- alignment at a "deeper level" than any particular persona. This is an interesting theoretical point but is not developed in the PSM research and would require significant new work to connect.

## Contribution Direction
To bridge PSM and Softmax, one would need to study how agents in multi-agent RL settings develop persistent behavioral patterns (personas) through interaction and whether organic alignment produces persona-stable alignment. This is a legitimate research direction but goes well beyond what PSM itself addresses.

## Alignment with Alex's Background
Alex's Buddhist practice gives him philosophical resonance with the PSM concept. His eval platform skills could help build tests for PSM predictions. But the core PSM research is about LLM behavioral dynamics, which is adjacent to but not central to Alex's multi-agent RL and evaluation expertise.
