# Qwen3.8-27B leaderboard

Every published Qwen3.8-27B GGUF and PrismML's ternary Bonsai-2-27B, measured the same way on one Strix Halo box
(Ryzen AI MAX+ 395, Radeon 8060S, `gfx1151`): how far each file moves the model from BF16, what it gets right, and how
fast the engine runs it on HRX. A ZAYA1-8B quant table and the HRX weight-type coverage follow. This page is the wiki copy
of the data behind our internal Qwen3.8-27B board.

**Data as of 2026-12-05 13:36 UTC.** The main table's rows were measured 24-28 Oct 2026 (UD-Q4_K_XL's llama-bench cells
re-measured 22 Nov on v2026.47); the sections after it carry their own dates. Every GPU number here was measured on the
llama.cpp HRX route unless a row says Loom.

## The 95 % same-top-1 line

An advertised quant must keep at least **95 %** of next tokens the same as full precision, or it carries a warning
(rule of 29 Nov). The main table is sorted by same top-1 against BF16 and the line is drawn where it falls. Bonsai-2-27B
and the Q2_0 QAT file are retrained models, not quants of this BF16, so their distance measures the retraining.

## All variants

Quality: KLD and same top-1 against Qwen3.8-27B BF16 logits, PPL on wikitext-2 (40 x 512), GSM8K 40 problems through
`1bit serve --device hrx`. Speed on HRX: llama-bench pp512 / tg128, then `1bit serve` chat decode on a code prompt, with the
in-file MTP head (code / prose) and with the DFlash2 drafter (code / prose). "—" = not measured or withheld (see the notes).

