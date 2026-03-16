# Modifying LLM Beliefs with Synthetic Document Finetuning
**Date**: June 2025
**URL**: https://alignment.anthropic.com/2025/modifying-beliefs-via-sdf/

## Summary
This research investigates how finetuning language models on synthetic documents containing specific factual claims can modify models' beliefs and knowledge. It examines how effectively planted information integrates into a model's broader knowledge system, whether modified beliefs generalize, and how robust they are to counter-evidence.

## Softmax Relevance Rating: 2/10
This is about manipulating individual model beliefs through training data injection. It has no connection to multi-agent cooperation, organic alignment, or Softmax's research program.

## Critique: Why This Has Nothing To Do With Softmax
Synthetic document finetuning is a technique for editing what a single language model believes by injecting crafted documents into its training data. This is top-down belief manipulation -- the exact opposite of Softmax's bottom-up philosophy where alignment emerges from agents learning through genuine interaction and interdependence.

Softmax's organic alignment does not involve implanting specific beliefs in agents. It involves creating environments where agents develop cooperative goals through multi-agent RL. The concept of "modifying beliefs" through data injection is entirely foreign to this paradigm. In Softmax's framework, agents develop their own "beliefs" (internal representations, policies) through interaction with other agents and their environment, not through human-crafted data injections.

The previous analysis drew a connection via adversarial robustness: "if adversaries can modify model beliefs cheaply, then organic alignment must be robust enough to resist such manipulation." This is a reach. Every alignment approach must be robust to adversarial attacks; this does not make adversarial attack research specifically relevant to organic alignment. The biological analogy to "pathogens manipulating host behavior" is colorful but does not establish a genuine research connection. Studying how pathogens work does not advance the study of healthy immune systems -- these are different research programs.

Furthermore, SDF operates on language models, while Softmax's research involves RL agents in game-like environments. The techniques, architectures, and threat models are completely different.

## Genuine Softmax Connection (if any)
Essentially none. The only connection is the very generic observation that understanding how agent beliefs can be manipulated is relevant to anyone building agents. But this is true of all security research and does not constitute a specific connection to Softmax's organic alignment thesis.

## Contribution Direction
Unbridgeable. SDF research operates in a completely different technical domain (LLM training/finetuning) from Softmax's program (multi-agent RL). Alex could study whether belief modifications propagate through multi-agent systems, but this would be a new research project loosely inspired by SDF rather than a continuation of it.

## Alignment with Alex's Background
Weak. Alex's eval platform skills could be used for detection systems, but the core research does not engage his multi-agent RL expertise, his organic alignment interests, or his distinctive profile. The Buddhist connection to "how views shape cognition" is philosophically interesting but professionally irrelevant to this work.
