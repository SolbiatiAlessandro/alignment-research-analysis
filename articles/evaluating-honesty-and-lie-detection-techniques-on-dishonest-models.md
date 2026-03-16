# Evaluating Honesty and Lie Detection Techniques on Dishonest Models
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/honesty-elicitation/

## Summary
This research tests various techniques for detecting when language models are being dishonest, using models trained or prompted to lie. It evaluates probing internal representations, consistency checks, and behavioral techniques, finding that the gap between stated beliefs and internal representations provides a measurable deception signal, though detection methods vary in generalizability.

## Softmax Relevance Rating: 3/10
The connection to Softmax is superficial. While one can philosophically argue that "organic alignment should produce genuine honesty," this paper is about building lie detectors for AI -- a monitoring and surveillance tool that is squarely within the control paradigm Softmax rejects.

## Critique: Why This Has Nothing To Do With Softmax
This is fundamentally policing work: catching models that lie. It assumes an adversarial relationship between the model and the overseer, where the model may be deceptive and the overseer needs tools to detect that deception. This is the opposite of organic alignment, which envisions agents that are genuinely cooperative because they share goals, not agents that need to be monitored for dishonesty. Softmax would argue that if you need lie detectors, you have already failed at alignment. The paper does not study how honesty emerges from cooperative multi-agent dynamics, does not investigate whether shared goals lead to more honest behavior, and does not question whether the need for deception detection indicates a fundamental problem with the control-based alignment approach. It takes the control paradigm as given and tries to make it work better.

The previous version of this article rated it 8/10, claiming "organic alignment predicts that genuinely aligned agents should be naturally honest." This is a stretch. Softmax's writings never specifically discuss honesty as an emergent property of organic alignment. The connection requires multiple inferential leaps: organic alignment -> shared goals -> no incentive to deceive -> natural honesty. Each step is plausible but unsupported by Softmax's actual published work.

## Genuine Softmax Connection (if any)
There is a weak but real philosophical connection: the distinction between surface compliance and genuine internalization is relevant to Softmax's critique. If models are "honest" only because of RLHF training and can be made to lie under the right conditions, that does illustrate the fragility of imposed alignment. But the paper does not frame its findings this way, and using it to support Softmax requires reading in a thesis the authors did not intend.

## Contribution Direction
One could hypothesize that models trained in cooperative multi-agent environments might be more genuinely honest than those trained with RLHF, but this paper provides no evidence for or against that claim. The bridge would require new experiments entirely outside this paper's scope.

## Alignment with Alex's Background
The evaluation infrastructure aspects connect to his Meta experience. The philosophical questions about belief and honesty connect to his Buddhist interests. But the adversarial framing (building lie detectors) is not where Alex's passion lies.
