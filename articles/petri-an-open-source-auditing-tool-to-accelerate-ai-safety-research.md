# Petri: An Open-Source Auditing Tool to Accelerate AI Safety Research
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/petri/

## Summary
Anthropic released Petri, an open-source tool for auditing model behavior, providing standardized frameworks for safety-relevant scenario testing, tracking behavioral changes across model versions, and sharing reproducible evaluation results. It includes modular evaluation suites, visualization, and ML workflow integration.

## Softmax Relevance Rating: 2/10
Petri is evaluation infrastructure tooling. It is paradigm-neutral -- it could theoretically be used to measure organic alignment properties, but it was built for and is designed around control-paradigm safety testing. Rating it highly conflates "useful for Alex's career" with "connected to Softmax's ideas."

## Critique: Why This Has Nothing To Do With Softmax
Petri is a tool, not a research finding. It has no thesis about alignment, no connection to multi-agent RL, no framework for emergent cooperation, and no position on organic versus control-based alignment. Its evaluation suites are designed to test safety properties (harmlessness, refusal behavior, jailbreak resistance) -- all control-paradigm concerns.

The previous version rated this 9/10 and described it as a bridge between Softmax's ideas and empirical testing. This is backwards. Petri was built to serve Anthropic's existing alignment paradigm. Extending it to test organic alignment properties would require Alex to design entirely new evaluation modules that Petri does not currently include. The tool's existence does not validate organic alignment; it provides infrastructure that could hypothetically be repurposed.

Any evaluation tool could theoretically be repurposed to test organic alignment properties. That is not a meaningful connection. By this logic, every evaluation framework, benchmark, and testing tool in ML would score highly for Softmax relevance, which would make the rating meaningless.

## Genuine Softmax Connection (if any)
None inherent. Petri is paradigm-agnostic infrastructure. The hypothetical connection -- "someone could build organic alignment evaluation modules on Petri" -- is about what Alex could do with the tool, not about what the tool is or what it was designed for.

## Contribution Direction
Alex could build organic alignment evaluation modules for Petri, but this is entirely his own contribution, not something this paper enables or invites. The bridge would be built from scratch by Alex, using Petri as generic infrastructure.

## Alignment with Alex's Background
Very high career relevance. Petri is an open-source AI eval platform; Alex builds AI eval platforms at Meta. Contributing to Petri is an obvious way to demonstrate his skills to Anthropic. But career relevance is not Softmax relevance.
