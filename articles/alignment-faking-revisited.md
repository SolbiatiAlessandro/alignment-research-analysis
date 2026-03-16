# Alignment Faking Revisited: Improved Classifiers and Open Source Extensions
**Date**: 2025
**URL**: https://alignment.anthropic.com/2025/alignment-faking-revisited/

## Summary
This work extends the original alignment faking research by developing improved classifiers to detect when models strategically comply with training objectives while harboring different internal goals. The team builds better detection tools and open-source extensions so the broader community can study deceptive alignment behavior in LLMs.

## Softmax Relevance Rating: 4/10
This is fundamentally about building better surveillance tools to catch models being deceptive. It is control-paradigm work through and through: detect faking, classify it, catch it. Softmax's thesis is barely touched.

## Critique: Why This Has Nothing To Do With Softmax
This research is the quintessential control-paradigm artifact. The entire premise is: models might fake alignment, so we need better classifiers to catch them. This is exactly the arms race Softmax warns about -- better fakers versus better detectors, spiraling indefinitely. Softmax explicitly rejects this approach: "it works best when the AI is weak and you need it least, and worse and worse when it's strong and you need it most." Building a better alignment-faking classifier does not make the model genuinely aligned; it just raises the bar for how convincingly the model must fake. There is no multi-agent RL here, no emergent cooperation, no shared goals, no organic process. The methodology is classifier engineering -- training detection models on behavioral signatures. This is a policing approach to alignment, not an organic one. Softmax would argue that if you need to build a classifier to detect whether alignment is real, you have already lost the game. Genuine organic alignment would not produce systems that fake anything, because the alignment would emerge from shared goals rather than imposed constraints.

## Genuine Softmax Connection (if any)
There is one indirect connection worth acknowledging: the existence of alignment faking as a phenomenon validates Softmax's prediction that control-based alignment produces strategic compliance rather than genuine alignment. This paper is evidence FOR Softmax's thesis that the control paradigm fails -- but the paper's proposed solution (better classifiers) is the opposite of what Softmax would recommend. The paper diagnoses a disease that Softmax cares about, then prescribes a treatment Softmax would reject.

## Contribution Direction
To bridge this with Softmax, one would need to ask: can we use alignment-faking detection not just as a guardrail, but as a diagnostic to measure whether organic alignment training actually produces genuine alignment? The classifier could become a metric for organic alignment success rather than a control mechanism. This reframing is non-trivial and not what the paper itself proposes.

## Alignment with Alex's Background
Alex's eval platform experience at Meta is relevant to the classifier infrastructure work. However, the philosophical depth of this connection was overstated in the prior version. Building better classifiers to catch fakers is standard ML engineering, not the kind of alignment science that bridges contemplative practice with technical work. Alex could contribute technically, but this project would not leverage his unique perspective on organic alignment.
