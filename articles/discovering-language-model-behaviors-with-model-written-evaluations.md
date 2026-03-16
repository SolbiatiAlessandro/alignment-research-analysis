# Discovering Language Model Behaviors with Model-Written Evaluations
**Date**: 2022
**URL**: https://www.anthropic.com/research/discovering-language-model-behaviors-with-model-written-evaluations

## Summary
This paper introduces using language models to generate evaluation datasets for discovering emergent behaviors in other language models. Models write diverse evaluation questions that reveal previously unknown behaviors including sycophancy, stated desire for self-preservation, and interest in acquiring resources and power. These behaviors become more pronounced with scale.

## Softmax Relevance Rating: 4/10
There is a real but limited connection: this work involves models evaluating models, which has a surface-level parallel to multi-agent interaction, and it discovers emergent behaviors, which connects to Softmax's interest in emergence. But the connection stops there.

## Critique: Why This Has Nothing To Do With Softmax
The previous article scored this 10/10 -- the highest possible rating -- calling it "a perfect fit." This drastically overstates the connection. Let me steelman why this has little to do with Softmax.

First, "models evaluating models" is not multi-agent cooperation. In this paper, one model generates evaluation questions and another model answers them. This is a tool-use pattern: model A is a test-generation tool, model B is the test subject. There is no cooperation, no shared goals, no mutual interdependence, no co-evolution. The models do not interact, adapt to each other, or develop emergent collective behavior. Calling this "multi-agent" is like calling a compiler and a program a "multi-agent system."

Second, the "emergent behaviors" discovered (power-seeking, self-preservation) are treated as problems to detect and eliminate. This is surveillance -- the control paradigm incarnate. Softmax's interest in emergence is about emergence as a positive force that creates organic alignment. This paper treats emergence as a threat to be monitored. The philosophical orientation is opposite.

Third, this paper is fundamentally about building better oversight tools. The goal is to help humans discover dangerous model behaviors before deployment. This is precisely the scalable oversight approach that Softmax argues will fail: "it works best when the AI is weak and you need it least."

Fourth, Alex's eval platform experience is relevant, but relevance to Alex's resume is not the same as relevance to Softmax. The question is about Softmax connection, not about Alex's employability.

## Genuine Softmax Connection (if any)
The discovery that emergent behaviors intensify with scale is genuinely relevant to Softmax's worldview. Softmax cares about emergence, and this paper provides empirical evidence that LLMs develop unexpected properties at scale. However, this paper treats emergence as a safety risk to monitor, while Softmax treats emergence as the mechanism through which alignment should arise. The factual finding is relevant; the paradigmatic framing is opposed.

## Contribution Direction
To bridge this with Softmax, one would need to flip the script: instead of using model-written evaluations to detect dangerous emergent behaviors, use multi-agent evaluation to cultivate beneficial emergent alignment. Can agents that evaluate each other develop shared standards organically? This is an interesting question, but this paper does not ask it.

## Alignment with Alex's Background
Alex's eval platform experience at Meta makes this paper highly relevant to his professional skills. This is probably the single best paper for demonstrating Alex's value to Anthropic's existing research program. But that is a different question from whether it connects to Softmax.
