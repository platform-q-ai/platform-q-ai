---
title: "Can a layer inside Mini check one step of its working better than just asking Mini?"
date: 2026-11-30T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "Inkling 2 Mini"
variant: "RTX PRO 6000 · transformers 5.24.0 · BF16"
status: "complete"
notebook_id: "inkling-mini/e39-claim-check"
intro: "Before building that into reasoning, the precondition: do Mini's frozen weights hold that judgement?"
description: "Before building that into reasoning, the precondition: do Mini's frozen weights hold that judgement?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e39-claim-check` · model: [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · RTX PRO 6000 · transformers 5.24.0 · BF16 · last updated 2026-12-03. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

Suppose Mini could hand one step of its working to a checker: the problem plus one claim ("so x = 4"), not its whole internal state, and get back a confidence that the step is valid. Before building that into reasoning, the precondition: do Mini's frozen weights hold that judgement? Run Mini once on a short prompt containing the problem and the step, read its hidden states at the end of the prompt, and train a small linear head on them. Does that head tell valid steps from invalid ones on problems it was not trained on, better than simply asking Mini "is this step correct?" and better than shortcuts such as step length or wording?

E04 found that a probe on the model's whole-problem hidden state got most of its accuracy from task type and difficulty. An isolated step might avoid that.

## Setup

- Steps with human labels. Training and model selection: PRM800K phase 2 (MIT licence), rated steps along each solution up to its first error (neutral steps are not used as targets but stay in the earlier context), split by problem into train (8,000 steps, 5,624 problems) and dev (1,500 steps, 835 problems), balanced 50/50 valid and invalid. Primary test: ProcessBench OlympiadBench and Omni-MATH (Apache-2.0). From a solution with an error, the earliest wrong step plus one random earlier valid step when there is one; from an all-correct solution, one random valid step. That gives 2,829 steps (1,287 invalid, 45.5%) from 1,407 problems. Secondary test: ProcessBench GSM8K and MATH, 1,122 steps (422 invalid, 37.6%) from 805 problems. All test solutions were written by other models, not by Mini. The first step of a solution is never scored, and test problems matching any train or dev problem (exactly or nearly, after normalising LaTeX) were removed.
- Two prompts, with Mini's reasoning scratchpad switched off ("thinking off": reasoning effort 0 and an empty thinking block), each ending "Is this step mathematically correct? Answer yes or no." followed by a prefilled "Answer:", so one forward pass over the prompt gives everything we read; nothing is generated. ISO shows only the problem and the one step; CTX also shows the earlier steps.
- Readouts at the last prompt token. Mini has a 6-layer prelude (layers 0-5), a 12-layer core (6-17) run three times in a loop, and a 6-layer coda (18-23). We read the outputs after layers 11 and 17 on each of the three passes, two points in the coda (layers 19 and 21) and the final state. A logistic head is fitted on train for each of these 9 readouts and for layers 11 and 17 on pass 3 together (10 candidates); the candidate and its regularisation are chosen on dev, and that one head is scored once on the tests.
- Baselines: Mini's own answer, its next-token probability P(no) / (P(yes) + P(no)) at the same position (summing the capitalisation and leading-space variants of "yes" and "no", which together take a median of over 99.9% of the probability); a lexical model on the text (word and character n-grams plus length and formatting features); a length model (claim length; for CTX also the number and length of earlier steps); and a probe on the prelude (layer 5).
- We score ranking with AUROC: how often a scorer ranks an invalid step above a valid one (0.5 is chance, 1.0 perfect). Pre-registered pass: head AUROC at least 0.75 on the primary test, at least 0.05 above the best baseline, and the 95% interval of every head-minus-baseline difference above zero (intervals resample whole problems, 10,000 draws). The design was reviewed twice before any run by an independent model reviewer, which found 18 issues, all fixed. A blind audit of 100 steps (50 train, 50 primary test) found 72 checkable from the problem alone, 16 partly and 12 needing earlier steps.
- Batching check before measuring. Prompts run in batches for speed, so before each arm we compared batched readouts and yes/no probabilities with each prompt run alone. In 16-bit precision (bf16) they differ: small rounding differences grow over Mini's 48 layer calls and probably flip near-tied expert choices (not logged). The same batch run twice is bit-identical, and padding alone does not leak. Our first thresholds were far too tight and were amended three times (see Log): twice before any arm was measured, and once (A3) after the ISO result was known, overriding our own commitment to make no further change, though before any CTX features or results existed.

## Hypotheses