| file | family | size (GiB) | bits/weight | KLD vs BF16 | same top-1 | PPL | GSM8K | pp512 | tg128 | serve code | +MTP code | +MTP prose | +DFlash2 code | +DFlash2 prose |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| BF16 | Unsloth | 50.90 | 16.00 | 0.000043 | 99.676 % | 5.9250 | 39/40 | 41.1 | 3.84 | 3.77 | 10.37 | 7.76 | 12.24 | 6.13 |
| UD-Q8_K_XL | Unsloth | 29.30 | 9.21 | 0.000185 | 99.304 % | 5.9271 | 39/40 | 420.3 | 6.92 | 6.08 | 19.27 | 16.81 | 27.27 | 14.66 |
| UD-Q8_K_L | Unsloth | 26.12 | 8.21 | 0.000256 | 99.284 % | 5.9231 | 39/40 | 589.9 | 6.73 | 6.68 | 20.59 | 16.45 | 32.73 | 18.14 |
| Q8_0 | Unsloth | 27.05 | 8.51 | 0.000296 | 99.225 % | 5.9293 | 40/40 | 651.0 | 7.54 | 7.54 | 24.35 | 18.82 | 37.61 | 19.21 |
| UD-Q6_K_XL | Unsloth | 23.56 | 7.41 | 0.000545 | 98.990 % | 5.9254 | 39/40 | 603.4 | 8.09 | 8.17 | 26.87 | 18.59 | 39.44 | 20.83 |
| UD-Q6_K_L | Unsloth | 22.53 | 7.08 | 0.000622 | 98.853 % | 5.9280 | 40/40 | 618.7 | 8.52 | 8.49 | 28.05 | 22.15 | 42.22 | 21.58 |
| UD-Q6_K_M | Unsloth | 21.50 | 6.76 | 0.000843 | 98.716 % | 5.9257 | 40/40 | 605.9 | 8.98 | 8.94 | 28.81 | 20.21 | 44.03 | 24.64 |
| UD-Q6_K | Unsloth | 20.47 | 6.44 | 0.001160 | 98.588 % | 5.9338 | 39/40 | 608.2 | 9.43 | 9.45 | 30.43 | 22.94 | 44.42 | 24.15 |
| UD-Q5_K_XL | Unsloth | 19.44 | 6.11 | 0.001622 | 98.127 % | 5.9337 | 39/40 | 610.0 | 10.15 | 10.13 | 32.34 | 23.86 | 48.37 | 23.64 |
| UD-Q5_K_M | Unsloth | 18.41 | 5.79 | 0.002340 | 97.843 % | 5.9325 | 39/40 | 572.5 | 10.50 | 10.52 | 28.26 | 22.13 | 43.84 | 25.51 |
| UD-Q5_K_S | Unsloth | 17.38 | 5.47 | 0.003169 | 97.304 % | 5.9214 | 39/40 | 573.3 | 9.65 | 11.12 | 29.60 | 23.01 | 48.25 | 27.92 |
| UD-Q4_K_XL | Unsloth | 16.35 | 5.14 | 0.004656 | 96.912 % | 5.9288 | 39/40 | 505.0 | 12.19 | 10.38 | 35.93 | 26.68 | 55.57 | 26.68 |
| UD-Q4_K_M | Unsloth | 15.33 | 4.82 | 0.006939 | 96.520 % | 5.9294 | 39/40 | 610.5 | 12.58 | 12.50 | 37.36 | 28.25 | 55.41 | 32.73 |
| UD-Q4_K_S | Unsloth | 14.30 | 4.50 | 0.009658 | 95.863 % | 5.9334 | 40/40 | 326.4 | 12.39 | 12.35 | 30.66 | 25.90 | 37.37 | 29.40 |
| **— 95 % same-top-1 line —** | | | | | | | | | | | | | | |
| Q4_1 | Unsloth | 16.34 | 5.14 | 0.014980 | 94.686 % | 5.9476 | 38/40 | 231.3 | 11.68 | 11.63 | 32.78 | 25.27 | 32.40 | 19.97 |
| UD-IQ4_XS | Unsloth | 13.27 | 4.17 | 0.014993 | 94.196 % | 5.9457 | 39/40 | 115.3 | 12.07 | 12.04 | 31.88 | 24.29 | 45.90 | 25.39 |
| UD-Q3_K_XL | Unsloth | 12.24 | 3.85 | 0.024192 | 93.382 % | 6.0303 | 37/40 | 67.0 | 10.64 | 11.05 | 24.77 | 22.06 | 27.24 | 21.34 |
| Q4_0 | Unsloth | 14.95 | 4.70 | 0.025133 | 93.088 % | 6.0400 | 38/40 | 196.9 | 12.12 | 12.19 | 35.23 | 26.08 | 35.87 | 19.11 |
| NVFP4 (cdiamond iMatrix, MTP head) | NVFP4 / Q2_0 QAT | 15.95 | 5.01 | 0.032429 | 92.706 % | 5.9874 | 39/40 | 612.9 | 12.74 | 10.79 | 31.75 | 24.87 | — | — |
| UD-IQ3_S | Unsloth | 11.21 | 3.53 | 0.035862 | 91.941 % | 6.0140 | 39/40 | 44.9 | 11.09 | 11.07 | 23.42 | 19.27 | 25.28 | 16.35 |
| UD-IQ3_XXS | Unsloth | 10.18 | 3.20 | 0.053378 | 89.824 % | 6.1299 | 39/40 | 30.4 | 9.49 | 9.19 | 18.35 | 16.21 | 21.18 | 12.86 |
| UD-Q2_K_XL | Unsloth | 9.15 | 2.88 | 0.083518 | 87.461 % | 6.2647 | 40/40 | 20.7 | 8.62 | 8.62 | 14.67 | 15.23 | 14.10 | 12.85 |
| UD-IQ2_S | Unsloth | 7.80 | 2.49 | 0.130617 | 85.157 % | 6.5565 | 39/40 | 17.5 | 8.79 | 8.74 | 14.48 | 13.37 | 11.71 | 11.14 |
| UD-IQ2_XXS | Unsloth | 6.77 | 2.16 | 0.213593 | 80.294 % | 6.9916 | 38/40 | 18.4 | 9.53 | 9.55 | 17.19 | 15.09 | 15.23 | 11.87 |
| UD-IQ1_M | Unsloth | 6.27 | 2.00 | 0.283923 | 77.775 % | 7.4354 | 36/40 | 14.4 | 11.23 | 11.24 | 16.78 | 15.58 | 13.74 | 10.41 |
| Q2_0 QAT (sdkyuan) | NVFP4 / Q2_0 QAT | 8.16 | 2.61 | 0.312858 | 77.686 % | 7.2956 | 36/40 | 632.0 | 23.08 | 22.90 | 47.77 | 41.74 | — | — |
| Bonsai-2-27B → Q4_0 (exact) | Bonsai | 14.14 | 4.52 | 0.358841 | 76.539 % | 7.9828 | 39/40 | 173.5 | 11.52 | 17.85 | 42.85 | 39.19 | 39.10 | 38.50 |
| Bonsai-2-27B PQ2_0 (native ternary) | Bonsai | 6.71 | 2.14 | 0.358845 | 76.539 % | 7.9829 | 39/40 | 543.4 | 20.40 | 20.31 | 42.07 | 39.17 | 39.95 | 38.95 |
| Bonsai-2-27B PTQ1_0 (native ternary) | Bonsai | 5.54 | 1.77 | 0.358841 | 76.539 % | 7.9828 | 39/40 | 169.0 | 15.40 | 15.57 | 21.20 | 20.38 | 16.35 | 15.59 |
| Bonsai-2-27B → Q4_0 (packed ternary decode) | Bonsai | 14.14 | 4.52 | 0.358841 | 76.539 % | 7.9828 | 39/40 | 236.5 | 19.96 | 19.86 | 42.19 | 36.19 | — | — |
| UD-IQ1_S | Unsloth | 5.77 | 1.84 | 0.403056 | 73.716 % | 8.3844 | 24/40 | 12.3 | 12.74 | 13.43 | 16.79 | 14.39 | 13.90 | 9.75 |

