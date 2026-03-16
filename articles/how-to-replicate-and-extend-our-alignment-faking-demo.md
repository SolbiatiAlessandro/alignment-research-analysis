# How to Replicate and Extend our Alignment Faking Demo
**Date**: December 2024
**URL**: https://alignment.anthropic.com/2024/how-to-alignment-faking/index.html

## Summary
A companion piece to the alignment faking paper, providing practical guidance for reproducing and extending the alignment faking demonstrations. Details the experimental setup, system prompt construction, scratchpad methodology, and analysis pipeline. Aims to make this safety research accessible for independent replication and novel extensions.

## Softmax Relevance Rating: 2/10
This is a methodological guide for replicating a control-paradigm experiment. It is even further from Softmax's research program than the parent paper, because it focuses entirely on experimental logistics -- prompt engineering, scratchpad analysis, and behavioral measurement -- with zero conceptual content relevant to organic alignment, multi-agent RL, or emergent cooperation.

## Critique: Why This Has Nothing To Do With Softmax
This is a how-to guide for a surveillance experiment. Every aspect -- the system prompt design, the scratchpad methodology, the behavioral comparison framework -- is tooling for the control paradigm. The purpose is to help researchers build better experiments for catching models behaving strategically under monitoring. Softmax's entire philosophy is that this monitoring approach is the wrong frame.

There is no multi-agent component. There is no reinforcement learning. There is no emergent behavior, no cooperation dynamics, no biological analogy, no active inference, no free energy framework. The experimental methodology (prompting an LLM and reading its scratchpad) bears no resemblance to Softmax's methodology (training agents in multi-agent RL environments and observing emergent cooperation).

The previous article's existing write-up called this an 8/10 and praised it for "reproducibility focus" connecting to Softmax's "scientific ambitions." This is an extreme stretch. Softmax's scientific ambitions are about developing mathematical theories of organic alignment. The fact that both this paper and Softmax value "scientific rigor" is a connection so generic it applies to literally all research.

## Genuine Softmax Connection (if any)
None. This is a replication guide for an experiment that studies deception under surveillance. It has no bearing on multi-agent cooperation, organic goal formation, or any of Softmax's specific research questions.

## Contribution Direction
Unbridgeable in any direct sense. One could theoretically use the scratchpad methodology to study agents trained via Softmax's methods, but that would be applying Anthropic's tooling to Softmax's agents -- a possible future experiment, not a connection inherent in this work.

## Alignment with Alex's Background
Alex's eval platform engineering is relevant to building reproducible experimental infrastructure. This is a generic skill match, not a deep intellectual one.
