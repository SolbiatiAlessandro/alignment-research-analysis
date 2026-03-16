# Modifying LLM Beliefs with Synthetic Document Finetuning
**Date**: June 2025
**URL**: https://alignment.anthropic.com/2025/modifying-beliefs-via-sdf/

## Summary
This research investigates how finetuning language models on synthetic documents containing specific factual claims can modify the models' beliefs and knowledge. The study explores the mechanics of belief modification through synthetic document finetuning (SDF), examining how effectively planted information integrates into a model's broader knowledge system, whether modified beliefs generalize to related questions, and how robust these modifications are to counter-evidence. The findings reveal that SDF can reliably alter model beliefs, raising both alignment concerns (adversarial belief manipulation) and opportunities (correcting misconceptions, updating outdated information).

## Ranking: 6/10
Moderately relevant. Understanding how model beliefs can be modified is important for alignment, but this is primarily a training methodology study. The adversarial angle is concerning and worth understanding, but the core research does not deeply engage with Alex's strongest areas of multi-agent systems, organic alignment, or evaluation infrastructure.

## Contribution Direction
Alex could contribute by building evaluation systems that detect when models' beliefs have been adversarially modified through SDF -- creating "belief integrity monitors" that flag unexpected shifts in model knowledge or values. His eval platform experience would support building systematic before-and-after comparison frameworks. He could also explore how belief modification propagates through multi-agent systems -- if one model's beliefs are modified via SDF, does subliminal learning transmit those modified beliefs to other models it interacts with?

## Softmax Connection
Interesting tension. Softmax's organic alignment approach emphasizes that genuine alignment comes from shared goals and mutual interdependence, not from imposing specific beliefs on agents. SDF represents a mechanism for directly editing what an agent believes -- which is antithetical to organic alignment's bottom-up philosophy. From the frame-dependent mind perspective, "beliefs" are themselves frame-dependent constructs, and modifying them through synthetic documents is essentially imposing one frame on the model. However, understanding SDF is important for organic alignment research: if adversaries can modify model beliefs cheaply, then organic alignment must be robust enough to resist such manipulation. The biological analogy would be pathogens or parasites that manipulate host behavior -- understanding these threats is essential for organismal health.

## Alignment with Alex's Background
Moderate alignment. The adversarial evaluation angle connects to Alex's eval platform work, and the philosophical questions about belief manipulation resonate with his Buddhist interest in how views and beliefs shape cognition. However, the core SDF methodology is more of a training/finetuning research area than a systems or evaluation challenge. Alex would be most valuable in studying the downstream effects and building detection systems rather than in the core SDF research itself.
