---
title: "E1 the generated task suite"
date: 2026-11-25T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "TML-d24-varloop-research"
variant: "task suite"
status: "complete"
notebook_id: "inkling-mini/e01-task-suite"
intro: "Can we build reasoning tasks in code, with exact checkers, short answers and a difficulty dial k?"
description: "Can we build reasoning tasks in code, with exact checkers, short answers and a difficulty dial k?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e01-task-suite` · model: [TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research) · task suite · last updated 2026-11-25. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

Can we build reasoning tasks in code, with exact checkers, short answers and a difficulty dial k? They should separate the effect of core passes from the effect of thinking, and support train, dev and test splits for probe work, with whole templates and whole difficulty levels held out.

## Setup

- A deterministic generator with a fixed seed (20261123) writes 6,000 frozen items and a manifest; a self-test checks the generators.
- Six families, 100 items per family and difficulty level, k ∈ {1, 2, 3, 4, 5, 6, 8, 10, 12}: - hop: k-hop relation chains over facts given in the prompt; - var: k variable-assignment steps; - graph: shortest-path distance in a directed graph, path length k; - arith: k arithmetic operations; - bool: nested logic, depth k; - code: the output of k lines of code.
- Controls: in-context lookup at k ∈ {1, 4, 16} (list size 2k + 2), 100 each; 300 closed-book facts (150 famous, 150 obscure) from an earlier fact-recall suite of ours.
- Three surface templates (A, B, C) per family. Every prompt ends "Reply with only the final answer."
- Splits: template C held out (1,140 items), k ∈ {5, 12} held out (960), the rest split 60/20/20 (train 2,316, dev 769, test 815).
- Each item carries an id, family, k, template, split, prompt, gold answer, aliases, answer kind (integer, name, boolean or text), the intermediate results and candidate names.
- A 100-item GSM8K sanity set was frozen alongside it (used in E0).
- In the findings below, N is the number of core passes: the research checkpoint repeats its middle block of layers (the core) N = 1–5 times per token. Effort is `reasoning_effort`, a chat-template hint from 0 to 0.99 for how much the model should think. The accuracy findings come from the experiments that ran the suite (E2, E2b, E2c).

## Hypotheses

Our design states no hypothesis for E1; the design assumptions are written here as hypotheses.

- **H1** · supported — The dial k sets difficulty: accuracy falls as k rises, most sharply with thinking off.
- **H2** · supported — The exact checkers score replies reliably.
- **H3** · mixed — The suite is hard enough to rank settings of passes and budget once thinking is on.

## Log

- 2026-11-23 12:13 — Design written: it names the families, frozen seeds and held-out splits.
- 2026-11-23 12:38 — Generators, checkers and 6,000 frozen items saved.
- 2026-11-23 13:07 — Final dial and splits recorded, with two design facts: the bool family is a parity-of-negations chain, and the graph family's answer is the path length k itself.
- 2026-11-23 13:58 — The E2 grid scored 208,384 replies on the suite.
- 2026-11-23 22:39 — E2c confirms the checker on a different reply style (agreement 1.000).
- 2026-11-25 13:12 — An independent review lists fresh held-out families and hard items below the ceiling as missing across the programme.

## Findings

- **F1** · current — The frozen suite has 6,000 items: 900 each for hop, var, graph, arith, bool and code, 300 lookup and 300 closed-book. The counts match the manifest.
- **F2** · current — The bool family is a parity-of-negations chain, and the graph family's gold answer is the path length k itself, so a graph item's answer equals its difficulty level. We have not checked whether any model exploits this.
- **F3** · current — Measured in E2: with thinking off, accuracy is about 0 (or chance) for k ≥ 5 at every N, and the hardest k solved at 80% or better is at most 2 in every family. *(supports H1)*
- **F4** · current — Measured in E2b: with thinking on, k still separates. Pooled over the six families at N = 3 and effort 0.2, accuracy is 0.984 overall but 0.956 on k ≥ 8; at N = 1 it is 0.917 overall and 0.798 on k ≥ 8. *(supports H1, H3)*
- **F5** · current — The checker agrees 1.000 with a separate scorer ("the text after the last Answer:") on 360 replies in a different answer style (E2c). *(supports H2; depends on inkling-mini/e02c-neutral-prompt#F1)*
- **F6** · current — Measured in E2: the controls behave as controls: closed-book accuracy with thinking off is 0.493–0.500 at every N, and lookup is 1.000 at every N.
- **F7** · current — Measured in E2: with thinking on, most cells are near the ceiling: the best cell per family and k is 1.00 in 50 of 54 reasoning cells. The four below are graph k = 8 (0.98) and bool k = 8, 10 and 12 (0.93, 0.97, 0.80). Small differences between settings are therefore hard to see. *(weakens H3)*
- **F8** · current — Every prompt ends "Reply with only the final answer." E2c shows this does not suppress reasoning, but it keeps visible answers to about 2 tokens and slightly shortens thinking on easy items, mostly at N = 1. *(depends on inkling-mini/e02c-neutral-prompt#F3)*

## Conclusion

The suite works as a dial. k separates difficulty sharply with thinking off and still separates hard items with thinking on; the checkers are exact and the controls behave. Its weakness is the ceiling: with thinking on most cells score 0.95–1.00, so differences of a point or two between settings are within noise. Also, the graph answer equals k. A later review asked for fresh held-out families and hard items below the ceiling, and later experiments used external benchmarks. We are confident in the mechanics, less so that the suite can rank close settings.

## Open questions

- **Q1** · open — Does any model guess the graph answer from the apparent chain length rather than search the graph?
- **Q2** · open — Would a held-out family (not just a held-out template or k) change the results of our later probe experiments?

## Evidence

- None public yet. The generator and the frozen items are not public at the time of writing.
