# Model-Internals Classifiers
**Date**: June 2025
**URL**: https://alignment.anthropic.com/2025/cheap-monitors/

## Summary
This research develops lightweight classifiers that operate on model internal representations (activations, hidden states) to detect safety-relevant properties like deception, harmful intent, or alignment faking. These "cheap monitors" run on model internals in real-time with minimal overhead, providing scalable runtime safety monitoring.

## Softmax Relevance Rating: 2/10
This is surveillance infrastructure for the control paradigm. It is about watching model internals to catch misalignment -- the opposite of fostering alignment that does not need watching.

## Critique: Why This Has Nothing To Do With Softmax
Model-internals classifiers are literally monitors designed to detect when an AI system is misbehaving internally. This is the control paradigm distilled to its purest form: do not trust the agent, watch its thoughts, intervene when they go wrong. Softmax explicitly rejects this approach, arguing that control mechanisms fail as agents become more capable.

The previous analysis tried to find a middle ground, arguing these classifiers "acknowledge that alignment has an internal dimension." This is a stretch. The classifiers do not care about genuine internal alignment -- they care about detecting specific activation patterns correlated with undesired behaviors. They treat model internals as evidence to be used against the model, not as a window into genuine alignment.

Softmax's approach to internal alignment is fundamentally different: they want agents that have genuinely internalized cooperative goals through multi-agent RL, such that monitoring their internals would be unnecessary. Building better surveillance tools does not advance this goal. If anything, it entrenches the assumption that agents cannot be trusted and must be policed.

The suggestion that this is a "bridge technology" is the weakest form of connection -- any safety tool can be called a "bridge technology." The question is whether this work contributes to organic alignment research, and the answer is clearly no. It contributes to making control-based alignment more effective, which is a different (and in Softmax's view, limited) goal.

## Genuine Softmax Connection (if any)
Minimal. One could argue that understanding model internals is valuable regardless of your alignment paradigm -- if you are building organically aligned agents, you might want to verify that internal representations reflect genuine cooperation rather than learned compliance. But the classifiers as designed are not tools for studying organic alignment; they are tools for catching bad behavior in control-aligned systems. Using them for organic alignment research would require substantial reframing.

## Contribution Direction
Largely unbridgeable in its current form. The underlying capability (reading model internals) could theoretically be repurposed for studying whether multi-agent RL produces genuinely cooperative internal representations. But that is a different research project from what this paper describes. As designed, this work deepens the control paradigm rather than bridging to organic alignment.

## Alignment with Alex's Background
Weak-to-moderate. The infrastructure challenge maps to Alex's eval platform skills. But this is control-paradigm tooling -- it does not engage his multi-agent RL interests, his organic alignment philosophy, or his distinctive profile. The "Buddhist contemplative observation of internal states" analogy is forced; vipassana meditation aims at liberation, not surveillance.
