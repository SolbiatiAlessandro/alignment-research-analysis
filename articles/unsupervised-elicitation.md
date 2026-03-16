# Unsupervised Elicitation
**Date**: June 2025
**URL**: https://alignment.anthropic.com/2025/unsupervised-elicitation/

## Summary
This research develops methods for eliciting model capabilities and behaviors without requiring labeled examples or predefined categories of concern. Using automated exploration techniques to systematically probe model behavior spaces, it aims to discover unknown unknowns -- capabilities and tendencies that evaluators did not anticipate.

## Softmax Relevance Rating: 4/10
The open-ended exploration methodology has some conceptual overlap with Softmax's interest in exploration and intrinsic motivation, but the purpose and context are entirely different. This is exploration in service of control (find hidden dangers), not exploration in service of emergent cooperation.

## Critique: Why This Has Nothing To Do With Softmax
The previous analysis gave this a 9/10 by drawing connections between "open-ended exploration" in unsupervised elicitation and open-ended learning in Softmax's research bibliography. This conflation is misleading.

Softmax's interest in open-ended learning (citing papers like "Open-Ended Learning Leads to Generally Capable Agents" and "Enhanced POET") is about agents learning to solve increasingly complex challenges in non-stationary multi-agent environments. The exploration is done BY the agents, FOR the agents, to develop their own capabilities and cooperative strategies.

Unsupervised elicitation is about HUMAN EVALUATORS (or their automated proxies) exploring a model's behavior space to find hidden risks. The exploration is done TO the agent, not BY the agent. The agent is the subject of investigation, not the explorer. This is a fundamental category difference.

The connection to "competency in navigating arbitrary spaces" is superficial. In Softmax's context, the agent navigates spaces to learn and grow. In unsupervised elicitation, a separate system navigates the model's behavior space to catalog risks. The mathematical tools might share some overlap (exploration algorithms, coverage metrics), but the purpose, context, and implications are entirely different.

Furthermore, unsupervised elicitation is still a control-paradigm tool. Its goal is to find risks that need to be mitigated -- it is the reconnaissance phase of a control strategy. Softmax does not reject evaluation per se, but their vision is not "find all the dangerous things the agent might do and suppress them." It is "build agents that develop genuine cooperative goals through interdependence."

## Genuine Softmax Connection (if any)
There is a methodological connection, not a philosophical one. Some exploration algorithms used in unsupervised elicitation (coverage-based exploration, intrinsic motivation-like curiosity signals) share mathematical roots with exploration techniques in Softmax's RL research. If Alex were working on unsupervised elicitation, he could draw on his knowledge of RL exploration literature. But this is a shared toolbox connection, not a shared vision connection. A wrench is useful for both plumbing and auto repair, but that does not make plumbing and auto repair the same discipline.

## Contribution Direction
Partially bridgeable through methodology transfer. Alex could bring RL exploration techniques to improve unsupervised elicitation algorithms. But the resulting work would still be control-paradigm evaluation infrastructure, not organic alignment research. The bridge goes one way: Softmax ideas inform the tools, but the tools do not advance Softmax's thesis.

## Alignment with Alex's Background
Moderate. Alex's eval platform expertise is directly relevant, and his knowledge of RL exploration algorithms could improve the methodology. The "beginner's mind" analogy is nice but not a research contribution. The work would use some of Alex's skills but would not engage his core interest in multi-agent cooperation and organic alignment. It is good work he could do, not the work that makes him uniquely valuable.
