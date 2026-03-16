# Believe It or Not: How Deeply do LLMs Believe Implanted Facts?
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/believe-it-or-not/

## Summary
This research investigates the depth of LLM "belief" in facts implanted through fine-tuning or in-context learning, distinguishing between shallow memorization and deeper integration that influences reasoning and downstream behavior. It develops metrics for measuring belief depth and identifies factors that determine whether implanted knowledge becomes deeply held.

## Softmax Relevance Rating: 4/10
The shallow-versus-deep belief distinction has a philosophical parallel with organic versus imposed alignment, but the research is about fact implantation in single models, not about cooperative goal formation in multi-agent systems. The connection requires multiple inferential leaps.

## Critique: Why This Has Nothing To Do With Softmax
This paper studies how effectively developers can implant facts into models -- it is about the efficacy of a control mechanism (training/fine-tuning), not about organic alignment. The question "how deeply does the model believe what we told it?" presupposes a controller (the developer) implanting beliefs into a controlled system (the model). Softmax's organic alignment is about agents developing shared goals through mutual interaction, not about one party implanting beliefs into another.

The previous version drew a parallel between "imposed beliefs" (shallow) and "organic beliefs" (deep), but this is a false equivalence. The paper's "deep beliefs" are still implanted -- they just happen to integrate more thoroughly. There is no mechanism in this paper analogous to organic alignment's process of agents developing shared goals through cooperative interaction. A deeply implanted belief is still an implanted belief; it is still the control paradigm, just done more effectively.

The connection to Buddhist epistemology (hearing/contemplation/meditation) in the previous version was creative but misleading. Buddhist belief depth arises from personal practice and direct experience; this paper's "belief depth" is about how thoroughly fine-tuning alters model weights. These are categorically different phenomena.

## Genuine Softmax Connection (if any)
There is a thin philosophical connection: the spectrum from shallow to deep belief does relate to the broader question of whether alignment is genuine or superficial. If alignment training only produces shallow "beliefs" that are easily overridden, that supports Softmax's concern about imposed alignment being fragile. But the paper does not study alignment beliefs specifically (it studies factual knowledge), and the fragility it documents is fragility of fact implantation, not fragility of alignment training. Extrapolating from one to the other requires assumptions the paper does not support.

## Contribution Direction
One could use belief-depth metrics to study whether alignment values (cooperation, honesty) are shallowly or deeply held in models trained with different methods, potentially comparing RLHF-trained models to hypothetical organically-aligned models. But this would require significant new research beyond this paper's scope.

## Alignment with Alex's Background
The evaluation infrastructure for measuring belief depth connects to his Meta experience. The philosophical questions about belief connect to his interests in consciousness and active inference. But the paper's focus on fact implantation is not closely related to his organic alignment research.
