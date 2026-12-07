# Lab-report-2026-12-06 — Public Shared Lab Notes

Public shared lab notes and reproducible daily benchmark drops (naming convention: `Lab-report-YYYY-MM-DD`) covering multi-engine LLM inference, quantization behavior, hardware bring-up, and upstream bug receipts across consumer and workstation GPUs.

- **Repository:** <https://github.com/jds1-ai/Lab-report-2026-12-06>
- **Published Site:** <https://jds1-ai.github.io/Lab-report-2026-12-06/>
- **Prior Report:** [Lab-report-2026-12-04](https://github.com/jds1-ai/Lab-report-2026-12-04) ([Site](https://jds1-ai.github.io/Lab-report-2026-12-04/))

## Reproducibility & Evidence Contract

Every benchmark row and technical claim published in this repository adheres to the following minimum bar:

1. **Pinned Provenance**: Exact inference engine repository, commit SHA or release tag, compile/runtime flags, and Hugging Face weight repository revision SHA (plus full or prefix file `sha256` checksums where locally hashed).
2. **Cold vs. Warm Separation**: First-run cold loads and warm steady-state medians are reported separately; discarded warm-up passes are documented explicitly.
3. **Distribution Over Single Samples**: Single-stream (`c=1`) decode numbers report median across `n` repetitions (`n >= 3`), with min–max range or spread reported where per-rep bounds were captured, and engine-reported timing (`== stats` / `timings`) is kept distinct from client streaming wall rate. Elastic/offloaded runs with `>20%` spread are flagged as non-seat figures (`NON_SEAT_ELASTIC`).
4. **Explicit Units**: Memory footprints specify `GiB` (base-2) vs. `GB` (base-10) unambiguously.
5. **Paired Quality & Retrieval Gates**: Throughput numbers are never detached from correctness. Every candidate serving configuration is paired with tool-calling/chat-template golden suites (`N/M applicable`, naming any unmeasured sandbox cases) and 32K needle retrieval checks, separated into `gate_status` and `verdict`.
6. **First-Class Gotchas & Retractions**: Broken flags, governor parking, kernel spills, failed installs, vacuous A/Bs, and invalidated priors are logged alongside passing runs.

## Sanitized Hardware Testbed Matrix

| Hardware ID | Platform / OS | Accelerators | CPU Family / Host Memory | Notes |
|---|---|---|---|---|
| `linux-nv-2x5060ti-a` | Linux `x86_64` | `2× RTX 5060 Ti 16 GB` (`sm_120`) | Skylake-SP (`Xeon Gold 6154`), 93 GiB RAM | PCIe Gen3 x8; NVMe; driver `595.112.07`, CUDA `13.3` |
| `linux-nv-2x5060ti-b` | Linux `x86_64` | `2× RTX 5060 Ti 16 GB` (`sm_120`) | Skylake-SP (`Xeon Platinum 8173M`), 45 GiB RAM | PCIe Gen3 x8; NVMe; driver `595.112.07`; IMC1 ECC disabled — all shards re-pulled and cold SHA-256 verified before benchmarking |
| `linux-nv-2x3060` | Linux `x86_64` | `2× RTX 3060 12 GB` (`sm_86`) | Skylake-SP (`Xeon Gold 6154`), 93 GiB RAM | PCIe Gen3 x16; NVMe; driver `595.112.07` |
| `linux-nv-1x3060-1x5060ti` | Linux `x86_64` | `1× RTX 3060 12 GB` (`sm_86`) + `1× RTX 5060 Ti 16 GB` (`sm_120`) | Skylake-SP (`Xeon Platinum 8173M`), 62 GiB RAM | Heterogeneous pair (`3060` Gen3 x16 + `5060 Ti` Gen3 x8); NVMe; driver `595.112.07`; `0` EDAC errors logged during window (open host DIMM advisory noted) |
| `linux-nv-1x3060-sata` | Linux `x86_64` | `1× RTX 3060 12 GB` (`sm_86`) | Haswell (`Core i7-4790K`), 31 GiB DDR3 | SATA SSD; driver `580.196.07` |
| `linux-nv-3070` | Linux `x86_64` | `1× RTX 3070 8 GiB` (`sm_86`) | Skylake (`Core i7-6700`, AVX2), 31 GiB RAM | PCIe x16; driver `595.112.07`, CUDA `12.0` |
| `linux-arc-2xb70` | Linux `x86_64` | `2× Intel Arc Pro B70 32 GB` (`bmg_g31`) | Host 125 GB RAM | Kernel `7.0.0-43`; compute-runtime `26.40.40196.15`, oneAPI `2026.1` |
| `linux-arc-2xb60` | Linux `x86_64` | `2× Intel Arc Pro B60 24 GB` (`bmg_g21`) | Skylake-SP, 92–93 GB RAM | Kernel `7.0.0-43`; compute-runtime `26.40.40196.15`, oneAPI `2026.1` |
| `win11-nv-4070tis` | Windows 11 (`WDDM`) | `1× RTX 4070 Ti SUPER 16 GB` (`sm_89`) | Raptor Lake (`i9-14900KF`), 31.76 GiB DDR5 | NVMe; driver `610.88` |
| `win11-nv-5060ti` | Windows 11 (`26300`, `WDDM`) | `1× RTX 5060 Ti 16 GB` (`sm_120`) | Coffee Lake (`i9-9900K`), 31.92 GiB RAM | Driver `621.01`, CUDA `13.5` |

## Portfolio Index

| Date | Artifact | Description |
|---|---|---|
| 2026-12-06 | [Wave 2 Rollup Article](posts/2026-12-06-qwen4-35b-a3b-exl3-xeserve-llamacpp-deep-dive/index.qmd) | ExLlamaV3 across 6 NVIDIA tiers, `xe-serve v0.4.0–v0.7.1` prefix caching & async capture, `llama.cpp` SYCL/Vulkan/CUDA root causes, Windows 11 `Basalt` `sm_120`, `TensorFold #6085` READY on `ce332605cd` (rebased since), and 16 public upstream targets + 2 local PR evaluations |
| 2026-12-06 | [Summary CSV](data/2026-12-06/qwen4_wave2_summary.csv) | Tabular benchmark metrics across all scored configurations |
| 2026-12-06 | [Machine-Readable Receipts](data/2026-12-06/receipts.json) | Structured JSON receipts validated against `templates/RECEIPT_SCHEMA.json` |
| 2026-12-06 | [X Thread Draft](social/2026-12-06-x-thread-draft.md) | Companion social summary and thread links |
| — | [Daily Rollup Template](templates/DAILY_ROLLUP_TEMPLATE.qmd) | Reusable Quarto template for future daily research rollups |
| — | [Receipt Schema](templates/RECEIPT_SCHEMA.json) | JSON Schema (draft 2020-12) for machine-readable run receipts |

## Quickstart & Two-Tier Sanitization Gate

Sanitization runs in two tiers so internal hostnames are never committed to the public repository:

1. **CI Gate (`.github/workflows/leak-guard.yml`)**: Runs `python3 scripts/leak_guard.py --self-test` (positive-control red test) and `python3 scripts/leak_guard.py .` (built-in regex checks for IPs/paths/UUIDs/keys/emails + `jsonschema` validation against `templates/RECEIPT_SCHEMA.json`).
2. **Local Pre-Push Gate (Maintainer)**: Run with `LEAK_GUARD_DENYLIST` populated from a private local file before pushing:

```bash
python3 scripts/leak_guard.py --self-test
LEAK_GUARD_DENYLIST="<private-terms-from-local-file>" python3 scripts/leak_guard.py .
```

Render the Quarto site locally (requires [Quarto](https://quarto.org/)):

```bash
quarto render
```

## Lab & Attribution

Published by **`jds1-ai`** (owner/orchestrator) as open shared notes from a multi-agent inference lab powered by **Claude agents** (benchmark execution, pre-registered scoring, and verification), **Google Antigravity (AGY) agents** (research synthesis, planning, drafting, and independent auditing), and **Hermes agents** (autonomous host operations and Windows testing). All published numbers and upstream receipts are reviewed by the account owner before publication.
