# 1bit engine

A model-agnostic C++ inference engine for AMD Ryzen AI (Strix Halo). **It runs inside
[Lemonade](https://github.com/lemonade-sdk/lemonade):** Lemonade's `onebit` recipe runs
`1bit serve`, which serves each model behind an OpenAI-compatible API on the NPU and on the iGPU
through HRX (other devices are Lemonade's own backends: the engine's Vulkan, ROCm, CUDA, Metal/MLX
and ZINC builds were removed in RFC #213 stage 3 and the core strip). Repository docs live in
`docs/`. This wiki records measured results, hardware facts and working practice.

## DeepSeek-V4 decode on HRX, the NPU scoring instrument, and new catalogue rows (2026-12-16)

**b148 is in our fork.** AMD's b148 HRX backend (`4a5e5304`) is merged into our llama.cpp fork line (fork
[#659](https://github.com/1bit-MONSTER/llama.cpp/pull/659), with the b148 merge work in
[#661](https://github.com/1bit-MONSTER/llama.cpp/pull/661) and
[#658](https://github.com/1bit-MONSTER/llama.cpp/pull/658)), and the engine pin moves through
[#4582](https://github.com/1bit-MONSTER/engine/pull/4582),
[#4587](https://github.com/1bit-MONSTER/engine/pull/4587) and
[#4588](https://github.com/1bit-MONSTER/engine/pull/4588).

**DeepSeek-V4-Flash decode now runs on HRX except four nodes.** `GGML_OP_FILL` had no HRX dispatch and the
decode graph reported 174 of 32,343 nodes off HRX (128 of them FILL). FILL on HRX, F32 and F16, moved
placement 174 -> 46 and measured **+34.2%** decode on the F32 fills alone (4.765 -> 6.394 tok/s) and **+14.0%**
on top with the F16 fills (6.047 -> 6.894 tok/s)
([#663](https://github.com/1bit-MONSTER/llama.cpp/pull/663)). F16 ADD and I32 CONT took it to
**4 nodes off HRX** ([#667](https://github.com/1bit-MONSTER/llama.cpp/pull/667)), all four by-design
mapped-weight `GET_ROWS`.

**Fused one-token MoE decode is opt-in.** The fused routed gate/up + SwiGLU decode kernel now accepts
IQ2_XXS, IQ2_XS and Q2_K and DeepSeek-V4's SwiGLU clamp under `GGML_HRX_KQUANT_MOE_DECODE=all` (default
behaviour unchanged; fork [#664](https://github.com/1bit-MONSTER/llama.cpp/pull/664)).

**The NPU container has a scoring instrument.** `1bit npu-run --dump-rows <dir>` writes each row's
vocabulary-wide logits and `tools/npu_kld_score.py` scores them against a recorded full-precision reference
with the same arithmetic as the CPU reference: same-top-1 and mean KLD over 8 x 512 wikitext-2 (2040
positions). On the ZR1-1.5B-GGUF `npu-container-q8` container that is mean KLD **0.160424 +- 0.005403** and
same-top-1 **81.176 +- 0.866 %** against the BF16 reference; same-top-1 is under the owner's 95 % bar, so
the row is honest and whether to publish it held is an owner decision. The closed-source NPU route is
unchanged ([#4577](https://github.com/1bit-MONSTER/engine/pull/4577),
[npu.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/npu.md)).

**Catalogue rows.** HRX text rows for GLM-4.7-Flash
([#4574](https://github.com/1bit-MONSTER/engine/pull/4574)), K2-Horizon-7B
([#4539](https://github.com/1bit-MONSTER/engine/pull/4539)) and K2-Horizon-32B
([#4579](https://github.com/1bit-MONSTER/engine/pull/4579)), Gemma-4-E2B-it
([#4580](https://github.com/1bit-MONSTER/engine/pull/4580)) and Gemma-4-E4B-it
([#4586](https://github.com/1bit-MONSTER/engine/pull/4586)), and Ornith-1.5-9B
([Lemonade #115](https://github.com/1bit-MONSTER/lemonade/pull/115)).

## Halogen conversion, signed sticks, and a gate that tells a gap from a pass (2026-12-08)

**Halogen containers convert to GGUF.** Every payload code with a decoder (`q4c`, `q8g64`, `q6g64`, `i4r`,
`ht`) is un-rotated out of its basis and written as `GGML_TYPE_Q8_0` instead of BF16 -- half the bytes of
bf16 and far below the 4-bit source's own error, so the write adds no error the source did not already
carry. `i4r`, 93.4% of the trunk, is converted rather than refused (96 tensors, 62.3 GB in / 128.3 GB out),
codes 0/2/4 are still copied byte for byte, and payloads are fetched by range request one band at a time,
so a 66.7 GB container (1510 tensors in, 1197 out, 136.5 GB) converts with no copy of itself on disk and a
few hundred MB resident ([#4030](https://github.com/1bit-MONSTER/engine/pull/4030),
[serve.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/serve.md)). The value-head order stopped
being a claim in a docstring: `--head-order-check` reads the reference BF16 tensor out of a shard by range
request, cuts both sides into 128-wide blocks and correlates every block against every block per axis, which
found the 48 value heads at **block 32 of 80** of `in_proj_qkv` (the 32 blocks of q and k come first, so a map
assumed to start at block 0 would have mis-mapped 4096 rows silently, best corr 0.9960)
([#4034](https://github.com/1bit-MONSTER/engine/pull/4034)); `--layer=all` then proved it on **36 of 36**
`linear_attn` layers of the real container (`qkv@32 z@0 out_proj@0 a@0 b@0`, all 48/48, best corr
0.9954-0.9966, un-permuted 2/48 or 34/80) ([#4059](https://github.com/1bit-MONSTER/engine/pull/4059)).

**A stick's model picker is decided by a release-signed manifest** (engine#3868, part 2 step 3). The cut
writes `<models>/models.json` with `models.json.sha256` and a `--domain models` signature, and
`1bit-model-get` decides a download from it, refusing an ambiguous signed line instead of taking the first
match ([#4046](https://github.com/1bit-MONSTER/engine/pull/4046), merged `f5208038e`;
[#4050](https://github.com/1bit-MONSTER/engine/pull/4050)). `1bit-models-verify` is the read side: it checks
what a stick holds against the manifest it already carries, read-only and with no new signature, reporting per
model `verified` / `changed` / `missing` / `not from the release` / `ambiguous`, exit 1 on anything that is not
the release's bytes and 4 when the manifest cannot be trusted
([#4055](https://github.com/1bit-MONSTER/engine/pull/4055)). A fetch also records what it installed, so
`models.json` carries `recorded: hub <repo>@<rev>` per file and the stick can tell a model its image shipped
from one fetched onto it afterwards ([#4062](https://github.com/1bit-MONSTER/engine/pull/4062)).

**hw-gate: an op that ran no case is a decision, not coverage.** The `ops` row read `rc 0` plus
`Backend HRX0: OK` as coverage, but `GATED_DELTA_NET`, `LIGHTNING_INDEXER`, `TOP_K_MASK` and the `DSV4_HC_*`
ops are fusion-claimed on HRX0 and their standalone cases decline, so the row was green without executing them
([engine#4053](https://github.com/1bit-MONSTER/engine/issues/4053)). It now takes the fork's zero-case report:
a known decline (`OPS_DECLINED_KNOWN`, default `GATED_DELTA_NET` on HRX0, overridable with
`HW_GATE_OPS_DECLINED` and emptiable to make every skip fail) is a PASS naming the op on every gate line, any
other skipped op is a FAIL listing it, a run that executed nothing is SKIP with `infra=1`, and older pins with
no report at all still pass ([#4057](https://github.com/1bit-MONSTER/engine/pull/4057)). #4061 fixed the
defect review found in it: the known-gap branch ran before the failed-case handling and returned PASS without
reading the failure count, so one failing case plus one declined op read as a pass
([#4061](https://github.com/1bit-MONSTER/engine/pull/4061)).

## GPU direction: moving to Loom (2026-11-21)

The engine's GPU route is moving to **Loom**: AMD's Loom model programs on the HRX runtime
([ROCm/hrx-system](https://github.com/ROCm/hrx-system),
[ROCm/hrx-loom-library](https://github.com/ROCm/hrx-loom-library); model cards by
[loom-fun](https://github.com/loom-fun), Jeremy Fowers and Daniel Holanda), served by `loom-serve`
behind `1bit serve`. On a Strix Halo box (Ryzen AI MAX+ 395, `gfx1151`) straight Loom beat our llama.cpp
fork with its HIP kernels on every model compared.

- **Per model, gated**: a model moves only after an interleaved A/B and an accuracy check (greedy
  agreement, KL divergence where available) against the current route
  ([engine#3158](https://github.com/1bit-MONSTER/engine/issues/3158)).
- **State**: no model has moved yet; `loom-serve` behind `1bit serve` is in progress. Coverage is
  [engine#3156](https://github.com/1bit-MONSTER/engine/issues/3156); models with no Loom card get
  programs written with loom-skills and weaver. Handing hybrid NPU prefill's KV cache to Loom
  decode is [engine#3157](https://github.com/1bit-MONSTER/engine/issues/3157).
- **Fallback**: the llama.cpp fork with ggml-hrx and our HIP kernels stays for models
  without a Loom program, with no new kernel work
  ([engine#679](https://github.com/1bit-MONSTER/engine/issues/679) and
  [engine#3103](https://github.com/1bit-MONSTER/engine/issues/3103) are parked).
- **Unchanged**: the NPU engine, the hybrid route, Lemonade as the parent, and 1bit OS.

Every GPU number on this wiki so far was measured on the llama.cpp route.

## 1bit OS is the Puppy Linux appliance (2026-11-02)

**1bit OS is Puppy Linux**: `ResolutePup64`, built with woof-CE on the Ubuntu 26.04 "resolute" base, with
Lemonade Server and the engine embedded in it and our MOK-signed `7.4.0-rc1-1bit` kernel underneath.
Headless by default (a console login, no X) with a second boot entry, `1bit OS (desktop)`, for Puppy's JWM
desktop; `bash`, `sudo` and `apt` work; models, Lemonade's config and the SSH keys persist on the
`1BIT-DATA` partition; Secure Boot stays on. It **boots on the Max+ 395 with Secure Boot on**: first on
2026-11-02 (cycle 12: `puppy-check` 25 rows, **20 PASS, 5 FAIL**, chat **200 OK, 70.49 tok/s, TTFT 1.30 s**,
**0 `amdxdna` errors**); cycle 24's full row set was `puppy-check` **42 rows, 1 FAIL, and 2 SKIP**, the single
FAIL being the checker's own defect rather than the image's. Cycle 26's own board boot, on 2026-11-05, **failed before
userspace** (`Waiting for partition
[1BIT-DATA]............... failed`: init's `blkid` poll gave up at 15 s while this board's stick bound `[sda]` at
45.7 s, [engine#1159](https://github.com/1bit-MONSTER/engine/issues/1159)), and **cycle 27** re-cuts c26 with
`/1bit/initrd.gz` alone — a 120 s wait plus a `still waiting` line, and [engine#1160](https://github.com/1bit-MONSTER/engine/pull/1160)
makes the build refuse an initrd under 90 s. **c27 then booted this board** (the same slow-medium shape that killed
c26: `sda1 sda2` at 3.86 s, boot to Lemonade serving in **50 s**), and its `puppy-check` measured **51 rows, 43 green,
1 FAIL, 7 SKIP**. The FAIL was `u4-release-check : no RESULT line` —
the release check's own bug (`PPID=$!` is a readonly bash builtin), which also left a 1000-token chat in the NPU
driver and cost that boot one TDR; the first, uninterrupted run was fully green (NPU chat **94.26 tok/s**, ladder
400/600/1000 all answered). **c28** is c27 plus that fix and **booted the board at 19:42 on 5 Nov**: **52 rows, 47
green, 3 FAIL, 2 SKIP**, boot to serving in 51.5 s, NPU 94.9–98.0 and HRX 85.4–87.1 tok/s — the three reds being a
non-streamed NPU chat the release check saw get no HTTP status, that check's own follow-up run on the same wedge
(`code 102`, one TDR), and `u9-degraded`'s first real firing.
**c29** adds the
console and installer fixes, is cut, unreleased, and booted the board at 22:13 for the demo take (one `code 614` NPU
turn, recovered to the fallback) — not a `puppy-check` run, so a full row set on it is still owed. Cycle 25's board
rows remain unrun. Cycle 31's image measures `vm-check` **76 PASS / 1 FAIL /
4 SKIP** over two runs, where the red is a known flaky console-scrape row (a different row each run) and the console rows
that matter passed in both. **Since cycle 20 the appliance ships no Lemonade API key**: Lemonade on
`0.0.0.0:13305` behaves like stock Lemonade, and console menu item 1 turns a key on and prints it. **Nothing is
published**: v2026.44 is still a draft and the next release carries the appliance. The `1bit-os-*` artifacts
named below are the BusyBox `os/mini` image, which is a CI/VM target and **not** 1bit OS. See [[1bit OS]].

## Status (2026-11-01)

> **Since this snapshot (2026-11-15):** v2026.44 is **still a draft**; nothing is tagged.
> What changed on 13-15 Nov:
> - **Bosgame BeyondMax (AXB35-02) USB:** every external USB-A and Type-C port enumerates once the keep-awake rule holds the
>   board's xHCI controllers awake. This was plug-tested on hardware on 2026-11-14 (BIOS 1.10). USB4/Thunderbolt devices,
>   and a 1bit OS boot with the rule loaded from the image, are not tested yet
>   ([`docs/axb35-usb-ports.md`](https://github.com/1bit-MONSTER/engine/blob/main/docs/axb35-usb-ports.md), engine#823).
> - **MTP:** the drafter no longer crashes on the first request to a GGUF that carries its own MTP head (engine#2433, fixed
>   by the llama.cpp pin in engine#2431).
> - **Pins:** the gpu-kernels pin moved twice and the llama.cpp pin once, each through the hardware gate (engine#2449,
>   engine#2453, engine#2461).
> - **CI:** more `tools/ci` gates now check the tree before merge.
> - **Issues:** 6 engine issues are open.
>
> The notes below are the earlier records and stay as written.

> **Since this snapshot (re-measured 2026-11-05):** the release is still unpublished, pending a finished
> live USB → install → publish run. The candidate chain has moved c19 → c29, and what
> each booted on hardware is now listed cycle by cycle above: c24, c27 and c28 have full board rows, c26's board boot
> failed on its medium and c27's 120 s initrd wait carried it, c25's board rows were never run, and c29 booted only for
> the 22:13 demo take, so a full `puppy-check` run on it is owed. c26 itself is **COMPLETE with every software gate
> green** — `vm-check` 75 PASS / 0 FAIL / 3 SKIP on its shipping artifact,
> kernel `7.4.0-rc1-1bit` with `amdxdna`. Everything below is the 2026-11-01 record and stays
> as written.

**v2026.44, the first release**, is a **draft** again (2026-11-01): the candidate that carries it (c19) has
not yet been booted or installed on hardware. **All the hardware evidence on this page is candidate c18's**
and is labelled that way; the current candidate's gate is VM-only until the
stick is booted on hardware. It boots a USB stick into Lemonade Server
with the engine on the iGPU through HRX and on the NPU; **live USB and a full install to the internal NVMe both
passed the release check 18 checks / 0 failures** on the board with Secure Boot on (HRX chat 299.5 tok/s live,
301.8 tok/s installed; decode bench 178.3 tok/s). The full pin set, the artifacts' sha256 and the whole gate table
are in [`docs/releases.md`](https://github.com/1bit-MONSTER/engine/blob/main/docs/releases.md#v202644-1-nov-2026--the-first-release);
the measurements behind them are on [[GPU HRX and Vulkan]] and [[NPU]].

Known in this image, fixed in the next candidate: the boot screen scrolls the kernel log and the chooser prints a
stale Lemonade version (#703, #704), two menus at boot with no visible DHCP/Lemonade progress and a menu font that
is small on the panel (#705, #707), a 2 GB `/data` on the live stick (#706), no firmware boot entry from
`1bit-install` and little install progress (#709, #710), and the stick's kernel can pick up an installed disk's data
partition (#711). The installed appliance is still the live image on disk in these candidates (#712); that
is what the Puppy appliance answers - see [[1bit OS]].

**Milestones before the release** (details in each PR and in `docs/`):

| what | where | state |
|---|---|---|
| **HRX pins moved to AMD's `e3e6a976` line**: hrx-system `3319e536` → `d3c731e1` (our four fixes replayed plus our long-context live-out fix for ROCm/hrx-system#1535), llama.cpp `1a5dcba2` → `8d9ce2c1a` (merges AMD's `hrx-graph-develop-v2` into our line, renames the corpus predicate to `multiple_of`, bounds the ARGSORT rank) | engine #441 (merged `fce3a68`), [docs/hrx.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/hrx.md) | measured on Strix Halo against the old pins: test-backend-ops **1141/1141**, long-prompt needles **20/20 + 5/5 + 5/5**, KLD **0** and identical output on Qwen3-0.6B and ZAYA1-8B, pp512 **+4.4% / +7.8%**, tg128 **+2.5% / +2.8%**. The single MUL_MAT f32 `m=1 n=1 k=2048` case that failed once in the bump test is the same kernel on both pins (engine#370): **0 failures in 30 focused runs** (20 new pin, 10 old, warm and cold JIT cache) and **3 × 1141/1141 full-suite runs**. The hold in `config/hrx-system-hold.config` now names `d3c731e1`, so later AMD moves stay manual |
| **DwarfStar bumped** `a7f2e1eaf36c` → `5b013dc1bb75` (upstream `fc80bd695da7` plus our 1BP v5 reader, converter and checker; old tip tagged `ds4-main-a7f2e1eaf36c`) | engine #429 (merged `353aa9d`), [docs/dwarfstar.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/dwarfstar.md) | checked on hardware: DeepSeek V4 Flash Q2, three fixed prompts at temperature 0, two reps each, **identical answers and token counts in every pairing** (new vs old pin, GGUF vs 1BP package), and `1bit serve -m <model>.1bp` routes a package to `ds4` by itself |
| **Project Manager gains two surfaces**: `--pm-router laya` has the engine's Laya router pick the expert before the PM's first round (`pm.routes`, `pm.routes_min_confidence`, reply `pm.routing`), and `--pm-spawn-url` adds `spawn_worker(worker, box, class, task)`, which asks a local executor for a long-running agent worker | engine #434, #436, [docs/pm.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/pm.md) | both off by default; `--pm` alone is unchanged. Router: a coding request routed to `code` (score 0.41, ~174 ms) and the PM delegated through Lemonade. Spawn: the executor's accept/refusal comes back as the tool result and the PM answers either way |
| **Census 2026-10-17** | engine #438, [docs/registry.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/registry.md) | 425,483 text-generation models, 338,650 with an architecture (2,822 architectures), **94.62% mapped**, **63.9% checked** on Strix Halo |
| **Laya bumped**: source `ca5045a3f1fa`, checkpoint revision `7b928d828b7b` | engine #439, [docs/laya.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/laya.md) | hash-verified fetch and the Laya tests |
| **ZAYA1-8B HRX NaN abort (engine#433) does not reproduce** | issue #433, [docs/hrx.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/hrx.md) | 0 aborts in **60 fresh loads** (20 alone, 20 beside a resident Qwen3-0.6B, 20 on the older pin `1a5dcba2`), 4 slots, unified KV, ctx 16384, 0 NaN lines. The reported 458-token tool-templated prompt cannot come from this model's template: 257 tokens with no tools, 629 with one, 726 with two, 851 with the four the game sends |

**The 2026-10-01 snapshot follows, kept as history.**

**Direction:** the engine is moving to **HRX (AMD's ggml-hrx, kernels in Loom) + the NPU**, as [geramyL](https://github.com/Geramy), a moderator on Lemonade's Discord, proposed; Vulkan comes out once HRX meets the gates in [RFC #213](https://github.com/1bit-MONSTER/engine/discussions/213) (decode within 10% of Vulkan on the showcase models, every Vulkan-checked architecture checked on HRX, `--mtp`/`--dflash`/`--parallel`/`--mmproj` on HRX). Until then Vulkan stays the default. **Decode gate status (2026-09-29, engine #239):** all four showcase models are within 10% of Vulkan on HRX: Qwen3.8-27B UD-Q4_K_XL 12.15 vs 12.48 (97%; was 58%), ZAYA1-8B 94 vs 93, Qwen3-0.6B 326.6 vs 357 (91.4%), Qwen3-Coder-30B-A3B 90.6 vs 93.7 (96.6%). HRX decode no longer spins a CPU core (27B at 71-76 C instead of 90-93 C). `--mtp` runs on HRX at 65-78% of Vulkan's speed (27B: 22.5/17.7/19.0 vs 34.6/24.3/24.5 tok/s); the other gates are still open. Since engine #257, `--mtp` on HRX also runs clean on every Qwen3.8-27B file: Q8_0, UD-Q5_K_XL and UD-Q6_K had aborted with NaN logits after a draft rollback.

| Step | What | State |
|---|---|---|
| 1 | The engine runs inside Lemonade: `1bit serve` (#21), vendored Lemonade removed (#22); the `onebit` recipe passes Lemonade's LLM tests on Vulkan and HRX, being prepared for upstream | merged (#6, #21, #22) |
| 2 | HRX + Vulkan in one llama.cpp build | merged (#7); our patched pin of AMD's ggml-hrx, rebased on every bump (#29): IQ3_XXS, honest op claims, decode past 256 tokens fixed (#46), and MoE models above 128 experts run (Qwen3.6-35B-A3B: prefill 909, decode 35 tok/s, KLD 0.005 vs Vulkan; before, batches faulted and decode was wrong) (#84). `--prefill-device hrx`: HRX prefills, Vulkan decodes, one zero-copy KV cache (#30). Vulkan also has its own upstream pin (#28) |
| 3 | NPU route, served through Lemonade's `onebit` recipe | merged (#8, #9): Qwen3-0.6B at 91.7 tok/s; XDNA driver pinned upstream (#12). The NPU runtime and kernels are private. Q4NX files: all three chunk kinds read (#33) |
| 3x | **Qwen3.6-35B-A3B MoE on the NPU** | served by `1bit serve --device npu` (#85): parity vs fp64 on 3 positions (argmax 846 / 198 / 3710), **16.3-16.5 tok/s** decode. See [[NPU#qwen36-35b-a3b-moe-on-the-npu]] |
| 3g | **GGUF on the NPU**: `1bit serve -m <gguf> --device npu` repacks a GGUF to Q4NX and runs it on the NPU's per-op forward | merged (#179, #181, #209; cleanup #211, #212): six architectures answer " Paris": MiniCPM5-1B (llama), Qwen2.5-7B (qwen2), Qwen3-Coder-30B-A3B (qwen3moe), Qwen3.6-35B-A3B (qwen35moe, GDN + MoE), MiniCPM4-8B (minicpm, LongRoPE + scales) and GLM-4.7-Flash (deepseek2, MLA). **Correctness, not speed**: 0.006-0.17 tok/s, one host-sequenced dispatch per op. The kernels stay private. See [docs/npu.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/npu.md#from-a-gguf) |
| 4 | Laya router | merged, opt-in (#18, #90, #91, #93; RFC #186 -> #187): asked for a device, Laya picked ZINC for every request, so it now **classifies each conversation** (code / prose / short, long_doc by size) and `config/route-policy.json` picks the device; `1bit serve --device auto --laya`. Classifier **95.5%** on 200 labelled requests (typed-decisions checkpoint). Every class stays on Vulkan until one has a measured faster device (llama-server fixes the drafter per server). The scorer runs on HRX (#206 -> #208, ggmlc from our fork on AMD's backend): **15-16 ms** a decision at 64 tokens (538 ms on the CPU, 24 ms on Vulkan), same 95.5%; through `1bit serve --laya` about 28 ms p50 per request. See [docs/laya.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/laya.md) |
| 5 | Every HF model, kept current (registry + daily census) | merged (#94): registry generated from the pinned llama.cpp, HRX fork and ZINC (265 HF architectures); first sweep 415,414 text-generation models, **mapped 93.28%, checked 64.18%** of those with an architecture. serve_e2e 19/20 across 7 architectures: all seven pass on HRX since the llama.cpp pin 96f6b89 (#104). GLM-4.7-Flash had been wrong on batched prompts because HRX's MUL_MAT_ID read route ids packed; Qwen3-Coder-30B-A3B now keeps flash attention at full context. See [docs/registry.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/registry.md) |
| + | **ZAYA1-8B (Zyphra) on Vulkan, HRX and ROCm**, from our llama.cpp | merged (llama.cpp #2, #5, #6; engine #107): matches transformers FP32 at 95/96 teacher-forced positions; Q4_K_M decode **93 tok/s** on Vulkan, 61.5 ROCm, **47.9 HRX** (was 25.5; HRX kernels for its router and grouped conv, engine #168, llama.cpp #24). See [[GPU HRX and Vulkan#zaya1-8b-zyphra-on-all-three-gpu-devices-2026-09-25]] |
| + | **ONNX models on the Radeon (Linux)**: ONNX Runtime's WebGPU provider (Dawn over Vulkan), `ONNX_WEBGPU=1 scripts/build-onnx.sh` | merged (#109): Qwen3-4B int4 decodes **52.9 tok/s** on the GPU vs 26.8 on the CPU; `serve_e2e --device onnx` passes. See [docs/onnx.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/onnx.md) |
| + | Apple: Lemonade `mlx` recipe (lemon-mlx-engine) | merged (#10), verified on an M4 |
| + | Hugging Face `tokenizers` v0.23.2 behind our C ABI: any `tokenizer.json`, byte-exact on 18 models (#19) |
| + | Linux kernel pinned to upstream v7.3-rc4 with `amdxdna` in-tree; packages built, not installed (#17) |
| + | ZINC pinned upstream; `zinc` Lemonade recipe; **NVIDIA through ZINC's CUDA backend** | merged (#14, with #15): Vulkan on Strix Halo 295 tok/s; **RTX 5090 167-173 tok/s** (Qwen3.5-9B, " Paris.") |
| + | **Qwen3.8-Flash-Next MTP on Vulkan**: the Vulkan pin carries upstream PR ggml-org#28243 (reviewed line by line) on our fork branch `1bit/vulkan-upstream`, rebased onto every upstream release until upstream merges it; it also fixes `-md` loading the target model instead of the draft | merged (#110): Qwen3.8-27B `--mtp` unchanged (same draft acceptance); Flash-Next + MTP measured 40-49 tok/s on the same patch code, re-run on the merged build pending |
| + | **MoE streaming from NVMe**: expert traces (3 families × code/chat/30k long, plus Flash-Next), cache policies replayed, the expert cache (`moe/`: pinned slots, `O_DIRECT` reads in flight, gate-ahead prefetch; `1bit moe-cache`), the three-way split measured both ways, the sweet spot per model | merged (#113): shared-budget LRU best; gate-ahead top-k covers 74-85% of misses; at 75% of experts in RAM 32-48 tok/s (Coder-30B), 32-39 (Qwen3.6-35B), 33-40 (GLM-4.7-Flash); every split loses to all-Vulkan0 (experts: Vulkan 135-171 GB/s, HRX 42-73, CPU 63-83, NPU 39); MTP leaves the drive's reads per token unchanged; demand reads are latency-bound, so reads must be queued across layers. Size-class slots (#137), packed slot arrays (#141); **streamed in decode** by `1bit serve --moe-slots N` on Vulkan (#150, fork #19): perplexity identical to all-Vulkan, Coder-30B 28-38 tok/s at 75% of experts, 8-10 at 25% (resident 79-91). Prefetch off the decode path (#154, fork #20): 43-45 tok/s at 75% (`serve` 39); the per-layer host round trip caps streaming near 57, and at 25% the drive is the limit. ARC, LRU-2 and W-TinyLFU don't beat the shared LRU (#156). `--moe-subst 0.5` (#161, fork #21): a resident expert stands in for a missing one: reads -20-27%, KLD 0.008-0.012, decode +10-35%. See [docs/moe-streaming.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/moe-streaming.md) |
| + | **DwarfStar (antirez/ds4) as a backend**: `1bit serve --device ds4` (source pinned in `third_party/ds4`, built against TheRock by `scripts/build-ds4.sh`; `--ssd-streaming` passes through) | merged (#111, #112): DeepSeek V4 Flash Q2 answers through the engine at 14.8 tok/s decode. From our fork [1bit-MONSTER/ds4](https://github.com/1bit-MONSTER/ds4) since #196: **1BP packages** (`gguf_to_1bp.py`, local or `hf://`; `1bit serve` recognises a `.1bp` and serves it on ds4); DeepSeek V4 Flash Q2's package gives the same answers as its GGUF. See [docs/dwarfstar.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/dwarfstar.md) |
| + | **Zyphra family on Vulkan**: Zamba2 (carried ggml-org#21412), Zamba v1 and BlackMamba (our model code), a Vulkan Mamba-2 scan for d_state 64 and a Vulkan Mamba-1 scan (every Mamba-1 model scanned on the CPU before), and a converter fix for SentencePiece-style tokenizer.json vocabs | merged (#114, #116, #117, #118): Zamba v1 and BlackMamba match the reference at 96/96 teacher-forced positions; decode Zamba2 1.2B 89.8 / 2.7B 45.2 / 7B 17.1 tok/s, Zamba v1 7B 14.9, BlackMamba-1.5B Q8_0 369, Mamba-370M 25.8 -> 173.5. ZAYA1-74B (sliding-window layers) in progress. See [docs/vulkan.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/vulkan.md) |
| + | **Zyphra's whole LLM family**: ZAYA1-74B-preview (sliding-window layers), ZAYA1-base and ZAYA1-reasoning-base (Zyphra's legacy checkpoint layout, converted by our converter), and the vision models ZAYA1-VL-8B (vision-only LoRA on image tokens, bidirectional image attention) and Zamba2-VL 1.2B/2.7B/7B through `1bit serve --mmproj` | merged (#129, #131, #139, #149; llama.cpp #11, #14, #15, #16, #17, #18): ZAYA1-74B Q4_K_M 35.4 tok/s decode; ZAYA1-8B-legacy converts to tensors byte-identical to ZAYA1-8B; ZAYA1-VL-8B matches Zyphra's own FP32 code at 100/101 teacher-forced positions; Zamba2-VL vision embeddings match transformers at mean cosine 0.9999 (CPU); a ZAYA bug with several sequences per ubatch (concurrent requests) found and fixed (#15). See [docs/vulkan.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/vulkan.md) |
| + | **OPT, GPT-Neo, CodeGen and GPT-J** from our llama.cpp (upstream has no model code for them), routed by `1bit serve --device vulkan` like ZAYA | merged (#138; llama.cpp #8): against transformers FP32, teacher-forced, opt-125m 96/96, gpt-neo-125m 96/96, codegen-350M-mono 96/96 (was 0/96: its fused projection is query, value, key), tiny GPT-J 89/89; the registry maps 323 HF architectures (vulkan 323, hrx 300, zinc 64). See [docs/vulkan.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/vulkan.md#opt-gpt-neo-codegen-and-gpt-j-from-our-llamacpp) |
| + | **Milestone: HRX decode-split race solved (#123, #140)**. The NaNs, GPU faults and nondeterministic decode on HRX0 came from one missing fence: every decode-split `reduce_fused` variant wrote the attention output to global memory, then packed `next_q8` behind a barrier that only fenced LDS, so a pack wave could quantize the slot's previous contents. Any process's KFD queue eviction opened the window, which is why it looked like page migration or contention. Fix: `barrier<global>` + `barrier<workgroup>` at all five pack sites. Decode-split is back on by default (`ONEBIT_HRX_DECODE_SPLIT=0` opts out) | merged (llama.cpp #28, #29; engine #176, #177, #178; multipass output vectorised #180): under forced foreign evictions Qwen3-Coder-30B went from 1/8 correct to 8/8 with no NaN, greedy Qwen3-0.6B from 13-34 divergent per ~177 requests to 0/354. And faster with it on, at ctx 2100: Qwen3-0.6B 140-158 tok/s (off: 118-122), Coder-30B 42-62 (47-49), ZAYA1-8B 38-42 (34-36); #180 adds +30-37% at depth 2100. See [docs/hrx.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/hrx.md#moe-router-expert-id-fault-fix-engine123) |
| + | `1bit serve` on the GPU: `--mtp` (2.4-2.9x on Qwen3.8-27B, 3.4x on code), `--parallel` (continuous batching, 5.8x the best single stream), `--adaptive` (Vulkan first, ROCm overflow), RAG (`--embed`, `--rerank`), `--device rocm` | merged (#41, #42) |
| + | Lean option: ROCmFP4 (Vulkan), ROCmI4 (ROCm, W4A4) and **Hadamard-rotated Q4_0** (ROCm, W4A4) | merged (#37, #189): `tools/hadamard_q4_0.py` rotates a model's matmul weights by a 32-point Walsh-Hadamard transform and stamps the file; `1bit serve` runs a stamped file on the lean ROCm build by itself. Qwen3.8-27B **pp512 509**, KLD 0.055 (plain W4A4 0.084, exact int8 0.029 at ~400); published as [1bit-MONSTER/Qwen3.8-27B-Q4_0-H32-GGUF](https://huggingface.co/1bit-MONSTER/Qwen3.8-27B-Q4_0-H32-GGUF); 1,024-token micro-batches for rotated files (#205): pp2048 2,001 -> 2,158; see [[Quantization]] |
| + | **W4A4 on MoE experts** and **`1bit serve --long-model`** (prompt-length routing) | merged (#199, #201-#203): expert matmuls take W4A4 (Qwen3-Coder-30B-A3B pp512 1,218 -> 2,156, KLD 0.048 -> 0.081). `tools/e2e_bench.py` measures TTFT + decode as effective tok/s; `--long-model` sends conversations with 2K+ prompt tokens to the rotated Q4_0 on ROCm W4A4, shorter ones to Vulkan: 71.3 / 53.1 / 25.5 / 13.1 effective tok/s at 512 / 2K / 8K / 16K (Vulkan alone 70.7 / 52.1 / 20.3 / 8.6). GLM-4.7-Flash does not take 4-bit activations; see [[Quantization]] |
| + | Unsloth Dynamic sweet spots for the top models: UD-Q4_K_XL lean, UD-Q5_K_XL accurate | measured 2026-09-24, [[Quantization]] |
| + | **Sub-4-bit GGUFs on HRX**: Q2_K, IQ2_XXS/IQ2_XS, IQ3_XXS and IQ2_S in the shared dequantizer and the K-quant decode kernels (they had fallen back to the CPU) | merged (llama.cpp #49-#51; engine #255): Qwen3-4B decode Q2_K 47 -> 75, IQ2_XXS 23 -> 39.5, IQ3_XXS 1.5 -> 33.4, IQ2_S 1.5 -> 11.3 tok/s, KLD equal to the CPU's. IQ1_S/IQ1_M in review (llama.cpp #53: 14.1 -> ~18.5 tok/s) |
| + | **Fix: NaN after an MTP rollback on Qwen3.5/3.8 (HRX)**. The gated delta-net kernel built each rollback snapshot's decay ratio c_t/c_s by dividing two exponentials, which gave 0/0 = NaN when a strongly forgetting head underflowed both | merged (llama.cpp #52, engine #257): ratios are now formed in log space. Q8_0 `--mtp` runs clean (15.7 / 20.2 tok/s, balanced power), and the AMDGPU fault on a repeated no-MTP request is gone too. Found with an LD_PRELOAD decode trace of the real server and a one-context replay |
| + | **Any drafter type beside a Hadamard-rotated model**: the rotation is now per tensor (the stamped file's Q4_0 weights only), not process-wide | merged (ROCmFPX #7, engine #262): a plain Q4_0 DFlash2 drafter accepts 216/263 drafts at 45.6 tok/s on code (was 0/337) |
| + | **WMMA attention for 256-wide heads on ROCm** (Qwen3.5/3.8 full-attention layers fell to the scalar tile kernel on gfx1151), plus an opt-in FlashPrefill V2 sparse prefill (`GGML_ONEBIT_FLASH_PREFILL=<alpha>`, off by default) | merged (ROCmFPX #8, engine #267): Qwen3.8-27B UD-Q4_K_XL pp32768 260 -> 310 tok/s, pp16384 302 -> 334; `1bit serve --device rocm` on a 14K-token prompt 307 -> 339 tok/s. Sparse at alpha 0.1: 325 -> 347 tok/s on 14-28K prompts, passkey 20/20, but outputs change, so it stays off ([docs/lean.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/lean.md#long-prompts-256-wide-attention-heads)) |
| + | **HRX prompt matmuls on the q8_1 x4 kernel**: Q4_K/Q5_K/IQ4_XS prompt matmuls had gone to the generic F32 WMMA kernels (94% of HRX prompt time on Qwen3.8-27B) | merged (llama.cpp #55, engine #273): Qwen3.8-27B UD-Q4_K_XL on HRX0 pp512 98.5 -> 334.6 tok/s, pp2048 98.1 -> 309.5; `1bit serve --device hrx` on a 14K-token prompt 90.7 -> 264.7 tok/s, same text; KLD vs BF16 0.00712 ([docs/hrx.md](https://github.com/1bit-MONSTER/engine/blob/main/docs/hrx.md#prompt-matmuls-on-the-q8_1-x4-kernel-llamacpp-55)) |
| + | **Census watch on GitHub Actions** ([RFC #246](https://github.com/1bit-MONSTER/engine/discussions/246)): a daily job files one deduped `census-watch` issue when a new HF architecture is unmapped; only the alert job can write issues, and it runs no repository code | merged (#263, #265): custom-code one-offs (`auto_map`, fewer than 3 uploaders) are reported without alerting |
| + | Documentation site at [1bit.gg](https://1bit.gg/) with the blog | merged (#31, #36, #44) |

## Detailed data

The measured data behind our leaderboards, as plain tables, for anyone who wants every number. Each page says what it measured, how,
and the date its data is from; quants are judged by the 95 % same-top-1 line.

- [Qwen4-35B-A3B leaderboard](Qwen4-35B-A3B-Leaderboard): our 95 % gate against F32, our measurements, and
  the Qwen4 builds others have published.
- [Qwen3.8-27B leaderboard](Qwen3.8-27B-Leaderboard): every published Qwen3.8-27B GGUF and Bonsai-2-27B on HRX, the Loom gate and
  our Loom card, the UD3.1 A/B, ZAYA1-8B quants and HRX weight-type coverage.
- [Engine measurements](Engine-Measurements): the engine's own numbers across models, routes and release checks, the Loom
  route gate, Inkling-2-Mini on Loom, per-file accuracy and prefix caching.
- [Roadmap](Roadmap): every public workstream with its status, progress and dates, and the release milestones.

## Pages

- [[1bit OS]]: what it is (Puppy Linux, headless by default, `apt`, persistence on `1BIT-DATA`), what the
  board run measured, the three bases in the tree, and what is not claimed yet.
- [[NPU]]: what XDNA 2 multiplies natively (int8 x int4, no ternary), Qwen3-0.6B
  on the NPU, the 35B MoE on the NPU, and how to
  read an ERT timeout.
- [[Quantization]]: why 4-bit on the NPU, ternary to 4-bit, Unsloth Dynamic
  GGUFs on the GPU, and the lean option (ROCmFP4, ROCmI4).
- [[GPU HRX and Vulkan]]: the two iGPU devices, measured speeds, and building.
- [[NVIDIA and ZINC]]: ZINC's CUDA backend on a rented RTX 5090, its model
  coverage per backend, and how to rent and reach the box.
- [[Apple Metal and MLX]]: the Metal backend and the MLX engine on an Apple M4.
- [[Working on the shared NPU]]: rules for agents sharing the one NPU.
