---
title: "Early stop and a 1-pass self-drafter"
date: 2026-11-24T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "TML-d24-varloop-research"
variant: "RTX PRO 6000 · transformers · BF16"
status: "complete"
notebook_id: "inkling-mini/e13-early-stop"
intro: "Can it stop a token's passes early when more passes would not change the answer, and save compute without losing accuracy?"
description: "Can it stop a token's passes early when more passes would not change the answer, and save compute without losing accuracy?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e13-early-stop` · model: [TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research) · RTX PRO 6000 · transformers · BF16 · last updated 2026-11-24. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

A research checkpoint of Inkling 2 can run a variable number of core passes per token (here at most 3). Can it stop a token's passes early when more passes would not change the answer, and save compute without losing accuracy? And can the same model at 1 pass act as its own speculative drafter for the 3-pass model? Three parts: (a) does the core state settle across passes, and which signal predicts a safe stop; (b) early-stop arms against fixed N = 1, 2, 3 passes; (c) a 1-pass self-drafter.

## Setup

- Core = layers 6-17; layers 0-5 before it and 18-23 after it run once, so a token at N passes costs 12 + 12·N layer visits.
- Settings from an earlier sampling study: effort 0.2, temperature 1.0, a 16,384-token thinking cap then a forced end; short answers up to 256 tokens, code up to 1,024. HumanEval scored in a sandbox with no network and a 10 s limit.
- Early stop: after pass 1 and after pass 2 a token halts if its phase's signal passes a threshold. A halted token's key/value and convolution entries are copied into the deeper passes. Implemented with hooks: every forward runs 3 passes physically, and compute is counted per token.
- Phases: read (the prompt), think (inside the thinking block), act (after thinking ends).
- (a) 150 items from our question suite (not used in b) plus 40 HumanEval problems at fixed 3 passes: 190 replies, 170,091 tokens. Thresholds (loose, mid, strict per phase, as target stop rates) written down before (b).
- (b) 450 question-suite items with thinking on, and all 164 HumanEval problems. Arms N1, N2, N3; EE-TA (read at 3 passes, early stop on think and act) at loose, mid and strict; EE-ALL (read also stops, at strict) at mid and strict; EE-LENS and EE-LENS-ALL (halt on the logit lens's confidence). Two seeds for N3, EE-TA-mid, EE-ALL-strict and EE-LENS.
- Logit lens: the model's own output layers applied to an intermediate state, to read off what it would predict now.
- (c) Drafter = the same model at 1 pass, k = 4 and 8 drafts, verifier fixed 3 passes or EE-ALL-strict, standard rejection sampling, on the 190 items of (a). Greedy exactness checked on 60 items, cap 1,024.
- Checks passed before any result: never-halt, all-halt-at-1 and all-halt-at-2 give token-identical output to fixed 3, 1 and 2 passes; halted tokens' deeper slots equal their pass-1 values; the lens on the pass-3 state reproduces the logits (KL 0); the rejection sampler matches the target distribution (total variation 0.0026 at n = 200k).

## Hypotheses

- **H1** · refuted — Pre-registered: EE-TA at its middle threshold keeps at least 98% of fixed-3 accuracy and pass@1 at no more than 0.75x core compute. Refuted 2026-11-24: 96% on the question suite at 0.90x, 98% on code at 0.84x.
- **H2** · supported — Pre-registered: EE-ALL with the strict read threshold keeps at least 97%.
- **H3** · supported — Pre-registered: self-drafting at k = 4 accepts at least 2.5 tokens per verify on act tokens and at least 1.5 on think tokens.
- **H4** · refuted — The core state settles across passes, so a small change between passes signals a safe stop. Refuted 2026-11-24 by part (a).

## Log

- 2026-11-24 10:04 — Plan written before any run: early stop with at most 3 passes, the self-drafter, H1-H3.
- 2026-11-24 10:48 — Part (a) done: states do not settle; halting metric and thresholds fixed before (b).
- 2026-11-24 10:56 — Added arm EE-LENS (halt on the lens's top-1 probability) after (a) and before any (b) result, because the cheap metrics predicted poorly.
- 2026-11-24 — The first (b) launch at 96 slots ran out of GPU memory in 5 of 8 jobs; all 3-pass arms were rerun at 64 slots. Some arms and seeds were trimmed to save cost.
- 2026-11-24 12:20 — The trims were undone before any results; nothing new was added.
- 2026-11-24 14:27 — Results in. H1 refuted, H2 and H3 supported.

## Findings

- **F1** · current — The core output changes as much from pass 2 to 3 as from 1 to 2 (median relative L2 change 0.38 against 0.37); only 39% of tokens change less in the second step (read 37%, think 39%, act 60%). *(refutes H4)*
- **F2** · current — The logit lens after pass 1 already agrees with the final top-1 on 0.91 of think tokens and 0.99 of act tokens, but only 0.77 of read (prompt) tokens.
- **F3** · current — Cheap change signals barely predict a safe stop: AUROC 0.57-0.71 for the pass-1 cosine change, and the pass-2 relative change is inverted (0.32-0.43). *(refutes H4)*
- **F4** · current — The lens's own confidence predicts a safe stop well (AUROC 0.84-0.99 by phase), but each check costs a run of the last six layers and the output head.
- **F5** · current — EE-TA-mid keeps 0.962 of N3's question-suite accuracy [0.946, 0.977] at 0.902x core compute, and 0.977 of its pass@1 [0.942, 1.013] at 0.840x. *(refutes H1)*
- **F6** · current — EE-ALL-strict keeps 0.983 on the question suite [0.971, 0.993] and 1.003 on code [0.978, 1.028], over 2 seeds, but saves little: 0.942x and 0.878x core compute. *(supports H2)*
- **F7** · current — EE-LENS keeps 0.978 on the question suite and 1.000 on code, but its checks plus longer thinking cost 1.085x and 0.973x of N3's core compute. *(depends on F4)*
- **F8** · current — Every early-stop arm thinks longer than N3 on the question suite (552-754 thinking tokens against 509), which eats most of its 1.12-1.45x per-token saving.
- **F9** · current — Fixed N = 2 beats every early-stop arm on the question suite: 0.980 of N3 [0.964, 0.993] at 0.742x core compute. On code it keeps 0.955 at 0.690x, and some early-stop arms do slightly better there with overlapping confidence intervals.
- **F10** · current — The model at 1 pass predicts its own 3-pass token 92% of the time as a drafter (acceptance 0.918 at k = 4 with the N3 verifier): 3.21 accepted drafts per verify on think tokens and 3.85 on act tokens. *(supports H3)*
- **F11** · current — As a speed lever the self-drafter is weak: each draft costs half a 3-pass token, so the modelled speed-up at k = 4 is 1.41x if decode is memory-bound (1.61x if the verify reuses the draft's first layers) and 1.00x once MoE expert traffic is counted.
- **F12** · current — An early-stop verifier lowers the speculative gain: 1.23x against 1.41x at k = 4 (memory-bound model).
- **F13** · current — Speculative greedy output is token-identical to plain greedy N3 on 12/60 (k = 4) and 11/60 (k = 8) items; 96 of 97 first divergences sit at a logit margin of 0.30 or less, so the gap is BF16 block numerics, not the acceptance rule.
- **F14** · current — Sampled accuracy with speculation matches plain decoding within noise: question suite 0.987 and 0.973 against plain 0.973, code 0.925 and 0.950 against 0.925.

## Ruled out

- **R1** · ruled-out — Per-token early stop as a compute lever on this checkpoint: it keeps accuracy but saves at most about 10-25%, less than fixed N = 2 on the question suite. *(depends on F8, F9)*
- **R2** · ruled-out — Cheap pass-to-pass change metrics as halting signals. *(depends on F3)*
- **R3** · ruled-out — The 1-pass self-drafter as the main speed lever; a cheap trained drafter is the better route. *(depends on F11)*

## Conclusion

The checkpoint's core state does not settle across passes, so "stop when it stops changing" has nothing to work with. Early stopping keeps accuracy (H2 holds) but the model then thinks longer, so the saving is small, and plain N = 2 is the better trade on the question suite. Only the lens's own confidence is a good halting signal, and it is not cheap. The 1-pass model is a near-perfect guesser of the 3-pass token but too costly to be a useful drafter. Fairly sure of the direction (450 + 164 items, two seeds on the key arms, confidence intervals about 2-3 points); the speed-ups are modelled, not measured.

## Open questions

- **Q1** · open — Can a small learned probe that imitates the lens confidence give a cheap halting signal with EE-LENS's accuracy?
- **Q2** · open — Would a checkpoint trained to switch depth mid-sequence avoid the longer thinking under early stop?

## Evidence

- None public. Findings rest on our internal measurement records, which are not public.
