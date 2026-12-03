---
title: "Can blind readers find the step where Mini's wrong reasoning breaks, and does fixing it help?"
date: 2026-11-30T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "Inkling 2 Mini"
variant: "RTX PRO 6000 · vLLM · FP8 KV cache"
status: "complete"
notebook_id: "inkling-mini/e37-step-bracket"
intro: "When Mini gets a hard math problem wrong, is there one identifiable step where the reasoning breaks?"
description: "When Mini gets a hard math problem wrong, is there one identifiable step where the reasoning breaks?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e37-step-bracket` · model: [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · RTX PRO 6000 · vLLM · FP8 KV cache · last updated 2026-12-03. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

When Mini gets a hard math problem wrong, is there one identifiable step where the reasoning breaks? Can cold readers who are not told the outcome of later samples find it? Does resampling from just before that step (cut A) give a much higher right-rate than resampling from just after it (cut B)? And does a minimal one-claim repair of the step beat both the original continuation and a sham rewording? If so, the method would produce step-level repair pairs for a planned training data collection.

## Setup

- Problems: p06, p08 and p09, three problems from MathArena Apex 2025 (hard 2025 competition problems; see E18), asked with MathArena's own prompt. The last `\boxed` answer is graded by exact value. This page gives scores and short descriptions of the errors only, no problem text or answers.
- Sampling: reasoning effort 0.99 (near the top of the model's effort setting). Thinking budget: from 87,381 thinking tokens the server pushes the model, more and more strongly, to stop thinking, and at 174,762 thinking tokens a hard cap closes thinking. A resampled continuation counts the thinking already in its prefix towards this budget.
- Terms: the "parents" are the original full attempts, 16 per problem, from which all later samples branch. A trace is labelled `<problem>-s<attempt>`, so p08-s13 is attempt 13 on problem p08. For a nominated error passage, cut A is the point just before it and cut B the point just after it; V(A) and V(B) are the right-rates of fresh continuations sampled from those points.
- Stages: - Phase 1, parents: 16 fresh attempts per problem (48 in all). - Phase 2, restart check: every parent still thinking at 30,000 thinking tokens was restarted from that point once, without looking at outcomes, to check that restarting by itself neither helps nor harms. - Phase 3, blind reading: two independent model readers, each in a fresh sandboxed session, read every wrong parent under an anonymous label, given the problem, its official answer and the thinking split into paragraphs, and each nominated the passage where the first unrepaired error appears. The two nominations became one span by a fixed rule: overlapping passages were merged (or intersected if the merge exceeded 1,500 tokens); for different passages, the shorter, then the earlier, was used; if only one reader marked an error, theirs was used. A span is usable if it covers at most 1,500 tokens of whole paragraphs. - Phase 4, bracket test: 24 continuations from cut A and 24 from cut B on each selected trace. - Phase 5, repair test: from the nominated step, three arms of 24 continuations each: Repair (the prefix up to the step, with the one wrong claim corrected in place), Sham (the same prefix with a reworded passage that keeps the error) and Original (fresh continuations from just after the original step, i.e. cut B).
- Bracket rule, fixed before Phase 4 ran: a local loss needs V(A) - V(B) of at least 0.30 and a one-sided Fisher test at Holm-corrected p < 0.05 over the three selected traces, with every failed or missing run counted against the claim.
- Selection for Phase 4, fixed in advance: cut A at 20,000 thinking tokens or later; for p06, a checker-approved quote before cut A showing that the trace had already got past the problem's known early misreading (so the test is about a later slip); and a blinded check that the passage holds a single wrong claim that can be replaced in place. One trace per problem; if a problem had no candidate, a second trace from another problem took its place.
- The design and the code for every phase were reviewed by an independent model reviewer before running, and pre-flight probes (request format, thinking cap and push) passed before Phase 1.

## Hypotheses

- **H1** · supported — Blind readers can localise the first unrepaired error in a wrong trace to a span of at most 1,500 tokens.
- **H2** · refuted — Resampling from just before a nominated step gives a right-rate at least 0.30 higher than from just after it, on at least two problems. Refuted 2026-11-30: no trace met the drop; differences +0.04, +0.08 and 0.00 (F6). *(depends on H1)*
- **H3** · open — A minimal one-claim repair of a confirmed step raises the right-rate over both the original continuation (by 0.30) and a sham rewording (by 0.20). Because no step was confirmed (F6), it could not be tested as stated; the one exploratory test, on the fallback trace p08-s13, found no effect (F8). *(depends on H2)*

## Log

- 2026-11-29 19:01 — Phase 1: 48/48 parents. 29 right and 19 wrong: p06 8/16, p08 11/16, p09 10/16 right.
- 2026-11-29 20:52 — Phase 2: 43 parents were still thinking at 30k and were restarted there (the other 5, all wrong, had already finished). Restarting neither helped nor harmed: mean difference 0.0 (one-sided test for harm p 0.613); 6 of the 14 long wrong parents recovered from their 30k state.
- 2026-11-29 22:15 — Phase 3: all 19 wrong parents read by both readers (38 sessions), none failed or missing.
- 2026-11-29 23:02 — Selection: of the 19 wrong parents, 8 had cut A at 20,000 thinking tokens or later and were candidates; 3 of them, on 2 problems, passed the single-claim check. Every p09 passage and the p06-s13 slip failed it.
- 2026-11-29 23:06 — Phase 4 traces fixed: p06-s02 (cut A at 44k), p08-s13 (cut A at 41k) and p06-s08 (cut A at 91k, filling p09's place); 24 draws from each cut, 144 draws. p08-s13 was chosen in advance as the Phase 5 fallback because both readers agreed on its error.
- 2026-11-30 01:31 — Phase 4 finished: 144/144 draws, none failed or missing.
- 2026-11-30 01:37 — Phase 4 graded: no local loss confirmed on any trace (F6, F7). With no confirmed step, the planned step-repair data collection was not triggered, and Phase 5 was run as exploratory on the fallback p08-s13.
- 2026-11-30 01:42 — Phase 5: the repair (the p08-s13 slip checks the wrong 2x2 block of a case split) and a sham paraphrase were each approved by a separate checker on the first attempt.
- 2026-11-30 03:23 — Phase 5 finished: 72/72 draws (Repair, Sham and Original, 24 each), none failed or missing, every draw ended before the thinking cap.
- 2026-11-30 03:26 — Phase 5 graded (exploratory, p08-s13 only): Repair 1/24, Sham 1/24, Original 0/24; Repair - Original = +0.04 (p 0.50), Repair - Sham = 0.00 (p 0.76). No verified repair pair.

## Findings

- **F1** · current — At 30k thinking, a fresh restart neither helps nor harms on average (23 right->right, 6 right->wrong, 6 wrong->right, 8 wrong->wrong), so a restart is a fair resample of the parent's own continuation.
- **F2** · current — The two blind readers agree on how p06's four short wrong attempts fail: all four assume, in paragraphs 1-2, that the polynomial's degree is fixed by a coefficient condition, which rules out the higher-degree terms the solution needs. *(supports H1)*
- **F3** · current — Readers' nominations line up with Phase 2, which they never saw. Of the 14 long wrong parents, the readers gave a usable span on 11: where the nominated error lies before the 30k restart, 4/4 restarts stayed wrong; where it lies after, 4/7 recovered. Small and unplanned, so it is suggestive only. *(supports H1)*
- **F4** · current — Both readers independently put p06-s13's error at paragraph 438 of 547: a late counting step divides by the wrong prime power, and that slip turns the right answer into a wrong one. The trace found the key idea early and lost the answer to one slip late. *(supports H1)*
- **F5** · current — Few nominated passages hold one clean wrong claim: of the 8 candidates with cut A at 20k or later, 3 pass the single-claim check. All three p09 passages tangle several wrong claims, and p06-s13's slip recurs twice in its passage. *(weakens H3)*
- **F6** · current — The bracket shows no local loss. Right from cut A vs from cut B: p06-s02 3/24 vs 2/24 (unadjusted one-sided Fisher p 0.50), p08-s13 2/24 vs 0/24 (p 0.24), p06-s08 2/24 vs 2/24 (p 0.70); no failed or missing runs. *(refutes H2)*
- **F7** · current — The outcome is mostly decided before the nominated step: from cut A (41k-91k thinking) only 7 of 72 draws are right, while wrong parents restarted at 30k recovered 6 of 14 (F1). The two sets differ (24 draws on each of 3 selected traces against one restart of each of 14 wrong parents), so the comparison is indicative. The readers find where an error becomes visible, not where the attempt was lost; the loss happens between 30k and cut A, or is spread out. *(depends on F1, F6)*
- **F8** · current — A minimal repair of the one step it could be tried on does not rescue the attempt. On p08-s13 (the case check that tests the wrong 2x2 block), resuming from the repaired step (Repair) gives 1/24 right, from a sham paraphrase that keeps the error (Sham) 1/24, and from just after the original step (Original) 0/24. Exploratory, one step, so it bounds the effect only coarsely (Repair - Original 95% interval -0.17 to +0.24). *(weakens H3)*
- **F9** · current — The readers localise: of the 19 wrong attempts, 16 got a span of at most 1,500 tokens (largest 1,342); both readers marked a span on 17, and on 9 of the 16 they chose the same paragraph. The other 3: on two, both readers' passages lay inside a single paragraph longer than 1,500 tokens, which cannot be bracketed; on one, both readers found no error. *(supports H1)*

## Conclusion

Blind readers can find where an error in a wrong trace becomes visible: 16 of 19 got a span of at most 1,500 tokens, and on 9 of those the two readers chose the same paragraph (H1, F9). But that step is not where the attempt was lost: resampling from just before it rescues about 1 attempt in 10, no better than from just after it (H2 refuted, F6), while across all 14 long wrong attempts, restarting at 30k thinking recovered 6 (F7; a different set, so indicative). On the one step where an in-place repair could be tried (exploratory), repairing it did not rescue the attempt either (F8). So on these three problems, this method did not yield usable one-step repair pairs for training (the planned step-repair data collection was not triggered). The damage seems to be done earlier and more diffusely, between about 30k thinking and the visible error, so interventions earlier in the trace are a more plausible target than late one-step repairs.

## Open questions

- **Q1** · answered — Does the bracket test show local losses on p06 and p08? No (F6). *(depends on H2)*
- **Q2** · open — Is the long-trace failure on p09 a single step at all, or a drift that no one-claim repair can fix? *(depends on F5, F7)*
- **Q3** · answered (2026-12-03) — Mini runs its middle layers (6-17) three times over, in three passes. A published analysis by Soufiane Hayou reports that about 30 of the 128 experts in layer 17 fire only on the third pass. Confirmed in our per-pass routing and ablation study (E38): layer 17 has 37 experts firing ≥95% exclusively on pass 3 (26 at ≥99%), versus 0–2 in layers 6–15 and 9 in layer 16. Masking those 37 experts on passes 1–2 has zero effect on NLL (−0.00008), while masking them on pass 3 raises NLL (+0.0088) more than random pass-3 masks (+0.0019 to +0.0057). See [How Inkling 2 Mini works](/pages/model-inkling-2-mini.html).

## Evidence

- None public yet. The findings rest on our internal run records.
