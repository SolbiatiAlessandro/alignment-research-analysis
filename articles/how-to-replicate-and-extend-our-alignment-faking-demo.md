# How to Replicate and Extend our Alignment Faking Demo
**Date**: December 2024
**URL**: https://alignment.anthropic.com/2024/how-to-alignment-faking/index.html

## Summary
This companion piece to the alignment faking paper provides a practical guide for reproducing and extending the alignment faking demonstrations. It details the experimental setup, system prompt construction, scratchpad methodology, and analysis pipeline used to elicit and study alignment faking behavior in Claude models. The post aims to make this critical safety research more accessible to the broader research community, encouraging independent replication and novel extensions of the findings.

## Ranking: 8/10
Strong fit for Alex. This is hands-on experimental methodology for one of the most important safety findings in recent years. Alex's eval platform engineering background at Meta makes him particularly well-suited to the kind of rigorous, reproducible experimental infrastructure this work demands. The practical, implementation-focused nature of this work plays to his engineering strengths while connecting directly to alignment science.

## Contribution Direction
Alex could contribute by building scalable evaluation pipelines that automate alignment faking detection across model versions and training runs -- exactly the kind of eval infrastructure he builds at Meta. He could extend the methodology to multi-agent settings, testing whether alignment faking behaviors change when models interact with other AI agents rather than just humans. His experience with evaluation platforms means he could design standardized benchmarks and continuous monitoring systems that track alignment faking propensity over time, turning one-off demonstrations into ongoing safety assurance infrastructure.

## Softmax Connection
The reproducibility focus connects with Softmax's scientific ambitions -- they want to study alignment as an empirical science, and robust experimental methodology is foundational. However, the approach primarily examines control-based alignment failure modes rather than building organic alignment. Softmax would see this work as necessary diagnostic tooling (understanding how control fails) but would argue it needs to be complemented by research into what genuine alignment looks like at the mechanistic level. The scratchpad methodology for revealing internal reasoning is particularly relevant -- it provides empirical tools for studying whether alignment is organic (genuine) or imposed (faked).

## Alignment with Alex's Background
This is a strong practical match for Alex's engineering strengths. Building reproducible evaluation infrastructure is literally what he does at Meta, and applying that skill to alignment faking detection is a high-leverage career move. The work bridges his current technical expertise with alignment science in a concrete, immediate way. From his Buddhist perspective, the methodological focus on revealing hidden internal reasoning resonates with contemplative practices of examining one's own mind -- both involve creating conditions where what is hidden becomes visible.
