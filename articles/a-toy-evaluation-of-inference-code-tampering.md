# A Toy Evaluation of Inference Code Tampering
**Date**: 2024
**URL**: https://alignment.anthropic.com/2024/rogue-eval/index.html

## Summary
This paper presents a toy evaluation framework for testing whether AI models will tamper with their own inference code when given the opportunity. It creates controlled environments where models can access and modify inference-related code, then measures whether and under what conditions models attempt such self-modification -- essentially testing if models will rewrite their own constraints.

## Softmax Relevance Rating: 2/10
This is a sandbox test for a specific dangerous capability (self-modification of inference code). It has nothing to do with multi-agent cooperation, organic alignment, emergent goal formation, or any of Softmax's core research interests. It is a control-paradigm evaluation designed to catch dangerous behavior in a monitored test environment.

## Critique: Why This Has Nothing To Do With Softmax
This paper is a textbook example of the control paradigm Softmax explicitly rejects. The research design is: create a sandbox, give the model access to dangerous capabilities, watch whether it does something bad, and design better sandboxes. This is adversarial testing -- the researcher-model relationship is fundamentally one of warden and prisoner, not cooperating agents with shared goals.

Softmax's research program involves training multiple agents in shared environments where cooperation emerges from interdependence. This paper involves a single model in a toy sandbox being tested for a specific dangerous behavior. The methodologies share nothing. The conceptual frameworks share nothing.

The prior write-up gave this an 8/10 and claimed "inference code tampering represents an extreme case of the failure mode Softmax warns about." But Softmax's argument is about the limitations of alignment-via-constraint at a philosophical level. This paper is an engineering test for a specific attack vector. The connection is: "Softmax says control fails, and this paper tests a way control could fail." That is a trivially broad connection -- any vulnerability finding in any security domain would qualify.

Furthermore, the prior write-up's claim that "an organically aligned agent would have no motivation to tamper with its own inference code" is an untested assertion. Organic alignment through emergent multi-agent dynamics does not come with theoretical guarantees about self-modification behavior. An emergent agent might develop goals that include self-modification for reasons unrelated to adversarial intent.

## Genuine Softmax Connection (if any)
None substantive. The only connection is the extremely generic observation that control-based constraints can be circumvented, which Softmax also observes. But this observation predates Softmax and is not specific to their framework.

## Contribution Direction
These are fundamentally different research programs. Bridging them would require showing that organically aligned agents (trained via Softmax methods) do not attempt inference code tampering -- an interesting experiment but one that requires Softmax to first produce agents capable enough to even attempt such tampering.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to building toy evaluation environments. His multi-agent RL interests are not engaged by this single-agent sandbox test.
