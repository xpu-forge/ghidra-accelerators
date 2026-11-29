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

Prebuilt extension ZIPs for the released modules (ghidra-cuda, ghidra-amdgpu,
ghidra-intelgpu, ghidra-applegpu, ghidra-falcon) are on each module's
Releases page. To get GPU machine code out of the files it ships in (fatbins,
host executables, archives, model and firmware images) before loading it, see
[gpu-extract](https://github.com/xpu-forge/gpu-extract).

## What's covered

| Module                | ISA                                         | Status |
|-----------------------|---------------------------------------------|--------|
| **ghidra-cuda**       | NVIDIA SASS, Maxwell → Blackwell (sm_50 – sm_121) | Volta and later: 96.6% character for character against `nvdisasm` on the repo's own test kernels (88.7% counting the `@Px` guard) |
| **ghidra-amdgpu**     | AMD GCN / RDNA / CDNA, GFX7 – GFX11 (37 targets) | 100% against `llvm-objdump` on 120 code objects (GFX7 unmeasured: no oracle); 92.35% over a 12M-word encoding sweep |
| **ghidra-applegpu**   | Apple AGX G13 – G16                         | G13: 18.8% operand-exact against community references; G15 unvalidated on its own silicon; G16 frames all 13 test M4 binaries |
| **ghidra-intelgpu**   | Intel Gen12/Xe-LP, Xe-HPG, Xe-HPC, Xe2      | 100% against `iga64` on 104 `ocloc` kernels; 81.87% over a random-word sweep. Gen9 not decoded |
| **ghidra-tpu**        | Google TPU v4 / v5e / v5p / Trillium        | UNVALIDATED scaffold (no public oracle) |
| **ghidra-aie**        | AMD Versal AI Engine (AIE / AIE-ML / AIE-2) | M1–M4 wired against AM009 mnemonics (about 60 constructors); nothing validated |
| **ghidra-tenstorrent**| Tenstorrent Tensix (Grayskull / Wormhole / Blackhole) | M1–M3 in, M4 (per-generation split) partial: 116 shared mnemonics, 119 `docs/opcodes.csv` rows |
| **ghidra-hexagon**    | Qualcomm Hexagon scalar + HVX + HMX (V66 – V75) | Scaffold: 0% base-mnemonic agreement with `llvm-objdump` on its corpus (see its `docs/STRONG_VALIDATION_FINDINGS.md`) |
| **ghidra-mali**       | ARM Mali Midgard / Bifrost / Valhall / Gen5 | Valhall: 64-bit grammar, 250 constructors, 245/245 base mnemonics on Mesa's Valhall assembler test cases (Mesa `17f1a2c18459`). Bifrost UNVALIDATED; Gen5 speculative; Midgard skeleton |
| **ghidra-adreno**     | Qualcomm Adreno A3xx – A8xx                 | cat0 – cat7 decode (278 constructors); UNVALIDATED against real shaders |
| **ghidra-ane**        | Apple Neural Engine v1 – v4                 | Speculative scaffold, UNVALIDATED (no public oracle) |
| **ghidra-rvv**        | RISC-V Vector 1.0 + matrix-ext + vendor variants | M1–M3 (RVV 1.0 families) plus SiFive, Andes and T-Head extensions; Esperanto and matrix variants are placeholders |
| **ghidra-falcon**     | NVIDIA Falcon fuc4 / fuc5 (GPU microcontroller, not SASS) | M1; decode checked against `envydis` over the full byte0 × byte1 space |

Figures are each module's own measurements; its `README.md` gives the method
and the caveats. Each module also has a `DEVELOPMENT.md`, and most have a
`PLAN.md` with their roadmap.

## Quick start

### Prerequisites

- Ghidra 12.0.4 or newer, unpacked locally (CI builds and tests every module
  on 12.0.4 and 12.2)
- JDK 21 for Ghidra 12.0.x, JDK 25 for Ghidra 12.2 (Temurin recommended)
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

Each module's extension ZIP lands in its own `dist/` directory, named for
the Ghidra it was built against and the build date, e.g.
`ghidra-tpu/dist/ghidra_12.2_PUBLIC_20261129_ghidra-tpu.zip`. Install via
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
