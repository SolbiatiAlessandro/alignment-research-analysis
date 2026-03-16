# Three Sketches of ASL-4 Safety Case Components
**Date**: 2024
**URL**: https://alignment.anthropic.com/2024/safety-cases/index.html

## Summary
This paper outlines three preliminary safety case components for Anthropic's ASL-4 (AI Safety Level 4): (1) mechanistic interpretability-based assurance against deceptive alignment, (2) extensive evaluations demonstrating absence of dangerous capabilities or presence of sufficient mitigations, and (3) hardened security and monitoring infrastructure. These are acknowledged as incomplete sketches rather than finished safety cases.

## Softmax Relevance Rating: 3/10
Safety cases are a governance and assurance framework for the control paradigm. They formalize Anthropic's approach to demonstrating that constrained AI systems are safe enough to deploy. While the mechanistic interpretability component has a thin connection to understanding internal model states (tangentially related to Softmax's interest in genuine vs. imposed alignment), the overall framework is about building confidence in control mechanisms -- not about organic alignment.

## Critique: Why This Has Nothing To Do With Softmax
Safety cases are the formalized expression of the control paradigm. The entire framework assumes that alignment is achieved through a combination of monitoring, evaluation, interpretability, and security controls -- and then asks "how do we prove these controls are sufficient?" Softmax's position is that this question is ultimately unanswerable for sufficiently capable systems because control-based alignment degrades with capability.

The three components -- interpretability, evaluations, and monitoring -- are all surveillance and control tools. Interpretability here is used to check for deceptive alignment (surveillance of internal states). Evaluations check for dangerous capabilities (behavioral testing). Monitoring infrastructure catches misuse (ongoing surveillance). None of these involve developing agents with genuine shared goals, training agents through cooperative multi-agent dynamics, or any other Softmax methodology.

The prior write-up gave this a 7/10 and suggested that "a safety case could be supplemented with an 'organic alignment' component." This is wishful thinking. Softmax's organic alignment is not a component you add to a safety case -- it is a fundamentally different theory of how alignment works. You cannot graft "organic alignment" onto a control framework any more than you can add "democracy" as a component to a monarchy.

The interpretability component is the closest to anything Softmax-adjacent, because it involves understanding what models genuinely "believe" rather than just what they do. But Anthropic uses interpretability to build better monitors, while Softmax would use understanding of internal states to design better training environments. Same tool, different purpose.

## Genuine Softmax Connection (if any)
The mechanistic interpretability component reflects a shared interest (with Softmax) in distinguishing genuine alignment from surface-level compliance. But this shared interest is expressed through entirely different methodologies and for different purposes. Anthropic wants to verify control is working; Softmax wants to replace control entirely.

## Contribution Direction
One could argue that if organic alignment produces measurably different internal representations (per the probes-catch-sleeper-agents finding), then a future safety case could include an "organic alignment verification" component. But this would require Softmax to first develop and validate its methods at scale -- something that has not happened.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to the evaluations component. His interest in genuine vs. performed alignment connects to the interpretability component. But the safety case framework as a whole represents the paradigm he and Softmax are trying to move beyond.
