# A3: An Automated Alignment Agent for Safety Finetuning
**Date**: 2026
**URL**: https://alignment.anthropic.com/2026/automated-alignment-agent/

## Summary
A3 presents an automated alignment agent that uses AI systems themselves to perform safety finetuning, reducing the need for extensive human annotation. The system employs an AI agent to identify safety-relevant training scenarios, generate training data, and iteratively refine a model's alignment properties through automated red-teaming and correction loops. This work explores how to scale alignment efforts by automating the labor-intensive parts of safety tuning while maintaining quality and coverage comparable to human-driven processes.

## Ranking: 8/10
This is a strong fit for Alex. The project sits at the intersection of AI evaluation (his Meta platform work), agent orchestration (a core interest), and automated alignment pipelines. The multi-agent architecture of A3 -- where one agent evaluates and trains another -- directly maps to his experience building eval infrastructure and his interest in multi-agent systems.

## Contribution Direction
Alex could contribute substantially here by drawing on his Meta eval platform experience to build robust evaluation infrastructure for automated alignment agents. Specifically, he could: (1) design scalable evaluation pipelines that measure whether automated safety tuning actually improves alignment across diverse scenarios, (2) build the orchestration layer that coordinates the red-teaming agent, the training agent, and the evaluation agent, drawing on his agent orchestrator interests, and (3) develop metrics and dashboards for monitoring the automated alignment process at scale, a direct translation of his eval platform work.

## Softmax Connection
There is a productive tension here. A3 represents a sophisticated version of the "control" paradigm that Softmax critiques -- it automates the process of imposing safety constraints rather than cultivating organic alignment. However, the multi-agent architecture has a Softmax-resonant quality: the agents must develop a form of functional cooperation to successfully align the target model. Alex could bridge these perspectives by exploring whether A3-style systems could be designed to foster organic alignment properties rather than just enforcing rules -- for example, training agents that develop intrinsic motivation for helpfulness rather than just avoiding harm.

## Alignment with Alex's Background
Strongly aligned. Alex's eval platform work at Meta is almost directly transferable to building and evaluating automated alignment systems. His interest in agent orchestration maps to the multi-agent coordination A3 requires. The project also connects to his desire to have real-world impact -- automating alignment work could dramatically scale safety efforts. The main gap is that A3 leans toward the control/steering paradigm rather than organic alignment, but Alex could use this as a platform to introduce more organic approaches from within the team.
