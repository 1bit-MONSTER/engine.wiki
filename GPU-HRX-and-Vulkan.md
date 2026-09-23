# GPU: HRX and Vulkan

The engine builds one llama.cpp, the AMD-Ecosystem fork pinned in
`third_party/llama.cpp`, with **both** `GGML_HRX2=ON` and `GGML_VULKAN=ON`
(`-DONEBIT_HRX=ON`, see `docs/hrx.md`). The Radeon 8060S (gfx1151) shows up as
two devices:

| Device | What it is |
|---|---|
| `Vulkan0` | RADV STRIX_HALO, KHR cooperative matrix, 124 GB unified memory |
| `HRX20` | HRX (ROCm/hrx runtime, JIT-compiled Loom kernels), gfx1151 |

## Measured

Qwen3-0.6B, llama-bench tg128, 2026-09-23:

| File | Vulkan0 | HRX20 |
|---|---|---|
| BF16 | 115 tok/s | 40 |
| Q4_K_M | 306 | 68 |
| UD-Q4_K_XL | ~300 | 83 |

Through Lemonade (step 2, PR #7), Qwen3-0.6B Q4_0 ran at 117 tok/s on Vulkan0
and 34 on HRX20.

- **Route GGUFs to Vulkan0.** On this box it is 3-5x faster than HRX20 for every
  file measured.
- **Q4NX GGUFs load only on HRX20.**

## Building

```
git submodule update --init --depth 1 third_party/hrx third_party/hrx-system third_party/llama.cpp
cmake -B build -G Ninja -DONEBIT_HRX=ON     # needs TheRock at /opt/rocm-therock
cmake --build build --target onebit          # ~4 min from a fresh clone on Strix Halo
```

`llama-perplexity` is not part of the `onebit` target. Build it in the sub-build
with `cmake --build build/hrx/llama --target llama-perplexity`.
