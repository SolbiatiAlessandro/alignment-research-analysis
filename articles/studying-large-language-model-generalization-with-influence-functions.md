# Studying Large Language Model Generalization with Influence Functions
**Date**: 2023
**URL**: https://www.anthropic.com/research/studying-large-language-model-generalization-with-influence-functions

## Summary
This paper scales influence functions to large language models to understand how individual training examples affect model predictions. The researchers develop efficient approximations to compute influence scores at scale, finding that influential examples share semantic or structural patterns with test queries rather than surface-level similarity, revealing generalization mechanisms in LLMs.

## Softmax Relevance Rating: 1/10
This has essentially nothing to do with Softmax. It is pure ML methodology research about training data attribution for single models.

## Critique: Why This Has Nothing To Do With Softmax
This paper is about computing Hessian-vector products to trace how individual training examples affect a single model's predictions. It has no multi-agent component, no emergent cooperation, no biological inspiration, no critique of control-based alignment, no organic alignment mechanism, and no connection to any of the research areas Softmax cites as inspirational (active inference, free energy principle, neural cellular automata, multi-agent RL, open-ended learning).

Softmax's research inspiration list includes work on emergent cooperation, causal emergence, intrinsic motivation, and hierarchical RL. Influence functions appear nowhere in their intellectual lineage. The methodological gap is total: influence functions are a tool for understanding single-model training dynamics through second-order optimization theory. Softmax studies how multiple agents co-evolve alignment through interaction.

The previous version of this article claimed a connection via "how experience shapes an agent's values" -- drawing an analogy between training data influence and biological development. This is a stretch so extreme it collapses under its own weight. Training data attribution via influence functions is a mechanical, linear approximation of gradient interactions. Biological development involves non-stationary, open-ended, multi-scale processes. These share the word "influence" and nothing else.

## Genuine Softmax Connection (if any)
None. This is pure ML interpretability tooling with no philosophical or methodological overlap with organic alignment research.

## Contribution Direction
Unbridgeable. To connect this to Softmax, you would need to use influence functions to study how individual agents' training data affects emergent multi-agent cooperation patterns. This is theoretically conceivable but so far removed from this paper's actual contribution that it constitutes a new research program, not a bridge.

## Alignment with Alex's Background
Alex's platform engineering skills could help build influence function infrastructure, but this is specialized ML optimization research that sits outside his core interests in organic alignment, multi-agent systems, and active inference.
