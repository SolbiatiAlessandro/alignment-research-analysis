# AuditBench: Evaluating Alignment Auditing Techniques
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/auditbench/

## Summary
AuditBench introduces a standardized benchmark for evaluating how well different auditing techniques can detect alignment failures, hidden behaviors, and safety issues in AI models. It provides model organisms with known planted flaws (backdoors, deceptive behaviors, subtle misalignments) and measures how effectively various auditing methods (interpretability tools, behavioral testing, red-teaming) can discover them.

## Softmax Relevance Rating: 2/10
This is a benchmark for catching bad behavior -- the definition of control-paradigm infrastructure. Softmax's thesis is that alignment should make such catching unnecessary.

## Critique: Why This Has Nothing To Do With Softmax
AuditBench is built on premises Softmax rejects: (1) that AI systems are adversaries whose hidden flaws must be detected, (2) that alignment is verified by testing for rule violations, and (3) that the right approach is better surveillance. Every model organism in AuditBench has "planted flaws" -- backdoors, deception, misalignment -- and the goal is to catch them. This is policing, not alignment. Softmax explicitly frames the control approach as an arms race that organic alignment avoids entirely. AuditBench is tooling for one side of that arms race. The prior analysis claimed AuditBench is "framework-agnostic" and could measure organic alignment properties. This is a stretch. Measuring "emergent cooperation" or "intrinsic motivation for group flourishing" would require entirely different evaluation paradigms -- not detecting planted flaws, but assessing the quality of genuine relational dynamics. AuditBench's architecture (known flaws, detection metrics) is structurally incompatible with this.

## Genuine Softmax Connection (if any)
There is a weak pragmatic connection: even Softmax would acknowledge that during a transition period, you need ways to verify that claimed organic alignment is genuine and not faked. But AuditBench is not designed for this -- it tests for planted control-paradigm failures, not for the presence or absence of organic alignment properties.

## Contribution Direction
To bridge these, you would need to design an entirely different kind of benchmark -- one that evaluates whether agents have developed genuine care, stable cooperation, and intrinsic motivation. That is a valid research direction, but it is not AuditBench. It would be a new project inspired by Softmax, not a contribution to this one.

## Alignment with Alex's Background
Alex's eval platform experience is directly applicable to benchmark engineering. But the intellectual substance of AuditBench -- what it measures and why -- is orthogonal to Softmax's concerns. Alex could build it well, but building it does not advance organic alignment.
