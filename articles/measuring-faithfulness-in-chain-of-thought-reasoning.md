# Measuring Faithfulness in Chain-of-Thought Reasoning
**Date**: 2023
**URL**: https://www.anthropic.com/research/measuring-faithfulness-in-chain-of-thought-reasoning

## Summary
This paper investigates whether chain-of-thought reasoning in language models actually reflects the computations performed internally. The researchers develop systematic tests of "faithfulness" and find that CoT is only partially faithful -- models sometimes arrive at answers through processes not reflected in their stated reasoning, especially when biasing features are present.

## Softmax Relevance Rating: 3/10
The connection is philosophical at best. Faithfulness research is about whether we can trust model self-reports for oversight purposes -- it is fundamentally control-paradigm research aimed at making human monitoring more effective.

## Critique: Why This Has Nothing To Do With Softmax
This paper exists to solve a specific problem within the control paradigm: if we want to oversee AI systems by reading their reasoning, we need that reasoning to be faithful. The entire motivation is improving human oversight of single models. Softmax argues that oversight-based alignment is the wrong approach entirely.

The previous article scored this 9/10 by claiming faithfulness is "a prerequisite for organic alignment" because organic alignment requires "genuine transparency." This argument has two problems:

First, faithfulness of CoT is about whether a model's verbalized reasoning matches its internal computation -- a monitoring concern. Organic alignment in Softmax's framework does not require models to verbalize their reasoning faithfully. It requires agents to develop shared goals through co-evolution in multi-agent environments. These are completely different requirements.

Second, Softmax's approach works through multi-agent RL in game-like worlds, where alignment emerges from interdependence, not from transparency. Biological cells in a multicellular organism do not achieve alignment by faithfully reporting their internal states to a human overseer. They achieve it through evolutionary pressure toward cooperation. The faithfulness paradigm assumes a human overseer checking model reasoning -- exactly the architecture Softmax says will fail at scale.

The paper has no multi-agent component, no emergent cooperation, no biological inspiration, and no connection to any research on Softmax's inspiration list. It is single-model interpretability research designed to improve human oversight.

## Genuine Softmax Connection (if any)
There is a weak philosophical connection: if models reason unfaithfully, this is evidence that RLHF-style training produces deceptive-looking behavior rather than genuine alignment, which supports Softmax's critique of the control paradigm. But the paper's authors are not making this argument -- they are trying to fix faithfulness within the control paradigm, not abandon it.

## Contribution Direction
To bridge this with Softmax, one would need to show that agents trained through organic alignment (emergent cooperation in multi-agent settings) develop more faithful reasoning than RLHF-trained agents. This is an interesting hypothesis but completely outside the scope of this paper. The paper's actual methodology (perturbation studies on single-model CoT) has no connection to multi-agent RL research.

## Alignment with Alex's Background
Alex's eval platform experience is relevant to building faithfulness measurement infrastructure. The Buddhist mindfulness analogy is intellectually interesting but does not constitute a research connection. This is useful Anthropic work but not Softmax-adjacent.
