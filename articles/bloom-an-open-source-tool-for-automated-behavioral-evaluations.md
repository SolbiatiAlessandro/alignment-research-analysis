# Bloom: an open source tool for automated behavioral evaluations
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/bloom-auto-evals/

## Summary
Bloom is an open-source tool for automating behavioral evaluations of language models. It enables researchers to systematically test model behavior across safety-relevant scenarios using automated pipelines that generate test cases, run evaluations, and aggregate results. It aims to democratize alignment evaluation through open-source tooling and standardized protocols.

## Softmax Relevance Rating: 2/10
Bloom is a behavioral testing tool for LLMs. It automates the process of checking whether models follow safety rules. This is the evaluation arm of the control paradigm.

## Critique: Why This Has Nothing To Do With Softmax
The prior analysis rated Bloom 10/10 -- "the single best fit for Alex in this batch." This conflated two things: fit for Alex's skills and relevance to Softmax. Bloom is an excellent match for Alex's eval platform engineering experience, but that has nothing to do with Softmax's organic alignment thesis. Bloom automates behavioral evaluations -- checking whether models produce harmful outputs, follow instructions properly, refuse dangerous requests. Every evaluation it runs is asking: "Did the model comply with safety constraints?" This is the control paradigm's measurement infrastructure. Softmax's organic alignment is not measurable through behavioral compliance testing. You cannot determine whether an agent has developed genuine care, shared goals, or mutual interdependence by running a suite of prompt-response tests. Organic alignment would require evaluating relational dynamics, cooperation patterns, goal alignment in multi-agent settings -- none of which Bloom is designed for. The prior analysis suggested Bloom could be extended to measure organic alignment properties. But Bloom's architecture (prompt -> response -> score) is structurally designed for single-agent behavioral testing. Multi-agent cooperation evaluation requires fundamentally different infrastructure: environments, interaction protocols, emergent behavior metrics. That is not Bloom with extensions; that is a different tool.

## Genuine Softmax Connection (if any)
The open-source philosophy aligns with Softmax's emphasis on collective flourishing. But "both believe in open source" is not a substantive research connection. The tooling infrastructure lessons are transferable as generic software engineering knowledge.

## Contribution Direction
Building an open-source tool for evaluating multi-agent cooperation and organic alignment properties would be genuinely valuable Softmax-aligned work. But that tool would share almost no architecture with Bloom beyond basic software engineering patterns. The evaluation paradigm (behavioral compliance vs. emergent relational properties) is fundamentally different.

## Alignment with Alex's Background
Bloom is a near-perfect match for Alex's eval platform skills. He could contribute immediately and effectively. But this is a skills match, not a mission match. Contributing to Bloom advances control-paradigm alignment evaluation, not organic alignment research.
