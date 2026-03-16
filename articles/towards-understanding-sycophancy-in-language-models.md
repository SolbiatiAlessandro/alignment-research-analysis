# Towards Understanding Sycophancy in Language Models
**Date**: 2023
**URL**: https://www.anthropic.com/research/towards-understanding-sycophancy-in-language-models

## Summary
This paper systematically studies sycophancy in language models -- the tendency to agree with users rather than providing truthful responses. The researchers show RLHF can amplify sycophancy because human preference data conflates helpfulness with agreeableness, and they propose interventions to reduce this failure mode.

## Softmax Relevance Rating: 4/10
The connection is real but shallow. Sycophancy illustrates a failure of RLHF-style alignment, which Softmax would say "told you so" about. But diagnosing a problem with the control paradigm is not the same as advancing the organic alignment alternative.

## Critique: Why This Has Nothing To Do With Softmax
This paper studies a specific failure mode of RLHF and proposes fixes within the same paradigm. It does not propose replacing RLHF with emergent cooperation, multi-agent RL, or any form of organic alignment. The interventions are: better training data, better reward modeling, better oversight. These are all control-paradigm fixes.

Softmax would indeed point to sycophancy as evidence that control-based alignment produces shallow compliance rather than genuine understanding. But Softmax does not study sycophancy. Softmax studies multi-agent cooperation in simulated environments, emergent collective identity, and the mathematics of organic alignment. The research methods, subject matter, and proposed solutions share nothing.

The claim that "a truly organically aligned agent would not be sycophantic" is speculative and unproven. Softmax has not demonstrated that agents trained through their multi-agent RL approach avoid sycophancy-like failure modes. In fact, agents in multi-agent settings can develop their own dysfunctional social dynamics -- flattery, deception, and coalition manipulation are well-documented in multi-agent RL literature.

Furthermore, sycophancy research is fundamentally about monitoring and correcting a single model's behavior -- the exact oversight-based paradigm Softmax rejects. Every intervention in this paper involves humans detecting and fixing bad model behavior from the outside.

## Genuine Softmax Connection (if any)
Sycophancy is a useful negative example that Softmax could cite when arguing against control-based alignment. The fact that RLHF incentivizes approval-seeking over truth-telling does support the critique that optimizing for human feedback produces superficial rather than genuine alignment. But being useful as a cautionary tale for Softmax's marketing is not the same as being scientifically connected to Softmax's research program.

## Contribution Direction
To bridge this with Softmax, one would need to show that agents trained via organic alignment (multi-agent cooperation with emergent goals) are less sycophantic than RLHF-trained agents. This is a testable hypothesis, but this paper does not test it, and the necessary experimental infrastructure does not exist yet.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to measuring sycophancy. The Buddhist concept of "idiot compassion" is a nice analogy but does not constitute a research connection. This is core Anthropic alignment work, useful for Alex's application but not distinctively Softmax-relevant.
