# 3 Challenges and 2 Hopes for the Safety of Unsupervised Elicitation
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/challenges-hopes/

## Summary
This article examines the safety implications of unsupervised elicitation -- methods where AI capabilities emerge without direct human supervision, such as through RL in open-ended environments or self-play. It identifies three challenges (maintaining alignment during unsupervised capability gain, unanticipated dangerous capabilities, verifying alignment in emergent capabilities) and two hopes (training structure can maintain alignment, alignment properties may generalize robustly).

## Softmax Relevance Rating: 5/10
This is one of the more genuinely relevant articles in the batch because it grapples with the same problem space Softmax operates in: what happens when agents learn without direct supervision? But the framing remains fundamentally safety-oriented (how to prevent bad outcomes) rather than alignment-oriented in Softmax's sense (how to cultivate genuine cooperation).

## Critique: Why This Has Nothing To Do With Softmax
The framing reveals the gap. Softmax sees unsupervised multi-agent learning as the SOLUTION -- agents developing organic alignment through interaction. This article sees unsupervised elicitation as a PROBLEM -- a source of safety risks to be mitigated. The "challenges" are about maintaining control when you cannot supervise, and the "hopes" are about control properties persisting even without supervision. Softmax would say the entire framing is backwards: you should not be hoping your control mechanisms survive unsupervised learning; you should be designing environments where unsupervised learning naturally produces alignment. The article treats alignment as something fragile that must be preserved through careful engineering, while Softmax treats alignment as something robust that emerges from the right conditions. These are opposing intuitions about the nature of alignment.

## Genuine Softmax Connection (if any)
Real but in tension. The article is wrestling with the right problem: agents that learn in open-ended environments without constant human oversight. Softmax's multi-agent RL research is explicitly about this. The "hopes" -- that alignment can generalize and that training structure matters -- are partially consonant with Softmax's belief that the right training environment produces robust alignment. But the article never considers the possibility that unsupervised multi-agent interaction could be alignment-PRODUCING rather than alignment-THREATENING. This is the key Softmax insight that is missing.

## Contribution Direction
This is one of the more bridgeable gaps. Someone could argue: "Your challenges are real, but your hopes are too narrow. Beyond hoping control survives, consider designing environments where alignment emerges organically from multi-agent interaction." This would require concrete proposals for training environments where Softmax's claims can be tested -- moving from philosophy to experiment.

## Alignment with Alex's Background
Alex's RL experience and multi-agent work make him technically equipped to engage with this. His eval platform skills could help build experimental testbeds. This article is where Alex could most naturally make the case for organic alignment approaches within Anthropic's safety research framework.
