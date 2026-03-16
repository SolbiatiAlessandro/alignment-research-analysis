# A3: An Automated Alignment Agent for Safety Finetuning
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/automated-alignment-agent/

## Summary
A3 presents an automated alignment agent that uses AI systems to perform safety finetuning, reducing the need for extensive human annotation. The system employs an AI agent to identify safety-relevant training scenarios, generate training data, and iteratively refine a model's alignment properties through automated red-teaming and correction loops. This is automation of the safety-tuning pipeline -- using one model to impose behavioral constraints on another.

## Softmax Relevance Rating: 2/10
This is the control paradigm made more efficient. Softmax explicitly rejects the premise that alignment comes from fine-tuning models to follow safety rules.

## Critique: Why This Has Nothing To Do With Softmax
A3 is the quintessential example of what Softmax argues against. The entire architecture assumes alignment means "making a model follow safety constraints" and the innovation is automating that constraint-imposition process. Softmax's core critique is that rule-based alignment "works best when the AI is weak and you need it least, and worse and worse when it's strong and you need it most." A3 does not challenge this -- it merely makes the weak-AI-control approach cheaper and faster. The multi-agent aspect (one agent training another) is not the kind of multi-agent cooperation Softmax describes. There are no shared goals, no mutual interdependence, no emergent cooperation. One agent is a tool imposing constraints on another. This is hierarchical control with extra steps, not organic alignment. The "agents must develop functional cooperation" framing from the prior analysis is misleading -- the red-teaming agent and training agent are orchestrated tools, not agents developing mutual care through interaction.

## Genuine Softmax Connection (if any)
Minimal. The only thread is that A3 demonstrates the escalating cost and complexity of control-based alignment -- which indirectly supports Softmax's argument that this approach does not scale. If A3 fails to produce robustly aligned models (as Softmax would predict), that failure is evidence for the organic alignment thesis. But this is a connection by negation, not by shared vision.

## Contribution Direction
Largely unbridgeable. A3 and Softmax are solving different problems with opposing philosophies. One could theoretically redesign A3 to foster organic alignment properties (e.g., training agents that develop intrinsic motivation through multi-agent interaction rather than through constraint-imposition), but that would be a completely different project, not a contribution to A3 as it exists.

## Alignment with Alex's Background
Alex's eval platform and agent orchestration experience could contribute to A3's engineering. But contributing to A3 means contributing to the control paradigm that Softmax rejects. Alex would need to decide whether he is comfortable building better guardrails while believing guardrails are the wrong approach.
