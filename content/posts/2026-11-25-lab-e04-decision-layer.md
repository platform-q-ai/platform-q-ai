---
title: "Per-pass decision layer (E4, E4b)"
date: 2026-11-25T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "TML-d24-varloop-research"
variant: "RTX PRO 6000 · transformers · BF16"
status: "complete"
notebook_id: "inkling-mini/e04-decision-layer"
intro: "Can a linear probe on the hidden state after each core pass predict whether the model's final answer will be correct, before any answer token is written?"
description: "Can a linear probe on the hidden state after each core pass predict whether the model's final answer will be correct, before any answer token is written?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e04-decision-layer` · model: [TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research) · RTX PRO 6000 · transformers · BF16 · last updated 2026-12-03. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

The model is [TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research), Thinking Machines' public research checkpoint of Inkling 2 that can run a variable number of core passes N (layers 6–17 repeated N times between a 6-layer prelude and a 6-layer coda; Apache-2.0, it shares pretraining with Mini). Can a linear probe on the hidden state after each core pass predict whether the model's final answer will be correct, before any answer token is written? Is it calibrated at every pass, including the under-trained passes 4 and 5? And (E4b) do Inkling 2 Mini's early passes give usable answers if read out through the coda?

## Setup

- Items: 5,924 items from our synthetic reasoning suite (six families: multi-hop lookup, variable tracking, graph paths, arithmetic, chains of negations, code output; plus controls). Splits: train 2,280, dev 756, test 800, held-out template 1,128, held-out difficulty (k = 5 and 12 steps) 960. Scores are on the pooled test splits (2,888 items) unless stated.
- Label at pass p: whether the model at N = p gets the thinking-off answer right (vLLM, NVFP4, greedy; thinking off is forced with an empty thinking block and a prefilled "Final answer:", and the first line is scored).
- Features: hidden states from transformers 5.24 with the weights dequantised to BF16, read at two positions: the last prompt token (as planned) and the position after the "Final answer:" prefill (the pre-answer position, added during analysis). States read: the prelude output, the core output after each pass, and the final normed state.
- Probes: one logistic probe per pass, plus one probe shared across passes. Fitted on train, chosen on dev, scored once on test.
- Baselines (added during analysis): the prelude state, item metadata (family, difficulty, template), and the model's own answer probability (E3).
- Metrics: AUROC (how well the probe ranks right answers above wrong ones; 0.5 is chance), AUROC within a family, expected calibration error (ECE: average gap between predicted and actual accuracy; 0 is perfect), and coverage at 95% precision.
- Numerics check: how often vLLM and transformers agree on the first thinking-off answer token, per N.
- E4b: Inkling 2 Mini's passes 1–3 read out early (the pass-p state run through the coda), compared with the variable-pass model's real answers at N = p; and probes on Mini's per-pass core state.

## Hypotheses

- **H1** · mixed — A per-pass linear probe at the last prompt token predicts final correctness on held-out data with AUROC ≥ 0.85 and ECE ≤ 0.05 at every pass, including 4–5. AUROC holds everywhere; ECE misses at N = 5 at the planned position (0.054) and holds at every pass at the pre-answer position.
- **H2** · supported — A single probe shared across passes is worse calibrated at N = 4–5 than at N = 3. The effect is small.

## Log

- 2026-11-23 12:13 — Protocol written with H1 and H2, for E4 and E4b.
- 2026-11-23 13:36 — Probe and feature-extraction code written.
- 2026-11-23 13:58 — The passes-by-thinking grid (E2) scored, giving the thinking-off correctness labels.
- 2026-11-23 14:21 — E4 and E4b results recorded, with the changes made during analysis: the pre-answer position and the three baselines added; labels from vLLM, features from transformers.
- 2026-11-23 14:22 — Verdict: H1 mostly supported, with the caveat that item metadata alone comes close.
- 2026-11-24 00:05 — A later check (E2d) found that greedy decoding with a short thinking cap distorts some results; the probe results were judged low risk, as their labels are thinking-off and involve no thinking cap.
- 2026-11-25 13:12 — An independent review: high pooled AUROC is largely explained by task and difficulty, and a good correctness probe does not make a good router. Recorded as F12.

## Findings

