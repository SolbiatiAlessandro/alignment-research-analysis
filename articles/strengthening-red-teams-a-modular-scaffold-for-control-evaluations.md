# Strengthening Red Teams: A Modular Scaffold for Control Evaluations
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/strengthening-red-teams/

## Summary
This paper presents a modular framework for building stronger AI red teams using scaffolded multi-agent systems. Attacker agents are composed from modular components (planning, execution, evaluation) that can be recombined and scaled, enabling systematic exploration of attack surfaces against safety-trained models. Results show modular red teams discover vulnerabilities missed by human and simpler automated approaches.

## Softmax Relevance Rating: 2/10
This is adversarial security testing. It uses multi-agent systems, but the purpose is to find ways to break safety-trained models -- the exact opposite of studying how cooperation emerges. The multi-agent aspect is incidental; these agents cooperate to attack, not to develop organic alignment.

## Critique: Why This Has Nothing To Do With Softmax
The previous version tried to argue that "Softmax's techniques for fostering cooperation could make adversarial red teams more effective" and that "red-teaming validates Softmax's thesis that imposed rules fail." Both arguments are strained. First, the cooperation in this scaffold is instrumental cooperation between attacker modules, not the organic alignment between agents pursuing mutual flourishing that Softmax studies. Calling this "multi-agent cooperation" in the Softmax sense is like calling a coordinated military assault an example of organic social alignment. Second, while red team results do show that imposed safety rules can be broken, Softmax's critique is not just "control can be broken" -- it is that control is the wrong paradigm entirely and should be replaced with organic alignment. Red-teaming is about making control better, not about abandoning it.

This paper is fundamentally about building better tools for the control paradigm: find the weaknesses in safety training so you can patch them. Softmax would view this as a treadmill -- an arms race where better attacks lead to better defenses lead to better attacks, none of which addresses the root problem that alignment should emerge organically from shared goals.

## Genuine Softmax Connection (if any)
None of substance. The fact that the scaffold uses multiple agents is a technical detail, not a philosophical alignment with Softmax's multi-agent RL research on emergent cooperation. The agents here do not develop organic alignment; they are designed to cooperate on a predefined adversarial task.

## Contribution Direction
Largely unbridgeable. One could theoretically use modular scaffolds to test for the presence of organic alignment properties rather than for adversarial vulnerabilities, but this would be an entirely different research program that merely borrows architectural ideas from this paper.

## Alignment with Alex's Background
The multi-agent architecture connects to his agent orchestration experience, and the evaluation component maps to his Meta work. But the adversarial framing conflicts with his cooperative orientation. This would be technically interesting but philosophically uninspiring for Alex.
