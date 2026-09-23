# 1bit engine

A model-agnostic C++ inference engine for AMD Ryzen AI (Strix Halo). One `1bit`
binary embeds Lemonade's server and runs models on the NPU, on the iGPU (HRX and
Vulkan) and on the CPU. Repository docs live in `docs/`. This wiki records
measured results, hardware facts and working practice.

## Status (2026-09-23)

| Step | What | State |
|---|---|---|
| 1 | Embedded Lemonade (`1bit lemonade`) | merged (#6) |
| 2 | HRX + Vulkan in one llama.cpp build | merged (#7) |
| 3 | NPU fast lane on full ELFs, served through Lemonade's `onebit` recipe | merged (#8, #9): Qwen3-0.6B at 91 tok/s |
| 4 | Laya router | next |
| 5 | Every HF model, kept current (registry + daily census) | planned |

## Pages

- [[NPU]]: what XDNA 2 multiplies natively (int8 x int4, no ternary), the fast
  lane, the open dx kernel's speed-up series, and how to read an ERT timeout.
- [[Quantization]]: why 4-bit on the NPU, ternary to 4-bit, and Unsloth Dynamic
  GGUFs on the GPU.
- [[GPU HRX and Vulkan]]: the two iGPU devices, measured speeds, and building.
- [[Apple Metal and MLX]]: the Metal backend and the MLX engine on an Apple M4.
- [[Working on the shared NPU]]: rules for agents sharing the one NPU.
