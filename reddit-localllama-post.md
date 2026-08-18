# r/LocalLLaMA 发布文案（英文帖草稿）

> 用途：直接复制到 r/LocalLLaMA 新帖。建议 Flair 选 **Benchmark**（或 **Discussion**）。
> 发布前请把两处 `<your-username>` / `<Your Name>` 替换为你的真实信息。

---

**Title:**
Vulkan beats ROCm on Strix Halo — measured decode tok/s across backends + MTP (27B dense / 35B MoE)

**Body:**

I finally sat down and ran a proper same-machine comparison of the Vulkan (RADV) vs ROCm (HIP) backends on a Strix Halo box, with and without MTP speculative decoding. Posting the numbers because most Strix Halo benchmarks I see are either single-backend or single-model, and the backend question comes up constantly.

**Hardware**
- AMD Ryzen AI MAX+ 395 (Strix Halo, 16C/32T)
- Radeon 8060S (gfx1151, iGPU, **no dedicated VRAM**)
- 128 GB LPDDR5X, unified memory
- Ubuntu 24.04.4 LTS, kernel 6.17.0-1032-oem
- Measured unified-memory bandwidth: ~230 GB/s

**Method**
- llama.cpp master (2026-08), separate Vulkan + HIP builds
- Bare: `llama-bench -p 512 -n 128 -b 512 -t 16`
- API: llama-server `/v1/chat/completions`, non-streaming, `max_tokens=200`
- Single request, serial, one model at a time (no concurrency noise)
- ±5% per cell

**Decode throughput (tok/s, higher = better)**

| Model | Arch | Quant | Vulkan bare | ROCm bare | Vulkan+MTP | ROCm+MTP | MTP gain |
|---|---|---|---|---|---|---|---|
| Qwen3.6-35B-A3B-APEX-MTP-I-Balanced | MoE | Q5_K_M | 66.86 | 56.41 | **80.89** | 69.47 | +21% |
| Hy-MT2-30B-A3B-APEX-Imatrix-I-Balanced | MoE | Q6_K | **74.28** | 59.19 | — | — | — |
| Qwopus3.6-27B-Coder-Compat-MTP | Dense | Q5_K_M | 11.23 | 10.94 | **22.38** | 19.38 | +99% |
| Qwen3.8-27B-AD | Dense | Q5_K_M | 10.76 | 10.52 | **16.98** | 14.09 | +58% |

**Takeaways**
1. **Vulkan wins everywhere** — bare +2~25%, with MTP +15~21%. On dense 27B the bare gap is tiny (~3%), but MTP widens it to ~15–20%. Production backend = Vulkan + MTP.
2. **Architecture >> backend.** MoE (67–81 tok/s) vs dense (11–22 tok/s) is a 3–7× gap no backend choice closes.
3. **MTP is huge on dense 27B** (+58%~+99%) and modest on 35B MoE (+21%).
4. **Bandwidth-bound.** ~230 GB/s unified bus; decode reads all weights per token, so Q8/Q5_4 quant directly sets speed.

The big caveat: this is a **UMA iGPU with no dedicated VRAM**. None of this transfers to a discrete GPU (RTX 4090 etc.) — different memory subsystem entirely.

Full matrix + raw methodology (bilingual): https://github.com/<your-username>/vulkan-vs-rocm

Curious what others see — if you've benchmarked Strix Halo (or other UMA APUs) on Vulkan vs ROCm, drop your numbers. Especially interested in whether newer ROCm (7.14 SDK) closes the gap on your box.
