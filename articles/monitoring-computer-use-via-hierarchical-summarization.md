# Monitoring Computer Use via Hierarchical Summarization
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/summarization-for-monitoring/index.html

## Summary
This research develops methods for monitoring AI agents performing computer tasks by using hierarchical summarization to compress verbose action logs into human-readable summaries at multiple levels of abstraction. The goal is to maintain meaningful human oversight as AI agents gain increasing autonomy.

## Softmax Relevance Rating: 2/10
This is a monitoring and surveillance system for autonomous AI agents. It is the control paradigm applied to agentic AI. There is essentially no connection to Softmax's organic alignment thesis.

## Critique: Why This Has Nothing To Do With Softmax
This paper is about building a monitoring system -- watching what an AI agent does on a computer and summarizing it for a human overseer. This is hierarchical control in its most literal form: a human supervisor at the top, an AI agent at the bottom, and a summarization layer in between to enable oversight.

Softmax explicitly critiques this approach. Their thesis is that monitoring-based alignment scales inversely with capability: as agents get smarter, they get better at performing actions that summarize innocuously while achieving misaligned goals. Building better summarization does not solve this fundamental problem; it just raises the sophistication threshold.

There is no multi-agent RL here. There is no emergent cooperation. The relationship between the monitored agent and the human overseer is adversarial by assumption -- the system exists because we do not trust the agent. Softmax envisions agents that are teammates, not employees under surveillance.

The prior version tried to connect hierarchical summarization to Softmax's interest in "how larger wholes emerge from parts." This is a category error. Hierarchical summarization is about information compression for human consumption, not about emergent properties of complex systems. A summary is a lossy compression of an action log, not an emergent phenomenon transcending its parts.

## Genuine Softmax Connection (if any)
None. This is pure control infrastructure. The prior version's suggestion that Softmax might "complement monitoring with organic alignment" is a generic claim applicable to any control-paradigm paper and does not constitute a specific connection.

## Contribution Direction
Effectively unbridgeable. One could imagine an alternative research direction: instead of monitoring agents from outside, design agents that are intrinsically motivated to provide transparent accounts of their actions. But that alternative is a different paper entirely and requires Softmax's multi-agent cooperative training paradigm, which is nowhere in this work.

## Alignment with Alex's Background
Alex's experience with agent orchestration and eval platforms is technically relevant to building monitoring systems. But this is standard software engineering for AI oversight, not alignment science. It does not engage his interests in organic alignment, active inference, or multi-agent cooperation in any meaningful way.
