<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zamboni-lab/mzforge-dist/main/docs/assets/mzforge-lockup-dark-transparent.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/zamboni-lab/mzforge-dist/main/docs/assets/mzforge-lockup-light-transparent.svg">
    <img alt="mzforge" src="https://raw.githubusercontent.com/zamboni-lab/mzforge-dist/main/docs/assets/mzforge-lockup-light-transparent.svg" height="96">
  </picture>
</p>

# mzforge

**`mzforge`** is a standalone, multi-vendor mass spectrometry converter, feature detector, and spectral library search tool developed by Zamboni Lab at ETH Zurich. It decodes proprietary vendor formats without vendor DLLs or external runtimes, reads plain or `.gz`-compressed `mzML` and `mzXML` inputs, centroids if needed, and creates compliant mzML, mzPeak, and MGF files.

**Copyright & License**: Copyright (c) 2026 ETH Zurich (Zamboni Lab) — released under the **mzforge Noncommercial License 1.0** (noncommercial academic/personal research only; no for-profit, commercial, fee-for-service, or clinical/diagnostic use; no redistribution, reverse engineering, or license circumvention; commercial licenses via Zamboni Lab / ETH transfer at ETH Zurich). See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt).

---

## Standalone CLI Executables (`v1.0.11`)

| File | Platform | Architecture | Description |
| :--- | :--- | :--- | :--- |
| `mzforge.exe` | Windows | `x86_64` | Single self-contained CLI executable (`v1.0.11`, built-in CUDA & `wgpu` DX12/Vulkan GPU support) |
| `mzforge` | Linux / WSL2 | `x86_64` | Single self-contained CLI executable (`v1.0.11`, baseline `x86_64`, glibc `<= 2.34`; built-in CUDA & `wgpu` Vulkan GPU support) |
| `mzforge-macos-arm` | macOS | `arm64` | Single self-contained CLI executable (`v1.0.10`, pending macOS `v1.0.11` rebuild; Apple Silicon, `wgpu` Metal GPU support) |

