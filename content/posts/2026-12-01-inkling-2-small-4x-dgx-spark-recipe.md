---
title: "Inkling 2 Small on four DGX Sparks: the recipe"
date: 2026-12-01T23:30:00.000000Z
draft: false
layout: post
tags: ["inkling", "gr8", "dgx-spark", "inference", "roce", "bf16"]
category: "Inference"
section: recipes
lab: "Thinking Machines"
model: "Inkling 2 Small"
variant: "4× DGX Spark · gr8 · BF16"
intro: "Lossless gr8 patches that turn four switchless-ring DGX Sparks into a full 1M-context BF16 reasoning server for Inkling 2 Small: 62 tok/s on code, 38 on prose, 85 on structured output, 96 on counting, and 1,256–1,398 tok/s prefill up to 128k — at 1.8 GHz locked (~28 W, 57 °C peak GPU)."
image: "/images/inkling-small-4x-spark.png"
image_alt: "Results card for Inkling 2 Small on four switchless-ring DGX Sparks at 1.8 GHz locked with 1M BF16 context: 62.2 tok/s code, 38.2 tok/s prose, 85.0 tok/s structured, 96.3 tok/s counting, 1,398 tok/s cold 32k prefill, 1,048,576-token exact BF16 KV cache, 0.0082 KL, 5/5 greedy parity, 57 °C and ~28 W peak GPU."
image_height: 675
description: "Lossless gr8 patches running Inkling 2 Small on four switchless-ring DGX Sparks with full 1M BF16 context: 62 tok/s code, 38 tok/s prose, 85 tok/s structured, 96 tok/s counting, and up to 1,398 tok/s prefill at 1.8 GHz (~28 W, 57 °C)."
author: "Platform Q.ai"
---