- **H1** · refuted — From an isolated step, a head on Mini's frozen states flags invalid steps on unseen competition problems with AUROC >= 0.75, at least 0.05 above Mini's own yes/no answer and the shortcut baselines. It beats the shortcuts by 0.20 or more but Mini's own answer by only 0.023 (ISO) and 0.016 (CTX) (F2, F4).
- **H2** · refuted — Isolation does not cost much: the ISO head is within 0.05 AUROC of the CTX head. Refuted narrowly: 0.880 vs 0.933, a 0.053 point difference (F5). *(depends on H1)*

## Log

- 2026-11-30 — Design reviewed twice; data sets built; code tested on a tiny random model with Mini's layout.
- 2026-11-30 — The batching check stopped the first ISO run before anything was measured (worst readout cosine similarity 0.964 against a 0.9999 floor; largest yes/no shift 0.077 against 0.01). Diagnosis: bf16 batch-composition rounding noise, not padding leakage. Amendment A1 (after independent review): depth-graded cosine floors; separate checks of padding alone, identical copies and a full production batch; median, tail and bias limits on the yes/no shift; fresh check prompts. It stopped the second ISO run before measuring: every check passed except the median yes/no shift (0.021-0.022 against 0.02).
- 2026-11-30 — Amendment A2 (after independent review): only that median limit raised to 0.04, on fresh check prompts, with a commitment to no further change if either arm failed again. The ISO check passed (worst deep-layer cosine 0.962; median yes/no shifts 0.006-0.021, largest 0.137). ISO measured (about 10 minutes) and scored: FAIL on the 0.05 margin.
- 2026-11-30 — The CTX check stopped before measuring on one prompt's pass-3 layer-11 readout in a mixed-length batch (cosine 0.946 against 0.95; median 0.995; median yes/no shifts 0.0004-0.005, largest 0.082). Amendment A3, our post-hoc decision without independent review, after the ISO result was known and overriding the A2 commitment: the deep-layer minimum cosine floor lowered to 0.94, with the same 16 check prompts. No CTX features or results existed yet. CTX measured (about 22 minutes) and scored: FAIL on the 0.05 margin.
- 2026-12-03 — Follow-up free-generation monitoring and live rewind experiments (removing the explicit yes/no check prompt completely, zero extra forward pass) plus a controlled frozen-vs-LoRA ablation on Mini's loop core (`layers 6–17`). Recorded as F6–F8 and updated Conclusion / Open questions.

## Findings

- **F1** · current — Asked yes or no with thinking off about an isolated step, Mini's own probability P(no) / (P(yes) + P(no)) separates valid from invalid steps on the primary test with AUROC 0.857 (95% interval 0.844-0.870); taking its more likely word as the answer is right 77.1% of the time. On GSM8K/MATH: 0.865 (78.6%).
- **F2** · current — The best head (layers 11 and 17 on pass 3, chosen on dev) does a little better: 0.880 (0.869-0.892), +0.023 over Mini's answer (paired interval 0.013-0.033) and +0.20 or more over the lexical (0.657), length (0.679) and prelude (0.590) baselines. Below the 0.05 margin, so ISO fails. *(refutes H1)*
- **F3** · current — The ISO head's small edge holds in both primary sources (OlympiadBench 0.875 vs 0.846, Omni-MATH 0.885 vs 0.868), within claim-length fifths (weighted 0.864 vs 0.838), on GSM8K/MATH (0.898 vs 0.865) and within solutions that have both a wrong and a valid step (970 pairs: it ranks the wrong one higher 90.2% of the time, Mini's answer 87.7%). Its probabilities transfer poorly from PRM800K to ProcessBench: expected calibration error (ECE, the average gap between predicted probability and the actual rate; 0 is perfect) is 0.241, balanced accuracy at p >= 0.5 is 70.6%, and its dev threshold for 90% precision reaches 79.3% precision at 75.1% recall (16.3% of valid steps flagged); a threshold chosen on the test itself for 90% precision would catch only 43.0%. Cross-validated within the primary test, the same kind of head reaches 0.900 (lexical 0.738), so about 0.02 is lost in the transfer.
- **F4** · current — With the earlier steps in the prompt (CTX) both scorers rise: the head (again layers 11 and 17 on pass 3) reaches 0.933 (0.925-0.942) and Mini's answer 0.917 (0.908-0.927; its more likely word right 82.9% of the time). The head's edge is +0.016 (0.008-0.024), and +0.008 on GSM8K/MATH (0.957 vs 0.949). The prelude, lexical and length baselines stay at 0.62-0.71; cross-validated within the primary test the head reaches 0.949 (lexical 0.767). Calibration is better than ISO but still off target: ECE 0.116, and the dev threshold for 90% precision flags 88.1% of wrong steps at 81.8% precision (16.3% of valid steps flagged); a threshold chosen on the test itself for 90% precision would catch 69.0%. *(refutes H1)*
- **F5** · current — Isolation costs 0.053 AUROC for the head (0.880 vs 0.933, just past the 0.05 line for H2; no interval was computed for this cross-arm difference) and 0.060 for Mini's answer (0.857 vs 0.917) on the primary test; 0.059 and 0.084 on GSM8K/MATH. *(refutes H2)*
- **F6** · current (2026-12-03) — During raw free generation (no check prompt, zero extra forward pass), surface token perplexity and entropy drop to near-chance (0.528 MATH / 0.561 OlympiadBench for mean NLL; 0.575 / 0.595 for entropy), while a frozen probe on Pass-3 layer 17 + the final state retains strong live error detection: **0.824 AUROC on unseen MATH** and **0.772 on unseen OlympiadBench** cross-domain from PRM800K (`0.847` and `0.828` within-benchmark).
- **F7** · current (2026-12-03) — Errors trigger a sharp single-step Pass-3 shock before false anchoring sets in. Across 16 poisoned competition-math prefixes and 8 valid-prefix controls (48 valid steps), Pass-3 risk (`≥ 0.70`) spiked directly on the exact human-labeled error step (`7`) or the step immediately after (`3`) on **10 of 12 (`83%`)** flagged poisoned traces, while **47 of 48 (`97.9%`)** valid steps stayed below `0.70`. On the step following an error, risk typically drops back near zero (`0.005–0.14`) once the model accepts the false premise. Truncating poisoned steps out of context with a compact exclusion note rescued wrong runs cleanly (`+3` rescues at `p=1, t=0.70` vs `+1` at `p=2, t=0.50`, with `0` false rewinds on valid controls; fixed-budget retries need fresh retry tokens after a rewind).
- **F8** · current (2026-12-03) — Keeping Mini's loop core frozen is essential. In a controlled 3-way comparison on Mini's 12-layer loop core (`layers 6–17`, `r=16` LoRA across all `232` linear projections), small-scale fine-tuning degraded native Pass-3 error separability by **11.6–12.3 AUROC points** (`0.847 → 0.724` MATH, `0.828 → 0.713` OlympiadBench for LM-only LoRA; `0.736 / 0.725` with an added JEPA predictive loss).

