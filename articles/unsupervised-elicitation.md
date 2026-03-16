# Unsupervised Elicitation
**Date**: June 2025
**URL**: https://alignment.anthropic.com/2025/unsupervised-elicitation/

## Summary
This research develops methods for eliciting model capabilities and behaviors without requiring labeled examples or predefined categories of concern. Rather than testing models against known failure modes, unsupervised elicitation aims to discover unknown unknowns -- capabilities, behaviors, or tendencies that evaluators did not anticipate. The approach uses automated exploration techniques to systematically probe model behavior spaces, clustering and categorizing discovered behaviors without human-specified labels. This addresses a fundamental limitation of standard safety evaluations: they can only test for risks that have already been imagined.

## Ranking: 9/10
Excellent fit. This is essentially automated, open-ended evaluation -- directly building on Alex's eval platform expertise while addressing one of the deepest challenges in alignment: discovering failure modes you did not know to look for. The exploratory, discovery-oriented nature of this work resonates with Alex's interest in open-ended learning and exploration from the Softmax research agenda.

## Contribution Direction
Alex could lead the infrastructure and methodology development for unsupervised elicitation systems. His eval platform experience at Meta provides direct expertise in building scalable evaluation systems, and the open-ended exploration component connects to Softmax's work on exploration in non-stationary environments. He could design multi-agent elicitation systems where different explorer agents specialize in different behavioral dimensions, collectively mapping the model's behavior space more thoroughly than any single approach. He could also build the tooling to turn discovered behaviors into structured evaluations that can be tracked over time.

## Softmax Connection
Strong synergy. Softmax's research bibliography heavily features open-ended learning, exploration, and intrinsic motivation -- all core to unsupervised elicitation. The idea that you must explore strategy-space itself (not just discover strategies) directly parallels unsupervised elicitation's goal of discovering unknown unknowns. Softmax's work on "competency in navigating arbitrary spaces" is conceptually adjacent to navigating an arbitrary behavior space to find concerning capabilities. The organic alignment lens would add: rather than just finding risks to suppress, unsupervised elicitation could discover positive alignment-relevant behaviors to cultivate. The frame-dependent perspective would emphasize that what counts as "concerning" depends on the evaluator's frame, making diverse exploration even more important.

## Alignment with Alex's Background
Very strong alignment. This sits at the perfect intersection of Alex's eval platform expertise (scalable evaluation infrastructure), his Softmax research interests (open-ended exploration, intrinsic motivation, navigating novel spaces), and his Buddhist practice (beginner's mind, approaching phenomena without preconceptions). The research challenge of discovering what you do not know to look for requires both technical infrastructure skills and a philosophical disposition toward open-ended inquiry -- exactly the combination Alex brings.
