<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mzforge-lockup-dark-transparent.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/mzforge-lockup-light-transparent.svg">
    <img alt="mzforge" src="docs/assets/mzforge-lockup-light-transparent.svg" height="96">
  </picture>
</p>

# mzforge

**`mzforge`** is a standalone, multi-vendor mass spectrometry converter and feature detector developed by Zamboni Lab at ETH Zurich. It decodes most proprietary vendor formats, centroids if needed, and creates compliant mzML, mzPeak, and more.

**Copyright & License**: (c) 2026 Zamboni Lab, ETH Zurich — released under the **mzforge Noncommercial Binary License 1.0** (noncommercial academic/evaluation use only; no commercial services, redistribution, reverse engineering, or license circumvention; commercial licenses via Zamboni Lab / ETH Zurich). See [`LICENSE`](LICENSE).

---

## Standalone CLI Executables (`v1.0.5`)

| File | Platform | Architecture | Description |
| :--- | :--- | :--- | :--- |
| `mzforge.exe` | Windows | `x86_64` | Single self-contained CLI executable (with built-in CUDA & `wgpu` DX12/Vulkan GPU support) |
| `mzforge` | Linux / WSL2 | `x86_64` | Single self-contained CLI executable (baseline `x86_64`, glibc; built-in CUDA & `wgpu` Vulkan GPU support) |

No external runtimes or vendor libraries are required. Checksums are recorded in [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## Python Wheels (`v1.0.5`, Python >= 3.11 `abi3`)

| File | Platform | Architecture | Description |
| :--- | :--- | :--- | :--- |
| `wheels/mzforge-1.0.5-cp311-abi3-win_amd64.whl` | Windows | `x86_64` (`win_amd64`) | Python `abi3` extension wheel (built-in CUDA & `wgpu` DX12/Vulkan GPU support) |
| `wheels/mzforge-1.0.5-cp311-abi3-manylinux_2_34_x86_64.whl` | Linux | `x86_64` (`manylinux_2_34`) | Python `abi3` extension wheel (built-in CUDA & `wgpu` Vulkan GPU support) |

All builds include runtime-loaded **CUDA** (NVIDIA desktop and headless Linux/HPC; no CUDA SDK required on non-NVIDIA systems) and **`wgpu`** (**Vulkan**, **DirectX 12**, and **Metal** across AMD Radeon, NVIDIA, Intel, and Apple Silicon), with automatic CPU fallback in `auto` mode. Select explicitly with `--backend` / `backend=` (`auto`, `cpu`, `gpu`, `cuda`, `wgpu`, `vulkan`, `dx12`, `metal`).

```bash
# Windows (PowerShell / cmd)
uv pip install wheels/mzforge-1.0.5-cp311-abi3-win_amd64.whl

# Linux / WSL2
uv pip install wheels/mzforge-1.0.5-cp311-abi3-manylinux_2_34_x86_64.whl
```

---

## Licensing & Execution Modes

`mzforge` requires cryptographic online authorization against the Zamboni Lab licensing server.

1. **Default Public Anonymous Mode (`public-anon`, no token required)**:
   - If no issued `mzforge.lic` certificate is configured, converting a proprietary vendor file automatically enrolls an anonymous, 1-machine **`public-anon`** certificate (`public.lic`) over an encrypted channel and caches it in `%APPDATA%\zamboni-mzforge\public.lic` (Windows) or `$XDG_CONFIG_HOME/zamboni-mzforge/public.lic` / `~/.config/zamboni-mzforge/public.lic` (Linux).
   - Default public rate limits: **2000 conversions/day**.
   - **Permitted under `public-anon`**: converting proprietary vendor inputs (`.wiff2`, Thermo `.raw`, Agilent `.d`, Bruker `.d` TDF, Waters `.raw`, Shimadzu `.lcd`/`.qgd`) to **`mzML`** or **`mzPeak`**.

2. **Issued License Mode (`mzforge.lic` via `mzforge activate`)**:
   - Unlocks all CLI subcommands (`convert` to `mzML`/`mzPeak`/`MGF`, `mzML` inputs, `info`, and `features`) according to the group policy bound to your license.
   - Override certificate locations with `--license <PATH>` / `MZFORGE_LICENSE_FILE` (for `mzforge.lic`), or `MZFORGE_PUBLIC_LICENSE_FILE` (for cached `public.lic`).
   - Run `mzforge deactivate` (alias `reset`) to remove a local certificate and return to `public-anon` mode.

---

## Quick Start

### Public Anonymous Vendor Conversion (no token needed)

```powershell
# Windows CLI — auto-enrolls public-anon (public.lic) on first vendor conversion
.\mzforge.exe convert run.wiff2 --mzML -o run.mzML
.\mzforge.exe convert run.raw --mzPeak --centroid -o run.mzPeak
```

```bash
# Linux / WSL2 CLI
chmod +x ./mzforge
./mzforge convert run.wiff2 --mzML -o run.mzML
./mzforge convert run.d --mzPeak -o run.mzPeak
```

### Activating and Using an Issued License (`mzforge.lic`)

```bash
# Claim & activate an issued token, check quota status, and run full commands
mzforge activate <host:port>/<64-hex-claim-token>
mzforge status
mzforge info run.wiff2
mzforge convert run.wiff2 -f mgf -o run.mgf
mzforge features run.wiff2 -o run_features.mgf --table run_features.tsv --json run_features.json
mzforge deactivate
```
