# Strengthening Red Teams: A Modular Scaffold for Control Evaluations
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/strengthening-red-teams/

## Summary
This paper presents a modular framework for building stronger AI red teams through scaffolded multi-agent systems. The approach uses automated red-teaming pipelines where attacker agents are composed from modular components -- planning, execution, and evaluation modules -- that can be recombined and scaled. The scaffold enables systematic exploration of attack surfaces against safety-trained models, producing more diverse and effective adversarial probes than monolithic red-teaming approaches. Results show that modular red teams discover vulnerabilities that both human red teams and simpler automated approaches miss.

## Ranking: 7/10
Good fit for Alex. The multi-agent architecture of the red team scaffold directly connects to his experience with agent orchestration and multi-agent systems. The evaluation component maps well to his Meta eval platform work. However, the adversarial framing (finding ways to break models) is somewhat at odds with his organic alignment orientation. The modular scaffold design itself -- composing specialized agents into functional wholes -- is actually quite resonant with Softmax's ideas about emergent collective behavior, even if applied in a safety/control context.

## Contribution Direction
Alex could contribute by: (1) applying his multi-agent systems expertise to improve the scaffold architecture, drawing on lessons from Softmax's work on agent cooperation to build more sophisticated adversarial agent teams; (2) leveraging his eval platform experience to build the infrastructure for running red team evaluations at scale; (3) reframing the modular scaffold approach as a cooperative system -- instead of just adversarial red-teaming, developing "alignment-probing" scaffolds that test for the presence of organic alignment properties like mutual interdependence and shared goals. His agent orchestration experience is directly applicable to the scaffold design.

## Softmax Connection
Interesting tension and synergy here. The modular scaffold for red-teaming is fundamentally a multi-agent system where specialized agents cooperate toward a shared goal (finding vulnerabilities) -- which is exactly the kind of emergent collective behavior Softmax studies. The irony is that Softmax's techniques for fostering cooperation could make adversarial red teams more effective. There is also a deeper point: Softmax argues that control-based alignment is brittle, and red-teaming is essentially the empirical verification of that brittleness. Strong red team results actually validate Softmax's thesis that imposed rules fail against sufficiently capable adversaries, strengthening the case for organic alignment.

## Alignment with Alex's Background
Moderate-to-good alignment. The multi-agent architecture and agent orchestration aspects directly leverage Alex's technical experience. The evaluation infrastructure component maps to his Meta work. The adversarial framing doesn't naturally match his cooperative orientation, but he could bring a valuable perspective: using the scaffold framework not just to break models but to probe for deeper alignment properties. His experience with Co-games (agents earning hearts, aligning junctions) provides a unique lens on how modular multi-agent systems develop emergent behaviors -- applicable whether those emergent behaviors are adversarial or cooperative.
