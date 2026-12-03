---
title: "How Inkling 2 Mini works"
layout: "model"
subtitle: "The architecture Thinking Machines released, with what our experiments have confirmed about its loops."
model: "Inkling 2 Mini"
diagram: "models/inkling-2-mini.svg"
---

## What We Know In Plain English

_(rev 3 · 3 Dec 2026)_

### First, a few ideas you need

**A state is a list of numbers.** When Mini reads text, every token becomes a list of 2,304 numbers. Each layer of the model takes that list, transforms it and passes a new list on. The list is everything the model "has in mind" about that token at that moment. No single number means anything on its own; meaning is spread across all of them.

**The latent space is where those lists live.** A list of 2 numbers is a point on a sheet of paper; a list of 3 is a point in a room. A list of 2,304 numbers is a point in a 2,304-dimensional space. Nobody can picture that, but the maths works the same. "Latent" just means hidden: it is the model's internal space.

**A direction is a way of moving through that space**, like north-east on a map. Ideas often line up with directions: moving a state along one might make the model more or less sure of something.

**A subspace is a group of directions taken together.** One direction is a line, two make a flat plane, sixteen make a 16-dimensional slice of the space. Asking "is the answer stored in a subspace?" means asking whether a small set of directions holds it while the rest holds other things. The number of directions is called the rank.

**A swap is our main tool.** Take two prompts that differ only in their answer, run both, and paste part of one prompt's state into the other's run at the moment it is about to answer. If the model then gives the other prompt's answer, the part we pasted carried it. It is like swapping one component between two identical machines to find which component decides the output.

**A lens or probe is a reading tool**: a small model trained to read information out of a state, for example "which word is this state heading towards?". A linear one can only draw straight lines through the space. These tools only show what they are able to read, so a low score can mean the reader is too weak, not that the information is missing.

### How Mini is built (released by Thinking Machines)

Mini has 24 layers. Each token goes through the first 6 layers (the prelude) once, the middle 12 layers (the loop) three times with the same weights, and the last 6 layers (the coda) once, which pick the next token. Each pass through the loop leaves a note: its summary of what it worked out, which the next pass reads.

### What the three passes do

- **Pass 1 sets the frame.** It works out what kind of token comes next: a list separator, the end of a list, the numbers in a sum. Of the three it is the easiest to read as words.
- **Pass 2 makes a small edit.** It changes pass 1's note only a little and is the hardest to read as words: it behaves like scratch space.
- **Pass 3 does the decisive rewrite — and switches to specialist experts at layer 17.** Pass 2's small edit acts like a trigger: pass 3 amplifies it into an almost completely new note using the same layer weights. Even though the weights are shared, our routing measurements confirm Soufiane Hayou's finding: at layer 17, **37 of the 128 mixture-of-experts blocks fire at least 95% exclusively on pass 3** (`26` at `≥99%`), compared with `0–2` in layers `6–15` and `9` in layer `16`. So the weights are shared while the active route through layer 17 changes sharply on the final pass.

### Where the answer is decided (tested on sums)

- **Not in passes 1 and 2.** Swap the state after pass 1 or pass 2 between two sums and the answer doesn't move: it isn't there yet.
- **In pass 3, at its very last layer (layer 17), at the moment the answer is about to be given.** Swap just that state and the model gives the other sum's answer as often as when everything pass 3 hands on is swapped. One layer earlier, nothing moves. For about half the sums the answer is complete there; the coda's second layer (layer 19) brings in the rest. Swap the first half's summary (layers 6–11) instead and the answer never changes.
- **Facts come later.** For a country's capital or an element's symbol, the read-out position holds nothing at the end of the loop: the coda's first two layers read the fact in.
- **It is not a tidy little code.** A few dozen directions out of 2,304 are essential: remove them and the answer no longer transfers. But they are not enough on their own: copy just those and the other answer appears much less often. Think of the answer as ink on a page. The key directions are the ink; take away the ink and the word is gone; but copy only the ink onto another page and it is only partly legible, because reading it depends on the page underneath.
- **The coda decodes it, and also looks back.** The last six layers turn that state into the next token, while also reading what came earlier in the prompt. That is why a full swap sometimes produces neither answer but a third number.

### Why our earlier reading tools under-sold it

A simple straight-line reader trained on these sums reads the exact answer from the layer-17 state about half the time, and kept improving as we gave it more examples; a slightly more flexible reader does better still. The model itself gets them all right. So when the lens chart above shows low readability after the loop, read it as the limit of the reader, not of the model.

### The unused vocabulary rows

The model's output table has 966 extra rows that match no word: they just round the table up to a neat size. The model was never trained to produce them and never does. They mattered to us only because our reading tools sometimes pointed at them, which mostly meant the reader couldn't match the state to any real word.

### Does looping more make Mini smarter?

Not without retraining, in everything we have tried. Running the loop more or fewer than three times breaks the model, because it learned a timed three-step routine rather than a process that settles. A gentler fourth pass, a second run of the last six layers, and passing more state between passes all left accuracy where it was. A version trained to run one to five passes gains a little up to about five passes and then stops changing. Where the three passes do clearly help is with thinking turned on: they make the model need much less written-out thinking for the same hard problems (measured with a capped thinking budget, rerun pending).

