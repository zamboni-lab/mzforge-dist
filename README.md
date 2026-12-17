# mzforge

**`mzforge`** is a standalone, pure-Rust multi-vendor mass spectrometry converter and LC-MS1 feature detector developed by Zamboni Lab at ETH Zurich. It decodes proprietary vendor formats natively without vendor DLLs, Wine, ProteoWizard, or `.NET` runtimes.

**License**: Copyright (c) 2026 Zamboni Lab, ETH Zurich — distributed under the **mzforge Binary Distribution License 1.0**. See [`LICENSE`](LICENSE).

---

## Standalone CLI Executables (`v1.0.4`)

| File | Platform | Architecture | Description |
| :--- | :--- | :--- | :--- |
| `mzforge.exe` | Windows | `x86_64` | Single self-contained CLI executable |
| `mzforge` | Linux / WSL2 | `x86_64` | Single self-contained CLI executable (baseline `x86_64`, glibc) |

No external runtimes or vendor libraries are required.

---

## Licensing & Execution Modes

`mzforge` requires cryptographic online authorization against the Zamboni Lab licensing server and fails closed (`exit 77`) if offline or unauthorized.

1. **Default Public Anonymous Mode (`public-anon`, no token required)**:
   - If no issued `mzforge.lic` certificate is configured, converting a proprietary vendor file automatically enrolls an anonymous, 1-machine **`public-anon`** certificate (`public.lic`) over an encrypted channel and caches it in `%APPDATA%\zamboni-mzforge\public.lic` (Windows) or `$XDG_CONFIG_HOME/zamboni-mzforge/public.lic` / `~/.config/zamboni-mzforge/public.lic` (Linux).
   - Default public rate limits: **30 conversions/day**, **2 queries/minute**, **15s minimum interval**.
   - **Permitted under `public-anon`**: converting proprietary vendor inputs (`.wiff2`, Thermo `.raw`, Agilent `.d`, Bruker `.d` TDF, Waters `.raw`, Shimadzu `.lcd`/`.qgd`) to **`mzML`** or **`mzPeak`** only.
   - **Blocked under `public-anon`** (requires an issued `mzforge.lic`): `MGF` export (`--mgf`), `mzML` input conversion, `mzforge info`, and LC-MS1 feature detection/export (`mzforge features`).

2. **Issued License Mode (`mzforge.lic` via `mzforge activate`)**:
   - Unlocks all CLI subcommands (`convert` to `mzML`/`mzPeak`/`MGF`, `mzML` inputs, `info`, and `features`) according to the group policy bound to your license.
   - Override certificate locations with `--license <PATH>` / `MZFORGE_LICENSE_FILE` (for `mzforge.lic`), or `MZFORGE_PUBLIC_LICENSE_FILE` (for cached `public.lic`).
   - Run `mzforge deactivate` (alias `reset`) to remove a local certificate and return to `public-anon` mode.

---

## Supported Mass Spectrometry Formats

| Vendor / Format | Input Support | Output Support | Notes |
| :--- | :--- | :--- | :--- |
| SCIEX `.wiff2` + `.wiff.scan` | Vendor (public + licensed) | `mzML`, `mzPeak` (public + licensed); `MGF` (licensed) | Passing `.wiff` resolves only when sibling `.wiff2` exists |
| Thermo `.raw` | Vendor (public + licensed) | `mzML`, `mzPeak` (public + licensed); `MGF` (licensed) | Pure-Rust decoder, no MSFileReader required |
| Agilent `.d` | Vendor (public + licensed) | `mzML`, `mzPeak` (public + licensed); `MGF` (licensed) | Decodes `AcqData/` natively |
| Bruker `.d` (`analysis.tdf`) | Vendor (public + licensed) | `mzML`, `mzPeak` (public + licensed); `MGF` (licensed) | TDF supported; TSF unsupported |
| Waters `.raw` directory | Vendor (public + licensed) | `mzML`, `mzPeak` (public + licensed); `MGF` (licensed) | Decodes `_HEADER.TXT` / `_FUNC*.DAT` natively |
| Shimadzu `.lcd` / `.qgd` | Vendor (public + licensed) | `mzML`, `mzPeak` (public + licensed); `MGF` (licensed) | Pure-Rust OLE2 decoder |
| PSI-MS `mzML` 1.1.0 | Licensed only | `mzML`, `mzPeak`, `MGF` (licensed) | `float32`/`float64`, zlib, indexed SHA-1 |
| `mzPeak` (Arrow / Parquet) | — | `mzPeak` (public from vendor; licensed from `mzML`) | Streaming Parquet output |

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
