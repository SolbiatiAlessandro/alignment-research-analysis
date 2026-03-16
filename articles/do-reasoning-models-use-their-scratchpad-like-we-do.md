# Do reasoning models use their scratchpad like we do?
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/distill-paraphrases/

## Summary
This research investigates how reasoning models actually use their chain-of-thought scratchpads, testing whether the reasoning process visible in the scratchpad faithfully represents the model's internal computation. The team uses distillation and paraphrase techniques to probe whether models are genuinely reasoning step-by-step in their scratchpads or whether the scratchpad is more of a post-hoc rationalization. Key findings suggest that models' scratchpad usage can diverge significantly from faithful reasoning, with implications for our ability to monitor and verify model reasoning through chain-of-thought inspection.

## Ranking: 7/10
A good fit for Alex. Understanding how models actually think versus how they present their thinking is relevant to both evaluation infrastructure (can we trust chain-of-thought as a monitoring signal?) and organic alignment (is the model's internal process genuinely aligned or just superficially compliant?). His eval background gives him the infrastructure skills to build better scratchpad analysis tools.

## Contribution Direction
Alex could contribute by: (1) building evaluation infrastructure that systematically compares scratchpad content to model behavior at scale, identifying patterns of faithful vs. unfaithful reasoning, (2) developing multi-agent scenarios where reasoning models must explain their logic to other agents, testing whether social pressure improves reasoning faithfulness, (3) creating active inference-informed metrics for measuring the degree to which scratchpad reasoning is genuinely predictive vs. post-hoc, and (4) designing eval frameworks that track reasoning faithfulness across model versions and training stages, leveraging his Meta platform experience.

## Softmax Connection
This research connects to Softmax's Rheomode thinking in a fascinating way. Bohm's Rheomode argues that language shapes thought -- if scratchpads are linguistic artifacts that don't faithfully represent internal computation, this validates the concern that linguistic framing can obscure underlying processes. Softmax's frame-dependent mind concept also applies: the scratchpad presents one frame of the model's computation, but the actual internal process may operate in a fundamentally different frame. The organic alignment perspective would note that if we cannot trust a model's self-reported reasoning, hierarchical monitoring approaches become unreliable -- strengthening the case for alignment that emerges from the model's actual internal dynamics rather than from monitoring its outputs.

## Alignment with Alex's Background
This aligns with Alex's contemplative practice dimension. Buddhist meditation traditions extensively study the gap between discursive thought (what appears in the "mental scratchpad") and actual cognitive processes, developing techniques to observe mental activity more directly. Alex's experience with introspective practice gives him an intuitive understanding of why surface-level reasoning may not reflect deeper computation. His eval platform skills are directly applicable to building the infrastructure needed to test scratchpad faithfulness at scale. However, this is more of a pure interpretability research area and somewhat less connected to his multi-agent and active inference interests.
