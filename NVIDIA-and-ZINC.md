# NVIDIA and ZINC

> **Back on the roadmap (2026-12-05):** NVIDIA (CUDA) and Apple (Metal) are planned for the single `1bit` binary; see [#3883](https://github.com/1bit-MONSTER/engine/issues/3883). The record below is from the earlier build.
>
> **This path is out of the tree (re-checked 2026-11-05).** `third_party/zinc`, `scripts/build-zinc.sh` and
> `docs/zinc.md` are all gone — the repository carries no file named `zinc` — because the engine is now HRX + our own
> HIP kernels + the NPU engine, inside Lemonade, and its ZINC, Vulkan, ROCm, CUDA and Metal/MLX builds went with
> RFC #213's stage 3 and the core strip. Everything below is the measured record from when this path ran (its pin and
> its numbers are not current state), kept because the measurements are still the reference for that work.

The engine reaches NVIDIA GPUs through [ZINC](https://github.com/zolotukhin/zinc),
an MIT-licensed Zig GGUF engine with its own Vulkan, ROCm, CUDA and Metal
kernels. The engine pins upstream `main` as `third_party/zinc`, builds it with
`scripts/build-zinc.sh <prefix> <backend>`, and serves it through Lemonade's
`zinc` recipe (`-DONEBIT_ZINC=ON`). See `docs/zinc.md` in the repo.

## Measured (pin `c50b4add`, 2026-09-23)

| Backend | Hardware | Model | Result |
|---|---|---|---|
| CUDA | RTX 5090 (`sm_120`), driver 615.71, CUDA 13.2 | Qwen3.5-9B Q4_K_M (`qwen35-9b-q4k-m`) | " Paris."; decode **167-173 tok/s** (5.8-6.0 ms/tok); prefill 309 tok/s on 5 tokens |
| Vulkan | Strix Halo Radeon 8060S (RADV, `RADV_PERFTEST=coop_matrix`) | Qwen3-0.6B Q4_K_M | first token 12095 (" Paris"), same as the NPU route and the CPU reference; decode **295 tok/s**, prefill 817 tok/s |
| Vulkan, through Lemonade | Strix Halo | `Qwen3-0.6B-ZINC` | `tests/zinc_lemonade_e2e.sh` PASS: "Paris.", streaming, Lemonade model name |
| ROCm | Strix Halo | none | builds and links ROCm 7; not run: no Qwen3.5/3.6 GGUF on the box |

## Model coverage per backend

- **CUDA and ROCm** share one forward pass that covers only the **Qwen3.5/3.6
  family**. `qwen3` GGUFs fail with `UnsupportedArchitecture`.
  Qwen3.5-0.8B `UD-Q4_K_XL` fails with `MissingTensor`. ZINC's own catalog
  (`zinc model list`) marks `qwen35-9b-q4k-m` and `qwen36-35b-a3b-q4k-xl`
  supported and `qwen36-27b-q4k-m` experimental.
- **Vulkan** also runs `qwen3`.
- There is **no BF16 weight path**; use a quantized GGUF (type 30 =
  `UnsupportedQuantType`).
- The CUDA build needs an explicit `-m <model.gguf>`; `--model-id` alone is refused.
- Lemonade's `/stats` shows 0 tok/s for zinc: its replies carry no `timings`.

## The rented box (Clore.ai)

- Order an NVIDIA rental on Clore.ai, and paste your SSH public key into the
  order's SSH key field **before** deploying. A key added to the account after
  the container starts is not installed; paste it into the rental's web shell
  instead.
- Keep the rental's connection details out of the repo. The
  2026-09-23 contract: 5 x RTX 5090 (32 GB each), 256 cores, 251 GB RAM,
  Ubuntu 24.04, only CUDA 11.7 preinstalled.
- CUDA 13.2: add NVIDIA's `cuda-keyring` for ubuntu2404, then
  `apt-get install cuda-nvrtc-dev-13-2 cuda-cudart-dev-13-2 libcublas-dev-13-2 cuda-driver-dev-13-2 cuda-nvcc-13-2`.
  The host driver provides `libcuda.so`.
- Build: rsync the engine tree, then
  `CUDA_HOME=/usr/local/cuda-13.2 scripts/build-zinc.sh /root/zinc-pin cuda`.
  The warning about `/usr/lib/wsl/lib` is harmless outside WSL.
