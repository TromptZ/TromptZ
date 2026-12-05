### PC Hardware & Emulation Performance QA

Performance QA & Systems Diagnostics contributor focused on GPU/CPU profiling, VRAM bottleneck analysis, and telemetry-driven optimizations for modern console emulation (Vulkan / C++).

- **Test Rig:** AMD Ryzen 5 5500 (6c/12t) · 16 GB DDR4-3200 · NVIDIA GeForce GTX 1660 Super (6 GB GDDR6)
- **Workflow:** Controlled A/B frametime benchmarking, custom C++ telemetry instrumentation, and AI-assisted patch validation (`Clang-cl` / `Ninja` / `CMake`)

---

### Featured Tools, Mods & Utilities (`totk-pc-recomp`)

* **[Zelda: Tears of the Kingdom Clarity Patcher](https://github.com/TromptZ/Zelda-Tears-of-the-Kingdom-Clarity-Patcher)** — Native, zero-FPS-cost distance fog and bloom patcher with live visual previews. Implements a custom in-place `BYML v7` binary patcher (`NODE_F32`) and `SARC`/`Zstandard` dictionary extractor in pure Python with SHA-256 verification and sandboxed self-tests.
* **[TotK Textures2K Patcher](https://github.com/TromptZ/Tears-of-the-Kingdom-recomp-textures2k-patcher)** — Automated 4K-to-2K texture downscaler that eliminates stutters and vram crashes with `HeapDef` VRAM budget configurator built to eliminate 6 GB / 8 GB GPU memory spills. Includes Tegra block-linear `.txtg` deswizzling, DXGI VRAM detection, and atomic resume support.
* **[TotK Save Manager](https://github.com/TromptZ/Zelda-Tears-of-the-Kingdom-Save-Manager)** — Portable multi-profile save manager with Yuzu/Ryujinx/Switch import, per-profile playtime tracking, automatic backup, SHA-256 tree integrity checks, crash recovery, and active process locking.
  
### Featured Open-Source Contributions ([zortos293/Lichii](https://github.com))

- **[PR #2556 — Batch readback `CopyBuffer` calls per `BufferId`](https://github.com/zortos293/Lichii/pull/2556):** Grouped per-slice GPU-to-CPU readback submissions into single batched `runtime.CopyBuffer` calls per buffer, cutting peak reader fence wait by **38.5%** (`473.8 ms/s` → `291.5 ms/s`) with zero readback verification mismatches.
- **[Issue #2477 — Render pass split & CPU serialization profiling](https://github.com/zortos293/Lichii/issues/2477):** Instrumented `vk_buffer_cache` and `vk_scheduler` (`EDEN_NX2_UPLOAD_SPLIT_TRACE`) to classify ~2,400 render-pass-breaking uploads/sec during particle bursts, ruling out held-pass hoisting (`1.2%` of breaks) and isolating tick-level read hazards.
- **[Issue #2444 — Buffer cache VRAM pressure regression on 6 GB GPUs](https://github.com/zortos293/Lichii/issues/2444):** Ran clean-cache A/B build comparisons on Turing 6 GB hardware, isolating `935 MiB` buffer cache growth (`947` buffers) triggering `1.27 GiB` host memory spill.
- **[Issue #2365 — 6 GB VRAM host spill & memory pressure triage](https://github.com/zortos293/Lichii/issues/2365):** Isolated `915 MiB` image allocations triggering `1.25 GiB` host memory spill on Turing 6 GB GPUs and validated pre-release memory fixes.