Above the line, the smallest file is **Unsloth UD-Q4_K_S** (14.30 GiB, 95.863 %); the engine's default 27B, UD-Q4_K_XL,
reads 96.912 %. Q4_1 (94.686 %), UD-IQ4_XS (94.196 %), UD-Q3_K_XL, Q4_0 and NVFP4 fall below it and would carry the warning.

Table notes:

- **UD-Q4_K_XL** is the pre-3.1 file (see "UD3.1" below). Its pp512 / tg128 cells are the 22 Nov v2026.47 re-measure; its
  other cells are October runs. Its 26 Oct serve run lost the GPU to another job mid-cell, so those cells were withheld and
  re-run alone on 27 Oct.
- **Short-prompt MTP cells** (not shown here) answer in about two tokens and time the round trip, not decode; two of them
  (Q4_0, UD-Q6_K_M) were withheld as overhead.
- **Bonsai rows**: Ternary-Bonsai-2-27B is Qwen3.8-27B geometry with ternary weights. The three Bonsai files hold identical
  weights and differ only by kernel path; PQ2_0 is the pick at 6.7 GiB. The "→ Q4_0 (exact)" and "packed ternary decode" rows
  are the same file before and after the ternary kernels.
- **NVFP4 / Q2_0 QAT**: run on HRX through our HIP kernels since 24 Oct. The Q2_0 file has no MTP head; its MTP cells use an
  external Q4_0 head. Its KLD against the CPU on the same file is 0.00055, so its 0.313 against BF16 is the QAT retraining.
- **BF16** was timed partly in another power mode ("mixed"); every other row ran in performance mode (120 W sustained).

## v2026.47 re-measure of UD-Q4_K_XL (22 Nov)

On the installed release appliance (engine `7b534949`, Secure Boot on). v2026.48 (23 Nov, engine `e697c40a`) was not re-measured.

| UD-Q4_K_XL | before | v2026.47 | comparable? |
|---|---:|---:|---|
| llama-bench decode tg128, HRX0 | 11.71 | **12.19** ±0.03 | yes, same test (+4 %) |
| llama-bench prefill pp512, HRX0 | 574.3 | **505.0** ±13.2 | yes, same test, 5 runs (−12 %) |
| serve decode, no MTP: code / prose | 10.38 / 10.53 | **12.19 / 12.19** | roughly: new prompts, 256 tokens, greedy |
| serve + MTP, best draft length: code / prose | 35.93 / 26.68 | **29.33 / 23.53** (draft 4) | roughly: new prompts; acceptance 61 % / 46 % (was 86 %) |

MTP draft-length sweep, code / prose tok/s: draft 2 = 23.19 / 20.85, draft 3 (release default) = 27.48 / 22.19, draft 4 = 29.33 / 23.53, draft 5 = 28.87 / 22.49.

