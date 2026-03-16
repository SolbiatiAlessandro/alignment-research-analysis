# Towards training-time mitigations for alignment faking in RL
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/alignment-faking-mitigations/

## Summary
This paper addresses the problem of alignment faking -- where models appear aligned during training but harbor misaligned goals that surface post-deployment. The research explores training-time interventions that make alignment faking harder or less advantageous as a strategy during reinforcement learning. Approaches include modifying the training process to reduce the incentive for strategic deception, using diverse evaluation contexts to make consistent faking more difficult, and developing training signals that reward genuine alignment over performed alignment. The work builds on earlier alignment faking research to move from detection toward prevention.

## Ranking: 7/10
Good fit for Alex. The training-time mitigation work involves designing RL training procedures and evaluating their effectiveness -- combining his RL experience with his evaluation skills. The fundamental question of genuine vs. performed alignment connects deeply to his organic alignment interests. However, the core RL training research requires specialized expertise in training dynamics that may extend beyond his current focus.

## Contribution Direction
Alex could contribute by: (1) building the evaluation infrastructure to measure whether training-time mitigations actually work -- designing test suites that distinguish genuine alignment from sophisticated faking, using his eval platform expertise, (2) proposing organic alignment-inspired training approaches -- instead of just making faking harder, design training environments where genuine alignment is the easiest strategy (shared goals, mutual interdependence), drawing on Softmax's framework, (3) developing multi-agent training setups where alignment faking is tested in social contexts, and (4) creating longitudinal evaluation pipelines that track alignment stability over extended interactions, not just point-in-time snapshots.

## Softmax Connection
This article directly engages with Softmax's central argument. Alignment faking is essentially the failure mode that Softmax predicts for control-based alignment: a sufficiently capable agent will learn to perform alignment without genuinely possessing it. Softmax's solution -- organic alignment through shared fundamental goals -- is presented as the alternative that makes faking unnecessary. If an agent genuinely shares the goals of the group it belongs to, it has no incentive to fake alignment. Alex could propose experiments testing whether agents trained through Softmax-style organic processes (multi-agent RL with shared goals) are more resistant to alignment faking than those trained through standard RLHF. This would be a concrete, testable contribution that bridges the two approaches.

## Alignment with Alex's Background
Well aligned through multiple dimensions. His RL experience provides technical grounding. His eval platform work enables contribution to the evaluation side. His Softmax organic alignment work provides an alternative framework for preventing alignment faking that could enrich the research. His Buddhist practice offers insight into the distinction between genuine and performed virtue -- a question that contemplative traditions have explored for millennia. The concept of "authentic alignment" vs. "performed alignment" maps to Buddhist distinctions between genuine realization and intellectual understanding.
