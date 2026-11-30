---
title: "How Inkling 2 Mini works"
layout: "model"
subtitle: "The architecture Thinking Machines released, with what our experiments have confirmed about its loops."
model: "Inkling 2 Mini"
diagram: "models/inkling-2-mini.svg"
---

## What We Know In Plain English

_(rev 2 · 30 Nov 2026)_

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
- **Pass 3 does the decisive rewrite.** Pass 2's small edit acts like a trigger: pass 3 amplifies it into an almost completely new note. Pass 3 uses exactly the same weights as pass 2. (An independent analysis by Soufiane Hayou reports that at layer 17 many of the model's experts fire almost only on pass 3, so the weights may be shared while the route through them is not; we have not checked this ourselves yet.)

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

Partly. Shown one of its own wrong attempts at a hard maths problem, it rejects about half of them, but it rarely reaches the right answer instead, and its verdict mostly matches what it gets when it simply solves the problem again. Picking among its attempts by its own verdicts did no better than a majority vote.

### What we don't know yet

- Whether a small trained subspace can carry the answer on its own. Our best attempt (64 directions, trained) is needed for the answer but not enough by itself, and was still limited by the amount of training data.
- Where the sum is actually worked out: the swaps show when the read-out position becomes sufficient, but earlier positions may already hold the answer.
- Whether all this holds for code and long written reasoning.
- What exactly pass 2's small edit encodes, and how much each layer reads from each earlier block.

## The findings in detail

Each token runs layers 0–5 once, layers 6–17 three times with the same weights, then layers 18–23 once: 48 layer runs from 24 layers of weights. 26.4B parameters, 3.4B active per token (about 5.4B counting the three passes), context up to 1M tokens.

**Confirmed in our experiments** (findings 1–9: one RTX 5090, 13 captured answers including maths and code, read with a trained "tuned lens"; findings 10–13: swapping the loop's state between about 9,400 pairs of maths prompts that differ in one number, on one rented RTX PRO 6000; finding 14 and the layer-17 timing in finding 10: the same swap at every one of the 48 layer runs, for sums and for two kinds of fact):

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
