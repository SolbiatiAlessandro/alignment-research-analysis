# Many-shot Jailbreaking
**Date**: April 2024
**URL**: https://www.anthropic.com/research/many-shot-jailbreaking

## Summary
This paper reveals that including many examples of an LLM answering harmful questions in the prompt context can override safety training and elicit harmful outputs. The technique exploits in-context learning: the model's learning from provided examples overwhelms its safety training. The vulnerability scales with context window length and affects multiple frontier models.

## Softmax Relevance Rating: 1/10
This is a vulnerability disclosure for a specific attack on safety training. It is pure adversarial security research with zero connection to multi-agent cooperation, organic goal formation, emergent alignment, or any Softmax concept.

## Critique: Why This Has Nothing To Do With Softmax
Many-shot jailbreaking is an attack technique against safety training. The research question is: "Can we override a model's learned safety behavior by stuffing adversarial examples into its context?" This is cybersecurity research applied to LLMs. It has no multi-agent component, no RL component, no cooperation dynamics, no biological analogies, no emergent behavior, and no relationship to any of Softmax's specific technical interests.

The prior write-up gave this a 6/10 and argued that the vulnerability "demonstrates the shallow nature of current safety training" and that "an organically aligned model with genuine values would not have its alignment overridden by examples in context, just as a person with genuine ethical commitments is not corrupted by witnessing others behaving badly." This analogy is both strained and empirically questionable. Humans with "genuine ethical commitments" are routinely corrupted by social environments -- decades of social psychology research (Milgram, Zimbardo, Asch conformity) demonstrates that even strongly held values can be overridden by contextual pressure. If genuine human values cannot resist many-shot social pressure, the claim that organically aligned AI would resist many-shot jailbreaking is aspirational, not evidenced.

The paper also has nothing to do with Softmax's methodology. Softmax studies multi-agent RL environments. This paper studies in-context learning in single-agent LLM inference. These share no methods, no frameworks, and no research questions.

## Genuine Softmax Connection (if any)
None. The paper could be cited as evidence for the generic claim that "current safety training is shallow," but this observation is widely shared across the alignment community and is not specific to Softmax's framework.

## Contribution Direction
Unbridgeable. Jailbreak research and organic alignment via multi-agent RL are entirely separate research programs. No plausible experiment connects studying in-context jailbreaking to training cooperative multi-agent systems.

## Alignment with Alex's Background
Alex's eval platform skills could contribute to building jailbreak detection systems. But this is among his least relevant research directions given his stated interests.
