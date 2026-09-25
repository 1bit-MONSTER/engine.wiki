# 1bit engine

A model-agnostic C++ inference engine for AMD Ryzen AI (Strix Halo). **It runs inside
[Lemonade](https://github.com/lemonade-sdk/lemonade):** Lemonade's `onebit` recipe runs
`1bit serve`, which serves each model behind an OpenAI-compatible API on the NPU, on the iGPU
(HRX and Vulkan), through ZINC (including NVIDIA) or MLX. Repository docs live in `docs/`. This
wiki records measured results, hardware facts and working practice.

## Status (2026-09-24, night)

| Step | What | State |
|---|---|---|
| 1 | The engine runs inside Lemonade: `1bit serve` (#21), vendored Lemonade removed (#22); the `onebit` recipe passes Lemonade's LLM tests on Vulkan and HRX, being prepared for upstream | merged (#6, #21, #22) |
| 2 | HRX + Vulkan in one llama.cpp build | merged (#7); our patched pin of AMD's ggml-hrx, rebased on every bump (#29): IQ3_XXS, honest op claims, decode past 256 tokens fixed (#46), and MoE models above 128 experts run (Qwen3.6-35B-A3B: prefill 909, decode 35 tok/s, KLD 0.005 vs Vulkan; before, batches faulted and decode was wrong) (#84). `--prefill-device hrx`: HRX prefills, Vulkan decodes, one zero-copy KV cache (#30). Vulkan also has its own upstream pin (#28) |
| 3 | NPU fast lane on full ELFs, served through Lemonade's `onebit` recipe | merged (#8, #9): Qwen3-0.6B at 91 tok/s; XDNA driver + XRT pinned upstream and built privately (#12). Layer kernel still captured: **our own dx, from scratch** (branch `npu-dx`, IRON + Peano pinned): stages M0-M3d pass (q4 GEMV, 16-core projection, RMSNorm, multi-block attention at 256 and 1,024 tokens, all within 0.5 bf16 ulp), and the NPU reads HRX memory in place (dma-buf, zero copy). Q4NX files: all three chunk kinds read (#33) |
| 3x | **Qwen3.6-35B-A3B MoE on the NPU**: the whole 40-layer token as one runlist submit, experts routed on the device | draft #52: **served by `1bit serve --device npu` on full ELFs** (C++ driver, no Python, no xclbin), parity vs fp64 on 3 positions (argmax 846 / 198 / 3710), **16.3-16.5 tok/s** decode, 3.7 s load (11.1 tok/s the same morning). See [[NPU#qwen36-35b-a3b-moe-one-submit-per-token-lax]] |
| 4 | Laya router | source + 3 checkpoints pinned, hash-verified fetch (#18); C++ scorer port next |
| 5 | Every HF model, kept current (registry + daily census) | planned |
| + | Apple: Lemonade `mlx` recipe (lemon-mlx-engine) | merged (#10), verified on an M4 |
| + | Hugging Face `tokenizers` v0.23.2 behind our C ABI: any `tokenizer.json`, byte-exact on 18 models (#19) |
| + | Linux kernel pinned to upstream v7.3-rc4 with `amdxdna` in-tree; packages built, not installed (#17) |
| + | ZINC pinned upstream; `zinc` Lemonade recipe; **NVIDIA through ZINC's CUDA backend** | merged (#14, with #15): Vulkan on Strix Halo 295 tok/s; **RTX 5090 167-173 tok/s** (Qwen3.5-9B, " Paris.") |
| + | `1bit serve` on the GPU: `--mtp` (2.4-2.9x on Qwen3.8-27B, 3.4x on code), `--parallel` (continuous batching, 5.8x the best single stream), `--adaptive` (Vulkan first, ROCm overflow), RAG (`--embed`, `--rerank`), `--device rocm` | merged (#41, #42) |
| + | Lean option: ROCmFP4 (Vulkan) and ROCmI4 (ROCm, W4A4) behind `--lean` | merged (#37); see [[Quantization]] |
| + | Unsloth Dynamic sweet spots for the top models: UD-Q4_K_XL lean, UD-Q5_K_XL accurate | measured 2026-09-24, [[Quantization]] |
| + | Documentation site at [1bit.gg](https://1bit.gg/) with the blog | merged (#31, #36, #44) |

## Pages

- [[NPU]]: what XDNA 2 multiplies natively (int8 x int4, no ternary), the fast
  lane, the open dx kernel's speed-up series, the 35B MoE in one submit, and how to
  read an ERT timeout.
- [[Quantization]]: why 4-bit on the NPU, ternary to 4-bit, Unsloth Dynamic
  GGUFs on the GPU, and the lean option (ROCmFP4, ROCmI4).
- [[GPU HRX and Vulkan]]: the two iGPU devices, measured speeds, and building.
- [[NVIDIA and ZINC]]: ZINC's CUDA backend on a rented RTX 5090, its model
  coverage per backend, and how to rent and reach the box.
- [[Apple Metal and MLX]]: the Metal backend and the MLX engine on an Apple M4.
- [[Working on the shared NPU]]: rules for agents sharing the one NPU.
