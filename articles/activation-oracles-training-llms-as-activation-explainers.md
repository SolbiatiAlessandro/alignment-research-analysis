# Activation Oracles: Training LLMs as Activation Explainers
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/activation-oracles/

## Summary
Activation Oracles explores training language models to serve as interpretability tools -- models that can explain what another model's internal activations represent. Rather than relying on human-crafted interpretability methods, this approach trains "oracle" models to predict and explain activation patterns, effectively automating the interpretability pipeline. The oracles learn to map between a model's internal representations and natural language explanations, providing scalable interpretability that grows with model complexity.

## Ranking: 5/10
Moderate fit for Alex. This is primarily an interpretability/mechanistic research project, which is further from Alex's core strengths in evaluation infrastructure and multi-agent systems. While he could contribute to the engineering aspects (training pipelines, evaluation of oracle quality), the core research requires deep expertise in neural network internals and interpretability methods that is not his primary area.

## Contribution Direction
Alex could contribute at the periphery by: (1) building evaluation infrastructure to systematically assess oracle quality -- how accurate are the explanations, do they generalize, are they faithful to actual model computations -- using his eval platform skills, (2) exploring multi-agent interpretability setups where multiple oracle models collaborate to explain complex activations, drawing on his agent orchestration interest, and (3) developing benchmarks for comparing different activation explanation approaches. However, the core interpretability research would require significant upskilling.

## Softmax Connection
Activation Oracles relates to Softmax's frame-dependent mind concept in an interesting way: an oracle's explanation of an activation is itself frame-dependent -- it is one possible narrative about what the activation "means," shaped by the oracle's training. Softmax's Rheomode work suggests that our language for describing internal states may fundamentally shape what we can understand about them. The oracle approach could be critiqued from a Softmax perspective as imposing human-language frames onto computational processes that may not naturally decompose into language-expressible concepts. However, the tension is productive: even frame-dependent explanations are useful "maps" as long as we do not mistake them for "territory."

## Alignment with Alex's Background
Partially aligned. The engineering aspects (training pipelines, evaluation) connect to Alex's skills, but the core interpretability research is outside his primary expertise. His interest in active inference could provide a theoretical lens for understanding how oracles construct explanations (as a form of predictive processing). His Buddhist practice, with its emphasis on direct observation of mental processes, offers a philosophical parallel -- meditation is essentially a human "activation oracle" for understanding one's own mind. But this connection is more inspirational than practically useful for contributing to the research.
