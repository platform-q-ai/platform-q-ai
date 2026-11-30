---
title: "E2d cap and greedy check"
date: 2026-11-25T12:00:00.000000Z
draft: false
layout: post
tags: ["lab-notebook", "inkling"]
category: "Experiments"
section: experiments
lab: "Thinking Machines"
model: "TML-d24-varloop-research"
variant: "RTX PRO 6000 · vLLM · NVFP4"
status: "complete"
notebook_id: "inkling-mini/e02d-cap-and-sampling"
intro: "Was 'more effort is worse' a property of the model, or of a 4k output cap and greedy decoding?"
description: "Was 'more effort is worse' a property of the model, or of a 4k output cap and greedy decoding?"
author: "Platform Q.ai"
---

*Lab notebook `inkling-mini/e02d-cap-and-sampling` · model: [TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research) · RTX PRO 6000 · vLLM · NVFP4 · last updated 2026-11-25. Claims keep their history: withdrawn and superseded ones stay, with the date and the reason.*

## Question

E2 and E2b found accuracy falling slightly as reasoning effort rose, at N ≥ 2 core passes (N is how many times the research checkpoint repeats its middle block of layers for each token). Is this a quirk of the model, or of the engine and its configuration? Two departures from the model's defaults were the suspects: a 4,096-token thinking cap that high effort hits more often, and greedy decoding where the model's `generation_config.json` asks for sampling at temperature 1.0.

## Setup

- Part 1, rescuing capped items: every item that hit the 4k cap in E2 (effort 0.99) and E2b (effort 0.9) at N = 1 and 3 (1,589 items), plus as many uncapped controls, re-run under A: greedy, cap 16,384; B: temperature 1.0, cap 16,384; C: temperature 1.0, cap 4,096.
- Part 2, the corrected effort curve: a fixed set of 900 items (the six reasoning families, k ≥ 4, 25 per family and k) at effort 0.1, 0.5 and 0.99 and N = 1 and 3, under A′: greedy, cap 16k and B′: temperature 1.0, cap 16k, compared with the original greedy 4k replies.
- Temperature 1.0 means the model's default sampling: temperature 1.0, no top-p or top-k, one sample per item.
- Repetition measures on the thinking text, fixed before looking: the zlib compression ratio of the last 8,000 characters; d8 = the share of distinct word 8-grams over the last 1,500 words; a loop = d8 < 0.5. Added afterwards: d8# and loop#, the same with every digit replaced by #.
- The sample was first sized small, then topped up to the full design before any result was analysed.

## Hypotheses

- **H1** · supported — The effort decline is an artefact of the configuration (the 4k cap and greedy decoding), not a quirk of the model.
- **H2** · supported — Greedy decoding is the main source of cap hits, through degenerate repetition loops.

## Log

- 2026-11-23 22:48 — Question raised: a quirk of the model, or an engine or configuration issue?
- 2026-11-23 22:52 — First E2d jobs started, on a small design.
- 2026-11-23 22:55 — Noted that earlier runs may need re-running depending on this check.
- 2026-11-23 23:19 — First batch (N = 1 and N = 3) finished; by then the sample had been topped up to the full design, before any result was analysed.
- 2026-11-24 00:06 — Last temperature-1.0 jobs done.
- 2026-11-24 00:10 — Results and verdict written: a configuration artefact; settings corrected.
- 2026-11-24 00:11 — The effort decline withdrawn across the programme; the frontier and the greedy arms of two later experiments (E9 and E10) flagged for re-run.
- 2026-11-25 13:12 — An independent review: part 1 is evidence about the mechanism, not an unbiased estimate; part 2 is the cleaner comparison; finding no gain from high effort does not prove the two are equal.

## Findings