### Can Mini check its own work?

**Yes — far more reliably inside Pass 3 than from its surface output probabilities, provided its loop weights stay frozen.**

- **Prompted step checks:** Given a problem, earlier steps, and one candidate step with a yes/no check prompt, Mini's own yes/no probability separates valid from invalid competition-math steps at **0.917 AUROC**, and a linear head on Mini's frozen Pass-3 states (`L11 + L17`) reaches **0.933 AUROC** (`0.945` on OlympiadBench, `0.947` paired).
- **Live monitoring during free generation (no check prompt, zero extra forward passes):** During raw thinking, there is no yes/no prompt and Mini's surface token perplexity and entropy are nearly blind (`0.53–0.56` AUROC). Reading a lightweight frozen monitor on **Pass-3 layer 17 + the final state** retains strong error detection at **0.824 AUROC on unseen MATH** and **0.772 on unseen OlympiadBench** (`0.847` and `0.828` within-benchmark).
- **Single-step error shock and false anchoring:** Pass-3 error risk spikes sharply (`0.72–0.998`) at the exact paragraph where a mistake enters (`10` of `12` high-confidence spikes land directly on the error step or the step immediately after, while `47` of `48` valid steps stay quiet), then drops back near zero (`0.005–0.14`) once Mini accepts the wrong premise and reasons smoothly on top of it.
- **How to break a false anchor:** Truncating poisoned steps out of context (with at most a 1-line exclusion) breaks the anchor and rescues wrong runs, whereas leaving verbose prose summaries of failed attempts in context tends to re-anchor Mini. On ARC-AGI-2, clean context wipes raised accuracy by `+16.6` points over stock, outperforming prose-lesson rollbacks (`+5.5` points).
- **Keep Mini's loop core frozen:** Small-scale fine-tuning or LoRA on Mini's loop layers (`L6–L17`) overfits local phrasing and degrades its native Pass-3 error geometry by **11.6–12.3 AUROC points** (`0.847 → 0.724` MATH, `0.828 → 0.713` Olympiad).

### What we don't know yet

- Whether a single lightweight frozen Pass-3 monitor generalizes equally well across code debugging, formal proofs, and grid/spatial reasoning in addition to competition maths.
- Where a sum is worked out before layer 17 of pass 3 gathers it at the read-out position: earlier positions may already hold intermediate values during passes 1 and 2.
- What exactly pass 2's small edit encodes, and how much each layer reads from each earlier block.
- How much end-to-end gain a live Pass-3 rewind hook delivers when wired directly into a high-throughput serving engine alongside fresh retry budgets.

## The findings in detail

Each token runs layers 0–5 once, layers 6–17 three times with the same weights, then layers 18–23 once: 48 layer runs from 24 layers of weights. 26.4B parameters, 3.4B active per token (about 5.4B counting the three passes), context up to 1M tokens.

