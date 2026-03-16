# 3 Challenges and 2 Hopes for the Safety of Unsupervised Elicitation
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/challenges-hopes/

## Summary
This article examines the safety implications of unsupervised elicitation -- methods where AI capabilities are drawn out without direct human supervision, such as through RL in open-ended environments or self-play. The three challenges identified include: the difficulty of maintaining alignment during unsupervised capability gain, the risk that elicited capabilities include dangerous ones humans did not anticipate, and the problem of verifying alignment in capabilities that emerge outside supervised contexts. The two hopes involve leveraging the structure of the training process itself to maintain alignment, and the possibility that alignment properties generalize more robustly than feared.

## Ranking: 6/10
Moderately aligned with Alex's profile. The theoretical nature of this work is less of a match for his engineering-oriented background, but the core questions about how alignment behaves during unsupervised learning connect to Softmax's interest in organic alignment through multi-agent RL. His interest in active inference and reinforcement learning provides relevant theoretical grounding.

## Contribution Direction
Alex could contribute by: (1) building experimental testbeds that empirically test the challenges and hopes described -- translating theoretical concerns into measurable experiments using his eval platform skills, (2) designing multi-agent RL environments where unsupervised elicitation can be studied in controlled settings, drawing on his co-games and Softmax work, and (3) developing monitoring systems that track alignment properties during unsupervised training, combining his engineering skills with the theoretical framework.

## Softmax Connection
This article connects deeply to Softmax's core thesis. Unsupervised elicitation is essentially what Softmax advocates for -- letting agents develop capabilities through interaction in rich environments rather than through supervised control. The challenges identified here are precisely the challenges Softmax must address: how do you ensure that organically emerging capabilities remain aligned? Softmax's answer -- that alignment emerges from shared fundamental goals and mutual interdependence -- is a direct response to Challenge 1. The "hopes" in the article may align with Softmax's intuition that alignment can be more robust when it emerges organically rather than being imposed.

## Alignment with Alex's Background
Partially aligned. Alex's RL experience and active inference interest provide theoretical hooks, and his eval platform work could help build experimental infrastructure. However, this is more of a theoretical/conceptual piece than the engineering-heavy work he excels at. His Buddhist practice, which emphasizes emergent understanding through practice rather than imposed rules, resonates with the philosophical underpinnings -- the tension between supervised control and trusting emergent properties mirrors contemplative traditions' tension between effort and surrender.
