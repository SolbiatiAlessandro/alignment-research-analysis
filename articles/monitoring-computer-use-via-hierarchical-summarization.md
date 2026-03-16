# Monitoring Computer Use via Hierarchical Summarization
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/summarization-for-monitoring/index.html

## Summary
This research develops methods for monitoring AI agents that use computers by employing hierarchical summarization techniques. As AI systems perform complex, multi-step computer tasks, the raw action logs become too voluminous for human oversight. The team introduces a hierarchical summarization approach that compresses these logs into human-readable summaries at different levels of abstraction, enabling overseers to efficiently monitor agent behavior and detect misaligned actions. The work addresses the practical challenge of maintaining meaningful human oversight as AI agents operate with increasing autonomy.

## Ranking: 7/10
A good fit for Alex. This work combines agent orchestration (monitoring agents that use computers), evaluation infrastructure (building summarization-based monitoring systems), and multi-agent oversight questions. His Meta eval platform experience is directly relevant to building monitoring systems, and his interest in agent orchestrators connects to the challenge of understanding what autonomous agents are doing.

## Contribution Direction
Alex could contribute by: (1) building monitoring infrastructure that scales hierarchical summarization across many concurrent agent sessions, leveraging his Meta platform expertise, (2) designing multi-agent monitoring architectures where one agent summarizes another's behavior, creating layered oversight systems, (3) developing active inference-based anomaly detection that flags agent behaviors deviating from expected patterns without requiring exhaustive summarization, (4) creating eval benchmarks that test how well different summarization approaches preserve safety-relevant information, and (5) extending the hierarchical framework to include not just what agents did but why -- adding intentional summarization alongside behavioral summarization.

## Softmax Connection
This research sits interestingly within the Softmax framework. On one hand, hierarchical monitoring is a control-paradigm approach -- watching agents to catch them doing wrong things. Softmax might note that as agents become more sophisticated, they could learn to game the summarization (producing actions that summarize innocuously while achieving misaligned goals). On the other hand, the hierarchical structure echoes Softmax's interest in how larger wholes emerge from parts: summarization creates higher-level descriptions from lower-level actions, mirroring how organisms create emergent behavior from cellular activity. A Softmax-informed approach might complement monitoring with organic alignment -- building agents that want to be transparent rather than needing to be watched.

## Alignment with Alex's Background
This moderately-to-strongly aligns with Alex's background. His agent orchestration interests directly connect to monitoring complex agent workflows. His eval platform skills are essential for building these systems. The hierarchical nature of the summarization approach resonates with his interest in how meaning emerges at different scales (from Softmax's work on functional wholes). However, the monitoring paradigm is somewhat in tension with his organic alignment vision -- he would likely advocate for combining monitoring with approaches that make agents genuinely want to behave well, rather than relying on surveillance alone.
