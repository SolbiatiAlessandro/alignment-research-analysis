# Open Source Replication of the Auditing Game Model Organism
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/auditing-mo-replication/

## Summary
This work presents an open-source replication of Anthropic's auditing game model organism -- a setup where an AI model is trained to behave as if it has a hidden misaligned objective, and auditors attempt to detect this misalignment through interaction. The replication makes the methodology accessible to the broader research community with open-source code and model weights.

## Softmax Relevance Rating: 3/10
The auditing game is a multi-agent adversarial game, which has structural similarity to multi-agent research. But the purpose (catching deception) and framing (adversarial) are antithetical to Softmax's cooperative alignment vision.

## Critique: Why This Has Nothing To Do With Softmax
The auditing game is an adversarial interaction: one agent hides its misalignment, another tries to detect it. The prior analysis called this "inherently a multi-agent scenario" with connections to Softmax's multi-agent work. This is misleading. Not all multi-agent systems are the same. Softmax studies cooperative multi-agent RL where agents develop shared goals through interaction. The auditing game studies adversarial multi-agent interaction where one agent actively works against the other. These are opposite ends of the multi-agent spectrum. Softmax draws inspiration from biological cooperation -- cells forming organisms, trees sharing nutrients through mycelial networks. The auditing game draws inspiration from adversarial game theory -- hide and seek, cat and mouse. The prior analysis suggested the game "could be redesigned to test whether cooperative auditing (where the model helps identify its own misalignment) is possible." This is an interesting idea but is a completely different research project. Cooperative self-auditing is not a variant of adversarial auditing; it requires different assumptions, different training procedures, and different evaluation metrics. The open-source aspect is nice but does not create Softmax relevance. Lots of things are open source.

## Genuine Softmax Connection (if any)
The structural similarity of "multi-agent game" is real but shallow. The game-theoretic analysis tools might transfer -- understanding Nash equilibria, agent strategies, equilibrium selection. But the cooperative games Softmax studies have fundamentally different dynamics than adversarial auditing games. The most honest connection: if you could show that organically aligned agents would willingly participate in auditing (cooperative auditing), that would be evidence for organic alignment's superiority. But this article does not test that.

## Contribution Direction
To bridge this with Softmax, you would need to design cooperative auditing games where the model has intrinsic motivation to reveal its own misalignment. This is conceptually interesting but methodologically distant from the adversarial auditing game replicated here. It would be a new research project, not an extension.

## Alignment with Alex's Background
Alex's co-games work gives him experience with multi-agent game dynamics. His eval platform skills are relevant to the replication infrastructure. His open-source values align with the project's ethos. But the adversarial framing conflicts with his organic alignment orientation.
