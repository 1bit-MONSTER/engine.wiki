# Qwen4-35B-A3B leaderboard

Qwen/Qwen4-35B-A3B (Apache-2.0) on Strix Halo: which quantized files keep the model's next-token choices, and how fast
each engine runs them. **Ours** rows are measured by us on a Strix Halo box (Ryzen AI MAX+ 395, `gfx1151`);
**theirs** rows are copied from each project's own published page and are not re-run here unless a row says so.
This page is the wiki copy of the data behind our internal Qwen4 board.

**Data as of 2026-12-05 18:40 UTC.** Every row keeps the date of its own measurement or source.

## Quality gate

Qwen4 quants are gated by the **confident-token rule** (decided 5 Dec 2026): a file passes when it keeps **at least 99 %**
of next tokens the same as the F32 reference **on positions where the F32 top-1/top-2 logit gap is above 1 nat** (62.6 % of
positions), and its **mean KLD is always published** next to it.

Why: the raw 95 % same-top-1 line used for other models cannot be reached by any file computed in BF16. The published BF16
weights themselves read 94.939 % against F32, and the smallest file that clears raw 95 % is about 78 GiB. The misses are
near-ties: at a flipped position the median F32 gap is 0.135 nats, and the 2.7 % of positions with a gap under 0.05 nats flip
about half the time in every arm, BF16 included. Restricting the count to confident positions separates real damage from that
noise. Other models keep the raw 95 % line. Evidence and discussion: engine PR #3757.

| file | size (GiB) | confident top-1 (gap > 1 nat) | ± | mean KLD | gate | same top-1, all positions (context) |
|---|---:|---:|---:|---:|---|---:|
| BF16 (control, the published weights) | 103.46 | 99.736 % | 0.051 | 0.016794 | control | 94.939 % |
| unsloth UD-Q8_K_XL | 58.01 | 99.677 % | 0.056 | 0.022158 | **pass** | 94.252 % |
| unsloth UD-Q4_K_XL | 33.75 | 99.041 % | 0.096 | 0.047572 | **pass** | 91.201 % |

The same measurement on PaoAI's published Qwen4 STRIX files is recorded under "Other Qwen4 builds" below, not ranked here. Confident-position
rows for the mixed-precision arms (M1-M9) were not re-run.

## Raw same-top-1 against F32 (context)

64 chunks x 512 tokens of wikitext-2 (16,320 scored positions), llama-perplexity KL divergence against F32 logits, upstream
llama.cpp `8b42ea7` on the CPU. "±" is the binomial standard error on same top-1; arms M1-M9 are our mixed-precision recipes
(Q8_0 experts, F16 elsewhere). The last column is the old raw 95 % line, kept for context only; it is not the Qwen4 gate.

