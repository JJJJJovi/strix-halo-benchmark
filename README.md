# Strix Halo LLM Inference Benchmarks — Vulkan vs ROCm + MTP

> Systematic, reproducible decode-throughput benchmarks comparing the **Vulkan (RADV)** and **ROCm (HIP)** backends and **speculative decoding (MTP)** on a single AMD Ryzen AI MAX+ 395 (Strix Halo, Radeon 8060S, 128 GB unified memory).

Same-machine, same-model, same-quant, same-flags comparison. Every cell is a single measurement (±5%); trend conclusions are unaffected.

The authoritative bilingual source is [`04-性能测试矩阵-对外版-双语.md`](./04-性能测试矩阵-对外版-双语.md). This README is the English-led, citation-ready version.

---

## Table of Contents

- [1. Test Environment](#1-test-environment)
- [2. Methodology (two calibrations — do not mix)](#2-methodology-two-calibrations--do-not-mix)
- [3. Performance Matrix (decode tok/s)](#3-performance-matrix-decode-toks)
- [4. How to Read](#4-how-to-read)
- [5. Reproducibility](#5-reproducibility)
- [6. Citation](#6-citation)
- [7. License](#7-license)
- [8. Disclaimer](#8-disclaimer)

---

## 1. Test Environment

### Hardware

| Item | Details |
|---|---|
| CPU | AMD Ryzen AI Max+ 395 (Strix Halo, 16C/32T, up to 5.1 GHz) |
| GPU | Radeon 8060S (gfx1151, integrated, unified-memory, no dedicated VRAM) |
| Memory | 128 GB LPDDR5X (8×16 GB, unified CPU/GPU addressing) |
| OS | Ubuntu 24.04.4 LTS, Kernel 6.17.0-1032-oem |

> **Architecture note (important):** the GPU has no dedicated VRAM; weights are read over the unified memory bus (~230 GB/s measured). Decode throughput is **bandwidth-bound**. Do **NOT** extrapolate these numbers to discrete-GPU machines (e.g. RTX 4090).

### Software

| Item | Version |
|---|---|
| llama.cpp | master source build (2026-08), separate Vulkan and HIP builds; legacy b10276 for reference |
| Vulkan driver | Mesa RADV 25.2.8 |
| ROCm | 7.2.4 (system package) / 7.14.0 (merged SDK) |
| Benchmarks | llama-bench (built-in) + llama-server HTTP API |

---

## 2. Methodology (two calibrations — do not mix)

| Method | Meaning | How |
|---|---|---|
| **Bare** | raw engine throughput, no serving layer | `llama-bench`, fixed flags `-p 512 -n 128 -b 512 -t 16` |
| **API** | production shape (llama-server + single HTTP request), **includes MTP** | `/v1/chat/completions`, non-streaming, `max_tokens=200`, `usage.completion_tokens ÷ elapsed` |

**Comparability:** compare within the same column group only (bare-vs-bare, API-vs-API). Bare vs API shows trend magnitude only. All runs: single request, serial, one model at a time — no concurrency interference.

---

## 3. Performance Matrix (decode tok/s)

Higher is better.

| Model (prefix) | Arch | Quant | Vulkan Bare | ROCm Bare | Vulkan+MTP | ROCm+MTP | MTP Gain | Best |
|---|---|---|---|---|---|---|---|---|
| `Qwen3.6-35B-A3B-APEX-MTP-I-Balanced` | MoE (A3B) | Q5_K_M | 66.86 | 56.41 | **80.89** | 69.47 | +21% | Vulkan+MTP |
| `Hy-MT2-30B-A3B-APEX-Imatrix-I-Balanced` | MoE (A3B) | Q6_K | **74.28** | 59.19 | — (no MTP head) | — | — | Vulkan |
| `Qwopus3.6-27B-Coder-Compat-MTP` | Dense | Q5_K_M | 11.23 | 10.94 | **22.38** | 19.38 | +99% | Vulkan+MTP |
| `Qwen3.8-27B-AD` | Dense | Q5_K_M | 10.76 | 10.52 | **16.98** | 14.09 | +58% | Vulkan+MTP |

- Bare columns = raw engine, same model/quant/flags. MTP columns = production serving shape. Methods differ (§2), but the **direction and magnitude of MTP gains are reliable**.
- Quants are **not** strictly comparable across rows: the 30B uses higher-precision Q6_K (a handicap here) yet is still the fastest.

---

## 4. How to Read

- **MoE vs Dense (the #1 speed factor):** MoE activates only a few B of params per token (A3B ≈ 3B) → fast (67–81 tok/s). Dense reads all weights every token (18–24 GB) → slow (11–22 tok/s). **Architecture, not the backend, dominates speed.**
- **MTP speculative decoding:** models with a built-in MTP head verify multiple candidate tokens per forward pass. 27B: +58%~+99%; 35B: +21%; 30B: no MTP head, cannot enable.
- **Vulkan vs ROCm:** Vulkan wins on every model (bare +2~25%, with MTP +15~21%) and extracts more from MTP — the basis for choosing Vulkan in production.
- **Feel reference:** 80 tok/s ≈ 120 Chinese chars/sec (imperceptible); 11 tok/s has a noticeable wait (~3–5 s per 200 chars).

---

## 5. Reproducibility

- llama.cpp master (2026-08), Vulkan & HIP builds same-generation, same flags.
- Fixed commands (§2), fixed model files.
- Serial single requests avoid UMA bandwidth contention.
- Raw scripts and production configs are archived alongside this repo; contact the author for reproduction details.

Suggested repo layout:

```
vulkan-vs-rocm/
├── README.md                              # this file
├── 04-性能测试矩阵-对外版-双语.md           # authoritative bilingual source
├── data/
│   ├── llama-bench-raw.txt                # bare-run raw output
│   └── llama-server-api-raw.txt           # API-run raw output
├── scripts/
│   └── run-bench.sh                       # fixed-flag harness
└── LICENSE
```

---

## 6. Citation

Plain text:

> &lt;Your Name&gt;, *Strix Halo LLM Inference Benchmarks: Vulkan vs ROCm with MTP*, 2026. Tested on AMD Ryzen AI MAX+ 395 / Radeon 8060S, 128 GB unified memory. https://github.com/&lt;your-username&gt;/vulkan-vs-rocm

BibTeX:

```bibtex
@misc{strix-halo-vulkan-rocm-2026,
  title  = {Strix Halo LLM Inference Benchmarks: Vulkan vs ROCm with MTP},
  author = {<Your Name>},
  year   = {2026},
  howpublished = {\url{https://github.com/<your-username>/vulkan-vs-rocm}},
  note   = {Tested on AMD Ryzen AI MAX+ 395 / Radeon 8060S, 128 GB unified memory}
}
```

---

## 7. License

Documentation and benchmark data: **CC-BY 4.0** — reuse and redistribute with attribution. Model weights follow their respective licenses.

---

## 8. Disclaimer

Results are single-machine measurements on one Strix Halo unit; ±5% per cell. The GPU has no dedicated VRAM; decode is bandwidth-bound over the unified memory bus (~230 GB/s). **Do not extrapolate to discrete-GPU systems.**
