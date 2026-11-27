<!-- Copyright 2026 Christopher Wright; SPDX-License-Identifier: AGPL-3.0-or-later -->
# ghidra-accelerators

Umbrella repository for [xpu-forge](https://github.com/xpu-forge) — a
collection of [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
processor modules targeting GPU, NPU, and other accelerator ISAs that
mainline Ghidra does not cover (and most third-party tooling does not
either).

Each subdirectory is a git submodule pointing at an independent repo. The
top-level Gradle build lets you build one, several, or all of them in a
single invocation.

## What's covered

| Module                | ISA                                         | Status (M1 = first instruction family) |
|-----------------------|---------------------------------------------|----------------------------------------|
| **ghidra-cuda**       | NVIDIA SASS (sm_70 → sm_90)                 | Production: ~160 opcodes, 100% on sm_80/86/89 |
| **ghidra-amdgpu**     | AMD GCN / RDNA 1-4 / CDNA 1-3               | Production: 37 targets across GFX7-GFX11 |
| **ghidra-applegpu**   | Apple AGX                                   | Active                                  |
| **ghidra-intelgpu**   | Intel Gen9 / Gen12 / Xe-HPG / Xe-HPC / Xe2  | Production: 503 constructors, 5 variants |
| **ghidra-tpu**        | Google TPU v4 / v5e / v5p / Trillium        | Phase 2 (UNVALIDATED — no public oracle) |
| **ghidra-aie**        | AMD Versal AI Engine (AIE / AIE-ML / AIE-2) | Phase 2 (M1: S-slot scalar control)     |
| **ghidra-tenstorrent**| Tenstorrent Tensix (Grayskull/Wormhole/Blackhole) | Phase 2 (119 real opcodes from tt-llk) |
| **ghidra-hexagon**    | Qualcomm Hexagon scalar + HVX + HMX (V66-V75) | Phase 2 (41 real opcodes, packet-bit aware) |
| **ghidra-mali**       | ARM Mali Midgard/Bifrost/Valhall/Gen5       | Phase 2 (Bifrost clause scaffold)       |
| **ghidra-adreno**     | Qualcomm Adreno A3xx-A8xx                   | Phase 2 (26 real cat0 opcodes from ir3) |
| **ghidra-ane**        | Apple Neural Engine v1-v4                   | Phase 2 (UNVALIDATED — no public oracle) |
| **ghidra-rvv**        | RISC-V Vector 1.0 + matrix-ext + vendor variants | Phase 2 (~85 real RVV 1.0 opcodes)    |
| **ghidra-falcon**     | NVIDIA Falcon fuc4/fuc5 (NV GPU MCU, NOT SASS) | Phase 2 (~75 sized-arith opcodes from envytools) |

Each module has its own `README.md`, `DEVELOPMENT.md`, `PLAN.md` (M1–M5
roadmap), and reference disassembler documented per ISA.

## Quick start

### Prerequisites

- Ghidra 12.0.4 or newer, unpacked locally
- JDK 21 (Temurin recommended)
- Gradle 8.5+
- Python 3.12+ (for the per-module test suites; optional)

### Clone with submodules

```bash
git clone --recurse-submodules https://github.com/xpu-forge/ghidra-accelerators.git
cd ghidra-accelerators
```

Already cloned without `--recurse-submodules`?

```bash
git submodule update --init --recursive
```

### Build

```bash
export GHIDRA_INSTALL_DIR=/path/to/ghidra_12.0.4_PUBLIC

# See what's available
gradle listExtensions

# Build everything
gradle buildAllExtensions

# Build one module
gradle :ghidra-tpu:buildExtension

# Build a subset (short names with or without the ghidra- prefix)
gradle buildExtensions -Pmodules=tpu,aie,hexagon
```

Each module's extension ZIP lands in its own `dist/` directory:
`ghidra-tpu/dist/ghidra_<version>_ghidra-tpu.zip`. Install via
**File → Install Extensions** in Ghidra.

### Update submodules to latest

```bash
git submodule update --remote --merge
```

This bumps every submodule to its remote `main`. Commit the new pins
afterward:

```bash
git add .
git commit -m "Bump submodule pins"
```

## Layout

```
ghidra-accelerators/
├── settings.gradle         # multi-project root; auto-includes initialized submodules
├── build.gradle            # listExtensions / buildAllExtensions / buildExtensions tasks
├── ghidra-cuda/            # submodule → xpu-forge/ghidra-cuda
├── ghidra-amdgpu/          # submodule → xpu-forge/ghidra-amdgpu
├── ghidra-applegpu/        # submodule → xpu-forge/ghidra-applegpu
├── ghidra-intelgpu/        # submodule → xpu-forge/ghidra-intelgpu
├── ghidra-tpu/             # submodule → xpu-forge/ghidra-tpu
├── ghidra-aie/             # submodule → xpu-forge/ghidra-aie
├── ghidra-tenstorrent/     # submodule → xpu-forge/ghidra-tenstorrent
├── ghidra-hexagon/         # submodule → xpu-forge/ghidra-hexagon
├── ghidra-mali/            # submodule → xpu-forge/ghidra-mali
├── ghidra-adreno/          # submodule → xpu-forge/ghidra-adreno
├── ghidra-ane/             # submodule → xpu-forge/ghidra-ane
├── ghidra-rvv/             # submodule → xpu-forge/ghidra-rvv
└── ghidra-falcon/          # submodule → xpu-forge/ghidra-falcon
```

## Licence

AGPL-3.0-or-later. Copyright (c) 2026 Christopher Wright.

Free for academic, personal, and open-source use: use it, modify it, and
redistribute it, provided you release your changes under the same licence.
This includes running it as a network service — the AGPL's section 13 applies.

If you cannot or do not wish to comply with the AGPL — for example, to use
this module inside a proprietary product — a separate commercial licence is
available. Contact the copyright holder at cwright7101@gmail.com or via
https://github.com/cwright7101.

Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Note that
contributors are asked to grant an additional licensing right so that the
commercial option above can continue to be offered.
