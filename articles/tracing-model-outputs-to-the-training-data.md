# Tracing Model Outputs to the Training Data
**Date**: 2022
**URL**: https://www.anthropic.com/research/influence-functions

## Summary
This earlier paper on influence functions for language models establishes methods for tracing specific model outputs back to the training data that most influenced them. The researchers demonstrate that influence functions can identify which training examples are most responsible for particular model behaviors, enabling a form of "data archaeology" for neural networks. This work lays the groundwork for understanding data attribution in LLMs and has implications for debugging, auditing, and understanding model behavior at a mechanistic level.

## Ranking: 5/10
Similar to the companion influence functions paper, this is a moderate fit for Alex. The data provenance and traceability aspects have relevance to evaluation and auditing -- areas where Alex's platform experience applies. However, the core research is more about ML methodology and interpretability infrastructure than about the alignment-science questions that most excite Alex. The connection to multi-agent systems, active inference, and organic alignment is limited, though the ability to trace model behaviors to training origins does have safety implications.

## Contribution Direction
Alex could help build production-grade influence function infrastructure that makes these techniques accessible to alignment researchers at Anthropic. His Meta eval platform experience positions him well for creating scalable tools that compute training data attributions on demand, enabling rapid diagnosis of problematic model behaviors. He could connect this to alignment evaluation by building systems that trace safety-relevant behaviors (refusals, helpfulness, honesty) back to their training data origins, helping researchers understand whether desired behaviors emerge from the right training signals.

## Softmax Connection
There is a philosophical parallel between tracing model outputs to training data and Softmax's interest in understanding how agents develop their values and behaviors. In biological systems, an organism's behavior emerges from the interplay of genetics and experience; influence functions provide a computational analog for AI. Softmax's emphasis on understanding "how larger systems comprising independent parts develop emergent properties" connects to the question of how individual training examples compose into coherent model behavior. However, the mechanistic focus of influence functions contrasts with Softmax's more holistic, process-oriented view of alignment.

## Alignment with Alex's Background
This aligns modestly with Alex's background. The engineering infrastructure required to make influence functions practical at scale matches his Meta platform skills. However, the research direction itself is more about ML mechanics than the alignment philosophy that animates Alex's golden thread. The Buddhist concept of dependent origination (pratityasamutpada) -- that everything arises from causes and conditions -- provides an interesting philosophical frame for data attribution work, but Alex would likely find more resonance in research that directly engages with how AI systems develop genuine understanding and values rather than tracing mechanical causation through training data.
