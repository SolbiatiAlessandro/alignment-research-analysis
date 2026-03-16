# Language Models (Mostly) Know What They Know
**Date**: 2022
**URL**: https://www.anthropic.com/research/language-models-mostly-know-what-they-know

## Summary
This paper investigates whether large language models can accurately predict which questions they will answer correctly. Larger models are increasingly well-calibrated -- when expressing high confidence, they are more likely correct. A form of metacognition emerges with scale, though imperfect, with implications for AI safety and deployment.

## Softmax Relevance Rating: 5/10
This paper has a genuine, if indirect, connection to Softmax's interests. The emergence of metacognition with scale is relevant to Softmax's thesis about emergent properties in complex systems, and self-knowledge is a plausible precondition for the kind of agent sophistication Softmax envisions.

## Critique: Why This Has Nothing To Do With Softmax
The previous article scored this 8/10, claiming the paper "connects powerfully to Softmax's philosophical foundations." Let me push back.

First, the "self-knowledge" studied here is calibration -- whether a model's confidence scores correlate with its accuracy. This is a statistical property, not "self-awareness" or "interiority" in any philosophically loaded sense. A well-calibrated weather forecast model "knows what it knows" in this same sense. Equating calibration with the "interiority" Softmax discusses (in the context of consciousness, phenomenal experience, and the moral status of AI) is a category error.

Second, this paper's practical application is improving human oversight. If a model can flag when it is likely wrong, humans can intervene more efficiently. This is a tool for the control paradigm: better uncertainty estimates help human overseers allocate their monitoring resources. Softmax would say this is useful but philosophically irrelevant to organic alignment.

Third, this is single-model research with no multi-agent component. Softmax's research program is about multi-agent cooperation and emergent collective behavior. A single model's calibration is a property of that model in isolation, not an emergent property of multi-agent interaction.

Fourth, the paper does not study anything in Softmax's methodological repertoire: no RL, no multi-agent environments, no evolutionary dynamics, no active inference, no open-ended learning.

## Genuine Softmax Connection (if any)
Two real connections, both indirect:

1. The emergence of calibration with scale supports Softmax's broader thesis that interesting properties emerge in complex systems without being explicitly trained. This is a data point for emergence being real and important, which is central to Softmax's worldview.

2. If organic alignment requires agents to honestly represent their capabilities (to cooperate effectively with other agents), then self-calibration is a precondition. An agent that cannot assess its own competence cannot effectively specialize within a cooperative group. This is a meaningful connection to Softmax's multicellular organism metaphor, where cells must "know their role."

However, the paper does not frame its findings in these terms, and the connection requires several inferential steps.

## Contribution Direction
To bridge this with Softmax: study whether multi-agent interaction improves individual agents' self-calibration. If agents that cooperate with others develop better self-knowledge (because cooperation requires honest self-assessment), this would directly support organic alignment. This is a testable hypothesis but not one this paper addresses.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to building calibration measurement systems. The Buddhist self-knowledge connection is philosophically interesting and more apt than most spiritual analogies in this batch -- contemplative practice genuinely involves developing accurate self-assessment, which parallels calibration research at a conceptual level. But conceptual parallels are not research connections.
