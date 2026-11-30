---
title: "Inkling 2 Mini on one RTX 5090: the recipe"
date: 2026-11-26T18:00:00.000000Z
draft: false
layout: post
tags: ["inkling", "vllm", "rtx-5090", "inference", "fp8"]
category: "Inference"
section: recipes
lab: "Thinking Machines"
model: "Inkling 2 Mini"
variant: "RTX 5090 · vLLM · FP8"
intro: "A set of vLLM patches that optimises Inkling 2 Mini on one RTX 5090 for long-running agentic tasks and coding: 344k tokens of context, four coding agents at about 1,040 tok/s in total with 10k tokens of context each (about 800 at 90k), and one agent at about 505 tok/s."
image_alt: "Animated Recipe V2 results card for Inkling 2 Mini on one RTX 5090: about 1,040 tok/s total with four agents at 10k context each (about 800 at 90k), about 505 tok/s for one agent at 10k context, 426 tok/s single stream on code, 344k tokens max context, about 450 W and 65 °C."
image_height: 675
image: "/images/inkling-mini-5090-v2.png"
video: "/images/inkling-mini-5090-v2.mp4"
description: "vLLM patches that run Inkling 2 Mini on one RTX 5090 for agentic coding: 344k context, ~1,040 tok/s across four agents at 10k context, ~505 tok/s for one."
author: "Platform Q.ai"
---

[Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) is a 26B looped mixture-of-experts model from Thinking Machines Lab. It activates only a few billion parameters per token, and it fits on a single 32 GB consumer GPU. We wanted to know how good a coding-agent server one RTX 5090 can be, without giving up what [vLLM](https://github.com/vllm-project/vllm) already does well: concurrent requests, prefix caching, chunked prefill, speculative decoding and an OpenAI-compatible API.

The result is a set of vLLM patches, open source under Apache-2.0: **[github.com/platform-q-ai/inkling-mini-5090](https://github.com/platform-q-ai/inkling-mini-5090)**.

## Results

Measured on one RTX 5090 with up to 4 concurrent sequences, FP8 KV cache, and the DFlash 2 drafter proposing 7 tokens. All speed figures are at temperature 1.0, Inkling's default sampling, not greedy decoding.

*Updated 30 November 2026* with the DFlash 2 drafter and further drafter kernels. The "first release" column is the first version of the patches (DSpark drafter), measured again on the same card with the same scripts. Its figures as first published were ~920 and ~670 for four agents, and 340 / 330 / 253 tok/s single stream. That last line mixed two benchmarks (code from the short-prompt benchmark below, JSON and prose from another), so every figure now names its benchmark.

### Coding agents

What matters for agents is several long conversations at the same time, not dozens of short chats. We sent four requests at once (or one). Each held a different slice of a real Rust codebase plus a coding task, with no prefix shared between them, and could write up to 4,096 tokens. "Warm" repeats them with each prompt already cached, as in a running agent session. The total is the sum of the four streams' decode rates while all four decode.

<div class="table-wrap"><table><thead><tr><th>agents, context each</th><th>first release</th><th>now</th></tr></thead><tbody><tr><td>4 agents, ~10k: total tok/s (warm, 5 runs)</td><td>914 ± 21</td><td><b>1,041 ± 23</b></td></tr><tr><td>4 agents, ~90k: total tok/s (warm, 2 runs)</td><td>~655</td><td><b>~800</b></td></tr><tr><td>1 agent, ~10k: tok/s (6 runs)</td><td>399 ± 25</td><td><b>504 ± 25</b></td></tr></tbody></table></div>

With four agents at 10k context each stream decodes at 206–307 tok/s (173–218 at 90k), and a warm request's first token arrives in about 0.2 s (0.5 s at 90k). At four streams the card draws about 450 W and stays at or under 65 °C.

### Short prompts, one stream

One request at a time: write a Rust module, a 40-record JSON array, or an essay, up to 2,048 tokens, 3 runs each.

<div class="table-wrap"><table><thead><tr><th>tok/s</th><th>first release</th><th>now</th></tr></thead><tbody><tr><td>code / JSON / prose</td><td>340 / 380 / 250</td><td><b>426 / 489 / 363</b></td></tr></tbody></table></div>

### Context

<div class="table-wrap"><table><thead><tr><th>measure</th><th>now</th></tr></thead><tbody><tr><td>prefill (60k-token prompt)</td><td>~11k tok/s</td></tr><tr><td>KV cache pool</td><td>474k tokens (first release: 380k)</td></tr><tr><td>max context</td><td>344k tokens</td></tr></tbody></table></div>

### Accuracy

With FP8, the model's next token matches the full-precision reference 95.7% of the time, over about 11,000 positions including a 57,556-token real-code prompt. The reference matches itself 96.4% of the time from run to run; that's the noise floor from kernel order and floating-point non-determinism. These agreement figures are greedy, teacher-forced comparisons against the reference.

The decode changes on their own don't change accuracy: 96.5%. The small drop comes from running prefill in FP8. If you'd rather keep prefill in BF16, one switch (`E22_DENSE_FP8=1`) does that. It measures 96.1% and costs about 115k tokens of KV pool.

## What changed

- **FP8 dense layers and LM head.** The dense projections and the head are stored in FP8 (per-channel weight scales, per-token activation scales), and their BF16 copies are freed. That memory goes to the KV cache, which is where the extra context comes from. For prefill, we wrote our own Triton W8A8 GEMM and FP8 quantisation kernels for the RTX 5090 (sm_120).
- **Decode kernels.** Programmatic dependent launch chained across kernels, so each kernel loads its weights while the previous one finishes; one launch for several projections; split-K where a small GEMM left the GPU idle; better MoE tiles; and split-KV local attention with an exact combine.
- **Speculative decoding.** Adaptive verification, so only drafts likely to be accepted are verified, with a threshold that rises with the number of concurrent requests.
- **The DFlash 2 drafter.** [inco.ai's DFlash 2 drafter](https://huggingface.co/incoai/Inkling-2-Mini-DFlash2) for Inkling 2 Mini is now the default. It drafts a whole block in one pass and accepts more drafts than the built-in DSpark drafter. We moved it onto the same kernels: FP8 linears and context K/V, a drafter-only 4-bit copy of the candidate head, fused Triton norms, RoPE, convolutions and cache writes, and split-KV draft attention. On the same build it beats DSpark by 5% at four agents with 10k context and by 8% for one agent. `DRAFTER=dspark` still serves DSpark, with its 16k-token draft vocabulary.
- **Reasoning effort profiles.** A request's `reasoning_effort` (`low`, `medium` or `high`) sets Inkling's thinking effort (0.2, 0.7 or 0.99). It also sets a thinking budget sized to the request's output room: `low` uses the server defaults (soft nudge from 5,000 thinking tokens, hard cap at 12,000), `medium` nudges from a third of the room and stops at two thirds, and `high` doesn't nudge and stops at 80%.

Every change has an environment switch that restores stock behaviour, so you can check any one of them yourself.

### Precision

The DFlash 2 drafter has 5 layers and proposes 7 tokens.

<div class="table-wrap table-text"><table><thead><tr><th>part of the model</th><th>precision</th></tr></thead><tbody><tr><td>Routed MoE experts</td><td>NVFP4, as shipped in the checkpoint; layers 20–23 in MXFP8</td></tr><tr><td>Attention projections, all 24 layers (fused qkv and output)</td><td>FP8 E4M3 weights with per-row scales; activations FP8 per-token in prefill (W8A8), BF16 in decode</td></tr><tr><td>LM head</td><td>FP8 E4M3</td></tr><tr><td>DFlash 2 drafter linears and context K/V</td><td>FP8 E4M3</td></tr><tr><td>DFlash 2 candidate head (a drafter-only copy of the LM head)</td><td>4-bit, one BF16 scale per 128 weights</td></tr><tr><td>Embeddings, router, loop gates, norms, short convolutions</td><td>BF16</td></tr><tr><td>KV cache</td><td>FP8 (the drafter's own cache BF16)</td></tr></tbody></table></div>

## Thinking budget: ThinkNudge

Inkling thinks before it answers, and on hard coding steps it can keep thinking for 16,000 tokens or more, sometimes drafting a whole implementation in its reasoning and running out of room before it answers. For an agent that's wasted time. ThinkNudge is a vLLM logits processor, included in the repo, that keeps thinking in proportion without cutting it off mid-thought.

- **Soft budget (the nudge).** Once a response has used `start` thinking tokens, the logit of Inkling's end-of-thinking token gets a boost of `base + per1k × (tokens past start) / 1000`, capped at `max`. The boost applies only at natural pauses, after a newline or a sentence end, so the model wraps up at the end of a thought rather than mid-sentence.
- **Hard cap.** At `cap` thinking tokens the processor forces the close sequence and stops the model opening another thinking block in that response. It forces only the close, so the model still chooses whether to answer or call a tool.
- **Counting.** Thinking is counted over the whole response, across every thinking block, so a model can't escape the budget by closing and reopening a block. Speculative drafts are tracked too: the state follows exactly the tokens vLLM accepts.
- **Fast.** The state lives on the GPU and two small Triton kernels update it each step with no host sync.

<div class="table-wrap"><table><thead><tr><th>server default</th><th>value</th></tr></thead><tbody><tr><td>nudge starts after</td><td>5,000 thinking tokens</td></tr><tr><td>boost: base / per 1k tokens / max</td><td>6 / 2 / 18 logits</td></tr><tr><td>boost applies at</td><td>pauses (newline or sentence end)</td></tr><tr><td>hard cap</td><td>12,000 thinking tokens</td></tr></tbody></table></div>

Inkling's end-of-thinking token sits about 15 to 30 logits below the top choice at a pause (median 23), so a boost that starts from zero does nothing for thousands of tokens. That's why the nudge starts with a step (`base`) and goes up to 18.

Any request can set its own budget through `vllm_xargs` (`think_nudge`, `think_end_boost`, `think_cap`), or use the effort profiles: `low` uses the server defaults (soft nudge from 5,000 thinking tokens, hard cap at 12,000), `medium` nudges from a third of the request's output room and stops at two thirds, and `high` doesn't nudge and stops at 80%.

The soft budget follows the think-end boost in [gr8](https://github.com/kindlingai/gr8), with two changes for Inkling: the boost starts with a step and is gated to pauses, and it tracks the thinking blocks the model opens itself. gr8 applies its boost only when the prompt leaves a thinking block open, which an Inkling prompt never does.

## Run it

```bash
git clone https://github.com/platform-q-ai/inkling-mini-5090
cd inkling-mini-5090
build/build.sh
hf download incoai/Inkling-2-Mini-DFlash2 --local-dir /path/to/Inkling-2-Mini-DFlash2   # next to the model
build/serve.sh /path/to/Inkling-2-Mini 8100
```

`DRAFTER=dspark build/serve.sh ...` serves the built-in DSpark drafter instead.

Then point any OpenAI-compatible client at `http://localhost:8100/v1`, model `inkling-2-mini`.

## Credits

- **[vLLM](https://github.com/vllm-project/vllm)** (Apache-2.0). Everything here is a set of patches to vLLM and its Inkling 2 support: the batching, paged KV cache, chunked prefill, prefix caching, speculative decoding and the OpenAI-compatible server are all vLLM's.
- **[Thinking Machines Lab](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**, for Inkling 2 Mini and its DSpark drafter (Apache-2.0).
- **[inco.ai](https://huggingface.co/incoai/Inkling-2-Mini-DFlash2)**, for the DFlash 2 drafter (Apache-2.0), and **[DFlash](https://github.com/z-lab/dflash)** by z-lab, the block-diffusion drafting method it builds on.
- **Ingine** by satellitedown ([inkling-2-mini-abliterated-ingine](https://github.com/satellitedown/inkling-2-mini-abliterated-ingine), Apache-2.0), a hand-written CUDA engine for Inkling 2 Mini on one RTX 5090. Profiling its decode step showed us where our own time was going, and several of our kernels follow its ideas: loading weights before the programmatic-dependent-launch wait, one launch for several projections, a single-kernel loop message-gate chain, the conv/mix layout, prefetching the expert down-projection, a confidence threshold for how many drafts to verify, and FP8 dense weights with per-row scales. No Ingine code is copied; each file in the repo says which idea it follows.
- **[gr8](https://github.com/kindlingai/gr8)**, whose think-end boost and thinking budget ThinkNudge's soft budget follows.
- **Ash and Mia of TensorFold**: this work was inspired by what they have shared and talked about, including Mia's DFlash 2 recipe for Inkling.
- **[Triton](https://github.com/triton-lang/triton)**, which the FP8 prefill, ThinkNudge and several decode kernels are written in, and **NVIDIA Nsight Systems**, used for the profiles.

How we got here, including what didn't work, is in [What we learned making vLLM faster on Inkling 2 Mini](2026-11-26-what-we-learned-making-vllm-faster.html).
