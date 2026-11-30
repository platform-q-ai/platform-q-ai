---
title: "At which layer does Mini's readout position take in the answer?"
date: 2026-11-29T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "Inkling 2 Mini"
variant: "RTX PRO 6000 · transformers · BF16"
status: "complete"
notebook_id: "inkling-mini/e33-layer-swap-map"
intro: "Along all 48 layer runs (prelude 0-5, passes 1-3 of layers 6-17, coda 18-23), when does P-1 start to carry what decides the first answer token, and when do earlier positions stop mattering?"
description: "Along all 48 layer runs (prelude 0-5, passes 1-3 of layers 6-17, coda 18-23), when does P-1 start to carry what decides the first answer token, and when do earlier positions stop mattering?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e33-layer-swap-map` · model: [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · RTX PRO 6000 · transformers · BF16 · last updated 2026-11-29. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

E32 found that at the end of pass 3 the readout position (P-1, the last prompt token) carries the first answer token of a sum about half the time, and that the carry sits in the state after layer 17. Along all 48 layer runs (prelude 0-5, passes 1-3 of layers 6-17, coda 18-23), when does P-1 start to carry what decides the first answer token, and when do earlier positions stop mattering? And for facts (country → capital, element → symbol), is that decided in pass 3 as for sums, or only in the coda, as an earlier lens reading of ours (not yet published) suggested?

## Setup

