---
title: "Carrying the loop state forward between passes"
date: 2026-11-26T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "Inkling 2 Mini"
variant: "RTX 5090 · vLLM"
status: "complete"
notebook_id: "inkling-mini/e20-loop-carry"
intro: "If pass p > 1 starts partly from where the previous pass ended, without any retraining, does Mini reason better on hard problems (Apex 2025), worse, or just differently?"
description: "If pass p > 1 starts partly from where the previous pass ended, without any retraining, does Mini reason better on hard problems (Apex 2025), worse, or just differently?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e20-loop-carry` · model: [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · RTX 5090 · vLLM · last updated 2026-11-26. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

Mini runs its core layers three times per token (three passes). As trained, each pass restarts from the state the earlier layers (the prelude) produced; the previous pass reaches the next only through a gated message bank and its own key/value cache. If pass p > 1 starts partly from where the previous pass ended, without any retraining, does Mini reason better on hard problems (Apex 2025), worse, or just differently?

## Setup

- Patch to vLLM's Inkling 2 loop code: with `INKLING_LOOP_CARRY_ALPHA` = a, pass p > 1 starts from `prelude + a * (carried - prelude)`, where `carried` is the first looped layer's read of the whole residual stack at the end of the previous pass. a = 0 skips the new code; a = 1 is full carry. Messages, per-pass KV caches and the output layers are unchanged. Prefill and decode run the same patched code.
- Smoke check: 5 fixed prompts, greedy, effort 0.2, 600 tokens, nudge off, on the unpatched server and on the patched server at a = 0, 0.25 and 1.
- On this page "pass" always means a loop pass inside the model; one full run over the 12 Apex problems is a "round".
- Benchmark: Apex 2025, 12 problems, E18's full-context settings (effort 0.99, 262,144-token context, a ThinkNudge push (a gentle push to stop thinking) from a third of the context to a hard cap at two thirds), same grader. Baseline = E18's three rounds (13/36).
- a = 1: three rounds on the 5090 (4 at a time). Sweep a = 0.05, 0.1, 0.5: round 1 on the 5090 (one round per alpha in turn), rounds 2–3 on the cloud card (E19's server plus the patch), plus one a = 0 control round there.
- Long think: a = 0 and a = 0.5 with a 524,288-token context (push from 174,762, cap at 349,525), one round each.
- Thinking analysis: style statistics, where the correct answer first appears in the thinking, and a hand-read search for the answer in other forms. This page names no problem text or answers.
- Credit: the idea comes from an internal design proposal for a learned, trained gated carry; here it is an untrained dial.

## Hypotheses

- **H1** · supported — a = 0 is bit-identical to the unpatched model.
- **H2** · refuted — Some a > 0 raises Mini's Apex score above the baseline. Caveat: with 12 problems only a large gain is ruled out; a small one cannot be excluded (see Conclusion).
- **H3** · supported — Full carry (a = 1) does not break Mini's reasoning: fluency and thinking style stay as at baseline.
- **H4** · mixed — With carry Mini reaches the right answer more often but fails to commit to it ("found it, then rejected it").
- **H5** · open — More thinking room (524k context) raises the score at a = 0.

## Log

- 2026-11-25 18:00 — Carry-forward compared with the shared-cache variant used earlier; taken up as an untrained dial.
- 2026-11-25 22:20 — Patch written; 22:28 committed with the smoke outputs; a = 1 Apex round 1 launched on the 5090. ARC runs with the patch held back.
- 2026-11-25 22:58 — a = 1 round 1: 3/12 (problems 3, 6, 8), losing 1 and 7, which the baseline always solved.
- 2026-11-25 23:06 — Thinking analysis: style unchanged; on problem 1 it found the correct answer and chose another; on 11 it reached the right value and kept a wrong one. 23:10 noted "baseline wrong attempts never state the correct answer".
- 2026-11-25 23:13 — Search for alternative answer forms: baseline problem 9 in round 2 also computed the answer and rejected it, so the 23:10 note was corrected.
- 2026-11-25 23:28 — A failed stop let a = 1 rounds 2 and 3 run alongside another job on the same GPU (scores valid, timings not).
- 2026-11-25 23:57 — a = 1 over three rounds: 12/36 against 13/36. Next: a = 0.5.
- 2026-11-26 00:13 — Order changed to 0.1, 0.05, then 0.5; 4 Apex problems at a time; one round per alpha in turn, in case one stood out.
- 2026-11-26 01:37 — Coverage table across settings; the found-then-rejected pattern is weaker than first said.
- 2026-11-26 01:53 — The alpha runs moved to the cloud card (the 5090 went to E21); a = 0 and a = 0.5 added with about 500k tokens of room, to see what Mini does with even more space to think.
- 2026-11-26 02:46 — Sweep and long runs done.

## Findings

- **F1** · current — At a = 0 the patched server's greedy replies to the 5 smoke prompts are identical to the unpatched server's (reasoning, content and token counts), and the unpatched server is identical to itself. *(supports H1)*
- **F2** · current — a = 0.25 and a = 1 already change every smoke reply (token counts 48/181/277/433/215 and 48/240/199/344/184, against 50/182/130/359/239 unpatched), all still correct and fluent.
- **F3** · current — a = 1 over three rounds scored 3, 4, 5 = 12/36, against the baseline's 5, 4, 4 = 13/36. *(refutes H2)*
- **F4** · current — Final sweep (Apex, correct/attempts): a = 0 17/48 (5, 4, 4 on the 5090 + 4 on the cloud card); a = 0.05 9/36 (2, 6, 1); a = 0.1 11/36 (4, 4, 3); a = 0.5 12/36 (5, 2, 5); a = 1 12/36 (3, 4, 5). No alpha beats the baseline; the round-to-round spread of 1–6 swamps the differences. *(refutes H2)*
- **F5** · current — The a = 0 control on the cloud card scored 4/12, inside the 5090 baseline's range, so the RTX PRO 6000 rounds are comparable.
- **F6** · current — Carry changes which problems are solved more than how many: at a = 1 problem 1 went from 3/3 to 0/3 and problem 8 from 1/3 to 3/3; problem 5 was solved once at a = 1 and once at a = 0.5 (never at baseline); problem 2 only at a = 0.05 (once).
- **F7** · current — On problem 6 a quick wrong answer (thinking stopped within 2–9k tokens) came in 9 of 12 carry attempts at 262k (a = 1 2/3, 0.5 3/3, 0.1 3/3, 0.05 1/3) against 2 of 5 at a = 0; a = 0.05 is the only carry setting that solved it (twice).
- **F8** · current — At a = 1 thinking style is unchanged on average (round 1 against 36 baseline attempts): tokens 92k vs 94k; "wait/hmm/actually" 3.5 vs 3.7 per 1k words; hedges 9.9 vs 9.9; distinct 4-gram ratio 0.969 vs 0.968; non-ASCII letters 2.2 vs 2.6 per 1k characters. *(supports H3)*
- **F9** · superseded — The baseline's wrong attempts never state the correct answer; only the carry runs find and then reject it. Superseded 2026-11-25: the alternative-form search found baseline problem 9 in round 2 computing the correct answer at 20% of its thinking and then choosing another (F10). *(supports H4)*
- **F10** · current — Correct answer reached anywhere in the thinking (hand-read): baseline 14/36 (13 final + problem 9 in round 2); a = 1 17/36; a = 0.5 6/12 (1 round); a = 0.05 3/12 (1 round). Counting strictly (the correct value proposed as the answer), the extra cases are only a = 1 problem 1 and a = 0.05 problem 3 (found numerically, then a different closed form guessed); problem 11's near-miss was a small-case ratio, not a proposed answer. *(supersedes F9; weakens H4)*
- **F11** · current — With a 524,288-token context both a = 0 and a = 0.5 scored 6/12, the best single rounds seen, using mean 114.8k and 121.3k completion tokens against about 94k at 262k. One round each. *(supports H5)*

## Ruled out

- **R1** · ruled-out — An untrained carry-forward dial as a way to make Mini better at Apex: no alpha from 0.05 to 1 beats a = 0. *(depends on F4)*

## Conclusion

An untrained carry-forward of the loop state does not help Mini on Apex. a = 0 is exact; any a > 0 changes outputs, yet Mini stays fluent even at full carry, and the scores at a = 0.05–1 (25–33%) sit at or below the baseline's 35%, within a round-to-round spread larger than any alpha effect. What carry changes is which path Mini commits to; the "finds the answer then rejects it" story rests on two clear cases. Fairly sure there is no large gain; a small one cannot be excluded with 12 problems. The one interesting lead is not carry at all: twice the thinking room gave 6/12 in both long runs.

## Open questions

- **Q1** · open — Does a 524k context reliably lift Apex above 4–5/12 at a = 0? Needs more rounds.
- **Q2** · open — Would a trained gate, or a per-pass answer check, do what the untrained dial does not?
- **Q3** · open — Does carry change ARC-AGI-2 scores on E19's test inputs that flip between rounds? Never run.

## Evidence

- Benchmark: MathArena Apex 2025, `huggingface.co/datasets/MathArena/apex_2025`.
- The patch, smoke outputs, transcripts and analysis rest on our internal records, which are not public.
