# Engine measurements on Strix Halo

The 1bit engine's own measured numbers across models, routes and releases, on a Strix Halo box (Ryzen AI MAX+ 395,
Radeon 8060S `gfx1151` + XDNA 2 NPU). This page is the wiki copy of the engine-side data behind our internal scoreboard.
It lists **our own measurements only**: the engine is built to be compatible with the rest of the Strix Halo field
(Lemonade picks a backend per model), so other engines' figures are not ranked here. Reference runs of other
engines on the same box exist and are kept with the source data.

**Data as of 2026-12-05 13:3x UTC.** Every table carries the date of its own runs. All rows are **verified** (measured by
us) unless they say otherwise.

Related pages: [Qwen4-35B-A3B leaderboard](Qwen4-35B-A3B-Leaderboard), [Qwen3.8-27B leaderboard](Qwen3.8-27B-Leaderboard),
[[1bit OS]], [[GPU HRX and Vulkan]].

## The 95 % same-top-1 line

An advertised quant must keep at least **95 %** of next tokens the same as full precision, or it carries a warning. The
per-file table below marks each file against it; fine-tunes are not judged (their distance is from the base model, not
from their own full precision).

## Release checks

What the release check recorded on the board with Secure Boot on, booted live from the stick and then installed to the
NVMe.