**Confirmed in our experiments** (findings 1–9: one RTX 5090, 13 captured answers including maths and code, read with a trained "tuned lens"; findings 10–13: swapping the loop's state between about 9,400 pairs of maths prompts that differ in one number, on one rented RTX PRO 6000; finding 14 and the layer-17 timing in finding 10: the same swap at every one of the 48 layer runs, for sums and for two kinds of fact; findings 15–17: per-pass MoE routing counts and router-mask ablations at layer 17, plus live free-generation Pass-3 monitoring, false-anchor rewind tests, and frozen-vs-LoRA ablations across PRM800K and ProcessBench MATH/OlympiadBench on RTX PRO 6000):

- **1** · The notes of loops 1 and 2 are mostly not word-shaped: about half their energy lies in the directions the output vocabulary reads least, and read as words they point at nothing. _(rev 1 · 27 Nov 2026)_
- **2** · The next loop reads the notes through four queries per layer. Most read the in-progress block (layers 12–17); the key and value queries of layers 8–9 read mainly the finished block (6–11). _(rev 1 · 27 Nov 2026)_
- **3** · Loop 2 changes the notes little: cosine similarity 0.91–0.93 with loop 1's, on every task. _(rev 1 · 27 Nov 2026)_
- **4** · Loop 3 rewrites them (similarity 0.02–0.19), although the messages it reads are nearly the same as the ones loop 2 read (cosine similarity 0.91–0.94). _(rev 1 · 27 Nov 2026)_
- **5** · By the end of loop 3 the form of the next token is mostly settled: for spacing, punctuation and operators it already matches the final choice 82–94% of the time. _(rev 1 · 27 Nov 2026)_
- **6** · For sums the answer reaches the read-out position by the end of loop 3 (finding 10), even though the lens reads only 51% of digits (and 47% of code names) there: the low score means the lens cannot read the state, not that the content is chosen later. A linear probe trained on 6,300 sums reads the exact answer from that state 47% of the time and was still improving with more data; a small nonlinear probe reads 61%. _(rev 3 · 30 Nov 2026)_
- **7** · In every pass, layers 6–11 barely change the lens readout: agreement with the final choice stays at 45–52%. The lens may miss work done there (layers 8–9 read the finished notes heavily). _(rev 2 · 29 Nov 2026)_
- **8** · In layers 12–17 of every pass the lens readout changes most: its no-word readouts peak at 50–74% at layers 14–15, then agreement climbs to 60%, 64% and 80% by the end of passes 1, 2 and 3. Part of the jump at layer 12 is the start of a new 6-layer block, and the no-word readouts mostly mark where the lens fails to fit the state. _(rev 2 · 29 Nov 2026)_
- **9** · Through the coda the lens readout rises from 75% at layer 18 to 100% (digits 55% to 82% by layer 20). This tracks how readable the state is to the lens, not where content is created: for sums the answer reaches the read-out position at layer 17 of loop 3, and the rest by layer 19 (findings 10 and 14). _(rev 3 · 30 Nov 2026)_
- **10** · The answer for a sum arrives here, at the end of loop 3, at the position where it is read out. Swap this state from a prompt with a different answer and the model gives that prompt's answer as often as when everything loop 3 hands on is swapped (53% vs 54% as its top token). A layer-by-layer map puts the arrival in one layer, layer 17 of pass 3: before it, swapping that position moves nothing (at most 0.5%). For about half the sums the answer is complete there; the coda's layer 19 brings in the rest. This shows where the position becomes sufficient, not where the sum is worked out: earlier positions may already hold it. _(rev 2 · 30 Nov 2026)_
- **11** · Swapping loop 3's first half (layers 6–11) instead never changes the answer, although the first coda layers give it about a quarter of their attention. _(rev 1 · 29 Nov 2026)_
- **12** · The answer is not a small separate code. Copying only the 16–64 directions (of 2,304) in which two prompts' states differ most brings the other answer 10–38% of the time; removing those same directions stops the transfer completely. _(rev 1 · 29 Nov 2026)_
- **13** · Even after a full swap, the model gives neither prompt's answer about a third of the time: the coda also combines what it reads at earlier positions. _(rev 1 · 29 Nov 2026)_
- **14** · Facts are read in later than sums. For prompts like a country's capital or an element's symbol, swapping the read-out position at the end of loop 3 never moves the answer (0%); the coda's first two layers (18 and 19) bring it in completely. _(rev 1 · 30 Nov 2026)_
- **15** · Layer 17 routes through pass-3 specialist experts. Across the 12 loop layers, layers 6–15 have only 0–2 experts firing ≥95% exclusively on pass 3 and layer 16 has 9, whereas layer 17 has 37 (26 at ≥99%). Masking those 37 experts on passes 1–2 has zero effect on loss (ΔNLL −0.00008), while masking them on pass 3 raises NLL (+0.0088) more than random pass-3 masks (+0.0019 to +0.0057). _(rev 1 · 3 Dec 2026)_
- **16** · Pass 3 flags reasoning errors live during free generation with zero check prompt. While Mini's surface token perplexity and entropy are nearly blind during raw thinking (0.53–0.56 AUROC), a frozen probe on Pass-3 layer 17 + the final state separates invalid from valid steps at 0.824 AUROC on unseen MATH and 0.772 on unseen OlympiadBench (0.847 and 0.828 within-benchmark; 0.933 when given an explicit check prompt). _(rev 1 · 3 Dec 2026)_
- **17** · Errors trigger a sharp single-step Pass-3 shock before false anchoring sets in, and small-scale fine-tuning harms this signal. Pass-3 risk spikes to 0.72–0.998 at the exact step an error enters (10 of 12 spikes land on the error step or the next step, while 47 of 48 valid steps stay quiet), then drops near zero once Mini builds on the false premise. Truncating poisoned steps out of context rescues wrong runs cleanly, whereas small-scale LoRA fine-tuning on layers 6–17 degrades native Pass-3 error AUROC by 11.6–12.3 points — so Mini's loop weights are best kept frozen. _(rev 1 · 3 Dec 2026)_

**Read the chart as a lower bound** (revision 2, 29 Nov 2026). Each line is how often a trained lens's top guess matches the model's final choice. The lens was still improving with more training data (half the data cost it 5–17 points at every layer), and on sums it misses an answer that swap experiments show is already there. Low values mean the lens cannot read the state, not that the information is missing; the no-word bars mostly mark where it fails to fit.

The chart's key points, as a table (agreement with the final choice; share of readouts pointing at no word):

| Layer run | All tokens | Digits | No-word |
| Prelude · layer 5 | 47% | 20% | 2% |
| Pass 1 · layer 11 | 49% | 20% | 1% |
| Pass 1 · layer 17 | 60% | 23% | 8% |
| Pass 2 · layer 17 | 64% | 33% | 45% |
| Pass 3 · layer 11 | 52% | 22% | 2% |
| Pass 3 · layer 17 | 80% | 67% | 27% |
| Coda · layer 18 | 75% | 55% | 26% |
| Coda · layer 20 | 87% | 82% | 10% |
| Coda · layer 23 | 100% | 100% | 0% |

Sources: the [Inkling 2 Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini), its config and weights. Our evidence and the ideas we ruled out are in the [lab notebooks](experiments.html).
