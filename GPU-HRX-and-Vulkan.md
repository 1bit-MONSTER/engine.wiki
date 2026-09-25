# GPU: HRX and Vulkan

The engine builds one llama.cpp, the org fork `1bit-MONSTER/llama.cpp` on branch
`1bit/hrx-vulkan`. It follows AMD's live ggml-hrx and is pinned to the pair AMD
tests together (`ROCm/ggml-staging-automation`), with `GGML_HRX=ON` and
`GGML_VULKAN=ON` (`-DONEBIT_HRX=ON`, see `docs/hrx.md`). `bump-hrx.yml` moves
both pins daily; the first bump was #13. The Radeon 8060S (gfx1151) shows up as
two devices:

| Device | What it is |
|---|---|
| `Vulkan0` | RADV STRIX_HALO, KHR cooperative matrix, 124 GB unified memory |
| `HRX0` | ggml-hrx on ROCm/hrx-system, gfx1151, through TheRock's HSA runtime |

The previous build used AMD's abandoned ggml-hrx2 (device `HRX20`). That code,
including our Q4NX kernels, is kept on the fork's `1bit/hrx2-archive` branch.

## Measured

Qwen3-0.6B, llama-bench pp512 / tg128 tok/s, 2026-09-23, llama.cpp `f1a0aca`,
hrx-system `51b1739`:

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

### Public and private GPU builds (engine #87, 2026-09-25)

Our GPU kernel work (the HRX fixes and ROCmI4 on Vulkan) is closed source. The public
engine builds AMD's HRX pair and upstream ROCmFPX as they are. A build with
`-DONEBIT_GPU_PRIVATE=<private checkout>` adds our fixes.

| | public build | private build |
|---|---|---|
| HRX0 and Vulkan0, ordinary models | yes | yes |
| MoE models above 128 experts on HRX (Qwen3.6-35B-A3B) | fails | runs: prefill 909, decode 35 tok/s, KLD 0.005 vs Vulkan |
| mid-length prompts on HRX (about 400-1,700 tokens) | wrong answers | correct |
| Unsloth Dynamic (UD) files on HRX | no | yes |
| `--prefill-device hrx` (HRX prefill, Vulkan decode) | no | yes |
| ROCmI4 on Vulkan (`--lean`) | CPU fallback | yes |

Vulkan remains the faster device for the 35B: 1269 tok/s prefill and 53.4 tok/s decode on
the Q8_0.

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
