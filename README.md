### PC Hardware & Emulation Performance QA

Performance QA & Systems Diagnostics contributor focused on GPU/CPU profiling, VRAM bottleneck analysis, and telemetry-driven optimizations for modern console emulation (Vulkan / C++).

- **Test Rig:** AMD Ryzen 5 5500 (6c/12t) · 16 GB DDR4-3200 · NVIDIA GeForce GTX 1660 Super (6 GB GDDR6)
- **Workflow:** Controlled A/B frametime benchmarking, custom C++ telemetry instrumentation, and AI-assisted patch validation (`Clang-cl` / `Ninja` / `CMake`)

---

### Featured Tools, Mods & Utilities (`totk-pc-recomp`)

* **[Zelda: Tears of the Kingdom Clarity Patcher](https://github.com/TromptZ/Zelda-Tears-of-the-Kingdom-Clarity-Patcher)** — Native mod that removes the heavy distance fog and excessive bloom for a cleaner image with zero FPS loss and live visual previews.
* **[TotK Textures2K Patcher](https://github.com/TromptZ/Tears-of-the-Kingdom-recomp-textures2k-patcher)** — Native tool that converts the 4K texture pack by HDPacks to 2K so low-VRAM GPUs (6–8 GB) don't stutter or crash while using the mod.
* **[TotK Save Manager](https://github.com/TromptZ/Zelda-Tears-of-the-Kingdom-Save-Manager)** — Portable multi-profile save manager with automatic backups, playtime tracking, and Yuzu/Ryujinx/Switch save import.

* **[TotK Draw Distance & LOD Patcher](https://github.com/TromptZ/Tears-of-the-Kingdom-Draw-Distance-LOD-Patcher)** - Native patcher that extends static scenery draw distance and widens the middle LOD band with zero CPU overhead and a 1 km safety cap against Panic Blood Moons.


  
### Featured Open-Source Contributions ([zortos293/Lichii](https://github.com))

- **PR #2556 — Vulkan Readback Batching:** Grouped per-buffer `CopyBuffer` readback submissions, cutting peak reader fence wait by **38.5%** (`473.8 ms/s → 291.5 ms/s`) with zero verification mismatches (follow-up to render-pass/scheduler profiling in **#2477**).
- **6 GB VRAM Regression & Spill Triage (#2444, #2365):** Isolated `1.25+ GiB` host memory spills on Turing 6 GB hardware via clean-cache A/B testing and validated pre-release memory fixes.


---
Find my releases on [GameBanana](https://gamebanana.com/members/6214341) and [Nexus Mods](https://www.nexusmods.com/profile/Trompt/mods).