**v2026.48 (23 Nov)**: 1bit OS v2026.48 (engine `e697c40a`, image sha256 `839a798d`); both runs 39 rows, **33 PASS, 6 SKIP,
0 FAIL** (the first installed run had 2 failures, engine #3342, fixed by #3343 and #3345 before the runs below).

| model | device | live stick | installed disk |
|---|---|---|---|
| Qwen3-0.6B-NPU-1bit | NPU | chat 96.5 / 97.2 tok/s | chat 94.9 / 96.6 tok/s |
| Qwen3-0.6B-NPU-1bit | NPU | bench: TTFT 312.5 ms, prefill 86.4, decode 92.2 tok/s | bench: TTFT 312.7 ms, prefill 86.4, decode 89.8 tok/s |
| Qwen3-4B-Instruct-2507-1bit | GPU (HRX) | chat 49.2 tok/s | chat 51.0 tok/s |
| Qwen3-0.6B-NPU-1bit | NPU | 512-token turn, streaming after a reload, a 400/600/1,000-token ladder and a queued second chat: all answered, 0 NPU timeouts, both runs | same |

**v2026.47 (22 Nov)**: 1bit OS c34, live stick then NVMe install.

| model | device | measured |
|---|---|---|
| Qwen3-0.6B | NPU | chat 96.6-98.2 tok/s |
| Qwen3-0.6B | NPU | bench: TTFT 315 ms, prefill 85.7 tok/s, decode 91.7 tok/s |
| Qwen3-4B-Instruct-2507 | GPU (HRX) | chat 46.5-50.0 tok/s |
| SD-Turbo | GPU | 512 px image in 17 s |

## Per-model engine numbers

Single measurements of our engine per model, from the arm files of each run. tok/s unless marked; "route" is the GPU
path the number was taken on.

| model | file | route | measured | date |
|---|---|---|---|---|
| Qwen3.8-27B | UD-Q4_K_XL | llama.cpp HRX, MTP | tg128 at empty context **24.51** (11.83 without MTP) | 4-9 Nov |
| Qwen3.8-27B | UD-Q4_K_XL | llama.cpp HRX | pp512 268.6, pp4096 397.4, TTFT 5.90 s (2K chat; `--no-strict-device`) | 7 Nov |
| Qwen3.8-27B | UD-Q4_K_XL | llama.cpp HRX | decode 10.79 (64 tokens) | 10 Nov |
| Qwen3.8-27B | NVFP4 + MTP | llama.cpp HRX + our HIP kernels | decode 23.66 | 13-14 Nov |
| Qwen3-0.6B | GGUF | llama.cpp HRX | pp512 3,772, tg128 300.94; decode 345.0 (64 tokens) | 9-10 Nov |
| Qwen3-4B | Q4_K_M | llama.cpp HRX | pp512 2,287, decode 77.79, TTFT 2K 0.92 s | 13-14 Nov |
| Qwen3-4B | Q4_K_M | llama.cpp HRX (engine main `2a821b55`) | pp512 3,210, tg128 75.5, 4 streams 193-208 aggregate | 21 Nov |
| Qwen3-Coder-30B-A3B | Q4_K_M | llama.cpp HRX, two slots | pp4096 1,611, decode 86.60 | 4-9 Nov |
| Qwen3-Coder-30B-A3B | Q4_K_M | llama.cpp HRX (engine main `2a821b55`) | pp512 1,627, tg128 74.4, pp16384 1,087, tg128 at 16K 46.9 | 21 Nov |
| Qwen3.6-35B-A3B | UD-IQ4_XS | llama.cpp HRX | prefill 710.07, decode 57.41 | 13-14 Nov |
| Qwen3.6-35B-A3B | UD-Q4_K_XL | llama.cpp HRX | plain decode (code) 59.3-59.8; 16k needle prefill 1,573-1,619, decode 53.4-54.7 | 23-24 Nov |
| Qwen3.8-Flash-Next | UD-IQ4_XS (2 Nov file) | llama.cpp HRX | pp512 419, pp4096 569, tg128 26.1, tg128 at 8K 13.0, TTFT 3.75 s | 2 Nov |
| Qwen3.8-Flash-Next | UD-IQ3_XXS | llama.cpp HRX | prefill 652 on an 18,000-character prompt (engine #572, bar 500); 7.28 decode at a 19,031-token prompt (engine #679, bar 20.0) | 13 / 21 Nov |
| ZAYA1-8B | Q4_K_M | llama.cpp HRX | pp512 1,922-2,010, tg128 154-156.46 | 9-14 Nov |
| Bonsai-2-27B | ternary | llama.cpp HRX | pp512 149, tg 15.2 | 4-9 Nov |
| Qwen4-35B-A3B | unsloth UD-Q4_K_XL | llama.cpp HRX (engine main `02bf9bca`) | pp2048 612 / 324 / 213 and tg128 25.49 / 14.44 / 8.37 at depth 0 / 8,192 / 32,768 | 5 Dec |

Notes: the Qwen4 falloff with depth comes from 183 of 6,726 graph nodes running off HRX (engine #3824, open). The 27B
`--parallel 4` arm of this harness stopped on HRX NaN logits (engine #1346) before the f16-range fixes of engine #2159 and
#2293 and has not been re-run with this harness; four streams served cleanly in a later run (37.7 tok/s aggregate).
gpt-oss-120b short-prompt cells were taken on a contended box and are not shown. No tok/J figure is shown: no arm passed
the attributable-power rule.

## Lemonade's benchmark method on our engine (27 Nov)

Lemonade's nightly benchmark (bench-nightly `7231d95f`, files unchanged): `lemonade bench` context-4k at 4096 and
context-32k at 32768, 3 runs + 1 warmup; PP = input tokens / fastest TTFT; 45-question accuracy, temperature 0, seed 42.
Same model file for every run (unsloth UD-Q4_K_XL).

| model | scenario | TG (tok/s) | PP (tok/s) | TTFT | memory | accuracy (45) | busy power |
|---|---|---:|---:|---:|---:|---|---:|
| Qwen3.5-4B | context-4k | 54.27 | 1,633 | 2,038 ms | 11.1 GB | 0.978 | 85.5 W |
| Qwen3.5-4B | context-32k | 47.35 | 1,626 | 15,346 ms | 15.3 GB | (same run) | |
| Qwen3.8-27B | context-4k | 13.11 | 322.2 | 10.3 s | 31.7 GB | 44/45 = 0.978 | 85.0 W |
| Qwen3.8-27B | context-32k | 10.88 | 307.8 | 80.8 s | 42.3 GB | (same run) | |

Memory: our fallback route allocates 4 slots x context by default.

## Loom route gate (engine #3158, 23-27 Nov)

The GPU route moves to Loom model by model. A model is routed only if its accuracy against the CPU arbiter is at least
the fallback route's (near-tie rule) and Loom is faster beyond the run-to-run spread; 4 interleaved rounds, one server at
a time. Absolute Loom numbers for the 27B are on the [Qwen3.8-27B page](Qwen3.8-27B-Leaderboard).

| model | accuracy | route |
|---|---|---|
| Qwen3.8-27B UD-Q4_K_XL | 87.5 % = 87.5 % vs the CPU arbiter | routed (#3390); re-checked on hrx-loom 0.3.0 |
| Qwen3-0.6B | pass | routed |
| Qwen3-4B | pass | routed |
| Qwen3-8B | pass | routed |
| Qwen2.5-Coder-7B-Instruct | pass | routed |
| Qwen2.5-Coder-1.5B-Instruct | pass | routed |
| GLM-4.7-Flash Q4_K_M | Loom 87.5 %, fallback 62.5 % vs the CPU arbiter | route merged (#3523), withdrawn (#3535) when the card became unavailable; returns via upstream loom-skills #1681 |
| ZAYA1-8B Q4_K_M | 8/8 = 8/8 (near-tie rule) | not routed: short decode not faster, no card path (#3385) |
| Inkling-2-Mini | every split a near-tie | routed (no-fallback clause: the fallback refused it under strict placement) |

Loom KLD is "cannot tell" on every row: loom-serve returns no log-probs (loom-fun/loom-skills#1680). Qwen3-1.7B (our port)
is gated and not routed.

## Inkling-2-Mini on the Loom route (22-27 Nov)

loom-fun's Loom card (Jeremy Fowers, Daniel Holanda; card `a8354e77`, UD-Q4_K_XL) on hrx-loom 0.3.0, preset chat 4 x 262144,
3 runs per cell, median [min-max], tok/s; decode = (completion tokens − 1) / (last − first token time); 16.8k prefill =
prompt tokens / TTFT on a 16,819-token needle prompt. Balanced = 85 W socket limit; performance = EC in performance mode,
peak Tctl 90 C. Energy is the APU's socket PPT at 1 Hz.

| arm | code decode | reasoning decode | sustained 2048 | 16.8k prefill | 16.8k decode | J/tok (code) | checks |
|---|---|---|---|---|---|---|---|
| draft d=3, performance (23 Nov) | 79.9 [78.9-81.5] | 73.9 [71.7-75.6] | 64.5 [57.5-70.9] | 2,258 [2,252-2,263] | 51.7 [49.3-51.8] | 1.4 (113 W) | needle 3/3, 17x23 6/6 |
| draft d=3, balanced (22 Nov) | 74.6 [70.2-76.9] | 65.8 [64.0-67.3] | 58.8 [52.2-64.8] | 2,022 [2,021-2,046] | 46.4 [44.3-46.5] | 1.1 (85 W) | needle 3/3 |
| d=0, performance (23 Nov) | 47.3 [47.3-47.3] | 47.1 [47.0-47.1] | 45.0 [45.0-45.1] | 2,271 [2,255-2,273] | 40.2 [40.2-40.5] | 1.8 | needle 3/3 |
| d=0, balanced (22 Nov) | 43.2 [43.1-43.2] | 43.7 [43.0-43.8] | 41.3 [41.1-42.6] | 2,026 [2,015-2,035] | 36.7 [36.4-37.4] | 1.9 | needle 3/3 |

Greedy text against a teacher-forced HF reference: code 96.3 %, reasoning 98.5 % (no KLD: loom-serve exports no logits).

**Long context** (needle prompts of 32,769 / 64,513 / 131,073 tokens, recall checked, 256 out, 3 runs, PP / TG tok/s):

| context | balanced d=0 | balanced d=3 | performance d=0 | performance d=3 | recall |
|---|---|---|---|---|---|
| 32k | 1,827 [1,730-1,840] / 37.2 | 1,769 [1,763-1,836] / 66.4 | 2,071 [2,017-2,111] / 36.7 | 2,074 [2,051-2,100] / 67.3 | 3/3 every cell |
| 64k | 1,385 [1,354-1,454] / 30.5 | 1,363 [1,355-1,372] / 41.8 | 1,590 [1,550-1,622] / 30.4 | 1,631 [1,628-1,657] / 42.4 | 3/3 every cell |
| 128k | 938 [914-948] / 21.3 | 912 [911-914] / 30.7 | 1,084 [1,078-1,085] / 21.2 | 1,045 [1,019-1,055] / 31.1 | 3/3 every cell |

Load: model registered in 8.1-8.3 s; first reply 15.2-15.4 s cold, 9.1 s warm (both modes).

**Concurrent requests** (24 Nov, balanced, the shipped 1bit-MONSTER/Inkling-2-Mini-loom card; C requests started together,
256 out; aggregate decode = sum(tokens − 1) / (last token − latest first token); aggregate / per request, tok/s):

| configuration | 1 | 4 | 8 | 16 | 32 | 64 |
|---|---|---|---|---|---|---|
| shipped preset (d=3) | 55.8 / 55.8 | 100.5 / 25.1 | 134.1 / 16.8 | 186.0 / 11.6 | 229.1 / 7.5 | all 503 |
| 64 x 32K deployment (d=0) | 50.9 / 50.9 | 99.5 / 24.9 | 134.1 / 16.8 | 184.2 / 11.5 | 216.8 / 6.8 | 301.5 / 7.5 (40 of 64 admitted) |

At 64 requests the limit is loom-serve's admission queue (`pending_requests`, default 32), which answers HTTP 503. Drafting
neither helps nor hurts from 4 requests up.

**Native-format arms** (engine #3333, 23-27 Nov). Arm A reads layers 20-23's routed experts as published MXFP8 (the rest as in
the GGUF); arm B adds NVFP4 attention and output head. Speed on Loom (draft d=3, interleaved rounds); KLD on
weight-equivalent GGUFs against the shared Hugging Face reference (16 chunks, 4,080 positions).

| arm | decode @0.7k / @5.6k | cold prefill, 5.6k | mean KLD | same top-1 | PPL ratio |
|---|---|---:|---:|---:|---:|
| GGUF card (loom-fun, stock) | 57.5 / 52.5 | 2,078 | 0.004571 | 98.02 % | — |
| A, as published (native NVFP4 + MXFP8) | 57.2 / 52.5 | 2,067 | 0.004583 | 97.99 % | 0.9992 |
| B, speed (A + NVFP4 attention and head) | 65.8 / 63.1 | 1,998 | 0.018259 | 95.07 % | 1.0115 |

Arm A, rebuilt on Unsloth's mainline GGUF layout, passed the #3158 gate on 27 Nov (near-tie rule 8/8; 17x23 3/3 at
90.7-91.1 tok/s; 16k needle 3/3, prefill 2,085-2,094, decode 53.3-54.0) and is what 1bit OS ships (#3553).

## Per-file accuracy and speed, interim (27 Nov)

KLD and same top-1 against the original weights on the CPU arbiter (llama.cpp, `--no-repack`); speed and GSM8K-40 on the
route the file is served on. Decode = code / prose / short prompts, 256 tokens.

| file | route | size (GiB) | KLD | same top-1 | 95 % line | speed (tok/s) | GSM8K-40 |
|---|---|---:|---:|---:|---|---|---|
| Inkling-2-Mini, our native NVFP4 + MXFP8 card | Loom, preset chat, d=3 | 20.33 | 0.004583 | 97.99 % | above | decode 59.8 / 51.8 / 53.5, prompt 1,733 (8,492 tok) | 39/40 thinking off, 39/40 on |
| Inkling-2-Mini, unsloth UD-Q4_K_XL | Loom, no drafter | 16.42 | 0.004024 | 97.89 % | above | decode 41.2 / 41.3 / 40.8, prompt 980 (8,494 tok) | 39/40 off, 39/40 on |
| Inkling-2-Mini, unsloth UD-IQ3_XXS | CPU arbiter only | 10.86 | 0.0210 | — | — | — | — |
| Inkling-2-Mini, unsloth UD-Q2_K_XL | CPU arbiter only | 8.51 | 0.0503 | — | — | — | — |
| Inkling-2-Mini, unsloth UD-IQ1_S | CPU arbiter only | 7.23 | 0.0839 | — | — | — | — |
| Inkling-2-Mini, bartowski bf16 (floor of the method) | CPU arbiter only | 48.64 | 0.00369 | 98.04 % | above | — | — |
| Qwen3.8-27B, unsloth UD-Q4_K_XL | Loom, card `3e43d41d` | 16.44 | 0.00524 | 96.94 % | above | decode 35.3 / 30.3 / 27.3, prompt 537 (7,286 tok) | 39/40 |
| Qwen3.8-27B, unsloth UD-Q4_K_XL | llama.cpp HRX | 16.44 | 0.00524 | 96.94 % | above | tg128 12.2, MTP 28.8 / 23.5 / 20.1, pp512 506, prompt 438 | 39/40 |
| Qwen3.8-27B, cdiamond iMatrix-NVFP4-MTP | llama.cpp HRX | 15.94 | 0.03217 | 92.89 % | below | decode 12.5, MTP 24.4, pp512 506 | 39/40 |
| Qwen3.8-27B, huihui-ai abliterated Q4_K (fine-tune, not judged) | llama.cpp HRX | 15.66 | 0.02914 | 92.65 % | not judged | decode 12.8, MTP 24.2, prompt 487 | 39/40 |
| Qwen3.8-27B, byteshape IQ4_XS-3.84bpw | llama.cpp HRX | 12.18 | 0.04975 | 91.63 % | below | decode 10.4, drafter 15.8, prompt 187 | — |

Inkling-2-Mini: CPU accuracy complete for 62 published files plus 5 gap quants of ours, 0 failures; the table is a summary.
llama-bench failed on HRX for the huihui and byteshape files (engine #3585); their speed is from `1bit serve`. QAT side
table against BF16: Qwen3.5-4B QUASAR Q4_0 KLD 0.0409 at 2.51 GiB, bartowski Q4_0 0.0478 at 2.58 GiB; gemma-4-E4B QUASAR
Q4_0 0.1466, bartowski Q4_0 0.3324 at the same size.

## Prefix caching (8 Nov)

How much prefix reuse `1bit serve` already has, as computed-token counts on Qwen3-4B (timings not quoted: the box was
contended).

| case | computed tokens |
|---|---|
| same prefix, same slot | 1 of 1,646: reuse is complete |
| five chat turns | only each new turn (117 / 122 / 129 / 132) |
| branching A+X / A+Y | the prefix survives; the other branch's tail is lost (+422 tokens against a radix tree) |
| 8 tails, one slot | 6,033 against a radix ideal of 4,504 (+34 %) |
| different slot | the same prompt on slot 2 recomputes all 1,646 tokens; a cross-slot index would close this |

## Tuning (27 Nov onward)

A full Hyperloom (v1.2.0) run over all 28 catalogue models. A setting counts only after an A C A C re-validation with every
gate passing (HRX fallback: KLD ≤ 0.01 + greedy text; Loom: needle + 17x23 + greedy text + Lemonade's 45 questions). No
validated setting yet: on Inkling-2-Mini the draft-depth screen found nothing above the shipped depth 3; the 27B's two
candidates are queued for re-validation; the other models are to do.

## Not shown

- NPU kernel, NPU runtime and NPU route work in progress: private work (not shown). Shipped NPU numbers are in the release
  checks above.
- Comparisons with other engines and their published figures (see the introduction).

## How it was measured

- One Strix Halo box (Ryzen AI MAX+ 395), one GPU job at a time unless a table says otherwise, 0 GPU faults on the runs shown.
- llama-bench pp/tg on HRX0; serve decode timed on streamed requests as (completion tokens − 1) / (last − first token time).
- Accuracy: llama-perplexity KL divergence and same top-1 against the original weights (CPU arbiter), greedy agreement with
  the CPU arbiter for the route gate, needle recall and the 17x23 arithmetic check for long-context runs.
- Labels: every row on this page is **verified** (we ran it).
