# Roadmap

The engine's roadmap rows as they stand: what each workstream is, its status, its progress and its dates. This page is the
wiki copy of the data behind our internal engine Gantt chart. Issue and PR numbers refer to
[1bit-MONSTER/engine](https://github.com/1bit-MONSTER/engine) unless a row names another repository.

**Data as of 2026-12-05 13:3x UTC** (chart version of that time). Dates are the planned start and end of each row;
progress is the share done as last audited.

Two kinds of rows are left out and counted at the end: **private work (not shown)**, which covers the NPU runtime, NPU
kernels and related research, and internal operations of our build machines.

## Open workstreams

| workstream | status | progress | start | end |
|---|---|---:|---|---|
| Q4_1 HIP kernels for HRX (the hybrid GGUF is Q4_1): kernel-level proof passed | in-progress | 70 % | 2026-10-23 | 2026-10-26 |
| Clean install: 1bit OS (Lemonade appliance) with Secure Boot | in-progress | 90 % | 2026-10-22 | 2026-10-28 |
| GEAK toolchain for kernel optimization: 4 kernels landed | in-progress | 90 % | 2026-10-24 | 2026-10-28 |
| HRX page fault and GPU reset when GTT nears its ceiling | in-progress | 0 % | 2026-10-31 | 2026-11-03 |
| Separate MTP draft head for qwen4exp on our route | in-progress | 0 % | 2026-10-31 | 2026-11-07 |
| Laya demo: Laya plays a 3D voxel game (Luanti + VoxeLibre), picking model and device per decision | in-progress | 20 % | 2026-11-06 | 2026-11-12 |
| hrx-system catch-up to upstream main | in-progress | 30 % | 2026-11-13 | 2026-11-21 |
| HRX long-context attention path (Flash-Next long-context decode, engine #679): parked with the move to Loom | blocked | 80 % | 2026-10-31 | 2026-11-24 |
| One HRX runtime: Vulkan through HRX's Vulkan HAL (prototypes) | in-progress | 10 % | 2026-11-16 | 2026-11-27 |
| IQ1_S / 1-bit 27B on HRX (#2832, #2858): four-format IQ prefill merged; 27B re-measure owed | in-progress | 40 % | 2026-11-17 | 2026-11-27 |
| LFM3 for 16 GB machines: LFM3-1.7B on HRX registered (#2918), GTT reserve scales with the pool (#2986) | in-progress | 50 % | 2026-11-20 | 2026-11-28 |
| AMD Ryzen AI catalog out of the box (restarted 15 Nov); Quark AWQ to Q4NX converter shipped (#2558) | in-progress | 35 % | 2026-11-15 | 2026-11-29 |
| AMD Hugging Face catalog runs out of the box on Linux | in-progress | 0 % | 2026-11-08 | 2026-11-30 |
| Hardware gate on the appliance runner | in-progress | 85 % | 2026-11-26 | 2026-12-01 |
| GPU kernels published under Apache-2.0 (gpu-kernels, loom-kernels) | in-progress | 60 % | 2026-11-28 | 2026-12-01 |
| NPU model chart: every model we list for the NPU proven to run there, with measured rates | in-progress | 80 % | 2026-10-29 | 2026-12-05 |
| All engine issues closed before any build | in-progress | 95 % | 2026-11-11 | 2026-12-05 |
| Box stability: GPU resets and reboots under load | in-progress | 80 % | 2026-11-13 | 2026-12-05 |
| GPU route = Loom: models move one at a time through the gated A/B (#3158); llama.cpp + HIP route kept as fallback | in-progress | 5 % | 2026-11-21 | 2026-12-05 |
| Native NVFP4 / MXFP8 for the Inkling Loom arms (engine #3333) | in-progress | 70 % | 2026-11-22 | 2026-12-05 |
| Hyperloom v1.2.0 tuning across the catalogue (engine #3347) | in-progress | 15 % | 2026-11-22 | 2026-12-05 |
| Concurrent NPU serving on the Lemonade route (#3318, #3327; off by default) | in-progress | 50 % | 2026-11-22 | 2026-12-05 |
| OS updater `1bit-update` (U1-U8): check, signed download, slot install, rollback, channel, notices | in-progress | 70 % | 2026-11-24 | 2026-12-05 |
| Quant quality bar: an advertised quant reaches 95 % same top-1 vs full precision (#3660) | in-progress | 10 % | 2026-11-29 | 2026-12-05 |
| v2026.50: release planned Sun 6 Dec 22:00 AST | in-progress | 75 % | 2026-12-01 | 2026-12-07 |
| Qwen4-35B-A3B support (qwen4exp: gated delta-net, 256 experts, 1 MTP layer) | in-progress | 40 % | 2026-12-04 | 2026-12-07 |
| Day-0 model support: a significant model runs in `1bit serve` the day it ships (stages S1-S5) | in-progress | 30 % | 2026-12-04 | 2026-12-11 |
| Full Loom treatment for every model: own Loom programs per format and op, behind the gated A/B (#3158) | in-progress | 25 % | 2026-11-22 | 2026-12-12 |
| Inkling family (GPU Loom + NPU): llama.cpp port as fallback (llama.cpp #489, engine #3344), Loom card routed | in-progress | 60 % | 2026-11-22 | 2026-12-12 |
| int4 x int4 prefill on the GPU matrix units for Qwen3.8-27B dense projections (#3349) | in-progress | 0 % | 2026-11-23 | 2026-12-12 |
| Laya "pause for heavy work" on 1bit OS (#3350) | in-progress | 5 % | 2026-11-23 | 2026-12-12 |
| Qwen3.8-27B board rebuild: every GGUF on its own Loom card | in-progress | 15 % | 2026-11-28 | 2026-12-12 |
| Other engines' model formats on our engine (compatibility) | in-progress | 15 % | 2026-12-04 | 2026-12-18 |
| Hybrid NPU prefill to Loom decode KV handover (#3157): needs a Loom feature | blocked | 5 % | 2026-11-22 | 2026-12-19 |
| Full-precision small models, fast | in-progress | 5 % | 2026-11-29 | 2026-12-19 |

## Planned platforms

| workstream | status | issue |
|---|---|---|
| NVIDIA GPUs (CUDA) in the single `1bit` binary | planned (owner direction, 2026-12-05) | [#3883](https://github.com/1bit-MONSTER/engine/issues/3883) |
| Apple silicon (Metal) in the single `1bit` binary | planned (owner direction, 2026-12-05) | [#3883](https://github.com/1bit-MONSTER/engine/issues/3883) |

AMD (HRX, our HIP and Loom kernels, the NPU) stays the main line. The CUDA and Metal rows are on the roadmap with no dates yet.

## Completed

| workstream | status | progress | start | end |
|---|---|---:|---|---|
| v2026.49: Inkling-2-Mini on Loom, signed `1bit-update` with rollback protection; published 30 Nov | completed | 100 % | 2026-11-24 | 2026-11-30 |
| Mesa RADV Vulkan in the 1bit OS image (#3584) | completed | 100 % | 2026-11-27 | 2026-11-28 |
| v2026.48 published (23 Nov): release check 33 PASS / 6 SKIP / 0 FAIL, live stick and installed disk | completed | 100 % | 2026-11-22 | 2026-11-23 |
| First published release: v2026.47 (22 Nov) | completed | 100 % | 2026-11-22 | 2026-11-22 |
| Final release gate: live-USB boot and full install on real hardware | completed | 100 % | 2026-10-25 | 2026-11-22 |
| Whisper encoder on the NPU (#1783) | completed | 100 % | 2026-11-20 | 2026-11-21 |
| Evaluation of BaseRT 0.5.3 on the same box (black box, container) | completed | 100 % | 2026-11-20 | 2026-11-21 |
| AMD Loom (loom-fun) evaluation; outcome: the GPU route moves to Loom | completed | 100 % | 2026-11-13 | 2026-11-21 |
| Unsloth Dynamic 3.1: Qwen3.8-27B UD-Q4_K_XL swapped to UD3.1 (#2646); task benchmark equal | completed | 100 % | 2026-11-16 | 2026-11-17 |
| Lemonade pin bump to v2026.44.1 and the 2026.45 GUI rework | completed | 100 % | 2026-10-29 | 2026-11-12 |
| Sentence embeddings on the NPU (/v1/embeddings), first model trit-embed-3l (#1312) | completed | 100 % | 2026-11-06 | 2026-11-10 |
| HRX op-test suite green: test-backend-ops 4601/4601, twice, no waivers (engine #1259) | completed | 100 % | 2026-11-06 | 2026-11-07 |
| Release candidates c3 to c15: c15 fully green on the software gate | completed | 100 % | 2026-10-23 | 2026-10-30 |
| Coordinated pin bump: llama.cpp + hrx-system (#565), gpu-kernels (#571), KLD bases re-verified | completed | 100 % | 2026-10-25 | 2026-10-25 |
| HIP kernel weekend: NVFP4 + Q2_0 on every kernel family, 2-16-token verify, DFlash2 selector, ZAYA one-token + lm_head, Bonsai ternary verify + PQ2_0 prefill, IQ2_S experts | completed | 100 % | 2026-10-24 | 2026-10-25 |
| Qwen3.8-Flash-Next on HRX: routed experts through the HIP add-on (fork #142, #144) | completed | 100 % | 2026-10-24 | 2026-10-25 |
| Hybrid on Linux: NPU prefill, KV handoff, HRX decode proven on Qwen3-0.6B (64-token greedy 8/8 equal to HRX) | completed | 100 % | 2026-10-23 | 2026-10-23 |
| Hybrid KV quality gate met (#541 tools/q4nx_to_gguf.py, exact) | completed | 100 % | 2026-10-23 | 2026-10-23 |
| `1bit serve --device hybrid` merged (#530), with fallback; tools/q4nx_to_gguf merged (#541) | completed | 100 % | 2026-10-23 | 2026-10-23 |
| Roadmap complete before the reinstall and test | completed | 100 % | 2026-10-20 | 2026-10-21 |
| 100 % HRX: placement census 43/43, gaps closed, strict placement by default (#482), gate placement and ABI checks (#484) | completed | 100 % | 2026-10-20 | 2026-10-21 |
| HRX placement-census gaps G1-G11: census 43/43 on HRX, all merged and pinned | completed | 100 % | 2026-10-20 | 2026-10-21 |
| Public binary drop: tooling and inputs done; first drop ships with the release tag | completed | 100 % | 2026-10-20 | 2026-10-21 |
| Release rehearsal: 3 passes on 21 Oct main; its finding fixed (#485) | completed | 100 % | 2026-10-19 | 2026-10-21 |
| Release blockers cleared (docs, NPU wording, hrx-system hold #468, gate coverage #474) | completed | 100 % | 2026-10-20 | 2026-10-20 |
| HRX hardware gate green on #453 (KLD bases recorded) | completed | 100 % | 2026-10-19 | 2026-10-20 |
| Lemonade fork: onebit options hardened (lemonade #14, engine #462) | completed | 100 % | 2026-10-19 | 2026-10-20 |
| Binary license and notices (#465); GCC 16 / std::simd (#463) | completed | 100 % | 2026-10-19 | 2026-10-20 |
| Engine #315 soak: CWSR save area in GTT (37 arms, 0 faults) | completed | 100 % | 2026-10-18 | 2026-10-19 |

## Not shown

- **private work (not shown)**: 7 rows (NPU runtime, NPU kernels, NPU speed and concurrency research).
- **internal operations (not shown)**: 5 rows (machine backups, firmware, cooling, fleet setup).

## Milestones

| date (UTC) | milestone |
|---|---|
| 2026-09-23 | NPU fast lane served through Lemonade |
| 2026-09-23 | `1bit serve` |
| 2026-09-27 | HRX decode race fixed (#123, #140) |
| 2026-09-28 | One server |
| 2026-09-29 | Direction: HRX + NPU |
| 2026-10-01 | Vulkan out, stage 1 |
| 2026-10-02 | Release pin |
| 2026-10-04 | Core strip; release held |
| 2026-10-05 | Core strip merged (#306) |
| 2026-10-06 | Merges: PM #321, security #322, 1bit OS #324 |
| 2026-10-06 | FA fix in the pin (#342); #314, #310 closed |
| 2026-10-09 | Engine pin #373 to the fork tip after the full Strix Halo gate (needle 20/20) |
| 2026-10-16 | HRX pair re-pinned (#419); #389 fixed by it |
| 2026-10-16 | #315 closed as a bounded negative (#425, #426) |
| 2026-10-16 | Census watch green again (#428) |
| 2026-10-16 | `1bit serve` /health + hung-backend watchdog (#394) and /metrics (#395) |
| 2026-11-22 | v2026.47 published: the first release |
| 2026-11-23 | v2026.48 published; release check 33 PASS / 6 SKIP / 0 FAIL, live and installed |
| 2026-11-30 | v2026.49 published |

Other milestones on the chart concern private NPU work or internal operations and are not shown.

See also: [Engine measurements](Engine-Measurements), [[1bit OS]].
