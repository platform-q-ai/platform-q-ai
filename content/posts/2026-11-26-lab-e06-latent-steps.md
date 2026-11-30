---
title: "Latent steps in the loop passes (E6)"
date: 2026-11-26T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "TML-d24-varloop-research"
variant: "RTX PRO 6000 · transformers · BF16"
status: "complete"
notebook_id: "inkling-mini/e06-latent-steps"
intro: "With thinking off, can we decode intermediate hop results from the core state after each pass?"
description: "With thinking off, can we decode intermediate hop results from the core state after each pass?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e06-latent-steps` · model: [TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research) · RTX PRO 6000 · transformers · BF16 · last updated 2026-11-26. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

The model is [TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research), Thinking Machines' public research checkpoint of Inkling 2 that can run a variable number of core passes N (layers 6–17 repeated N times between a 6-layer prelude and a 6-layer coda; Apache-2.0, it shares pretraining with Mini). If the loops work as hidden thinking steps (Saunshi et al. 2025 show that T loops can simulate T steps of chain of thought), the result of step ("hop") j should be readable from the hidden state, and first readable at about pass j. With thinking off, can we decode intermediate hop results from the core state after each pass?

## Setup

- Thinking off, forced with an empty thinking block and a prefilled "Final answer:"; the state is read at the position just before the answer.
- Names, from two families of our synthetic reasoning suite (multi-hop lookup, and graph paths where hop j is the node at distance j): - logit lens: the final norm and output head applied directly to the core state after pass p; - readout: the p-pass model's real next-token distribution at that position (prelude, p passes, coda). - A hop counts as decoded when the first token of the hop-j name scores highest among all names in the prompt (chance 0.084 for multi-hop, 0.092 for graph).
- Integers (variable tracking, plus arithmetic and code output): a multinomial linear probe (standardised, reduced to 256 dimensions by PCA fitted on train, because the full-width fit was too slow) predicts the last digit of the hop-j value; regularisation chosen on dev, scored on the test splits. Majority-class rates 0.13–0.21.
- Criterion fixed before looking: hop j is decodable at pass p when accuracy is at least 0.5. H1 holds if the first decodable pass rises with j by about one pass per hop.
- A positive control (decode the N = 5 model's own first answer token with the same recipe) was added after the null result, to check the probe's strength. It is post hoc.

## Hypotheses

- **H1** · refuted — With thinking off, the intermediate result of hop j can be linearly decoded from the hidden state and first becomes decodable at about pass j. Refuted under the pre-set criterion; the weak positive control (F5) means this does not show the hops are absent.

## Log

- 2026-11-23 12:13 — Protocol written with H1, on three families with thinking off.
- 2026-11-23 13:36 — Feature-extraction code written.
- 2026-11-23 14:21 — Results recorded: no hop decodable at any pass. Changes from the protocol: logit lens and real readout for names; a last-digit probe on 256 PCA dimensions for integers (arithmetic and code output added); a positive control added after the null result and labelled post hoc.
- 2026-11-23 14:22 — Verdict: H1 refuted under the pre-set criterion, with a weak probe; next step listed as stronger probes at every token position.
- 2026-11-25 13:12 — An independent review: E6's failure cannot establish that latent reasoning is absent, given its weak positive control. Recorded as F6.

## Findings

- **F1** · current — Multi-hop names are not decodable at any pass: lens 0.03–0.14 and readout 0.03–0.20 across hops 1–6 and passes 1–5, against chance 0.084 and the 0.5 bar. *(refutes H1)*
- **F2** · current — Graph path nodes are at chance and do not change with depth: lens and readout 0.04–0.105 at every pass (chance 0.092). *(refutes H1)*
- **F3** · current — Last-digit probes on intermediate integer values score mostly at or below the majority class: variable tracking 0.03–0.20, arithmetic 0.07–0.20, code output 0.05–0.18, against majority 0.13–0.21. The few cells above majority (at most 0.20 against 0.15–0.18) rest on 40–153 test items. *(refutes H1)*
- **F4** · current — The only rising trace: the real readout of hop 2's name goes from 0.10 at pass 1 to 0.20 at pass 5. It stays far below the 0.5 bar.
- **F5** · current — Post hoc positive control: the same probe recipe decodes the N = 5 model's own first answer token from the pre-answer core state at only 0.88–0.92 against a 0.84 majority class, and from the last prompt token at 0.83–0.85 (no better than majority). The recipe is weak, so F3 is weak evidence of absence. *(weakens F3, H1)*
- **F6** · current — Independent review, 2026-11-25: as thinking off is a change of distribution for this model and the positive control is weak, E6 supports "loops and thinking are complementary here", not "loops hold no latent steps". *(weakens F1, F3)*

## Conclusion

No intermediate hop result shows up linearly in the core state after any pass, by logit lens, real readout or digit probe. H1 fails its pre-set test. But the probe recipe barely beats the majority class even on the model's own answer, so this is weak evidence that the hops are absent, and strong evidence only that this recipe cannot see them. We believe, with low to moderate confidence, that the loops do not work as one readable hop per pass on these tasks with thinking off.

## Open questions

- **Q1** · open — Do stronger probes (full width, every token position, tuned lens) find hop results, and does any first appear at pass j?
- **Q2** · open — With thinking on, do loop passes hold intermediate results that the written thinking later states?

## Evidence

- Saunshi et al. 2025, "Reasoning with Latent Thoughts: On the Power of Looped Transformers" (public paper), for the loops-as-steps idea.
- These findings rest on our internal run records and analysis scripts, which are not public.
