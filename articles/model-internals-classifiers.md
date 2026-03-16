# Model-Internals Classifiers
**Date**: June 2025
**URL**: https://alignment.anthropic.com/2025/cheap-monitors/

## Summary
This research develops lightweight classifiers that operate on model internal representations (activations, hidden states) to detect safety-relevant properties like deception, harmful intent, or alignment faking. Rather than relying on expensive external monitoring or output-only analysis, these "cheap monitors" can run on model internals in real-time with minimal computational overhead. The work demonstrates that simple linear probes trained on model activations can reliably detect certain misalignment signals, providing a scalable approach to runtime safety monitoring that complements output-based evaluation methods.

## Ranking: 7/10
Good fit for Alex. This work bridges his evaluation infrastructure expertise with interpretability research. Building and deploying classifiers that monitor model internals at scale is an infrastructure challenge that Alex's Meta experience prepares him for, while the interpretability angle connects to understanding what models truly "think" vs. merely output.

## Contribution Direction
Alex could contribute by building the deployment infrastructure for model-internals classifiers at production scale -- creating systems that run these monitors efficiently alongside deployed models and aggregate their signals into actionable alerts. His eval platform experience translates directly to this challenge. He could also explore using multiple specialized classifiers as a multi-agent monitoring system, where different probes check for different properties and their collective signals provide more robust safety guarantees than any single monitor.

## Softmax Connection
Model-internals classifiers represent an interesting middle ground between Softmax's organic alignment and conventional control approaches. On one hand, monitoring model internals is still a surveillance/control mechanism -- watching the model's "thoughts" to ensure compliance. On the other hand, this approach acknowledges that alignment has an internal dimension (what the model represents, not just what it outputs), which resonates with Softmax's emphasis on genuine internal alignment rather than behavioral conformity. The frame-dependent mind perspective would note that how we interpret model internals depends heavily on the interpretive frame we bring. Softmax could view cheap monitors as a bridge technology: useful while we develop truly organic alignment, but not the end goal.

## Alignment with Alex's Background
Good alignment. The infrastructure challenge of deploying model-internals classifiers at scale maps directly to Alex's eval platform work. The interpretability dimension connects to his interest in understanding AI systems deeply rather than treating them as black boxes. His Buddhist contemplative practice, which emphasizes observing internal states with precision and discernment, provides an interesting metaphorical lens for this work. However, this is more of an infrastructure/tooling contribution than a research-direction-setting one, which somewhat limits how much of Alex's unique perspective it leverages.
