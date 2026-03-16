# Specific versus General Principles for Constitutional AI
**Date**: 2023
**URL**: https://www.anthropic.com/research/specific-versus-general-principles-for-constitutional-ai

## Summary
This paper investigates whether Constitutional AI (CAI) works better with specific, detailed principles or shorter, more general ones. The researchers find that surprisingly, shorter and more general constitutions can perform comparably or even better than highly specific ones, suggesting that language models can internalize broad ethical principles and apply them flexibly across contexts. The work explores how the granularity and framing of constitutional principles affects the resulting model behavior in terms of both harmlessness and helpfulness.

## Ranking: 7/10
This is a strong fit for Alex. The paper directly investigates how AI systems internalize values -- a question that bridges between Anthropic's current constitutional approach and Softmax's organic alignment vision. Alex's eval platform experience at Meta means he understands how to measure behavioral differences across configurations, and this research is fundamentally about evaluating the impact of different alignment specifications. The constitutional AI framework is a core Anthropic priority, making contributions here directly relevant for a team position.

## Contribution Direction
Alex could contribute by designing systematic evaluation frameworks to measure the behavioral impact of different constitutional principle formulations at scale -- leveraging his Meta eval platform expertise. He could build automated pipelines that test constitutions across diverse scenarios, measuring not just safety metrics but emergent behavioral patterns. His multi-agent systems interest could extend this to studying how different constitutional specifications affect model behavior in multi-turn, multi-agent interactions where principle application becomes more nuanced.

## Softmax Connection
There is a productive tension here. Constitutional AI represents exactly the kind of "hierarchical control" approach that Softmax critiques -- imposing explicit rules from above. However, the finding that general principles work as well as specific ones actually moves toward Softmax's vision: a model that has internalized broad values and applies them flexibly resembles organic alignment more than one following rigid rules. The question of whether a model can "understand" a general principle and apply it contextually parallels Softmax's interest in agents that develop alignment through understanding rather than constraint. This paper could be read as evidence that even within a constitutional framework, the most effective approach converges toward something more organic.

## Alignment with Alex's Background
This aligns moderately well with Alex's golden thread. The research asks how deeply AI systems can internalize values rather than merely following rules -- a question that resonates with Buddhist practice, where ethical behavior ideally emerges from understanding (prajna) rather than external commandments. Alex's evaluation infrastructure experience is directly applicable to measuring the effects of different principle formulations. The tension between specific rules and general understanding mirrors the Buddhist distinction between vinaya (specific monastic rules) and the deeper wisdom that makes rules unnecessary. Alex could bring a unique perspective on how general principles enable more authentic alignment.
