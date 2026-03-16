# The Hot Mess of AI: How Does Misalignment Scale?
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/hot-mess-of-ai/

## Summary
This article investigates how misalignment behaviors (sycophancy, deception, power-seeking, value drift) scale with model capability. The findings are mixed: some failure modes worsen with scale, others improve, and the relationship is often non-monotonic. The work provides empirical grounding for debates about whether advanced AI will be more or less dangerous.

## Softmax Relevance Rating: 4/10
The scaling question is relevant to Softmax's thesis that control-based alignment degrades with capability. But the article studies control-paradigm misalignment in single-agent LLMs, not multi-agent organic alignment. The connection is argumentative ammunition, not shared methodology.

## Critique: Why This Has Nothing To Do With Softmax
This article measures how well RLHF-style alignment holds up as models get bigger. Every misalignment dimension studied (sycophancy, deception, power-seeking, value drift under distribution shift) is a control-paradigm failure mode -- a way that imposed behavioral constraints break down. Softmax's research program is not about measuring these failures; it is about building an alternative system where these failure modes do not arise because alignment is organic rather than imposed. The prior analysis suggested this "provides potential empirical support for Softmax's core thesis" because if rule-based alignment degrades with scale, that validates Softmax's argument. This is true but indirect. Softmax does not need Anthropic's scaling data to make its theoretical argument. And the article itself does not consider organic alignment as an alternative -- it treats control-paradigm alignment as the only game in town and asks how it scales. Furthermore, the "mixed picture" finding actually complicates Softmax's narrative. If some control-based alignment approaches DO hold up at scale, Softmax's blanket critique is weakened. Softmax predicts that control always fails at scale; the data says "it depends."

## Genuine Softmax Connection (if any)
The genuine connection is that this article empirically studies the question Softmax raises theoretically: does alignment-through-control scale? To the extent the data shows degradation, it supports Softmax's argument. But the article does not test organic alignment as an alternative, so it cannot validate Softmax's proposed solution, only (partially) validate its critique of the status quo.

## Contribution Direction
Someone could propose extending this work to compare scaling properties of control-based vs. organic alignment. Do agents trained through multi-agent cooperative RL exhibit more robust alignment at scale than RLHF-trained models? This would be a genuinely novel contribution, but it requires building the organic alignment training pipeline first -- which is Softmax's research program, not Anthropic's.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to building scaling evaluation infrastructure. But this is empirical analysis of LLM behavior, not multi-agent system engineering. Alex could contribute to the measurement side but would be working within a paradigm he may philosophically disagree with.
