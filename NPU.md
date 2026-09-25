# NPU (Strix Halo XDNA 2)

The NPU is one shared device: `0000:c6:00.1`, 8 columns, AIE2P tiles.
This page records measured facts. Every number has a committed source,
linked in its row.

## What the hardware multiplies natively

From the toolchain's own AIE API header
(`mlir_aie/include/aie_api/detail/mmul.hpp`, table of matrix-multiply modes,
XDNA2 row):

| Operand widths | Native modes | MACs per instruction |
|---|---|---|
| **8b x 4b** (int8 activations x int4 weights) | 4x16x16 | **1024** |
| 8b x 8b | 4x8x8, 8x8x8 | 256 / 512 |
| 16b x 8b | 4x4x8, 8x4x8, 4x8x8, 2x8x8 | <= 256 |
| bf16 x bf16 | 4x8x8 | 256 |

There is **no ternary, 2-bit or 1-bit multiply mode**. The consequences:

- **4-bit is the NPU's sweet spot.** int4 weights are the narrowest the
  hardware multiplies, at twice the int8 rate. Below 4 bits, weights have to be
  unpacked on-core, which saves bytes but buys no math.
- **A ternary model converts to 4-bit exactly.** A weight in {-1, 0, +1} x s is
  exact in int4 and in q4_1 (min -s, step s, nibbles 0/1/2). The only loss is
  how the scale is stored.

## Bonsai-8B in 4-bit on the NPU

Bonsai-8B is a 1-bit model. Packed as 4-bit Q4NX, it ran through
1bit-MONSTER's npu-infer full-ELF int8 x int4 path on 2026-09-23, compared with
an independent CPU reference decoded from the same container:

| | |
|---|---|
| argmax ("The capital of France is") | 12095 " Paris", matches |
| correlation with the reference | 0.9984 (Qwen3-8B on the same path: 0.9916) |
| top-10 overlap | 10/10 |

That harness is a correctness test, at 280 s/token. A serving path for 8B still
needs a runlist lane like the Qwen3-0.6B one below. One trap: Bonsai pads only
its `lm_head` to 151680 rows, and its embedding keeps the real 151669.

## The fast lane (serving path in this repo)

`npu/` runs Qwen3-0.6B as one runlist per token (28 layers plus the lm head) on
full ELFs generated in C++, with no xclbin (PRs #8, #9):

- **Accuracy:** logits bit-identical to the reference lane, 24/24 steps.
- **Speed:** 11.0 ms/token (91 tok/s), and 87 tok/s served through Lemonade's
  `onebit` recipe.

## The open dx layer kernel (1bit-MONSTER benchmarks)

This is the 16-tile 4x4 dx on OpenFlowLM-Next's open engine. Every step keeps
the logits byte-identical and 24/24 against the q4_1 CPU reference.

| Step | ctx 1000 | ctx 2000 | Source |
|---|---|---|---|
| OpenFlowLM stock 8-tile dx | 30.5 tok/s | 15.7 | 1bit-MONSTER #2675 |
| 4x4, two contexts | 30.9 | 20.3 | #2675 |
| 4x4, one context: final norm + lm head on the dx cores | 35.0 | 20.9 | #2675 |
| + per-core KV planes | 43.3 | 30.1 | #2676 |
| + 8 attention cores | **50.7** | **37.6** | #2680 |
| closed fast lane, for comparison | 78.1 | | #2649 |

**Where the time goes.**

- **At long context, attention compute dominated.** An `ATTN_NULL` build (stream
  the KV window, compute nothing) showed 78% of the per-row cost was compute.
- **At short context it is data movement.** The layer takes 0.34 ms even with
  both the GEMV and the attention math switched off.

## Qwen3.6-35B-A3B MoE, one submit per token (lax)

Engine draft PR #52, `docs/npu-lax.md`. The open `lax` whole-layer design (MIT, pinned in
`third_party/OpenFlowLM-Next`) runs all 40 layers of the 35B as ONE XRT runlist submit:
30 DeltaNet + 10 full-attention layers, the 8 routed experts of each layer picked by an
on-device router and fetched by per-column "emitter" cores that retarget pinned shim
descriptors. Weights are packed from `model.q4nx` at load time by the C++ driver (`npu/lax_pack`, byte-identical to the
Python packer; 3.7 s, ~22 GB of buffers). It runs on full ELFs and `1bit serve -m <dir> --device npu`
serves it: 16.3-16.5 tok/s decode, ~21 tok/s prompt.

Full ELFs needed two fixes. mlir-aie folds +0x80000000 into buffer args >= 5; aiebu moves it into the
relocation addends and XRT's ELF patcher adds it again, so ptab/state/cfg pointed 2 GB off (unfold it).
And a full-ELF context loses its array configuration after another context runs, so the init ELF
(`load_pdi`) heads every token's runlist; it costs nothing measurable.

| Step (2026-09-24) | 40 layers | chat tok/s |
|---|---|---|
| first correct decode | 75.8 ms | 11.1 |
| full-attention layers skip the dummy DeltaNet + pad bands | 67.5 ms | 12.3 |
| DeltaNet fills/drains issued head-major across the 8 cores (714 -> 187 us per step) | 53.5 ms | 14.7 |
| router: weights on two streams, vector top-8, MoE header overlapped | 47.7-48.1 ms | 16.1 |

Parity: 3 positions vs the fp64 reference, logits corr >= 0.999993, same argmax and top-5.
The measured NPU DDR read peak is ~57 GB/s; the weight streams run at 45-53 GB/s, and the
bandwidth ceiling for this model is ~22 tok/s (estimate). On the same box Vulkan decodes the
Q8_0 GGUF at 53 tok/s, so the NPU's role for this model is a concurrent second stream
(11 tok/s alongside a Vulkan run without slowing it, ~75-80 W less package power).

Three faults made every earlier "it completes" run compute garbage; they are general IRON /
AIE traps:

1. **Two `acquire(1)` on one object fifo return the SAME element.** Acquire counts are
   cumulative; take a pair with `acquire(2)`. (The emitter read the router's probabilities as
   its pool address.)
2. **Host-sequence fills and on-device pushes on one MM2S queue race.** Equal-sized transfers
   do not hang, they swap content. Give one side the whole queue.
3. **A lock a BD releases must be acquired somewhere.** AIE2 locks are 6-bit; one that only
   counts up hangs the device after a fixed number of layers, which looked like a firmware
   "8 layers per context" limit.

And one schedule lesson: host sequences issued core-by-core with a 3-deep pipeline serialise
the cores; issue head-major across cores.

## Reading an ERT timeout

The NPU is shared, and one faulting kernel makes the driver's watchdog reset
**every** hardware context. Before blaming a kernel, read the watchdog dump:

```
journalctl -k | grep -E "IO_PAGE_FAULT|tdr_work|Dumping ctx"
aie2_dump_ctx: Dumping ctx ctx.<pid>.1, hwctx 15, sub=12011, comp=12010   <- still progressing: collateral
aie2_dump_ctx: Dumping ctx ctx.<pid>.1, hwctx 14, sub=1, comp=0           <- stuck on its first job
```

- **Progressing** (`sub` = `comp` + 1) means the context was killed by someone
  else's hang.
- **Stuck at `sub=1, comp=0`**, right after an `IO_PAGE_FAULT`, marks the one
  that caused it.

See [[Working on the shared NPU]].