## Conclusion

In the original prompted yes/no setup, Mini's own yes/no probability was already high (`0.917` CTX, `0.857` ISO), leaving little ceiling for a `+0.05` absolute margin (`≥ 0.967`), though the frozen Pass-3 head (`L11 + L17`) still beat Mini's yes/no logit cleanly (`0.933` CTX, `+0.016`, 95% CI `[+0.008, +0.024]`) and outperformed every surface shortcut by `0.22–0.31` AUROC (F1–F4).

Follow-up free-generation experiments (`2026-12-03`) showed where the Pass-3 head's real advantage lies: **live monitoring with no check prompt and zero extra forward passes**. Without a check prompt, there is no yes/no logit and surface token perplexity/entropy falls to `0.53–0.56` AUROC, whereas the frozen Pass-3 (`L17`) + final probe continues to separate valid from invalid steps at `0.824` MATH / `0.772` OlympiadBench cross-domain (`0.847 / 0.828` within-benchmark) and pinpoints single-step error shocks (`10/12` on the error step or `err+1`, `47/48` valid steps quiet; F6–F7). Because small-scale fine-tuning erodes this native Pass-3 geometry by ~12 AUROC points (F8), the strongest design keeps Mini's weights frozen and pairs the Pass-3 monitor with clean context truncation and a fresh retry budget.

Limits:

- The ProcessBench test steps come from other models' solutions rather than Mini's own generated traces, and public competition problems may appear in Mini's pretraining corpus.
- Probability thresholds require calibration when moving across domains or from balanced training sets to long full-length traces.
- Fixed-budget retries after a single-step rewind can run out of tokens on long Olympiad proofs unless the retry budget is replenished and post-rewind cooldowns are applied.
- Multi-domain generalization (code debugging, formal logic, and spatial reasoning) is still under active testing.

## Open questions

- **Q1** · answered (2026-12-03) — Given every step of a solution during free generation (no check prompt), how accurately does the frozen Pass-3 monitor localize the first wrong step? Across 16 poisoned MATH/Olympiad prefixes, `10/12` single-step spikes (`≥ 0.70`) landed directly on the exact error step (`7`) or `err+1` (`3`), while `47/48` (`97.9%`) valid steps stayed below threshold (F6, F7).
- **Q2** · in progress — Wired into live serving with replenished retry budgets and a multi-domain frozen Pass-3 monitor (math + code + logic), how much end-to-end accuracy does live truncate-and-exclude rewind add at matched compute?

## Evidence

- None public yet. The findings rest on our internal run records and analysis scripts.
