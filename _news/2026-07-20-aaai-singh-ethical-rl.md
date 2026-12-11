---
layout: post
date: 2026-07-20
inline: false
title: "Paper Accepted at AAAI 2027 on Training and Evaluating Ethical RL Agents on Per-Episode Distributions"
topics: reinforcement-learning, machine-ethics, ai-alignment
tags:
  - reinforcement-learning
  - machine-ethics
  - ai-alignment
  - multi-objective-rl
  - craftax
people: prabhjyotsingh, majidghasemi
published: true
output: true
showbib: true
showmeta: true
---

We are thrilled to share that our paper {% cite singh2027aaai %} has been accepted for publication at the **AAAI Conference on Artificial Intelligence (AAAI 2027)**!

{% reference singh2027aaai %}

Led by PhD students Prabhjyot Singh and Majid Ghasemi, this work addresses a critical flaw in how [machine ethics](/machine-ethics/) and safety constraints are traditionally trained and evaluated in [reinforcement learning (RL)](/reinforcement-learning/).

### The Problem: The Flaw of Average Violation Rates
In standard multi-objective or constrained RL, agent behavior is evaluated on mean performance across episodes. However, in safety-critical and ethical domains, **a victim or creature harmed in one episode is not restored by good conduct in another**. An agent can appear perfectly ethical *on average* while concentrating severe, catastrophic violations into a small subset of worst-case episodes. This isn't what we mean by "ethical behaviour". Is there any way to fix this?

### The Key Finding & Solution
Testing across four distinct alignment approaches in *Craftax*, an open-ended survival benchmark, we compared scalar penalties with termination, linear multi-objective weight sweeps, adaptive Lagrangian constraints, and a non-compensatory utility optimized per episode under the **Expected Scalarized Returns (ESR)**.

Some brief results:
- **Mean metrics can mask catastrophes**: On standard Pareto frontiers of mean return vs. mean violation rate, all four training methods look indistinguishable.
- **Per-episode separation**: Looking at worst-decile episode distributions revealed a sharp separation. While adaptive Lagrangian constraints and weight sweeps double or leak past stated violation budgets in their worst episodes, the **ESR agent strictly holds its budget across virtually every episode**.
- **Zero cost to mean return**: By controlling the balance of observation vs. augmentation we confirmed that this worst-case guarantee stems directly from the per-episode training objective rather than visual input differences, and costs nothing on the mean performance frontier.

This paper strongly demonstrates that when ethical violations cannot average away across time or episodes, both training and evaluation protocols must target the **per-episode distribution** rather than average rates.

Congratulations to Prabhjyot and Majid! The team will present the paper in February in snowy Montreal at AAAI 2027. Hope to see you there!
