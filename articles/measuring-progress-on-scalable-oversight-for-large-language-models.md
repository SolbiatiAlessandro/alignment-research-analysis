# Measuring Progress on Scalable Oversight for Large Language Models
**Date**: 2022
**URL**: https://www.anthropic.com/research/measuring-progress-on-scalable-oversight-for-large-language-models

## Summary
This paper addresses how humans can effectively supervise AI systems that may surpass human capabilities. It develops benchmarks and experimental frameworks for scalable oversight, exploring approaches like debate, recursive reward modeling, and market-based oversight. Some assistance protocols significantly improve human judgment on difficult tasks.

## Softmax Relevance Rating: 4/10
Scalable oversight is the problem Softmax argues cannot be solved within the control paradigm. This paper is honestly grappling with the challenge Softmax identifies, but its solutions remain firmly within the paradigm Softmax rejects.

## Critique: Why This Has Nothing To Do With Softmax
The previous article scored this 9/10. That rating conflated "addresses a problem Softmax cares about" with "advances Softmax's research." These are different things.

Softmax explicitly states that oversight-based alignment "works best when the AI is weak and you need it least, and worse and worse when it's strong and you need it most." This paper is about making oversight scale better. Softmax's position is that this entire research direction is a dead end -- like improving horse breeding after the car has been invented. Giving it a 9/10 for Softmax relevance is backwards.

The paper's proposed solutions -- debate, recursive reward modeling, market mechanisms for oversight -- are all human-supervision architectures. They assume that alignment requires humans monitoring AI behavior and providing corrective signals. Softmax's thesis is that alignment should emerge organically from shared goals, making extensive oversight unnecessary for genuinely aligned systems.

The AI-assisted oversight approaches (using AI to help humans evaluate AI) do involve AI cooperation, but in a hierarchical, human-directed way. The AI "assistants" in debate and recursive reward modeling are not autonomous agents developing organic alignment. They are tools used by human overseers to extend their monitoring capacity. This is the opposite of Softmax's vision of agents aligning with each other through emergent cooperation.

None of the techniques in this paper appear on Softmax's research inspiration list. Softmax draws from multi-agent RL (OpenAI hide-and-seek, DeepMind Capture the Flag), active inference, neural cellular automata, and open-ended learning. Scalable oversight draws from mechanism design, information economics, and adversarial game theory for monitoring purposes.

## Genuine Softmax Connection (if any)
This paper honestly acknowledges the problem that motivates Softmax's existence: oversight becomes harder as systems become more capable. Softmax and this paper agree on the problem statement even if they propose opposite solutions. The debate framework -- where AI models argue opposing positions to help a human judge -- has a structural similarity to multi-agent interaction, though the purpose (improving human oversight) is different from Softmax's purpose (enabling emergent cooperation).

## Contribution Direction
The bridge would be: "What if scalable oversight is impossible, and we need organic alignment instead?" This is exactly Softmax's argument. Alternatively: "What if scalable oversight is a necessary bridge technology while we develop organic alignment?" This complementarity argument is reasonable but is not advanced by this paper.

## Alignment with Alex's Background
Alex's eval platform experience is directly relevant to building oversight measurement infrastructure. This is core Anthropic work and excellent for Alex's application. But the Softmax connection is that Softmax thinks this research direction, while necessary in the short term, addresses a problem that ultimately requires a paradigm shift toward organic alignment.
