# Petri 2.0: New Scenarios, New Model Comparisons
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/petri-v2/

## Summary
Petri 2.0 is an updated version of Anthropic's Petri framework for creating and studying model organisms of misalignment -- AI systems with deliberately planted flaws that serve as controlled test subjects for alignment research. This update introduces new misalignment scenarios (more sophisticated deception, subtle value drift, context-dependent misbehavior), enables comparisons across different base models, and provides improved tooling for researchers to create custom model organisms. The framework serves as a testbed for developing and validating alignment techniques.

## Ranking: 9/10
Excellent fit for Alex. Petri is essentially an evaluation platform for alignment research -- a system for creating controlled test subjects and measuring how well alignment techniques work against them. This maps almost perfectly to Alex's eval platform work at Meta. The framework engineering, scenario design, and systematic comparison methodology are all directly in his wheelhouse. The multi-model comparison aspect adds a dimension that leverages his experience working across different AI systems.

## Contribution Direction
Alex could contribute by: (1) engineering the Petri platform itself -- building the infrastructure for creating, managing, and evaluating model organisms at scale, directly translating his Meta eval platform expertise, (2) designing new misalignment scenarios that test for organic alignment failure modes (not just rule violations but breakdowns in cooperation, empathy, or shared goals), drawing on Softmax's framework, (3) building the comparison infrastructure that enables systematic cross-model evaluation, (4) developing automated scenario generation using agent orchestration -- AI agents that design novel misalignment scenarios, and (5) creating evaluation metrics that go beyond binary pass/fail to capture alignment quality on a spectrum.

## Softmax Connection
Petri could be a bridge between Softmax's organic alignment vision and Anthropic's empirical safety research. Currently, model organisms likely focus on control-paradigm failures (rule violations, deception, sabotage). Alex could extend Petri to include organic alignment scenarios: model organisms that fail to develop cooperation, that lose intrinsic motivation for helpfulness, or that break down under multi-agent pressure. This would allow Softmax's theoretical claims to be empirically tested within Anthropic's research infrastructure. The platform-agnostic nature of Petri means it could serve both paradigms without ideological commitment.

## Alignment with Alex's Background
Exceptionally well aligned. Petri is an eval platform for alignment, and Alex builds eval platforms. The scenario design work connects to his co-games autoresearch. The multi-model comparison connects to his experience evaluating different AI systems at Meta. The potential to extend Petri toward organic alignment scenarios connects to his Softmax work. This project offers perhaps the clearest path for Alex to contribute his existing skills while also advancing the organic alignment research agenda he cares about.
