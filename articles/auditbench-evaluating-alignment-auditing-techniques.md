# AuditBench: Evaluating Alignment Auditing Techniques
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/auditbench/

## Summary
AuditBench introduces a standardized benchmark for evaluating how well different auditing techniques can detect alignment failures, hidden behaviors, and safety issues in AI models. The benchmark provides a suite of model organisms with known planted flaws -- backdoors, deceptive behaviors, subtle misalignments -- and measures how effectively various auditing methods (interpretability tools, behavioral testing, red-teaming) can discover them. This enables systematic comparison and improvement of alignment auditing approaches.

## Ranking: 9/10
This is one of the best fits for Alex. AuditBench is essentially an evaluation platform for alignment techniques -- a meta-eval system. Alex's entire career at Meta has been building evaluation infrastructure, and this project translates that expertise directly into alignment science. The benchmark design, metric development, and platform engineering aspects are squarely in his wheelhouse.

## Contribution Direction
Alex could contribute by: (1) designing the benchmark infrastructure itself -- the platform that runs auditing techniques against model organisms and produces comparable metrics, drawing directly on his Meta eval platform engineering, (2) developing the evaluation methodology -- what metrics best capture auditing quality, how to handle partial detections, how to weight different failure modes, (3) scaling the benchmark to cover new model organisms and auditing techniques as they emerge, and (4) building automated CI/CD-style pipelines where new alignment techniques are automatically benchmarked against the suite.

## Softmax Connection
AuditBench is framework-agnostic in a way that could serve both control-based and organic alignment paradigms. From Softmax's perspective, auditing is a necessary tool regardless of alignment philosophy -- even organically aligned systems need ways to verify that alignment is genuine and robust. The benchmark could be extended to evaluate whether organic alignment properties (emergent cooperation, intrinsic motivation for group flourishing) are present and stable, not just whether safety rules are followed. This represents a potential synthesis: using rigorous evaluation (Alex's strength) to measure organic alignment properties (Softmax's interest).

## Alignment with Alex's Background
Exceptionally well aligned. This is the most direct translation of Alex's Meta eval platform work into alignment science. Building benchmarks, designing evaluation metrics, creating infrastructure for systematic comparison -- this is exactly what he does. His interest in making research impactful is served by the fact that a good benchmark shapes an entire research field. The project also connects to his co-games autoresearch work, which involves evaluating agent behaviors in structured scenarios.