- Design: a written design, revised once after an independent model review whose points were all adopted, then an implementation plan, amended four times and independently reviewed over several rounds before the full run.
- Token-aligned recipient/donor pairs with the same P-1 token (`<|content_text|>`), swapped inside one batch so each row is the other's donor. After layer run r the donor's state at P-1 goes into the recipient and the rest of the recipient's forward runs.
- Arms at every r: F(r), the whole P-1 frontier (every tensor at P-1 computed by run r and read later: running hidden, stored blocks, the note crossing passes, the prelude), and H(r), the running hidden only (read at block ends only: it is a partial sum inside a block).
- Families: sums = E32's validation cohort exactly (1,530 valid directed rows, arithmetic 1,032 + variables 498); facts = capital (396 valid rows, 17 entity groups) and element (436 rows, 12 groups), two templates each; E29's 35 non-boolean pairs as an anchor.
- Layer runs are numbered 1-48 in forward order (prelude 1-6, pass 1 7-18, pass 2 19-30, pass 3 31-42, coda 43-48), so run 42 is layer 17 of pass 3 and run 43 is the coda's first layer, layer 18. d50 (d90) is the first layer run at which the transfer rate reaches 0.5 (0.9); "sustained" means it stays at or above that level from then on. "A3B3" is the swap of both pass-3 parts E32 swapped: A3 = block 6-11 of pass 3, B3 = the state after layer 17 of pass 3.
- Measure: top-1 transfer rate (the donor's first answer token wins), macro-averaged over donor answer tokens (facts: over entities), with units bootstrapped (sums: connected components of both edit sets; facts: entity groups), 1,000 draws.
- Checks that had to pass before results counted: environment and revision pins, an exactness check on the forked forward, a null control, an exact hook reference against E32's split forward on every anchor arm, and row-by-row replication of E32 on decisive rows (checked on the smoke runs and again on the full run).
- Four smoke runs (the second failed the replication check on a too-strict all-rows rule; the third passed every check but was projected to exceed the GPU-time cap set in advance, which was then raised), then the full run 13:09-13:31 (1,434 GPU seconds).

## Hypotheses

- **H1** · supported — For sums, P-1 takes in the answer in the second half of pass 3: F low through the end of pass 2 and through layer 11 of pass 3, high at the end of pass 3, d50 in runs 31-42.
- **H2** · supported — The coda stops reading earlier positions within its first three layers (d90 sustained at or before run 45).
- **H3** · supported — Facts transfer only in the coda: F(42) low and d50 at run 43 or later.
- **H4** · supported — At the end of pass 3 the carry for sums is in the running hidden: H(42) equals F(42) within the interval.

## Log

- 2026-11-29 06:47 — Smoke 1: every gate passed at the smoke scale; cross-row layout noise up to 3 logits measured.
- 2026-11-29 11:48 — Smoke 2 failed the replication check (A3B3 all-row agreement with E32 0.9375 < 0.95, on near-tie rows). The plan was amended: agreement of at least 0.99 on decisive rows (E32's probability for the right answer ≥ 0.9, at least 0.6 of the rows) and at least 0.85 on all rows.
- 2026-11-29 12:47 — An independent review found that the replication check would pass even if the A part were dropped; two further amendments replaced that statistical check with an exact anchor reference against E32's split forward, now required. Smoke 3 passed every check but was projected over the GPU-time cap.
- 2026-11-29 13:09 — GPU-time cap raised. Smoke 4 passed within it; full run launched.
- 2026-11-29 13:31 — Run complete, evidence verified. All checks passed, including the final replication check. Analysis run on the verified output.

## Findings

- **F1** · current — For sums the step is a single layer: the last core layer of pass 3. Pooled F(r) at P-1 is at most 0.005 at every run up to 41 (end of pass 2: 0.000; layer 16 of pass 3: 0.005) and 0.544 at run 42 (layer 17, pass 3). First and sustained d50 are both run 42 in every bootstrap draw. Arithmetic 0.004 → 0.541, variables 0.028 → 0.836. So until layer 17 of pass 3 runs, the recipient's earlier positions override whatever the donor's P-1 column holds; layer 17 is where P-1 reads the answer in. *(supports H1)*
- **F2** · current — The coda finishes the job within two layers. F(43) = 0.544 (layer 18 adds nothing), F(44) = 0.999 (layer 19), 1.000 from run 47. d90 sustained = run 44 in every draw. After layer 19, P-1 needs nothing more from earlier positions; the half of sums not carried by the end of pass 3 is read in by layer 19. *(supports H2)*
- **F3** · current — Facts are not at P-1 at all by the end of pass 3. F(42) = 0.000 for capital and element, [0.000, 0.000], every leave-one-group-out fit the same. Capital: F(43) = 0.887, F(44) = 1.000 (d50 sustained run 43); element: F(43) = 0.018, F(44) = 1.000 (run 44); both families and the pool match the facts-in-the-coda outcome set before the run. With F(42) at zero there is no "other" mass, so the in-kind share (an earlier, not yet published lens reading that pass 3 ranks the right kind of answer) is not measurable here. *(supports H3)*
- **F4** · current — At the end of pass 3 the sums carry is all in the running hidden: F(42) - H(42) is equivalent to zero (arithmetic net +0.003, variables +0.004; label "equivalent"), as E32 F2 found. In the coda the hidden alone is not enough right after a block boundary (H(43) = 0.014 arithmetic, 0.000 variables, against F 0.54 and 0.84), as the design said it would be: H after layer 18 holds one layer's output. *(supports H4)*
- **F5** · current — The run replicates E32 row by row. Against E32's validation rows: A3B3 top-1 agreement 0.999 on the 1,115 decisive rows and 0.975 on all 1,530 valid rows, macro 0.544 vs E32's 0.537 on the same keys (E32 reported 0.536); B (H42) 0.999 / 0.969, 0.542 vs 0.530; A alone 0.000 as in E32. On E29's 35 original non-boolean pairs, A3B3 transfers 26/35 top-1 (E29 25, E32 27); on the 30 of those pairs that are also valid in this run, 24 of 30 (E32: 31 pairs).
- **F6** · current — Batch layout moves logits but not these steps. Rows recomputed without their batch partners agree on top-1 with the batched rows 0.987 on average (minimum 0.714 on one of 60 batches; median max |Δ logit| 3.0). That noise is small against a 0.005 → 0.54 step but bounds any difference of a few points between arms.

## Ruled out

- **R1** · ruled-out — That passes 1 and 2 build up the answer at the readout position step by step, or already decide it. Pooled F is 0.000 at the end of passes 1 and 2 and at most 0.005 anywhere before layer 17 of pass 3 (variables alone at most 0.028), as F1 shows. This is about P-1 only; passes 1 and 2 may still do the work at earlier positions.
- **R2** · ruled-out — That pass 3 holds the fact at P-1 and the coda only reads it out, as F3 shows.

## Conclusion

The readout position stays empty of the answer until the very end of the loop. For a sum, the answer arrives at P-1 in one layer, layer 17 of the third pass, and for about half the sums it is complete there; the coda's layer 19 brings in the rest. For a fact it does not arrive in the loop at all: the coda's first or second layer reads it in. Everything the three passes do before that layer, they do somewhere other than the readout position. So questions about what the loop adds have to be asked at earlier positions, or at layer 17 of each pass. The swap shows where P-1 becomes sufficient, not where the value is computed. Layer 17 may only gather an answer that earlier positions already hold.

## Open questions

- **Q1** · open — At which positions and layers do passes 1 and 2 hold the operands or the sum? A swap at the operand positions, at the same 48 runs, would show where the answer is computed before layer 17 of pass 3 gathers it.
- **Q2** · open — Is layer 17's gather pass-specific? Does layer 17 in passes 1 and 2 already gather a partial answer that the pass restart then discards (F at runs 18 and 30 is 0.000, but those swap the stored note, not what layer 17 read)?
- **Q3** · open — Why does a capital arrive at layer 18 and an element symbol at layer 19?

## Evidence

- None public yet. The findings rest on our internal run records.
