# Question Decomposition Improves the Faithfulness of Model-Generated Reasoning
**Date**: 2023
**URL**: https://www.anthropic.com/research/question-decomposition-improves-the-faithfulness-of-model-generated-reasoning

## Summary
This paper demonstrates that decomposing complex questions into smaller sub-questions improves the faithfulness of model-generated reasoning. When models answer sub-questions independently before composing a final answer, the reasoning chain more accurately reflects the computations driving conclusions, reducing unfaithful shortcuts.

## Softmax Relevance Rating: 2/10
A narrow prompting technique for improving single-model reasoning faithfulness. The connection to Softmax's multi-agent organic alignment program is nearly nonexistent.

## Critique: Why This Has Nothing To Do With Softmax
This paper describes a prompting strategy -- breaking questions into sub-questions -- that makes single-model reasoning more faithful. It is an engineering technique within the oversight paradigm: the goal is to make model reasoning more transparent so humans can monitor it more effectively.

The previous article scored this 8/10 by drawing an analogy to Softmax's interest in "how complex systems emerge from simpler components" and comparing sub-questions to cells specializing in an organism. This analogy is misleading. Question decomposition is a top-down technique imposed by the prompt designer. It is not emergence. The sub-questions do not self-organize, compete, cooperate, or evolve. A human (or another model) decides how to decompose the question, and the model obediently answers each sub-question. This is the opposite of the bottom-up, self-organizing processes that Softmax studies.

Softmax's inspiration list includes work on emergent tool use, multi-agent cooperation, open-ended learning, and intrinsic motivation. Question decomposition is a fixed prompting strategy with no learning, no agents, no interaction, and no emergence. The methodological distance is vast.

The comparison to vipassana (analytical meditation where practitioners examine experience component by component) is creative but scientifically vacuous. Vipassana involves a conscious agent examining its own experience. Question decomposition involves an LLM answering sub-questions sequentially. These share the word "decomposition" and nothing more.

## Genuine Softmax Connection (if any)
None. This is a prompting technique for improving transparency in single-model reasoning. It has no connection to multi-agent RL, emergent cooperation, organic alignment, or any of Softmax's research areas.

## Contribution Direction
Unbridgeable in any direct sense. To connect this to Softmax, one would need to study whether multi-agent reasoning (where different agents handle different sub-questions) produces more faithful composite reasoning than single-model decomposition. This is a different research question that this paper does not address.

## Alignment with Alex's Background
Alex's eval platform experience could help build question decomposition infrastructure, but this is a narrow prompting technique, not an alignment research direction that connects to his broader interests.