- **F1** · current — At the pre-answer position the per-pass core probe reaches AUROC 0.911–0.932 and ECE 0.020–0.042 at N = 1–5 (N = 3: 0.925 / 0.020; N = 5: 0.932 / 0.028). *(supports H1)*
- **F2** · current — At the planned position, the last prompt token, the core probe reaches AUROC 0.885–0.900 and ECE 0.027–0.054; N = 5 (0.054) misses the 0.05 target. *(weakens H1)*
- **F3** · current — The pre-answer probe holds up on held-out data: AUROC 0.900–0.940 on the held-out template and 0.850–0.882 on held-out difficulty. *(supports H1)*
- **F4** · current — Item metadata alone (family, difficulty, template) reaches AUROC 0.893–0.916, close to the probes. Within a family the pre-answer probes score 0.852–0.894 against metadata's 0.777–0.814, so the hidden state adds real but smaller signal. *(weakens H1)*
- **F5** · current — The model's own answer probability is a poor correctness signal with thinking off: AUROC 0.572–0.658, ECE 0.486–0.507.
- **F6** · current — The shared probe's ECE is 0.026, 0.019, 0.031, 0.040 and 0.038 at N = 1–5 (AUROC 0.897–0.908), so it is slightly worse calibrated at N = 4–5 than at N = 3. Per-pass ECE at the same position is 0.034–0.054. *(supports H2)*
- **F7** · current — The prelude state alone reaches AUROC 0.840–0.870, but only 0.687–0.813 on the held-out template; the core passes add most where templates are new.
- **F8** · current — Coverage at 95% precision is small: 0.11–0.17 of items for the pre-answer core probe (achieved precision 0.90–0.96).
- **F9** · current — vLLM (NVFP4) and transformers (BF16) agree on the first thinking-off answer token 94.6–95.3% of the time across N, so labels and features come from slightly different numerics.
- **F10** · current — E4b: Mini's early-exit first-answer-token accuracy at passes 1–3 is 0.710, 0.729 and 0.786, against 0.748, 0.772 and 0.786 for the variable-pass model's real first token at N = p. Mini's early passes read out a little worse; at pass 3 they are equal.
- **F11** · current — E4b: probes on Mini's per-pass core state predict Mini's own pass-p first token with AUROC 0.894, 0.823 and 0.841 (ECE 0.050, 0.092, 0.042), and the variable-pass model's N = p answer with AUROC 0.887, 0.869 and 0.863.
- **F12** · current — Independent review, 2026-11-25: being right before the answer is not the same as benefiting from another pass, and much of the pooled AUROC is task and difficulty. The probes are a correctness signal, not evidence that they can pick a pass count. *(weakens F1)*

## Ruled out

- **R1** · ruled-out — The model's own answer probability as the decision layer for thinking-off answers: it is barely above chance (F5). *(depends on F5)*

## Conclusion

A linear probe on any core pass predicts thinking-off correctness well (AUROC about 0.91–0.93 at the pre-answer position) and is calibrated at every pass, including 4 and 5: calibration does not break down on the under-trained passes. But most of that AUROC comes from knowing the task family and difficulty, and the probes cover only about 15% of items at 95% precision. Confidence is fairly high in the numbers and moderate in their use: they come from thinking-off labels only, mixed numerics and greedy decoding. Inkling 2 Mini's early passes read out almost as well as the variable-pass model's at the same depth.

## Open questions

- **Q1** · answered — Does a good correctness probe give a good per-request router? No; see E5.
- **Q2** · open — Do the probes hold with labels and features from one engine, and with thinking on, temperature 1.0 sampling and a 16k cap?
- **Q3** · answered (2026-12-03) — Can a probe on Mini's pass-3 hidden states detect reasoning errors on real competition problems? Yes: on frozen Inkling 2 Mini, a Pass-3 probe reaches 0.933 AUROC on prompted step checks and retains 0.824 MATH / 0.772 OlympiadBench AUROC (`0.847 / 0.828` within-benchmark) during raw free generation with no check prompt, where surface token perplexity drops to 0.53–0.56. See [E39](/posts/2026-11-30-lab-e39-claim-check.html) and [How Inkling 2 Mini works](/pages/model-inkling-2-mini.html).

## Evidence

- These findings rest on our internal run records and analysis scripts, which are not public.
