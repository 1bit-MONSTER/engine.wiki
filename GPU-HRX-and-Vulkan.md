# GPU: HRX and Vulkan

**The Vulkan half of this page is history.** Until RFC #213 stage 3 one llama.cpp build carried both
`GGML_HRX=ON` and `GGML_VULKAN=ON`; the engine now builds ggml-hrx only (HRX + HIP kernels, plus the
CPU from the same build) and Lemonade serves other devices with its own backends. The Vulkan columns
below are the comparison that decided HRX, kept because they are the measured record.

## Pin move, 2026-10-18 (engine #441)

| | old | new |
|---|---|---|
| `third_party/hrx-system` | `3319e536` | **`d3c731e1`** (`1bit/e3e6a976-pin-6`: AMD's `e3e6a9766ccb`, our `HRX_AQL_BLOCK_SIZE` / `HRX_COMMAND_BUFFER_MODE` knobs, engine #409, #410, #401, #6 replayed, plus our live-out fix for ROCm/hrx-system#1535) |
| `third_party/llama.cpp` | `1a5dcba2` | **`8d9ce2c1a`** (`1bit/hrx-bump-e3e6a976`: AMD's `hrx-graph-develop-v2` `43b0ec2c4` merged into our line, the corpus predicate renamed to `multiple_of`, a bound on the ARGSORT rank) |

Measured on Strix Halo against the old pins (engine #441): test-backend-ops `-b HRX0` **1141/1141**;
`-o MUL_MAT` **347/347 ×10** on each pin; long-prompt needles **20/20** at 4732 tokens, 5/5 and 5/5 on
the smaller probes and the 1.7B model; `hrx_long_prompt.py` 5/5; FA stress 0/20 bad; KLD **0.000000**
with the same top token and identical perplexity on Qwen3-0.6B, Qwen3.8-27B and ZAYA1-8B; `serve --device
hrx` 5/5 identical temp-0 outputs on two models; pp512 **+4.4%** (Qwen3-0.6B) and **+7.8%** (ZAYA1-8B),
tg128 **+2.5%** and **+2.8%**.

The one flake: `MUL_MAT(f32, m=1, n=1, k=2048)` reported `ERR 1.58e-3 > 5e-4` once in seven bump-test
runs. It is the same kernel on both pins (`common.mul_mat.f32_f32_decode`, engine #370), and a later
run of that case found **0 failures in 30 focused runs** (20 new pin, 10 old, warm and cold JIT cache)
plus **3 × 1141/1141 full-suite runs**, with `journalctl -k` showing 0 ring-timeout/DeviceLost lines.

Long context: the #1535 shape (a needle beyond 4.7K) passes on the new pin at **8032 tokens 5/5** and
**16532 tokens 5/5** on Qwen3-0.6B (trained context 40960, `-c 20480`, `-np 1`), 0 NaN.
The engine#433 ZAYA1-8B NaN abort still does not reproduce (60 fresh loads, 0 aborts).

### The build this page used to describe

The engine builds one llama.cpp, the org fork `1bit-MONSTER/llama.cpp`. It follows AMD's live ggml-hrx
and is pinned to the pair AMD tests together (`ROCm/ggml-staging-automation`), with `GGML_HRX=ON`
(`-DONEBIT_HRX=ON`, see `docs/hrx.md`). `bump-hrx.yml` moves both pins daily; the first bump was #13. The Radeon 8060S (gfx1151) shows up as
two devices:

| Device | What it is |
|---|---|
| `Vulkan0` | RADV STRIX_HALO, KHR cooperative matrix, 124 GB unified memory |
| `HRX0` | ggml-hrx on ROCm/hrx-system, gfx1151, through TheRock's HSA runtime |

The previous build used AMD's abandoned ggml-hrx2 (device `HRX20`). That code,
including our Q4NX kernels, is kept on the fork's `1bit/hrx2-archive` branch.

## Measured

Qwen3-0.6B, llama-bench pp512 / tg128 tok/s, 2026-09-23, llama.cpp `f1a0aca`,
hrx-system `51b1739`.

**The choices these numbers implied are also 2026-09-23, and two of them can no longer be followed.** The bullets below say
"use Vulkan0" for the sub-4-bit files and that Vulkan0 "stays the default for plain GGUFs": `--device vulkan` is not a route
in this engine any more — `1bit serve --device vulkan` exits at once, and Lemonade serves Vulkan with its own backend
([docs/lemonade.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/lemonade.md#vulkan-rocm-metal-and-cuda-are-lemonades)) —
and every ggml weight type now runs on HRX, including the sub-4-bit ones that failed here
([docs/models.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/models.md),
[docs/hrx.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/hrx.md)). Below is that day's table, kept as the record:

| File | Vulkan0 | HRX0 | previous HRX20 (tg) |
|---|---|---|---|
| BF16 | 4504 / 144 | 7646 / 101 | 40 |
| Q4_K_M | 14097 / **349** | **21990** / 314 | 68 |
| UD-Q4_K_XL | 13943 / 324 | 17906 / 293 | 83 |
| UD-Q2_K_XL | 13468 / 388 | fails | 92 |
| UD-IQ2_M | 13768 / 396 | fails | 62 |
| UD-IQ1_S | 13997 / 436 | fails | 89 |

- **HRX went from 3-5x slower than Vulkan to close behind it.** HRX prefill is
  now 1.3-1.7x Vulkan's. Decode is within 10% on the 4-bit files and 30% behind
  on BF16.
- **Vulkan0 still decodes fastest**, so it stays the default for plain GGUFs.
- **Sub-4-bit UD files fail on HRX0.** ggml-hrx has no IQ3_XXS matmul but
  accepts the op when the graph is scheduled, so there is no CPU fallback
  (`unsupported HRX node ... iq3_xxs`). Use Vulkan0 for them.
- **Q4NX does not load on HRX0.** The Q4NX kernels were in ggml-hrx2 and have
  not been ported.
- **The first HRX request is slow through Lemonade** (17.5 tok/s telemetry on a
  short chat, against 314 in llama-bench), probably kernel compilation on first
  use. Vulkan0 shows 468 tok/s on the same test.

### MoE models above 128 experts (engine #84, 2026-09-25)

Before pin `c075cc1`, **Qwen3.6-35B-A3B (256 experts) failed on HRX0**:
- **Prompt batches faulted.** Every batch of 2 or more tokens faulted the GPU.
- **Decode was wrong.** Its roughly 41 tok/s decode computed wrong output (KLD 15.3
  against Vulkan).

There were two causes:
1. **The router assumed 128 experts.** It wrote its partition table in the 128-expert
   layout, but the kernels that read it expect another layout above 128.
2. **Fused-only ops went to the CPU.** Our own claim rule sent them there (router chain,
   gated delta net).

Qwen3.6-35B-A3B Q8_0 at the fixed pin:

| | before | after |
|---|---|---|
| prefill, pp512 | 141 | 909 |
| decode, tg128 | 14.1 | 35.3 |
| KLD vs Vulkan | 2.63 | 0.0046 |

- **Engine check:** through the engine, `serve_e2e` passes and batch-2 prefill runs at 44.6 tok/s.
- **Vulkan is still faster on this model:** 1269 tok/s prefill and 53.4 tok/s decode.
- **Qwen3-Coder-30B-A3B** decodes on HRX again, at 89.4 tok/s.
- **Still open:** `-fa off`, and more than one sequence per batch.

### MoE and MLA models beyond Qwen (engine #104, 2026-09-25)

The llama.cpp pin `96f6b89` makes every checked GGUF architecture pass on HRX0 (qwen3, qwen2,
qwen3moe, qwen35moe, deepseek2, minicpm and llama; `registry/checked.json`). The fixes:
- **MUL_MAT_ID route stride.** llama.cpp's route ids are an `[n_used, T]` view of the
  `[n_expert, T]` argsort. HRX's generic expert matmul read them packed, so in a batched
  prompt every token after the first used the wrong experts. GLM-4.7-Flash answered
  garbage at `-ub` 16 and above but correctly at 1-4. With GLM's real expert weights, the
  l2 error against the CPU was 1.36 before the fix and 8e-3 after. Qwen models were immune,
  because their router dispatch supplies the stride.
- **Flash attention for MLA and full context.** Head size up to 576 and up to 262144 KV
  tokens, so HRX0 no longer declines flash attention and pushes llama.cpp onto the path
  without it. The FA `value_stride` covers a whole KV row (n_kv_head x head_size).
- **The path without flash attention** now compiles, and HRX0 no longer claims a sigmoid
  router's SUM_ROWS.
- **Debug switches.** `GGML_HRX_DISABLE_DISPATCH=<name substrings|fused>` and
  `GGML_HRX_LOG_DISPATCH=1` bisect fused dispatches.

### ZAYA1-8B (Zyphra) on all three GPU devices (2026-09-25)

Zyphra trained ZAYA1 on AMD Instinct GPUs; upstream llama.cpp has no ZAYA (its draft,
ggml-org/llama.cpp#23112, closed on 2026-09-05). It ran from our llama.cpp
(1bit-MONSTER/llama.cpp #2, #5; engine #107), converted with our converter, on Vulkan, HRX and ROCm — three routes at
the time. Today it runs on HRX like every other GGUF: `--device vulkan` and `--device rocm` exit at once (the note under
"Measured" above says which of this page's advice no longer applies).

Q4_K_M (5.17 GiB), llama-bench pp512 / tg128 tok/s, perplexity on the engine docs (c=512):

| Device | Prefill | Decode | Perplexity |
|---|---|---|---|
| Vulkan0 | 3,437 | **93.0** | 21.57 |
| ROCm0 (`GGML_HIP=ON`, gfx1151) | ~2,400 | 61.5 | 21.78 |
| HRX0 | 1,175 | 25.5 | 21.55 |

- **Matches transformers.** Against `ZayaForCausalLM` in FP32, the F16 GGUF picks the same next token at
  95 of 96 teacher-forced positions; the miss is a 0.07-nat tie (transformers' own BF16 run matches
  FP32 at 91).
- **What was wrong before:**
  - The old GGUF had RoPE theta 1e6 instead of the checkpoint's 5e6.
  - The router's skip expert could never win.
  - One expert tensor had the wrong shape; it only worked because the 8B's two dims are equal.
  - Newline tokens were control tokens.
- **What made it fast:**
  - CCA's grouped convolution runs as one batched matmul per tap instead of ten small matmuls.
  - Decode went from 50 to 93 tok/s on Vulkan.
- **What HRX and ROCm needed:**
  - Recurrent state written as whole rows.
  - No concat of strided views, and `rms_norm` in place of `l2_norm`.
  - The router's EDA term built before the matmul that HRX fuses with it: HRX0 read it before it was written.
  - A two-tap `ssm_conv` kernel on ROCm.
- **Vulkan stays the default.** It decodes fastest, 1.5x ROCm and 3.6x HRX.

## Building

```
git submodule update --init --depth 1 third_party/hrx-system third_party/llama.cpp
cmake -B build -G Ninja -DONEBIT_HRX=ON     # needs TheRock at /opt/rocm-therock
cmake --build build --target onebit
```

`1bit` points HRX at TheRock's `libhsa-runtime64.so.1`: the distro libhsa does
not expose the device. To run `llama-bench` or `llama-server` from the sub-build
by hand, export it yourself:

```
export IREE_HAL_AMDGPU_LIBHSA_PATH=$(grep ONEBIT_HRX_LIBHSA build/CMakeCache.txt | cut -d= -f2)
build/hrx/llama/bin/llama-bench -m model.gguf -dev HRX0 -ngl 99
```

`llama-perplexity` is not part of the `onebit` target. Build it in the sub-build
with `cmake --build build/hrx/llama --target llama-perplexity`.

## The Vulkan pin carries upstream PRs (#110, 2026-09-26)

`--device vulkan` builds `third_party/llama.cpp-vulkan`, which is our fork branch
`1bit-MONSTER/llama.cpp` `1bit/vulkan-upstream`: ggml-org's latest release plus
upstream pull requests we carry until upstream merges them. The daily
`bump-llama-vulkan` rebases them onto each new release; one that upstream merged
drops out, one that no longer applies stops the bump for a hand rebase. The list
is in [docs/vulkan.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/vulkan.md#carried-upstream-prs).

| Carried | Why | On |
|---|---|---|
| [ggml-org#28243](https://github.com/ggml-org/llama.cpp/pull/28243) | Qwen3.8-Flash-Next's MTP draft head, so `1bit serve --mtp` works for it; also fixes `-md` opening the target model instead of the draft file | v0.5.0 (`62484fba`) |

Measured with the engine built from #110: Qwen3.8-27B UD-Q4_K_XL + `--mtp` gives
the same answers and the same draft acceptance as v0.5.0 (188/200, 171/252, 6/6).
Flash-Next UD-Q4_K_XL + MTP (draft length 3) measured 40-49 tok/s on the same
patch code (25-26 without MTP); the re-run on the merged build is pending a box
with room for its 104 GiB.