[Inkling 2 Small](https://huggingface.co/thinkingmachines/Inkling-2-Small) is Thinking Machines Lab's 48-layer sparse mixture-of-experts reasoning model: 384 routed experts with 8 active per token, `hidden_size = 4,608`, hybrid sliding-window (`1,024`) and full-attention layers (`48` Q heads / `8` KV heads, GQA 6), a 23-layer vision tower, a built-in 5-layer speculative MTP drafter proposing up to 7 tokens, and a 1M-token trained context window.

Our goal was specific: build a **cool-running, zero-precision-loss single-stream reasoning orchestrator** with the model's **full 1M-token (`1,048,576`) exact BF16 context window** on four NVIDIA DGX Sparks (GB10, 128 GB unified LPDDR5X each) wired in a switchless 200G RoCE ring — designed to hold entire repositories and long reasoning chains while farming out execution work to [Inkling 2 Mini on one RTX 5090](2026-11-26-inkling-2-mini-rtx-5090-recipe.html) (~505 tok/s single stream).

Starting from [kindlingai/gr8](https://github.com/kindlingai/gr8) (`dcdf683` with `--ring` support), thirteen measured iterations on top of [gr8](https://github.com/kindlingai/gr8) `v1.8.0` took single-stream decode up **3.2–3.4×** and 128k prefill up **11.5×** — without quantising a single trunk weight, KV cache entry, prefill attention op, or cross-rank reduction, and without lifting our conservative `1.8 GHz` GPU/CPU clock caps.

The result is a numbered series of patches, build script and Docker Compose setup, open source under the MIT licence: **[github.com/platform-q-ai/inkling-small-4x-spark](https://github.com/platform-q-ai/inkling-small-4x-spark)**.

## Results

Measured on four DGX Sparks wired in a switchless 200G RoCE ring (`SHAPE=ring`), with native weights, **full 1M (`1,048,576`) single-stream BF16 KV cache**, BF16 prefill attention, and the built-in 5-layer MTP drafter (`MTP=7`, `GR8_S2_ADAPT=1`). All figures below are from [gr8](https://github.com/kindlingai/gr8)'s `gr8bench` at temperature 0 (`reasoning_effort` low, 4 runs per decode workload, cold salted prompts for prefill) with GPU and CPU clocks capped at `1.8 GHz`.

### Single-stream decode

<div class="table-wrap"><table><thead><tr><th>workload (4 runs each)</th><th>baseline (iter 0)</th><th>patched (1M BF16, 1.8 GHz)</th><th>speedup</th><th>accept / tok per step</th></tr></thead><tbody><tr><td>Code</td><td>19.2 tok/s</td><td><b>62.2 tok/s</b></td><td><b>3.24×</b></td><td>0.74 · 4.67 tok/step</td></tr><tr><td>Prose</td><td>11.3 tok/s</td><td><b>38.2 tok/s</b></td><td><b>3.38×</b></td><td>0.39 · 2.33 tok/step</td></tr><tr><td>Structured</td><td>~26 tok/s</td><td><b>85.0 tok/s</b></td><td><b>~3.27×</b></td><td>0.85 · 5.64 tok/step</td></tr><tr><td>Counting</td><td>~31 tok/s</td><td><b>96.3 tok/s</b></td><td><b>~3.11×</b></td><td>0.91 · 6.56 tok/step</td></tr></tbody></table></div>

Step times at `1.8 GHz` sit at **60.5 ms/step** on prose, **66.6 ms/step** on structured output, **68.5 ms/step** on counting, and **69.7 ms/step** on code.

### Long-context prefill and post-prefill decode

Each prompt is cold and uniquely salted (no prefix cache hit on the first pass), followed by a decode phase and a warm prefix-cached check.

<div class="table-wrap"><table><thead><tr><th>prompt length</th><th>baseline prefill</th><th>patched prefill (TTFT)</th><th>speedup</th><th>decode after prefill</th></tr></thead><tbody><tr><td>8k tokens</td><td>197 tok/s (~41 s)</td><td><b>1,336 tok/s</b> (6.10 s)</td><td><b>6.78×</b></td><td><b>35.7 tok/s</b></td></tr><tr><td>32k tokens</td><td>185 tok/s (~177 s)</td><td><b>1,398 tok/s</b> (23.41 s)</td><td><b>7.56×</b></td><td><b>33.4 tok/s</b></td></tr><tr><td>128k tokens</td><td>~109 tok/s (~1,200 s)</td><td><b>1,256 tok/s</b> (104.31 s)</td><td><b>11.52×</b></td><td><b>26.8 tok/s</b></td></tr></tbody></table></div>

### Why full 1M BF16 context fits on four 128 GB Sparks

Only **9 layers** use global attention (**8** in the 48-layer trunk: layers `5, 11, 17, 23, 29, 35, 41, 47`, plus **1** in the 5-layer MTP drafter: layer `2`); the other 44 layers use fixed `1,024`-token sliding windows. At `TP=4` (`2` KV heads per rank, `head_dim = 128`), all 9 global layers combined cost `9 KiB / token` per Spark — **`9.00 GiB`** for the entire **`1,048,576`-token BF16 KV cache**.

With `SESS=1, CAP=1048576, --prefill 4096`, the server exposes `max_model_len: 1,048,562`, boots in **72 s** with **2.6–3.1 GiB** free RAM per Spark, and retains **1.3–2.1 GiB** free after full CUDA graph capture and 128k prefill with **zero OOM warnings**. Warm prefix-cached TTFT is **0.37 s** at 8k and **0.56 s** at 32k. (If you prefer more OS headroom, setting `CAP=524288` leaves **6.5–6.8 GiB** free per Spark.)

### Thermals, power, and why we kept the 1.8 GHz cap

We monitored four sensor groups across all four Sparks (`GPU`, `ACPI max`, `mlx5` NIC ASIC, and `NVMe`) during every benchmark, and ran an uncapped GPU clock test (`2,405–3,003 MHz`) on iteration 9 to measure the real trade-off.

<div class="table-wrap"><table><thead><tr><th>clock policy</th><th>code / prose</th><th>32k / 128k prefill</th><th>peak GPU temp</th><th>peak ACPI temp</th><th>peak GPU power</th></tr></thead><tbody><tr><td><b>1.8 GHz cap (1M BF16, default)</b></td><td><b>62.2 / 38.2 tok/s</b></td><td><b>1,398 / 1,256 tok/s</b></td><td><b>52–57 °C</b></td><td><b>59–71 °C</b></td><td><b>~25–28 W</b> (16 W dec)</td></tr><tr><td>Uncapped GPU 2.4–3.0 GHz (iter 9)</td><td>60.9 / 37.1 tok/s</td><td>1,453 / 1,356 tok/s</td><td>76 °C</td><td>80 °C</td><td>~61 W</td></tr></tbody></table></div>

Decode on GB10 is overwhelmingly LPDDR5X-bandwidth-bound, not compute-bound: lifting the GPU cap more than doubled power draw (`~26 W → ~61 W`) and added `+20 °C` to GPU temperature for only ~2.5% faster decode. Our software wins in iterations 11–13c **beat uncapped iteration 9 on every decode workload while running full 1M BF16 context at 1.8 GHz, ~28 W peak, and 57 °C**.

### Accuracy (zero precision loss)

Every accepted iteration had to pass two gates:

1. **[gr8](https://github.com/kindlingai/gr8) official 16-sequence top-20 KL check (`kl.compare`, 4,096 positions):** `mean KL = 0.008189377`, `p95 = 0.0378`, `top-1 diff = 2.78%` — bit-for-bit identical from iteration 9 through iteration 13c.
2. **Head parity check (`head2` greedy vs. full-vocab BF16):** Across five diverse 128-token prompts (code, prose, counting, JSON, derivation), comparing the 2-bit-screened exact-BF16-rescored head (`logprobs=false`) against full-vocab BF16 (`logprobs=true`) matched **5/5 replies character-for-character (640/640 tokens)**.

## What changed

All changes live in our numbered patch series on top of [kindlingai/gr8](https://github.com/kindlingai/gr8) `v1.8.0` (`f23ab48`):

- **Forward-ported `--ring` to [gr8](https://github.com/kindlingai/gr8) `v1.8.0` (iter 1).** Brought switchless 4-node RoCE ring support onto `v1.8.0` and switched the KV layout to `CAP=524288` BF16.
- **8× MoE RDMA cut + fused rank-order all-reduce sum (iter 2).** Combined each rank's top-8 routed expert outputs locally in FP32 (`k_combine_f32`) before the ring all-reduce, cutting MoE network traffic 8×, and fused rank-order FP32 summation directly to BF16 (`k_ink2_ar_sum_bf16`). Prefill jumped 2× immediately (`294 → 599 tok/s`).
- **Warp-parallel router & plan for `NE = 384` (iter 3).** [gr8](https://github.com/kindlingai/gr8)'s fast warp router and single-block expert planner were gated at `NE <= 256`; Inkling 2 Small has `384` experts, so it fell back to a slow path (`42.9 ms` per `M=8` step). Extending `k_pick_warp` and `k_plan_fast_512` to `NE <= 512` cut router time to `1.27 ms` and jumped code decode `33.5 → 48.2 tok/s`.
- **Prefill chunking + `NT=8` MoE prefill + zero-copy RDMA (iters 4–5).** Raised prefill chunk size to `2,048` (later `4,096`), added zero-spill `NT=8` MoE prefill tiles with dead-column skip, and wrote attention/MoE partials directly into the RDMA send slot.
- **`GQA = 6` grouped FlashDecode TC + TP=4 INT8 MTP body & device argmax (iter 6).** Extended grouped FlashDecode Tensor Core attention (`16-bit hi+lo` exact BF16 `P@V`) and grouped MTP attention to `GQA = 6` (`24×` fewer KV reads, jumping 128k post-prefill decode from `12.2 → 28.4 tok/s`), enabled TP=4 INT8 quantization on the 5-layer MTP drafter body, and moved MTP greedy argmax to a 16-byte device-side RDMA exchange.
- **Bit-exact flat FP32 Reduce-Scatter + BF16 All-Gather prefill fabric + `GQA = 6` `PF_ATTN_V2` (iter 7).** Cut bottleneck prefill ring traffic **2.67×** while staying bit-exact, extended zero-spill `PF_ATTN_V2` (`cp.async`, `ldmatrix`, `hi+lo` `P@V`) to `GQA = 6`, and routed prefill router logits through cuBLAS BF16 TC. Prefill surged to `1,216–1,325 tok/s`.
- **Calibrated adaptive speculation (iter 8).** Enabled `GR8_S2_ADAPT=1` with a cost curve measured directly on our 4× Spark cluster (`GR8_INK2_S2_COST=35.5,5.13,6.5,1.0,0.0,0.0`), boosting prose `30.8 → 35.4 tok/s`.
- **Balanced 2×/2× bidirectional TP=4 ring relay + 90 KiB `attn_res_fast` (iter 9).** Even ranks relay CW (`Port 0 → 1`) and odd ranks relay CCW (`Port 1 → 0`), balancing all 8 directed RoCE links from `3×/1×` to exact `2×/2×` (**1.5×** effective ring bandwidth). Raised `k_ink2_attn_res_fast` dynamic SMEM cap to `90,112 B` for layers 36–47 (`D = 8, 9`) and skipped redundant Split-K reductions on fused QKV (`tiles >= 192`). Code decode jumped `53.9 → 59.4 tok/s`.
- **TP=4 CUDA graphs + device greedy trunk argmax + fused router Split-K reduce-pick (iter 11).** Lifted [gr8](https://github.com/kindlingai/gr8)'s `TP=1`-only CUDA graph gate using a device-resident fabric step counter and parity-keyed graph cache, and added device-side greedy trunk argmax (16-byte RDMA exchange, zero host sync). Code jumped to `61.2 tok/s`, counting to `95.1 tok/s`.
- **Single-stream `SESS=1, CAP=1048576, --prefill 4096` (iter 12–13c).** Dedicated the entire KV pool to one full 1M BF16 stream (`1,048,562` tokens, `2.6–3.1 GiB` free at boot, `1.3–2.1 GiB` free post-benchmark with zero OOMs) and raised prefill chunk size to `4,096` (`8k: 1,336`, `32k: 1,398`, `128k: 1,256 tok/s`).
- **2-bit block-32 proxy screen + exact native BF16 top-128 rescore for greedy trunk `lm_head` (iter 13c).** Inspired by [Basalt](https://github.com/jesdga95/basalt)'s `head_proxy.cuh`: screens each rank's `50,304` vocab rows with a `69.1 MiB` 2-bit proxy (chunked at `MAX_M = 4` to stay at 2 CTAs/SM with zero register spills), selects top-128 candidates via deterministic 2048-bin histogram, and rescores all 128 in **100% exact native BF16** directly into `f.send`. Microbenchmarked **2.5×–4.8× faster** (`2.56–4.02 ms → 0.53–1.42 ms`) with 5/5 exact greedy parity; requests asking for `logprobs` or `temp > 0` bypass cleanly to full-vocab BF16.

### What didn't make the cut (and why)

- **Q4_0 MTP drafter (full body in iter 10, `lm_head`-only in iter 13b).** Full Q4_0 saved `1.2 ms/step` and `264 MiB/Spark`, and Q4_0-only MTP `lm_head` saved `0.93 ms/step` (pushing prose to `39.6 tok/s` and structured to `85.5 tok/s`), but in both cases 4-bit logit noise dropped code acceptance from `0.74 → 0.65` (`52.1–56.6 tok/s`). Kept opt-in via `GR8_INK2_MTP_Q4`; default stays INT8.
- **2-bit screen + BF16 rescore inside the 7-step MTP RNN (iter 13a).** Running `top-128 + BF16 rescore` seven times per round (`1.67 ms`) was slower than our existing INT8 `fold_w` kernel (`0.48 ms`). Using `head2` for the trunk and INT8 for MTP gave the best of both worlds.
- **Blackwell PDL (`griddepcontrol`, audited from Basalt).** Microbenchmarked inside a CUDA graph on `sm_121a` across 480 small kernel boundaries: `0.529 → 0.395 ms` (`-0.134 ms`, `0.28 µs/boundary`). On an `8 ms/step` single-GPU model that's meaningful; on our `67–70 ms/step` sparse-MoE cluster step the total gain is `<0.6 ms (<0.9%)`, inside run-to-run noise.
- **Tree-style speculative verification.** Unlike dense models where extra verify rows are nearly free, each extra verify row on a 384-expert sparse MoE activates new experts (`~5–6 ms/row`). A depth-1 second branch with `p2 ≈ 0.15` yields `+10.7%` accepted tokens for `+11.8%` step cost (break-even or negative).

### Precision

<div class="table-wrap table-text"><table><thead><tr><th>part of the model</th><th>precision</th></tr></thead><tbody><tr><td>Routed MoE experts (layers 0–39 / 40–47)</td><td>NVFP4 / MXFP8, native checkpoint weights</td></tr><tr><td>Attention projections (QKV, output), router, norms, sconv, embeddings, vision tower</td><td>BF16</td></tr><tr><td>Trunk LM head (greedy)</td><td>2-bit block-32 proxy screen + exact native BF16 top-128 rescore (full BF16 for sampling / logprobs)</td></tr><tr><td>KV cache &amp; prefill attention</td><td>BF16 (no FP8 KV or FP8 prefill attention)</td></tr><tr><td>Cross-rank all-reduce / prefill RS+AG</td><td>FP32 accumulation → BF16 (no FP8 comms)</td></tr><tr><td>Built-in 5-layer MTP drafter (draft-only; trunk always verifies in exact BF16)</td><td>INT8 weights (body, LM head, fold_w); BF16 drafter KV cache</td></tr></tbody></table></div>

### Hardware roof-line

Per verify step (`avg M ≈ 5.5` rows, ~40 active experts per layer), each Spark streams **~6.9 GB** of weights and activations over LPDDR5X (`~190 GB/s` sustainable at `1.8 GHz`) and executes **114** 200G RoCE ring collectives (`~5.5 ms`), giving a physical lossless floor of **~65–68 ms/step** against our measured **61.9–70.8 ms/step** — within ~3–5% of the hardware limit at `1.8 GHz`.

## Run it

On one DGX Spark (with any running inference container stopped so unified RAM is free for `nvcc`):

```bash
git clone https://github.com/platform-q-ai/inkling-small-4x-spark
cd inkling-small-4x-spark
./scripts/build.sh
```

That clones upstream [kindlingai/gr8](https://github.com/kindlingai/gr8) at `f23ab48`, applies `patches/0001`–`0010`, compiles `g6m4_ink2` (`MODEL=ink2`), and writes `out/g6m4_ink2` and `out/options.py`. Copy `out/`, `compose.yaml`, and `.env` (from `.env.example`) to all four Sparks:

```bash
GR8_MODEL=ink2
MODEL=/models/ink2
MODEL_DIR=/path/to/Inkling-2-Small
LOCAL_BIN_DIR=./out
PEERS=10.1.0.1,10.1.0.2,10.1.0.3,10.1.0.4
SHAPE=ring
MTP=7
CAP=1048576
SESS=1
REUSE=1
GR8_IMAGE=ghcr.io/kindlingai/gr8:v1.8.0
EXTRA_ARGS=--prefill 4096
EXTRA_ENV=GR8_INK2_VISION=1 GR8_INK2_CUBLAS_PREFILL=1 GR8_INK2_TC_PREFILL_ATTN=1 GR8_INK2_PF_ATTN_V2=1 GR8_INK2_PF_ATTN_FP8=0 GR8_INK2_KV_FMT=bf16 GR8_INK2_DEC_GRP_TC=1 GR8_INK2_LOCAL_GRP=1 GR8_INK2_GPU_HEAD_PACK=1 GR8_S2_ADAPT=1 GR8_INK2_S2_COST=35.5,5.13,6.5,1.0,0.0,0.0
```

Start all four nodes (`docker compose up -d`). The cluster boots in ~72 s and serves an OpenAI-compatible endpoint at `http://<head-ip>:8100/v1`, model `inkling-2-small` (`max_model_len: 1,048,562`). You can check 5/5 greedy parity against full-vocab BF16 with `python3 scripts/verify_greedy_parity.py --url http://<head-ip>:8100/v1`.

## Pairing with Inkling 2 Mini on RTX 5090

In practice, this 4× Spark cluster acts as the **orchestrator** (long-context planning, architecture review, multi-file debugging across up to **1M tokens** in full BF16) while farming out fast inner-loop edits, tests, and tool execution to [Inkling 2 Mini on a single RTX 5090](2026-11-26-inkling-2-mini-rtx-5090-recipe.html) (~505 tok/s single stream, ~1,040 tok/s across four agents).

## Credits

- **[KindlingAI / gr8](https://github.com/kindlingai/gr8)** (MIT Licence, `gr8 engine contributors`, led by [@adapt-ai-systems](https://github.com/adapt-ai-systems), [@coffee-the-dev](https://github.com/coffee-the-dev), and [@mmastrac](https://github.com/mmastrac), with TP=4 ring and engine contributions from [@eqvse](https://github.com/eqvse), [@cl83](https://github.com/cl83), [@jakejharris](https://github.com/jakejharris), [@knapcio](https://github.com/knapcio), and [@chuck-ads](https://github.com/chuck-ads)). Everything here is a patch series on top of `gr8 v1.8.0`: the Inkling 2 CUDA kernels, RoCE RDMA fabric, S2 speculative scheduler, Rust frontend/loader, Docker packaging, and `gr8bench` precision/throughput suite are all `gr8`'s.
- **[Thinking Machines Lab](https://huggingface.co/thinkingmachines/Inkling-2-Small)** (Apache-2.0) for Inkling 2 Small, its 23-layer vision tower, and its built-in 5-layer MTP drafter.
- **[Basalt](https://github.com/jesdga95/basalt)** by Jesús Gulfo (MIT Licence), whose `head_proxy.cuh` inspired our 2-bit block-32 proxy screen + exact native BF16 top-128 trunk rescore kernel and whose `pdl.hpp` guided our Blackwell PDL evaluation. No Basalt source code is copied.
- **[TensorFold](https://github.com/ashhart/TensorFold)** (Ash and Mia) and **[Strata](https://github.com/Niko1221/Strata)**, whose public repositories we audited during the later iterations (confirming our 2×/2× ring relay geometry and explaining Metal 3-bit EXL3 vs. CUDA BF16 trade-offs).
