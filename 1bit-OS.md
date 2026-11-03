# 1bit OS

**1bit OS is a Puppy Linux appliance.** It is `ResolutePup64`, built with [woof-CE](https://github.com/puppylinux-woof-CE/woof-CE) on the Ubuntu 26.04 "resolute" base, with [Lemonade](https://github.com/lemonade-sdk/lemonade)'s server and the 1bit engine embedded in it, running **our** kernel rather than the distribution's. The same image is the live/try stick and the installed system.

| what | |
|---|---|
| base | `ResolutePup64` (woof-CE on the Ubuntu 26.04 `resolute` base); live from the stick, or a frugal install on a disk |
| kernel | `7.3.0-rc4-1bit-perfopt`, ours, MOK-signed, with `amdxdna` (NPU) and `ec_su_axb35` (fan and EC) signed the same way |
| Secure Boot | on: shim → our MOK-signed grub → our MOK-signed kernel → our signed modules |
| boot | **headless by default**: a console login on tty1, no X. A second boot entry, `1bit OS (desktop)`, starts Puppy's JWM desktop on the same system |
| userland | `bash`, `sudo`, `apt`, `sshd`, `mokutil`: an ordinary Linux box, not an initramfs |
| persistence | everything that has to last is on the `1BIT-DATA` partition, which is Puppy's save layer (`PUPMODE=12`): models, Lemonade's config and cache, SSH keys |
| what it serves | Lemonade Server on `:13305` with its web app, its model catalogue and the engine as its `onebit` backend: the Radeon 8060S iGPU through HRX and our HIP kernels, the XDNA 2 NPU through our own runtime |

## Where it stands (2026-11-02)

The appliance **booted on the Max+ 395 with Secure Boot on** (cycle 10, second attempt — the first stopped at a boot-media race that cycle 11 pins to `pupsfs=1BIT-DATA` and guards with an init that cannot exit). Measured on the board:

- `puppy-check` **25 rows, 20 PASS, 5 FAIL** — the five are the cycle-12 list, not silence
- Lemonade on `0.0.0.0:13305` answering with its API key; catalogue 1 model (`Qwen3-0.6B-1bit`, `onebit`)
- chat **200 OK, 70.49 tok/s, TTFT 1.30 s**; **0 `amdxdna` errors**

In QEMU, on the same build: G2 (boots on our kernel, layers its SFS), G3 (`amdxdna` and `ec_su_axb35` present, signed, verify against the enrolled MOK), G7 (the save layer persists across a reboot, `PUPMODE=12` on `1BIT-DATA`), the init guard (`panic-repro.sh`, with the boot pin and with it deliberately broken) and `vm-check` 19 PASS / 0 FAIL with Secure Boot on.

**Nothing is published yet.** The next release carries the appliance: v2026.44 is a draft, and the `1bit-os-*` artifacts of the c18-c20 candidates are the BusyBox `os/mini` image, which is a CI/VM target and **not** 1bit OS.

When it is published, the image comes from **[Hugging Face](https://huggingface.co/1bit-MONSTER/1bit-OS)**, not from the GitHub release: `1bit-os-puppy.img.xz` (2,212,389,580 B compressed, 9,128,902,656 B written) with its `SHA256SUMS`, because a GitHub release asset is capped at 2 GiB. That repository is private until v2026.44 is published, so it answers 401 before then. Write it with

```sh
sha256sum -c SHA256SUMS --ignore-missing
xz -dc 1bit-os-puppy.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
```

(or point balenaEtcher / Rufus in DD mode at the `.img.xz`, which they take directly) onto a stick of **16 GB or more**. Writing it with `dd` alone leaves the stick with **no Lemonade API key**, so also put the key and your SSH key on `1BIT-DATA` — the write and prepare steps, and the Secure Boot notes, are [`docs/install.md`](https://github.com/1bit-MONSTER/engine/blob/main/docs/install.md) ([engine#867](https://github.com/1bit-MONSTER/engine/issues/867)). The GitHub releases page keeps the `lemonade-onebit` package, the release notes and the release `SHA256SUMS`, and links there for the image.

## The three bases in the engine tree

| where | what it is | shipped |
|---|---|---|
| [`os/v3/puppy/`](https://github.com/1bit-MONSTER/engine/tree/main/os/v3/puppy) | **1bit OS**, the appliance above: the woof-CE recipe, our kernel as woof-CE's kernel package, the probes and the gates | the next release |
| [`os/v2/`](https://github.com/1bit-MONSTER/engine/tree/main/os/v2) | the same appliance on a minimal Ubuntu 26.04 root filesystem with systemd, updated with `.deb`s from `1bit.gg/apt`; the documented fallback | no |
| [`os/mini/`](https://github.com/1bit-MONSTER/engine/tree/main/os/mini) | the BusyBox image: one EFI file, everything in RAM. **Not 1bit OS**: the QEMU `vmtest`/`vmtest-release` target, and the medium the c18-c20 candidates carried | no |

## Why Puppy and not our initramfs (the short version)

The initramfs cannot grow a package manager or a persistent layer: everything is in RAM and the update path is a reflash. Puppy brings both, plus a save-layer model (`pupmode` 5/12/13, save file or folder) that is the answer to engine#706, at the cost of size (1.25 GB ISO, 1.3 GB unpacked) and boot time (108.8 s to the first screen in a 2 vCPU / 2 GiB QEMU, against 24.5 s for the initramfs). Our kernel plus our drivers, not the distribution's, was the part that had to be built: a kernel **config** gap of about fifteen `=y` symbols (`os/v3/puppy/kernel-puppy.fragment`), not a fork. The measurements, the four blockers and the gates table are in [`docs/os-v3-live-puppy-eval.md`](https://github.com/1bit-MONSTER/engine/blob/main/docs/os-v3-live-puppy-eval.md); the design is [`docs/os-v3.md`](https://github.com/1bit-MONSTER/engine/blob/main/docs/os-v3.md).

## What is still the board's, and not claimed

- the install to the board's own internal disk, and the boot from it with the stick out (QEMU has done both)
- the HRX catalogue in the appliance: 1 model today, where the c20 image listed 23 HRX + 4 NPU `onebit` entries
- the NPU through Lemonade, the desktop on the JetKVM console, and the device rows of `puppy-check`