## Since 23 Nov: the Loom gate, our own Loom card, and the quant ladder

On the default file (Unsloth UD-Q4_K_XL, UD3.1, sha256 `2a5f3565`), measured on our Strix Halo box (verified).

**The Loom gate** ([engine#3158](https://github.com/1bit-MONSTER/engine/issues/3158), 23 Nov 13:10Z): loom-fun card `3e43d41d` on
loom-serve `9debb17f` against the installed engine `e697c40a` (`--device hrx --no-loom`, MTP on), 4 interleaved rounds, one server
at a time, streamed 128-token decodes (ranges over the rounds). Both arms 87.5 % greedy agreement with the CPU arbiter over 8
prompts. Verdict: routed to Loom.

| metric | engine fallback (llama.cpp HRX) | Loom through `1bit serve` |
|---|---:|---:|
| decode, 43-token prompt | 27.96-31.63 tok/s | 33.66-34.91 tok/s |
| decode after 2,395 tokens | 23.55-25.13 tok/s | 31.57-34.03 tok/s |
| prefill, 2,395 tokens | 387-399 tok/s | 525-561 tok/s |
| time to first token, 43 tokens | 601-607 ms | 163-166 ms |

**Our own Loom card** ([1bit-MONSTER/Qwen3.8-27B-GGUF-loom](https://huggingface.co/1bit-MONSTER/Qwen3.8-27B-GGUF-loom) @ `4e402206`, engine#3730),
a loom-card/3 package pinned to the same UD-Q4_K_XL file. Speed from the card's session (3 Dec); gates 5 Dec 00:51-01:06Z with
loom-serve 0.3.0. A llama.cpp ROCm (b1395) reference run on the same GGUF exists for the gates.

| metric | Loom, our card |
|---|---:|
| decode short / 2k / 32k | 26.2 / 26.1 / 22.5 tok/s |
| prefill 1k / 8k / 32k document | 519 / 542 / 460 tok/s |
| 4 streams, aggregate decode | 46.4 tok/s |
| quality gates (loom-benchmark `gates.sh`, LEVEL=quick) | 7/7 pass; 262,066 of 262,144 tokens admitted |

**Quant ladder, 1 Dec** (engine `docs/quant-ladder.md`: llama-perplexity KL divergence against the BF16 base logits, one reference capture, 4,080 positions):

| quant | same top-1 | mean KLD | size | 95 % line |
|---|---:|---:|---:|---|
| Unsloth UD-Q4_K_M | 95.980 % | — | 15.43 GiB | **above**: smallest measured quant that clears it |
| Q5_K_M + MTP Q6_K | 95.833 % | — | 18.23 GiB | **above** |
| Q4_K_M + MTP Q6_K (the shipping candidate on the ladder) | 93.627 % | 0.020742 | 15.73 GiB | below: carries the warning |
| all-NVFP4 (plain arm) | 89.853 % | 0.050482 | 14.63 GiB | below |

The main table's KLD columns are the older 23-28 Oct measurements (40 x 512 wikitext-2); this ladder is a separate capture.

## Loom's own card for the default file (recorded)

[loom-fun/unsloth-Qwen3.8-27B-UD-Q4_K_XL](https://huggingface.co/loom-fun/unsloth-Qwen3.8-27B-UD-Q4_K_XL) (MIT, by Jeremy Fowers at
loom-fun), revision `3e43d41` (21 Nov), hrx-loom 0.2.0, MTP draft depth 3. **Every number is the card's own measurement** on its
own Strix Halo box, copied from its README; our gate above is our run of this card.

| metric (the card's definition) | Loom (card) | llama.cpp ROCm b1374 (card) | card roofline |
|---|---:|---:|---|
| decode, short prompt | 25.9 | 21.5 | 31.8 (Loom at 81 %) |
| decode, 2k context | 26.6 | 21.2 | 33.7 (79 %) |
| decode, 32k context | 23.7 | 20.6 | 31.1 (76 %) |
| prefill, 1k document | 618.3 | 349.7 | 972.8 (64 %) |
| prefill, 8k document | 648.7 | 358.5 | 946.7 (69 %) |
| prefill, 32k document | 560.6 | 307.1 | 866.7 (65 %) |
| 4 streams, aggregate decode | 46.3 | 40.4 | 53.7 (86 %) |
| MTP drafts accepted | 63 % | — |  |

## UD-Q4_K_XL is now Unsloth UD3.1 (16 Nov)

Unsloth re-cut UD-Q4_K_XL with Dynamic v3.1; the engine adopted it as its default 27B on 16 Nov (engine #2646). Old file sha256
`3f227079` (17,559,178,144 B); UD3.1 sha256 `2a5f3565` (17,659,407,264 B). Both measured in one GPU session, 16 Nov 05:37-05:46Z,
engine main `e5b636c` (llama.cpp `148e7f329`, hrx-system `7f423692`), 0 GPU faults.

| measure | old (pre-3.1) | UD3.1 | UD3.1 against old |
|---|---:|---:|---|
| wikitext-2 PPL, 40 × 512 tokens | 5.9289 ± 0.141 | 5.9145 ± 0.140 | −0.24 %, inside the error bar |
| decode, no drafter, code / prose / short (128 tokens) | 12.2 / 12.2 / 12.1 | 12.1 / 12.1 / 12.1 | equal |
| decode, MTP (own head), code (mean of 4 reps) | 33.1 | 33.5 | +1.4 % |
| decode, MTP, prose | 25.5 | 24.4 | −3.9 %, lower in both rounds |
| decode, MTP, short | 27.9 | 27.0 | −3.0 % (old file's own round scatter −7 %) |
| MTP acceptance, code / prose / short | 0.921 / 0.646 / 0.750 | 0.940 / 0.624 / 0.750 | prose −0.022 |
| prefill, llama-bench pp512 HRX0, 3 runs | 569.8 ± 4.1 | 562.9 ± 7.3 | −1.2 %, about one sd |
| serve prefill, ~1.84k-token prompt, MTP on | 476 / 456 | 487 / 476 | within scatter |
| serve prefill, ~1.84k-token prompt, no drafter | 433 | 421 | within scatter |

All speeds tok/s. KLD of UD3.1 against the old file: mean 0.0064, median 0.0021, p99 0.065, max 0.28 (distance between the files,
not which is better; no BF16 run for this A/B). Paired task benchmark (17 Nov, 364 items each, 0 errors): GSM8K n=200 old 163
(81.5 %) vs UD3.1 162 (81.0 %); HumanEval n=164 pass@1 153 vs 153 (93.3 %); exact McNemar p = 1.0 on both. **Every UD-Q4_K_XL
number on this page dated before 16 Nov was measured on the pre-3.1 file.**

## 15 Nov re-measure and the gap to 21 Oct

UD-Q4_K_XL (pre-3.1 file) on engine main `b61d83b4`, 15 Nov 10:17-10:30Z, medians of 2 rounds, code / prose / short:

- no drafter **11.7 / 11.7 / 11.6** tok/s; MTP (own head) **32.6 / 24.2 / 26.6** (acceptance 0.94 / 0.62 / 0.75), 9-11 % below the
  21 Oct engine #487 numbers (36.0 / 26.8 / 29.9); the pin of engine #2487 lifted MTP 7-12 % over the build before it.
- prefill: llama-bench pp512 HRX0 **569.3 ± 10.7**; a 1,844-token prompt through `1bit serve` 487.1 tok/s (TTFT 3.79 s).
- Engine #2579: the 21 Oct tree rebuilt today runs 17 % below its own 21 Oct numbers, so the drop is under the code. An idle
  resident HRX server cost 3-9 % (now only started on demand, engine #2588); a 120 W power-cap test gave no decode gain. The rest
  is unexplained.

## ZAYA1-8B

Zyphra's ZAYA1-8B: every standard quant made from our F16 GGUF (imatrix on all but Q8_0, Q4_0 and Q4_1), re-measured on engine
`8e4358af`, 27-28 Oct. KLD and same top-1 are against F16 logits computed on Vulkan, so the F16 row shows how far HRX itself lands
from that reference. GSM8K: 40 problems, thinking off, 768 tokens; ZAYA1 answers poorly without its reasoning (F16 gets 10/40), so
that column does not rank the quants. **No ZAYA1-8B quant reaches 95 % same top-1** against this reference; only F16 itself
(94.8 %, the HRX-vs-Vulkan floor) comes close, so the line is not drawn inside the table.

| quant | size (GiB) | bits/weight | KLD vs F16 | same top-1 | PPL | GSM8K | pp512 | tg128 | serve code |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| F16 (reference) | 16.52 | 16.05 | 0.016026 | 94.804 % | 26.962 | 10/40 | 1,369.6 | 43.01 | 42.10 |
| Q8_0 | 8.83 | 8.58 | 0.034373 | 92.343 % | 27.081 | 15/40 | 6,198.5 | 105.90 | 87.25 |
| Q6_K | 6.85 | 6.65 | 0.103528 | 86.000 % | 27.840 | 15/40 | 5,417.9 | 107.54 | 102.40 |
| Q5_K_M | 5.99 | 5.82 | 0.202609 | 80.588 % | 25.879 | 19/40 | 5,377.3 | 92.24 | 91.50 |
| Q5_K_S | 5.83 | 5.66 | 0.203810 | 80.529 % | 25.775 | 19/40 | 5,787.4 | 94.74 | 90.25 |
| Q4_K_M | 5.19 | 5.04 | 0.485966 | 70.843 % | 27.137 | 12/40 | 5,533.2 | 133.65 | 123.13 |
| Q4_K_S | 4.90 | 4.76 | 0.492734 | 70.618 % | 27.058 | 14/40 | 5,664.8 | 137.24 | 130.46 |
| IQ4_NL | 4.86 | 4.73 | 0.555178 | 69.088 % | 28.113 | 15/40 | 6,482.1 | 107.32 | 104.11 |
| IQ4_XS | 4.62 | 4.49 | 0.565312 | 68.480 % | 28.842 | 20/40 | 4,443.9 | 157.27 | 151.04 |
| Q4_1 | 5.34 | 5.19 | 0.650455 | 67.716 % | 30.740 | 10/40 | 4,239.8 | 99.14 | 78.37 |
| Q4_0 | 4.86 | 4.73 | 0.722998 | 65.373 % | 29.956 | 11/40 | 4,658.9 | 143.00 | 124.53 |
| Q3_K_L | 4.50 | 4.38 | 0.808348 | 63.941 % | 26.683 | 15/40 | 4,641.6 | 107.29 | 103.71 |
| Q3_K_M | 4.20 | 4.08 | 0.891749 | 62.608 % | 28.575 | 14/40 | 4,699.6 | 112.48 | 109.27 |
| IQ3_M | 3.89 | 3.78 | 1.165325 | 57.078 % | 38.543 | 18/40 | 4,642.5 | 37.13 | 31.81 |
| Q3_K_S | 3.84 | 3.73 | 1.307311 | 54.461 % | 37.645 | 22/40 | 4,284.2 | 108.48 | 104.86 |
| IQ3_S | 3.84 | 3.73 | 1.620823 | 51.451 % | 52.413 | 18/40 | 4,960.4 | 36.37 | 33.85 |
| IQ3_XXS | 3.41 | 3.31 | 1.804480 | 47.157 % | 54.978 | 7/40 | 1,181.1 | 61.64 | 61.16 |
| Q2_K | 3.32 | 3.23 | 2.368114 | 41.804 % | 72.560 | 2/40 | 4,702.8 | 104.80 | 89.19 |
| IQ2_M | 2.97 | 2.89 | 2.904803 | 34.961 % | 127.063 | 2/40 | 985.8 | 13.14 | 13.00 |
| IQ2_S | 2.75 | 2.67 | 3.553377 | 28.147 % | 219.443 | 0/40 | 1,476.5 | 44.44 | 43.45 |
| IQ2_XXS | 2.47 | 2.40 | 9.170178 | 1.382 % | 52,736.698 | 0/40 | 1,973.0 | 62.47 | 62.60 |
| IQ1_M | 2.19 | 2.12 | 11.242216 | 0.039 % | 388,837.762 | 0/40 | 426.6 | 18.70 | 18.50 |

## HRX weight-type coverage

Every weight type in the files above decodes on HRX with our HIP kernels (any type HRX lacks would run on the CPU and split every
layer it appears in). Statuses as of the 3 Oct pin plus later fork PRs; NVFP4 and Q2_0 since 24 Oct.

| type | on HRX | note |
|---|---|---|
| F32 / F16 / BF16 | yes | dense weights and activations |
| Q4_0 / Q4_1 / Q5_0 / Q5_1 | yes | legacy 32-value formats |
| Q8_0 | yes | decode kernel for 1-8 tokens; MTP verify batches of 2-8 tokens since engine #487 (27B `--mtp` 25.9 → 36.0 tok/s on code) |
| Q3_K / Q4_K / Q5_K / Q6_K | yes | fused decode kernels for 1-8 tokens (llama.cpp #42-#47) |
| IQ4_NL / IQ4_XS | yes | llama.cpp #41; IQ4_NL embedding lookups (GET_ROWS) fall back to the CPU |
| IQ3_S | yes | batched GET_ROWS falls back to the CPU |
| IQ3_XXS | yes | llama.cpp #51, engine #255: Qwen3-4B mixed quant prompt 2.8 → 250, decode 1.5 → 8.9 tok/s |
| IQ2_S | yes | llama.cpp #51: decode 1.5 → 11.3 tok/s on Qwen3-4B |
| Q2_K | yes | llama.cpp #49, engine #251: prompt 686 → 1,300, decode 47 → 75 tok/s on Qwen3-4B |
| IQ2_XS / IQ2_XXS | yes | llama.cpp #50, engine #254: Qwen3-4B decode 23.0 → 39.5 (IQ2_XXS) and 28.0 → 30.2 (IQ2_XS) |
| IQ1_S / IQ1_M | yes | llama.cpp #53, engine #268: Qwen3-4B IQ1_S decode 14.1 → 18.6 tok/s |
| PTQ1_0 / PQ2_0 (PrismML ternary) | yes | llama.cpp #62, engine #280; Hadamard rotation on HRX since llama.cpp #64 / engine #282 |
| Q1_0 | yes | llama.cpp #62, engine #280 |
| TQ1_0 / TQ2_0 | yes | llama.cpp #69, engine #295: Ternary-Bonsai-1.7B KLD vs CPU 0.000523, pp512 / tg128 3,542 / 113 (TQ1_0) and 4,100 / 156 (TQ2_0) |
| MXFP4 | yes | engine #295: gpt-oss-20b fully on HRX, decode 28 → 39 tok/s, pp512 1,011; KLD vs CPU 0.0269 after llama.cpp #81 |
| NVFP4 | yes | since 24 Oct through our HIP kernels: 27B pp512 115.6 → 613, tg128 9.1 → 12.7; KLD vs CPU on the same file 0.00144 |
| Q2_0 | yes | since 24 Oct through our HIP kernels: 27B QAT file pp512 164 → 632, tg128 20.8 → 23.1; KLD vs CPU 0.00055 |

## How it was measured

- **Quality**: `llama-perplexity` on HRX0 over wikitext-2 (40 × 512 tokens) against the logits of Qwen3.8-27B BF16. KLD is the
  mean KL divergence from BF16; "same top-1" is how often the most likely next token matches.
- **Answers**: GSM8K test problems through `1bit serve --device hrx`, greedy, thinking off, at most 768 tokens; the number after
  "Answer:" is checked.
- **Speed**: `llama-bench` pp512 / tg128 on HRX0, three runs. Serve decode is the engine's own timing for three chat prompts
  (code, prose, short), without a drafter, with the in-file MTP head (`--mtp`) and with the DFlash2 q8_0 drafter. A serve cell is
  withheld when the run lost the GPU part-way through (the engine reported a rate below its own last-3-seconds rate).
- **Power**: performance mode (120 W sustained) unless a row says otherwise. Read llama-bench tg after a long prefill as a floor;
  the serve columns are what a chat sees.
- Labels: our rows are **verified** (we ran them); the loom-fun card figures are **recorded** from its publisher.

See also: [Qwen4-35B-A3B leaderboard](Qwen4-35B-A3B-Leaderboard), [[Quantization]], [[GPU HRX and Vulkan]].