- **F1** · current — On the 1,589 capped items, accuracy is 0.531 originally (greedy, 4k), 0.705 greedy at 16k, 0.752 at temperature 1.0 with 16k, and 0.649 at temperature 1.0 with the same 4k cap. Still capped: 100%, 44%, 27% and 72%. *(supports H1)*
- **F2** · current — Under greedy decoding, 87% of the replies still capped at 16k end in a counting or bracket loop (loop#); at temperature 1.0 none do, in any cell. *(supports H2)*
- **F3** · current — 30% of the original greedy capped replies already end in a loop# (17% by the d8 measure fixed in advance); the rest look like long reasoning or over-checking. *(supports H2; supersedes inkling-mini/e02b-effort-sweep#F10)*
- **F4** · current — The controls do not change: uncapped items score 0.94–1.00 in every condition.
- **F5** · current — On the same 900 hard items at N = 3, effort 0.99 minus effort 0.1 is −1.9 points [−3.1, −0.7] under the original greedy 4k setup, −0.2 [−1.6, +1.1] greedy at 16k, and +0.8 [−0.4, +2.1] at temperature 1.0 with 16k: the decline disappears. *(supports H1; supersedes inkling-mini/e02b-effort-sweep#F3, inkling-mini/e02-passes-vs-thinking#F9)*
- **F6** · current — At N = 1 accuracy never fell with effort: +1.9, +2.1 and +0.6 points in the three setups, none significant.
- **F7** · current — Effort still mostly buys tokens: at N = 3, temperature 1.0 and 16k, accuracy is 0.976, 0.976 and 0.983 at effort 0.1, 0.5 and 0.99, while mean thinking rises from 670 to 943 to 1,594 tokens (2.4×).
- **F8** · current — At temperature 1.0 with a 16k cap, cap hits are 0.0–1.2% at N = 3 and 0.9–5.7% at N = 1 (part 2, across the three effort levels).
- **F9** · current — On the hard items passes still matter under the corrected setup: at effort 0.1, temperature 1.0 and 16k, N = 3 scores 0.976 against 0.881 at N = 1.
- **F10** · current — Corrected settings for later runs: effort 0.1–0.2, the model's default sampling (temperature 1.0), a 16k thinking cap, and never greedy decoding with a 4k cap. If greedy decoding is required, use 16k and expect loops on hard items. *(answers inkling-mini/e00-setup#Q1, inkling-mini/e02b-effort-sweep#Q1, inkling-mini/e02-passes-vs-thinking#Q2)*
- **F11** · current — The E2 and E2b cost frontier and exchange rates were computed with cut-off high-effort cells and should be re-run at temperature 1.0 with 16k before being relied on. Losses in the greedy arms of E9 and E10 (greedy, 2k cap) are partly cap hits. *(weakens inkling-mini/e02-passes-vs-thinking#F10, inkling-mini/e02b-effort-sweep#F5)*
- **F12** · current — The d8 measure fixed in advance misses counting loops ("4211 (", "4212 (", ...) whose 8-grams differ only in the numbers. d8# was added after the first look and is labelled as such.
- **F13** · current — Limits of the evidence: part 1 selects items that failed under greedy decoding, so its rescue rate is not an unbiased estimate for all items; sampling is one sample per item; and the +0.8 at high effort is not significant, which is not the same as equal. *(weakens F1, F7)*

## Ruled out

- **R1** · ruled-out — The model getting worse at reasoning with higher effort: the decline is gone once the cap is lifted. *(depends on F5)*
- **R2** · ruled-out — Greedy decoding with a 4k cap as an evaluation setup for this model. *(depends on F1, F2)*

## Conclusion

The effort decline was an artefact of the configuration: mostly the 4k thinking cap, made worse by greedy decoding, which falls into counting and bracket loops on hard items. Under the model's own sampling with a 16k cap the effort curve is flat at N = 3 and N = 1, and higher effort buys about 2.4× the thinking for no significant gain. Low effort stays the recommendation, on cost grounds, not accuracy. We are confident in the verdict: two independent fixes each remove the decline, and the controls are unchanged. The frontier and exchange rates from E2 and E2b have not been re-run and should not be relied on.

## Open questions

- **Q1** · open — With several samples per item, is high effort truly equal to low effort on hard items, or slightly better (the +0.8 points)?
- **Q2** · open — Does the E2 cost frontier still favour N = 1 when re-run at temperature 1.0 with 16k? Not re-run as of 2026-11-26.

## Evidence

- None public yet. The findings rest on our internal run records.