No external runtimes or vendor libraries are required. Checksums are recorded in [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## Python Wheels (`v1.0.11`, Python >= 3.11 `abi3`)

| File | Platform | Architecture | Description |
| :--- | :--- | :--- | :--- |
| `wheels/mzforge-1.0.11-cp311-abi3-win_amd64.whl` | Windows | `x86_64` (`win_amd64`) | Python `abi3` extension wheel (`v1.0.11`, built-in CUDA & `wgpu` DX12/Vulkan GPU support) |
| `wheels/mzforge-1.0.11-cp311-abi3-manylinux_2_34_x86_64.whl` | Linux | `x86_64` (`manylinux_2_34`) | Python `abi3` extension wheel (`v1.0.11`, built-in CUDA & `wgpu` Vulkan GPU support) |
| `wheels/mzforge-1.0.10-cp311-abi3-macosx_11_0_arm64.whl` | macOS | `arm64` (`macosx_11_0_arm64`) | Python `abi3` extension wheel (`v1.0.10`, pending macOS `v1.0.11` rebuild; Apple Silicon, `wgpu` Metal GPU support) |

All builds include runtime-loaded **CUDA** (NVIDIA desktop and headless Linux/HPC; no CUDA SDK required on non-NVIDIA systems) and **`wgpu`** (**Vulkan**, **DirectX 12**, and **Metal** across AMD Radeon, NVIDIA, Intel, and Apple Silicon), with automatic CPU fallback in `auto` mode. Select explicitly with `--backend` / `backend=` (`auto`, `cpu`, `gpu`, `cuda`, `wgpu`, `vulkan`, `dx12`, `metal`). Python bindings never print to `stdout` or `stderr`.

```bash
# Windows (PowerShell / cmd)
uv pip install wheels/mzforge-1.0.11-cp311-abi3-win_amd64.whl

# Linux / WSL2
uv pip install wheels/mzforge-1.0.11-cp311-abi3-manylinux_2_34_x86_64.whl

# macOS (Apple Silicon, v1.0.10 pending v1.0.11 rebuild)
uv pip install wheels/mzforge-1.0.10-cp311-abi3-macosx_11_0_arm64.whl
```

---

## Benchmarks

### LC-MS Feature Detection & MS2 Linking (SCIEX ZenoTOF 8600 ZTScan DIA)

Measured across 6 window-width methods (12 sample runs, up to ~140k scans/file) comparing `mzforge` and `MS-DIAL 5.5` (`v5.5.261122` console `lcms`). Both pipelines were annotated against the same positive-mode NIST2020 library (765,380 entries, 30.16M fragments; 417 unique DDA Top12 InChIKey-14 reference compounds).

| Metric | mzforge | MS-DIAL 5.5 |
| :--- | :---: | :---: |
| End-to-end wall time (s/file) | **6.25–14.52** | 807.96–4,723.70 (13.5–78.7 min) |
| Relative speedup vs. MS-DIAL 5.5 | **129–333× faster** | — |
| Feature detection + MS2 linking (s/file) | **2.67–7.81** | 807.96–4,723.70 |
| 2/2 replicate recall (%) | **44.4–48.7** | 35.2–39.8 |
| Median intensity CV (%) | 17.4–20.7 | **14.0–17.4** |
| Annotated features (mean/rep, NIST2020 pos) | **484–642** | 269–372 |
| Unique top-1 InChIKey-14 (mean/rep) | **406–528** | 222–308 |
| DDA Top12 IK14 overlap (417 total) | **106.5–191.5** | 91.0–135.5 |

*Notes*: `MS-DIAL 5.5` ran on centroided `.mzML` (`mzforge convert --centroid`, excluded from MS-DIAL wall time) using `0.005 Da` centroid tolerance and Voronoi half-step ZTScan isolation-window offsets. Both engines were evaluated sequentially on uncontended runs.

### Format Conversion & Spectral Library Search Throughput (`v1.0.9`)

Measured on a 28C/56T Xeon workstation with dual NVIDIA GPUs:

- **SCIEX `.wiff2` conversion & feature detection**:
  - `.wiff2` → `.mzML`: **219.6 ms**
  - `.wiff2` → `.mzPeak`: **264.3 ms**
  - `.mzML` → `.mgf`: **270.2 ms**
  - Feature detection (3,984 features, exact `0.000%` parity across CPU / CUDA / `wgpu-vulkan`): **326.9 ms** wall (**153.7 ms** pipeline)
- **MS/MS spectral library search (`100k` library × `4k` queries, 28 peaks)**:
  - Exact `combo` (`±0.005 Da`): **5 ms** (CPU)
  - `--expand-adducts` (`±0.005 Da`): **337 ms** (8T CPU) / **341 ms** (CUDA)
  - Open / analog `combo` (`±200 Da`): **254 ms** (56T CPU) / **393 ms** (CUDA, **2.09×** vs 8T CPU)
  - Dual-GPU batch (`4 × 4k` files, `±200 Da`): **1,444 ms** (**1.52×** over single GPU)
  - Against NIST2020 (765k entries, 30.16M fragments), `mzforge search` is **45–350× faster** per file than pure-Python/Numba matching (`1.88 s` library load).

---

## Licensing & Execution Modes


1. **Issued License Mode (`mzforge.lic` via `mzforge activate`)**:
   - Contact **Zamboni Lab (ETH Zurich)** to apply for a license claim token, then activate with `mzforge activate <host:port>/<64-hex-claim-token>`.
   - Unlocks CLI subcommands (`convert` to `mzML`/`mzPeak`/`MGF`, plain or `.gz`-compressed `mzML`/`mzXML` inputs, `info`, `features`, and `search`) and Python APIs according to the group policy bound to your license.
   - Override certificate locations with `--license <PATH>` or `MZFORGE_LICENSE_FILE`.
   - Run `mzforge deactivate` (alias `reset`) to remove a local `mzforge.lic` certificate.

2. **Optional Public Anonymous Mode (`public-anon`, Disabled by Default)**:
   - Anonymous self-enrollment is controlled per product on the licensing server and is **disabled by default** for `mzforge`. When disabled, `mzforge` exits with code `77` and directs you to contact Zamboni Lab (ETH Zurich) to apply for a license.
   - If explicitly enabled by the licensing server administrator, converting supported vendor inputs (`.wiff` WIFF1, Thermo `.raw`, Agilent `.d`, Bruker `.d` TDF, Waters `.raw`, Shimadzu `.lcd`/`.qgd`) to **`mzML`** or **`mzPeak`** may auto-enroll a rate-limited, 1-machine `public-anon` certificate (`public.lic`). Reading or converting **SCIEX `.wiff2`** always requires an issued non-`Public` license. Override the `public.lic` cache location with `MZFORGE_PUBLIC_LICENSE_FILE`.

---

## CLI Highlights & Input Handling

- **Folders & glob patterns everywhere**: `convert`, `features`, `search`, and `info` accept one or more files, vendor bundles, plain folders, or glob patterns (`*`, `?`, `[...]`, `**`, including quoted patterns like `"data/*.raw"`).
- **Automatic deduplication**: Overlapping inputs (for example `data/` and `"data/*.raw"`) are deduplicated by canonical path. Inside folders and broad globs, paired `.wiff`/`.wiff2` acquisitions pick `.wiff2` when a non-`Public` license is active (or `.wiff` otherwise), while an explicitly specified `.wiff` path is always read directly as WIFF1.
- **Actionable diagnostics**: Missing paths, empty folders, unmatched patterns, and incomplete `.d`/`.raw` bundles fail with hints listing the expected input format and bundle markers.
- **Multi-file & multi-GPU batching**: Control concurrency with `-j/--jobs <N>` and assign GPU workers round-robin with `--gpu-device <auto|all|0,1,...>`.
- **Consistent logging**: Default output prints concise progress and summaries on `stderr` (ANSI styling only on interactive TTYs without `NO_COLOR`); `-q/--quiet` (alias `--silent`) suppresses non-error chatter including `activate`/`deactivate` confirmations, and `-v/--verbose` adds per-file batch diagnostics (`-q` and `-v` are mutually exclusive).

---

## Quick Start

### Activating and Using an Issued License (`mzforge.lic`)

Contact **Zamboni Lab (ETH Zurich)** to apply for a license claim token, then activate and run commands:

```powershell
# Windows CLI
.\mzforge.exe activate <host:port>/<64-hex-claim-token>
.\mzforge.exe status
.\mzforge.exe convert run.wiff2 --mzML -o run.mzML
.\mzforge.exe convert raw_dir\ --mzPeak --centroid -o out_dir\
```

```bash
# Linux / WSL2 CLI
chmod +x ./mzforge
./mzforge activate <host:port>/<64-hex-claim-token>
./mzforge status
./mzforge info raw_dir/
./mzforge convert run.wiff2 -f mgf -o run.mgf
./mzforge features raw_dir/ -o feat_dir/ -f all --jobs 4 --verbose
./mzforge search feat_dir/ --library library.lib5 -o hits_dir/ --gpu-device auto
./mzforge deactivate
```

```bash
# macOS (Apple Silicon) CLI
chmod +x ./mzforge-macos-arm
./mzforge-macos-arm activate <host:port>/<64-hex-claim-token>
./mzforge-macos-arm status
./mzforge-macos-arm info raw_dir/
./mzforge-macos-arm convert run.wiff2 -f mgf -o run.mgf
./mzforge-macos-arm features raw_dir/ -o feat_dir/ -f all --jobs 4 --verbose
./mzforge-macos-arm search feat_dir/ --library library.lib5 -o hits_dir/ --gpu-device auto
./mzforge-macos-arm deactivate
```