| arm | what | size (GiB) | same top-1 vs F32 | ± | mean KLD | raw 95 % line (context) |
|---|---|---:|---:|---:|---:|---|
| F16 | F16, no quantization (F16 activations) | 103.46 | 99.369 % | 0.062 | 0.001031 | above |
| M6 | experts Q8_0 except layers 0-7 F16; PLE and rest F16 | 80.96 | 95.558 % | 0.161 | 0.012646 | above |
| M3 | PLE Q8_0, rest F16 | 85.58 | 95.282 % | 0.166 | 0.015130 | above |
| M9 | M6 with experts of layers 24-39 at Q6_K | 78.06 | 95.165 % | 0.168 | 0.014768 | above |
| M7 | experts Q8_0 except layers 0-3 F16; PLE and rest F16 | 78.15 | 95.000 % | 0.171 | 0.015910 | above |
| BF16 | BF16 (the published weights), BF16 compute | 103.46 | 94.939 % | 0.172 | 0.016794 | below |
| M8 | experts Q8_0 except layers 0-1 F16; PLE and rest F16 | 76.74 | 94.669 % | 0.176 | 0.017296 | below |
| M1 | experts Q8_0, rest F16 | 75.34 | 94.516 % | 0.178 | 0.019624 | below |
| UD-Q8_K_XL | unsloth UD-Q8_K_XL | 58.01 | 94.252 % | 0.182 | 0.022158 | below |
| plain-Q8_0 | plain Q8_0 from the same BF16 | 55.02 | 93.297 % | 0.196 | 0.028898 | below |
| UD-Q6_K_XL | unsloth UD-Q6_K_XL | 48.63 | 93.009 % | 0.200 | 0.032951 | below |
| UD-Q5_K_XL | unsloth UD-Q5_K_XL | 40.23 | 92.188 % | 0.210 | 0.036201 | below |
| mix-q4body-q8engram | mix: Q4 body + Q8 engram | 43.29 | 91.305 % | 0.221 | 0.045023 | below |
| UD-Q4_K_XL | unsloth UD-Q4_K_XL (Lemonade's GGUF entry) | 33.75 | 91.201 % | 0.222 | 0.047572 | below |

Notes: the F16 row is a control (F16 compute noise only, 99.369 %); the BF16 row is the published weights themselves and sits
0.06 points under the raw line. Across these rows, flips track mean KLD closely (flips about 39.6 x sqrt(KLD)), so raw 95 %
needs a mean KLD of about 0.0165 or lower, which BF16 compute alone (0.0168) does not reach. One more arm (M9b) is still running
and is not shown.

## Our measurements

"verified" = we ran it. Decode and prefill are tok/s; the 4-stream column is aggregate decode.

| entry | engine | hardware | size (GB) | same top-1 | KLD | decode (tok/s) | prefill 1k | prefill 8k | prefill 32k | 4 streams | status | label |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1bit sweet-spot candidate (arm M6, chosen under the raw 95 % line) | 1bit engine (Loom route, our kernels) | Strix Halo (AI MAX+ 395) | 86.9 | 95.558 % | 0.012646 | — | — | — | — | — | candidate | verified |
| 1bit engine route, main 02bf9bca (llama.cpp 14b72b76, HRX) | 1bit engine (llama.cpp HRX route) | Strix Halo (AI MAX+ 395) | 36.2 | — | — | 25.49 | — | — | — | — | measured | verified |

Row notes:

- **1bit sweet-spot candidate (arm M6, chosen under the raw 95 % line)**: Arm M6 from the raw table above (experts Q8_0 except layers 0-7 F16). Size here is GB; 80.96 GiB. Chosen under the raw 95 % line; under the confident-token gate UD-Q4_K_XL (33.75 GiB) also passes, so the sweet-spot choice is open again. Its speed on our kernels is not measured yet.
- **1bit engine route, main 02bf9bca (llama.cpp 14b72b76, HRX)**: The engine's llama.cpp HRX route (engine main `02bf9bca`, llama.cpp `14b72b76`) on unsloth UD-Q4_K_XL, llama-bench `-p 2048 -n 128 -r 3`, 5 Dec: pp2048 612 / 324 / 213 and tg128 25.49 / 14.44 / 8.37 at depth 0 / 8,192 / 32,768. The falloff with depth comes from 183 of 6,726 graph nodes running off HRX (including the lightning indexer); it is not a pin regression (A/B against the previous pin). The GPU route is moving to Loom model by model.

**Voided measurements.** A first 16 x 512 quant ladder against the BF16 GGUF (4 Dec 17:15Z: ggml-org Q4_K_M, unsloth UD-Q8_K_XL,
UD-Q4_K_XL, UD-IQ3_XXS, UD-Q2_K_XL and a Q4-body/Q8-engram mix) was voided the same day: a Q8 file at 93.9 % pointed at the
instrument, not the files. The gate above (64 x 512 against F32, with control rows) replaces it.

## Published by others, in the same columns (recorded)

Copied from each project's README or docs as of 4-5 Dec; not re-run by us except where an "ours" row above says so. Their same-top-1 numbers use their own reference and instrument, so they do not compare cell by cell with our F32 gate.

| entry | engine | hardware | size (GB) | same top-1 | KLD | decode (tok/s) | prefill 1k | prefill 8k | prefill 32k | 4 streams | status | label |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| loom-fun Qwen4 Loom card @b8de41dfa6c5 (revision before @0d30b911) | Loom (hrx-loom 0.3.0) | Strix Halo (DevLab runner) | 36.0 | — | — | 70.8 | 2,115.4 | 2,373.1 | 2,159.0 | 144.9 | published | recorded |
| loom-fun Qwen4 Loom card @901b9972 (older baseline; Lemonade v2026.50.3 shipped against it) | Loom | Strix Halo (DevLab runner) | 36.0 | — | — | 70.2 | 2,047 | 2,564 | 2,046 | 147.3 | superseded | recorded |
| loom-fun Qwen4 Loom card, earlier revision | Loom | Strix Halo | 36.0 | — | — | 77.02 | 1,909.9 | 2,002.2 | 1,699.1 | — | superseded | recorded |
| Qwen4-35B-A3B-Strata Ultra | Strata | their instrument | 39.6 | 97.622 % | — | — | — | — | — | — | published | recorded |
| Qwen4-35B-A3B-Strata Balanced | Strata | their instrument | 34.16 | 96.788 % | — | — | — | — | — | — | published | recorded |
| Qwen4-35B-A3B-Strata Compact | Strata | their instrument | 23.01 | 89.288 % | — | — | — | — | — | — | published | recorded |
| jesdga Qwen4-35B-A3B-Basalt NVFP4 | Basalt | RTX 5090 (NVIDIA Blackwell) | 46.2 | 95.19 % | 0.0230 | 472 | — | — | — | — | published | recorded |
| Gufo v0.40.0, AR (no draft) | Gufo | Strix Halo 128 GB | 36.2 | — | — | 58.2 | — | — | — | — | published | recorded |
| Gufo v0.40.0, MTP (the model's own blk.40 head) | Gufo | Strix Halo 128 GB | 36.2 | — | — | 82.1 | — | — | — | — | published | recorded |
| llama.cpp 59b71652 as Gufo measured it | llama.cpp (ROCm 10.1, -fa 1) | Strix Halo 128 GB | 36.2 | — | — | 42.5 | — | — | — | — | published | recorded |
| Gufo, AR at depth 0 (UD-Q4_K_XL) | Gufo | Strix Halo 128 GB | 36.2 | — | — | 58.4 | 3,306 | — | — | — | published | recorded |
| Gufo, AR at depth 8,192 | Gufo | Strix Halo 128 GB | 36.2 | — | — | 56.4 | — | 3,166 | — | — | published | recorded |
| Gufo, AR at depth 32,768 | Gufo | Strix Halo 128 GB | 36.2 | — | — | 56.2 | — | — | 3,010 | — | published | recorded |
| llama.cpp 59b71652 at depth 0, as Gufo measured it | llama.cpp (ROCm 10.1, -fa 1) | Strix Halo 128 GB | 36.2 | — | — | 42.5 | 1,282 | — | — | — | published | recorded |
| llama.cpp 59b71652 at depth 8,192 | llama.cpp (ROCm 10.1, -fa 1) | Strix Halo 128 GB | 36.2 | — | — | 40.0 | — | 1,119 | — | — | published | recorded |
| llama.cpp 59b71652 at depth 32,768 | llama.cpp (ROCm 10.1, -fa 1) | Strix Halo 128 GB | 36.2 | — | — | 35.4 | — | — | 752 | — | published | recorded |
| Gufo vs F32 CPU reference (their quality metric) | Gufo | Strix Halo 128 GB | 36.2 | 94.9 % | 0.0251 | — | — | — | — | — | published | recorded |
| Gufo vs llama.cpp 59b71652 (same instrument, their measurement) | Gufo | Strix Halo 128 GB | 36.2 | 97.2 % | 0.0190 | — | — | — | — | — | published | recorded |
| Gufo-win, AR at depth 0 (UD-Q4_K_M, Windows) | Gufo-win (Windows port) | Strix Halo 128 GB, 96 GB carve | 35.2 | — | — | 61.6 | 2,743 | — | — | — | published | recorded |
| Gufo-win, AR at depth 8,192 | Gufo-win (Windows port) | Strix Halo 128 GB, 96 GB carve | 35.2 | — | — | 58.6 | — | 1,982 | — | — | published | recorded |
| Gufo-win, AR at depth 32,768 | Gufo-win (Windows port) | Strix Halo 128 GB, 96 GB carve | 35.2 | — | — | 54.8 | — | — | 1,809 | — | published | recorded |
| Gufo-win, MTP at depth 0 (Q8_0 sidecar, adaptive 7 drafts) | Gufo-win (Windows port) | Strix Halo 128 GB, 96 GB carve | 35.2 | — | — | 71.9 | — | — | — | — | published | recorded |

Row notes:

- **loom-fun Qwen4 Loom card @b8de41dfa6c5 (revision before @0d30b911)**: Card README @b8de41dfa6c5: MTP depth 3, 49 % of drafted tokens accepted; decode 2k 72.1 / 32k 67.4; prefill 2k 2,289.1 / 16k 2,322.9; 4 streams with drafting off.
- **loom-fun Qwen4 Loom card @901b9972 (older baseline; Lemonade v2026.50.3 shipped against it)**: Card README @901b9972, the baseline Lemonade v2026.50.3 shipped against; superseded.
- **Qwen4-35B-A3B-Strata Compact**: Below the 95 % line on their own instrument.
- **jesdga Qwen4-35B-A3B-Basalt NVFP4**: NVIDIA RTX 5090, not a Strix Halo option; decode = conversation with DFlash2; prompt 16,390 tok/s.
- **Gufo v0.40.0, AR (no draft)**: `gufo bench -p 2048 -n 128` on unsloth UD-Q4_K_XL; pp is a 2,048-token prompt, not a document column. Their quality: 94.9 % top-1 / KL 0.0251 vs an F32 CPU reference (256 rows).
- **Gufo vs F32 CPU reference (their quality metric)**: 256 rows; one 190-token tool prompt with thinking off reads mean KL 0.246 (their own open issue).
- **Gufo-win, AR at depth 0 (UD-Q4_K_M, Windows)**: Windows port, UD-Q4_K_M (a different file); no quality measurement published.

## Other Qwen4 builds for Strix Halo (their claims, unverified)

| build | publisher | engine | size (GB) | their top-1 | their KLD | their reference | decode claim | prefill claim | other claims | our check |
|---|---|---|---:|---:|---:|---|---|---|---|---|
| PaoAI STRIX Q4 trunk | PaoAI | paoai-engine 2.1.0 (closed container; based on llama.cpp forks) | 23.77 (trunk only; PLE shard extra (Q8_0 21.77 GB or IQ4_NL 11.53 GB), needs --ple) | 91.88 % | 0.0404 | BF16, 4 x 4096 | 61.8-70 (MTP n_max=2) | ~2,286-2,335 at 64K | 1M context: 1,550 pp / 46.9 tg (Q4 + PLE-Q8) | Measured 5 Dec on our F32 instrument (Q4 trunk + PLE-Q8_0 on stock upstream llama.cpp, 64x512): confident top-1 98.982 ± 0.099 % (just under the 99 % confident-token gate), mean KLD 0.050945; all positions 91.091 % |
| PaoAI STRIX Q5 trunk | PaoAI | paoai-engine 2.1.0 | 26.72 (trunk only; PLE shard extra) | 93.28 % | 0.0286 | BF16, 4 x 4096 | — | — | — | not measured yet |
| PaoAI STRIX Q6 trunk | PaoAI | paoai-engine 2.1.0 | 31.36 (trunk only; PLE shard extra) | 94.06 % | 0.0214 | BF16, 4 x 4096 | — | — | — | not measured yet |
| PaoAI STRIX Q8 trunk | PaoAI | paoai-engine 2.1.0 | 38.25 (trunk only; PLE shard extra) | 94.46 % | 0.0194 | BF16, 4 x 4096 | — | — | No PaoAI tier reaches 95 %. Their reference is BF16, ours F32 (our BF16-vs-F32 control is 94.9 %), so the numbers do not compare as-is. | Measured 5 Dec on our F32 instrument (Q8 trunk + PLE-Q8_0 on stock upstream llama.cpp, 64x512): confident top-1 99.472 ± 0.072 %, mean KLD 0.029319; all positions 93.382 % |
| jcbtc Qwen4-35B-A3B-CIRU-STRIX-IU4 | jcbtc | CIRU llama.cpp v7.0.3 | — (19.0 GiB LM GGUF + Q8 embedding table paged from NVMe; ~43 GiB with MTP and mmproj) | — | — | none published | 51.86 plain / 67.15 MTP (one short request) | 2,689 at 4K | HumanEval 152/164 | Their runtime, different instrument (5 Dec, engine #3757): built from their MIT source, run on the GPU with their production profile, 64x512 against our F32 reference: same top-1 87.469 ± 0.259 %, mean KLD 0.092365; no same-runtime control row yet, so not comparable cell by cell with the CPU rows |
| Embedl Qwen4 mix + FlashHead | Embedl | llama.cpp + their FlashHead draft head | 41 (their own mix, peak 41 GB) | — | — | none published | 70 with FlashHead (llama.cpp 49, Qwen4 MTP 64) | — | Quality claim: level with UD-Q4_K_XL on GSM8K / IFEval / MMLU-Pro. Our UD-Q4_K_XL: 91.201 % vs F32 (verified). | no weights published to measure yet |
| libosmos qwen4-35b-a3b pack | libosmos | libosmos v0.24.1 (C/HIP, MIT) | 23.7 (UD-Q4_K_M with inline MTP + 41.0 GB BF16 Engram streamed from SSD; 39 GiB resident) | — | — | none published | 43.8 plain; 62.9-64.6 MTP | 1,834 at depth 0 -> 1,343 at 256K | 8 streams 151 aggregate at 32K; HumanEval 154/164; GSM8K 99/100 | speed and logit-level runs planned; their API refuses logprobs, harness route |
| smfworks qwen4-strix-halo recipe (unsloth UD-Q8_K_XL) | smfworks | stock llama.cpp ROCm | 62.3 (unsloth UD-Q8_K_XL (58.01 GiB)) | — | — | none published | 30-42 | ~850 at 27K | — | same file measured by us (verified): confident top-1 99.677 %, passes the Qwen4 confident-token gate; mean KLD 0.022158; 94.252 % on all positions |
| Strata on UD-Q4_K_XL (coldniko) | Strata (coldniko) | Strata | 36.2 (unsloth UD-Q4_K_XL) | — | — | none published for this file | 94.8 (preliminary, developer-reported) | — | Strata packs publish their own top-1 (Ultra 97.622 %, Balanced 96.788 %, Compact 89.288 %; their instrument) - see the main table. | same file measured by us (verified): confident top-1 99.041 %, passes the Qwen4 confident-token gate; mean KLD 0.047572; 91.201 % on all positions |
| Lemonade v2026.50.5 Qwen4-35B-A3B-Gufo (gufo 0.40.0, UD-Q4_K_XL) | Lemonade / gufo-org | Gufo 0.40.0 | 36.2 (unsloth UD-Q4_K_XL) | 94.9 % | 0.0251 | F32 CPU reference, 256 rows (their QUALITY.md) | 58.4 AR / 82.1 MTP | 3,306 (2,048-token prompt) | — | same-top-1 via its logprobs planned |
| Lemonade v2026.50.5 Qwen4-35B-A3B-Loom (loom-fun card) | Lemonade / loom-fun | Loom (hrx-loom 0.3.0) | 36.0 (ggml-org Q4_K_M) | — | — | none published | 70.8 (card README @b8de41df); 77.02 (REPORT.md) | 2,115 / 2,373 / 2,159 at 1k / 8k / 32k | 4-stream 144.9 | ggml-org Q4_K_M quality 87.82 % vs BF16 (64x512, older instrument); loom-serve 0.3.0 returns no logprobs |

**PaoAI STRIX files on our instrument (recorded under others, not ranked).** Stock upstream llama.cpp loads their split as published
(`-m STRIX-Qn-1.0.gguf --ple PaoAI-PLE-Q8_0.gguf`); same 64 x 512 F32 reference as the gate above, 5 Dec. Their own closed container was not run.

| file | confident top-1 (gap > 1 nat) | ± | mean KLD | confident-token gate | same top-1, all positions (context) |
|---|---:|---:|---:|---|---:|
| PaoAI STRIX-Q8-1.0 + PLE-Q8_0 | 99.472 % | 0.072 | 0.029319 | at or above 99 % | 93.382 % |
| PaoAI STRIX-Q4-1.0 + PLE-Q8_0 | 98.982 % | 0.099 | 0.050945 | below 99 % | 91.091 % |

## How it was measured

- **Quality**: `llama-perplexity --kl-divergence` over wikitext-2, 64 x 512 tokens, against the logits of the F32 upcast of the
  ggml-org BF16 GGUF, upstream llama.cpp `8b42ea7` on the CPU. "Same top-1" is how often the most likely next token matches the
  reference; KLD is the mean KL divergence (lower is closer). F16 and BF16 control rows show the instrument's own floor.
- **Confident top-1**: same top-1 counted only on positions where the F32 reference's top-1/top-2 log-prob gap is above 1 nat;
  the per-position gaps come from a copy of llama-perplexity that also writes each position's top-1/top-2 log-probs (compute unchanged;
  its BF16 row reproduces the all-position control exactly).
- **Speed**: llama-bench on HRX0, one GPU job on the box, 0 GPU faults.
- Labels: **verified** = we ran it; **recorded** = copied from a published source; **planned** = not yet true.

See also: [Qwen3.8-27B leaderboard](Qwen3.8-27B-Leaderboard), [[Quantization]], [[GPU HRX and Vulkan]].
