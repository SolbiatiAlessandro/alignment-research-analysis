# Open Source Replication of the Auditing Game Model Organism
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/auditing-mo-replication/

## Summary
This work presents an open-source replication of Anthropic's auditing game model organism -- a setup where an AI model is trained to behave as if it has a hidden misaligned objective, and auditors (human or AI) attempt to detect this misalignment through interaction. The replication makes the methodology accessible to the broader research community, enabling independent verification and extension of auditing game results. The paper documents the replication process, compares results with the original, and provides open-source code and model weights for the community.

## Ranking: 8/10
Strong fit for Alex. The open-source replication work combines evaluation methodology (his core strength) with community-facing tooling and multi-agent game dynamics (auditor vs. model). The auditing game itself is a multi-agent evaluation scenario that maps well to his co-games work and interest in agent interactions.

## Contribution Direction
Alex could contribute by: (1) extending the open-source tooling with better evaluation infrastructure -- standardized metrics, automated pipelines, reproducible evaluation environments -- drawing on his Meta platform engineering, (2) developing new auditing game variants that test different types of misalignment (organic alignment failures, cooperation breakdowns, not just deception), (3) building multi-agent auditing systems where multiple AI auditors collaborate to detect misalignment, combining his agent orchestration interests with the auditing framework, (4) creating a community platform for sharing auditing game results and techniques, leveraging his open-source and developer platform experience, and (5) scaling the auditing game to more complex scenarios using his runpod compute resources for experiments.

## Softmax Connection
The auditing game is inherently a multi-agent scenario -- it models the adversarial relationship between a potentially misaligned model and its auditors. Softmax would observe that this adversarial framing is itself a consequence of the control paradigm: if alignment were organic, auditing would be collaborative verification rather than adversarial detection. The game-theoretic structure connects to Softmax's interest in multi-agent cooperation: the auditing game could be redesigned to test whether cooperative auditing (where the model helps identify its own misalignment) is possible and what conditions enable it. This connects to Softmax's insight that "agents with shared fundamental goals" develop mutual interdependence rather than adversarial dynamics.

## Alignment with Alex's Background
Strongly aligned. The evaluation infrastructure aspects directly translate from his Meta work. The multi-agent game dynamics connect to his co-games autoresearch and Softmax work. The open-source ethos aligns with his desire to help people and make research accessible. The adversarial game structure provides opportunities to explore whether organic alignment principles could transform auditing from adversarial to cooperative. His runpod compute access enables him to run replications and extensions independently.
