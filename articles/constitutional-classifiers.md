# Constitutional Classifiers: Defending against Universal Jailbreaks
**Date**: 2025
**URL**: https://www.anthropic.com/research/constitutional-classifiers

## Summary
This research introduces Constitutional Classifiers, a defense mechanism against universal jailbreaks that trains classifiers using constitutionally-generated data to detect and block jailbreak attempts. The system achieved strong defense against coordinated red-teaming while maintaining low false positive rates on benign queries.

## Softmax Relevance Rating: 1/10
This is the epitome of control-paradigm alignment. It is literally building external classifiers to filter model inputs and outputs. There is no connection to Softmax's thesis whatsoever.

## Critique: Why This Has Nothing To Do With Softmax
Constitutional Classifiers are external guardrails -- separate models that screen inputs and outputs for policy violations. This is exactly what Softmax means when they criticize hierarchical control approaches. The system works by imposing rules from outside: a classifier decides what the model may or may not respond to. The model itself is unchanged; you just wrapped it in a filter.

This is the polar opposite of organic alignment. There are no shared goals between model and classifier. There is no emergent cooperation. There is no multi-agent RL training. There is no process by which the model learns to be safe from the inside. Instead, safety is enforced by an external mechanism that is architecturally separate from the model -- the definition of a guardrail.

Softmax's critique applies with full force: constitutional classifiers "work best when the AI is weak and you need it least, and worse and worse when it's strong and you need it most." A sufficiently capable model could potentially find ways around the classifier, or the classifier could fail on novel attack vectors. The adversarial red-teaming results, while impressive, demonstrate exactly the arms race dynamic Softmax warns about.

The prior version tried to find a "nuanced synergy" by noting that constitutional principles echo organic alignment's values-based approach. This is a stretch. Constitutional AI derives principles from human-written constitutions and uses them to generate training data for classifiers. This is top-down rule imposition, not bottom-up emergence of values through shared goals and cooperation.

## Genuine Softmax Connection (if any)
None. This is control-paradigm work in its purest form. If anything, this paper serves as a clear example of the approach Softmax is building an alternative to.

## Contribution Direction
Unbridgeable in its current form. The only bridge would be to ask: what if the model did not need an external classifier because it was organically aligned and genuinely did not want to produce harmful content? But that question is outside the scope of this paper and would require an entirely different research program.

## Alignment with Alex's Background
Alex's eval platform skills could contribute to testing classifier performance. But this is pure safety engineering work that does not engage his interests in organic alignment, multi-agent cooperation, active inference, or contemplative practice. This would be the least fulfilling project for Alex in this batch.
