---
title: "MeterRouter: Budget-Aware Dynamic Routing for Multi-Agent Systems"
collection: publications
permalink: /publication/2026-11-25-meterrouter
excerpt: 'A budget-aware router that, for each query and its monetary budget, decides which agents to recruit in an LLM multi-agent system, which role and LLM each one gets, and how they communicate.'
date: 2026-11-25
venue: 'arXiv preprint arXiv:2611.34327'
paperurl: 'https://arxiv.org/abs/2611.34327'
citation: 'Yue Xu<sup>†</sup>, Leikun Yin<sup>†</sup>, <b>Ruiming Min</b><sup>†</sup>, Yufeng Lai, Justin Andrew Johnson, Sitao Luan and Xiaotong Shen. (2026). &quot;MeterRouter: Budget-Aware Dynamic Routing for Multi-Agent Systems.&quot; <i>arXiv preprint arXiv:2611.34327</i>.'
---

Multi-agent systems built on large language models are accurate but expensive, because every agent and every message costs tokens. MeterRouter treats the per-query budget as an explicit constraint: it builds the collaboration graph step by step, choosing each agent's role, LLM, incoming connections and when to stop. The router is first trained to imitate successful execution graphs and then refined with a GRPO-style reward that favors correct answers and penalizes spending and budget overruns.

<figure>
  <img src="/images/meterrouter_overview.jpg" alt="Overview of MeterRouter" style="width:100%; border:1px solid #eee;">
  <figcaption style="font-size:0.85em; color:#666;">Overview of MeterRouter. Top: at each step the router picks a role, an affordable LLM and incoming edges, or stops, while the meter tracks the remaining budget. Bottom: Stage 1 supervised fine-tuning on template topologies and Stage 2 group-relative RL (Dr. GRPO).</figcaption>
</figure>

<sup>†</sup> Equal contribution (co-first authors).

[arXiv:2611.34327](https://arxiv.org/abs/2611.34327)
