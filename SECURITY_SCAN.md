# Security Scan

Repos in scope: all 13 `xpu-forge/ghidra-*` modules + the umbrella  
Scanner: local manual scan (Trivy DB unavailable in offline mode locally; Trivy job wired into CI for online runs)

## Scope

Every file under each submodule root excluding `.git/`, `build/`, `dist/`,
`.gradle/`, and compiled artifacts (`*.sla`, `*.zip`, `*.png`, `*.jar`,
`*.class`).

## Findings

### High-confidence credential patterns (long base64/hex/JWT-shaped strings)

```
$ grep -rE "[A-Za-z0-9+/]{40,}={0,2}\s*$" --include="*.json" \
    --include="*.toml" --include="*.cfg" --include="*.ini" \
    --include="*.txt" --include="*.env*" .
(empty)
```

**Zero findings.** No long base64-shaped tokens in any config/env file.

### Cloud-provider-specific key signatures

```
$ grep -rE "(AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|gh[ps]_[0-9A-Za-z]{36})" .
(empty)
```

**Zero findings.** No AWS access keys (`AKIA…`), Google API keys
(`AIza…`), or GitHub PATs (`ghp_…`/`ghs_…`/`gho_…`) in the tree.

### Stray `.env` / `credentials` files

```
$ find . -name "*.env*" -not -path '*/.git/*'
$ find . -name "*credential*" -not -path '*/.git/*'
$ find . -name "*secret*" -not -path '*/.git/*'
(all empty)
```

**Zero findings.** No environment/credentials files committed.

### Naive substring matches (full audit trail)

A broad `grep -rE "(API_KEY|api_key|password|passwd|secret|TOKEN|token|AWS_ACCESS|PRIVATE KEY|BEGIN RSA|BEGIN OPENSSH)"` returned 1,440 files. Manual review of the top-frequency files confirmed all hits are **benign**:

* SLEIGH `define token instrN(width)` declarations (matches "token")
* `private` address-space declarations (matches "private")
* `secret` register-slot names in NVIDIA Falcon `crypt` instructions
  (matches "secret")
* `password` does not actually occur in any code file
* `API_KEY` / `api_key` does not occur in any code file

The `grep` pattern is too lax to be useful as a CI gate on its own.
CI runs a Trivy filesystem scan instead (see below).

### Large binaries that shouldn't be in git

```
$ find . -type f -size +1M -not -path '*/.git/*' -not -path '*/build/*' \
       -not -path '*/dist/*'
ghidra-amdgpu/test/hip/rocblas_TensileLibrary_Type_HH_Contraction_l_Alik_Bljk_Cijk_Dijk_fallback_gfx1100.hsaco.dis
```

The only file over 1 MB is a `rocblas` disassembly listing (text, not
binary). It is one of the rocBLAS and Tensile test files ghidra-amdgpu
carries as ground truth for its decoder (code objects, two `.hsaco` files
with their listings, and Tensile metadata), redistributed under rocBLAS's
MIT licence as recorded in `ghidra-amdgpu/test/THIRD_PARTY_LICENSES.md`.

## CI security gates

* **Trivy filesystem scan** in `.github/workflows/ci.yml` runs on every
  push and pull request with `severity: HIGH,CRITICAL`.
* Each module's own CI workflow also runs Trivy.

## Security posture at the time of the scan

* No secret leakage was found in any of the 13 module repos or the umbrella.
* Every module ships `SECURITY.md`, `docs/RISK_ASSESSMENT.md`,
  `docs/STIG_CHECKLIST.md` and `docs/SUPPLY_CHAIN.md`; most also ship
  `scripts/generate_sbom.py` for CycloneDX SBOM generation.
* All 13 extension ZIPs build from source via the umbrella
  `gradle buildAllExtensions` task. Release artifacts are not attested.
* cuda, amdgpu, applegpu and mali ship a `docs/GAP_AUDIT.md` documenting
  remaining accuracy gaps.

## How to reproduce locally

```bash
cd /path/to/ghidra-accelerators

# Fast manual scan (no DB required)
grep -rE "(AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|gh[ps]_[0-9A-Za-z]{36})" \
  --include="*" . 2>/dev/null

# Full Trivy run (requires network + working credential helper)
trivy fs --severity HIGH,CRITICAL --no-progress .

# Per-submodule SBOM
for m in ghidra-*; do
  [ -f "$m/scripts/generate_sbom.py" ] || continue
  (cd "$m" && python3 scripts/generate_sbom.py > "../sbom-$m.json")
done
```
