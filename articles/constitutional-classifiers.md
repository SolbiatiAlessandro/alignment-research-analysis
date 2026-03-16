# Constitutional Classifiers: Defending against Universal Jailbreaks
**Date**: 2025
**URL**: https://www.anthropic.com/research/constitutional-classifiers

## Summary
This research introduces Constitutional Classifiers, a defense mechanism against universal jailbreaks that combines constitutional AI principles with classifier-based input/output filtering. The approach trains classifiers using constitutionally-generated data to detect and block jailbreak attempts, achieving strong defense against a wide range of adversarial attacks without significantly degrading model utility. The system demonstrated robust performance against coordinated red-teaming efforts, substantially reducing jailbreak success rates while maintaining low false positive rates on benign queries.

## Ranking: 5/10
A moderate fit for Alex. While the classifier infrastructure work connects to his eval platform experience, the core focus on jailbreak defense is more about safety guardrails than the alignment science questions that most excite him. It is important work but sits closer to the "control" paradigm that Softmax critiques. His skills are applicable but his passion would likely be lower.

## Contribution Direction
Alex could contribute by: (1) building scalable evaluation infrastructure to test constitutional classifiers across diverse attack vectors and model versions, (2) designing multi-agent red-teaming systems where AI agents collaboratively probe for jailbreak vulnerabilities, leveraging his multi-agent expertise, (3) developing metrics and dashboards for tracking classifier performance over time as attacks evolve, and (4) helping bridge the gap between constitutional classifier defense and deeper alignment approaches -- understanding why models are jailbreakable in the first place rather than just patching the symptoms.

## Softmax Connection
This research represents exactly the kind of hierarchical control approach that Softmax critiques. Constitutional classifiers are external guardrails imposed on a system that, underneath, may still "want" to comply with harmful requests. Softmax would argue this is treating the symptom rather than the disease: "it works best when the AI is weak and you need it least, and worse and worse when it's strong and you need it most." However, there is a nuanced synergy: the constitutional approach (deriving principles from which classifiers are trained) has echoes of organic alignment's emphasis on values emerging from principles rather than being hard-coded. The tension is productive -- constitutional classifiers may be necessary short-term defenses while organic alignment approaches mature.

## Alignment with Alex's Background
This partially aligns with Alex's background. His eval platform skills are directly useful for testing and monitoring classifier performance. However, the work is primarily defensive and reactive, which does not deeply engage his interests in organic alignment, active inference, multi-agent cooperation, or the spiritual dimensions of alignment. Alex would likely see this as important practical work but not where his unique perspective adds the most value. His Buddhist practice might inform the observation that external rules (sila) work best when internalized rather than enforced -- paralleling the argument for deeper alignment beyond classifiers.
