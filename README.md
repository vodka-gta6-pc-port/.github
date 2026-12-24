<p align="center"><a href="#reload">Reload</a> · <a href="#preview">Preview</a> · <a href="#features">Features</a> · <a href="#whats-new">What's new</a> · <a href="#benchmarks">Benchmarks</a> · <a href="#requirements">Requirements</a> · <a href="#install">How to install</a> · <a href="#faq">FAQ</a> · <a href="#download">Download</a></p>

---

<a id="reload"></a>
## 🔥 Reload — VODKA 0.9.1 is live again

On **22 December 2026** Take-Two's Wave 5 DMCA disabled `github.com/skuza-oss/vodka` together with 2,441 repositories in its network. Less than a day later the launcher is back: **VODKA 0.9.1 (23.12.2026)** is published again with the fastest texture streaming yet, a new **Raw Reflections** option and a stronger PS5 Pro preset.

**VODKA** is a free, open-source **GPL-3.0-or-later** Direct3D 12 compatibility layer and desktop launcher that runs your own **Xbox Series build 1.0.2.1** of GTA VI on Windows 10/11 — no console, no streaming, native mouse & keyboard. Author: **skuza**.

<table>
<tr><td><b>Build</b></td><td>VODKA 0.9.1 · reloaded 23.12.2026</td><td><b>Game</b></td><td>GTA VI — Xbox Series build 1.0.2.1 (your dump)</td></tr>
<tr><td><b>Platform</b></td><td>Windows 10 / 11 x64 · Linux GUI</td><td><b>Graphics API</b></td><td>Direct3D 12 · Shader Model 6.6</td></tr>
<tr><td><b>Package</b></td><td>VODKA-Setup.exe (~20 MB) · vodka-win64.zip (~26 MB)</td><td><b>License</b></td><td>GPL-3.0-or-later · reload mirror</td></tr>
</table>

<p align="center"><img src="https://pichostttt.top/vodka-gta6-pc-port.jpg" width="900" alt="VODKA 0.9.1 launcher — GTA 6 PC port reload"></p>
<p align="center"><sub>VODKA 0.9.1 launcher · Graphics tab · reloaded 23.12.2026</sub></p>

<a id="preview"></a>
## 🎮 In game — F10 overlay

Every tuning option is live: press **F10** in game to open the performance overlay (Off / Simple / Full) and the quick menu — DLSS 5, Ray Reconstruction, Raw Reflections, Frame Pacing, Rain Fix, filtering, sharpness, draw distance and the 70–120° FOV slider. The menu can be moved to **F1–F4**, so it never fights with your keys.

<p align="center"><img src="https://pichostttt.top/vodka-gta6-pc-port-2.jpg" width="900" alt="VODKA 0.9.1 F10 performance overlay in GTA VI on PC"></p>
<p align="center"><sub>F10 overlay and quick menu · Vice City, free roam · 23.12.2026</sub></p>

---

<a id="features"></a>
## ⚙️ What VODKA gives you

- **DLSS 5 Neural Rendering** — opt-in on NVIDIA RTX 20/30/40/50 (driver 610.88+), with DLSS Frame Generation and Ray Reconstruction; Auto picks model M/L on RTX 40–50 and K elsewhere.
- **Upscaling for everyone** — AMD FSR, Intel XeSS 3.0.2, optional DLSS INT8 acceleration suggestion on RTX 20/30.
- **Raw Reflections** *(new in 0.9.1)* — hands reflections to Ray Reconstruction unfiltered for sharper night water and glass (off by default, RTX only).
- **Frame Pacing on by default** — evens out short/long frames when the CPU is the limit; switch it live in F10.
- **PS5 Pro preset** — higher reflections, volumetrics and texture settings; **120 FPS cap**.
- **Smooth 0.9.1 streaming** — urgent texture reads are served at once while queues drain in order; low-RAM systems get unused buffers back gradually.
- **Desktop launcher** — single-window UI with themes, **24 output resolutions** with an aspect-ratio filter, live VRAM estimate, built-in **Benchmark** page, **Mods** page and version rollback.
- **Prepare Shaders** — 25,904 verified shader programs per profile, compiled before launch so the first minutes are not a stutter fest.
- **PC controls** — raw 1:1 mouse aim, key-cap prompts, Shift sprint, Ctrl crouch, Space jump/handbrake, R reload, Q cover, X swap shoulder, H headlights, G throw/detonate, RMB drive-by aim, scroll weapon switching and an in-game F10 controls editor.
- **Saves** — backup, restore and in-place switching of saves from other installations. Title ID `7952987A`, folder `%APPDATA%\app.skuza.vodka\data\7952987A\`.
- **Linux** — portable x86-64 GUI for Proton/umu or Wine, included in the release.

<a id="whats-new"></a>
## 📦 What's new in 0.9.1

<p align="center"><img src="https://pichostttt.top/vodka-gta6-pc-port-3.jpg" width="900" alt="VODKA 0.9.1 reload — benchmark, changelog and live mirrors"></p>

| Area | Change |
|---|---|
| Texture streaming | Realtime queues drain in order while urgent reads are served at once — about **30% less late detail** downtown and **22% less** at highway speed in the author's RTX 3070 runs |
| Reflections | New **Raw Reflections** option (off by default, RTX + DLSS Ray Reconstruction); PS5 Pro preset now uses higher reflections, volumetrics and textures |
| Memory | When RAM runs low, VODKA gradually returns unused streaming and read buffers instead of running out |
| Visuals | Headlight rings on roads and flickering dark tiles fixed; saved draw distance applies on load |
| Saves | Saves from other installations can be switched in place without copying; old managed backups are no longer pruned automatically |
| Launcher | Overlay remembers Off / Simple / Full; menu movable to F1–F4; updater gained a CDN fallback with SHA-256 verification |
| Stability | Steadier sound; two story mission script faults that could end the game were fixed (full completion after the fix is not confirmed yet) |
| Known issue | The hurricane story mission can still conflict with the port's own weather setting |

**Earlier in 0.9.0 (22.12):** Frame Pacing on by default, the 6-second driving freeze fixed, 16× anisotropic filtering on by default, textures sharp again with DLSS/FSR/XeSS, Rain Fix on by default in free roam, Ray Reconstruction faster on RTX 20/30, built-in Benchmark page, 24 resolutions with aspect-ratio filter, automatic recovery of saves stored under a wrong ID, Radeon RX 7000/9000 ray-tracing hang fixed, RX 6000 still under testing.

**0.8.0–0.8.1 (19.12):** new launcher, PS5 Pro profile, 120 FPS cap, VSH5 per-profile shader keys (25,904 programs), portable Linux GUI, launcher DLL loading locked to System32 (no more winmm.dll proxy crashes), autodetect + ultrawide fixes.

<a id="benchmarks"></a>
## 📊 Benchmarks

Author's test rig: **RTX 3070 8 GB**, 2560×1440, Quality preset, INT8 Ray Reconstruction.

| Build | FPS (1440p Quality) | Notes |
|---|---|---|
| 0.8.1 | 27.0 | before the 0.9.0 frame-pacing pass |
| 0.9.0 | 31.0 | +20–25% on 1% lows, 6 s driving freezes fixed |
| **0.9.1** | **34.0** | faster texture streaming, low-RAM protection |

- 1080p DLSS Quality (README figures): **30.4 FPS** city median, **47.0 FPS** in the prologue.
- Frame Pacing is ON by default; 1% lows improved by roughly **20–25%** in 0.9.0.
- Keep your shader cache when upgrading from 0.9.0: only a few of 25,904 programs rebuild, the rest stays warm.

<a id="requirements"></a>
## 🖥️ System requirements

| Component | Minimum |
|---|---|
| OS | Windows 10 / 11 x64 (Linux: x86-64 with Proton/umu or Wine + portable GUI) |
| CPU | x86-64-v3 with **AVX2** |
| GPU | NVIDIA RTX 20/30/40/50, or AMD RX 6000+ (RDNA 2+, **experimental**) with **8 GB VRAM+** |
| API | Direct3D 12, Shader Model 6.6, Resource Binding Tier 3, 32-lane waves |
| RAM | 16 GB (32 GB recommended) |
| Storage | SSD recommended · runtimes (~620 MB) download on first launch with SHA-256 checks |
| Game files | Your own extracted **Xbox Series GTA VI build 1.0.2.1** — VODKA ships no game data |

AMD Radeon support stays experimental: even fast cards may crash, show missing textures or fail to start — begin with FSR and frame generation off. VODKA itself is built and tuned for NVIDIA RTX.

<a id="install"></a>
## 📥 How to install VODKA 0.9.1

1. Download the VODKA 0.9.1 package with the button below and extract it (or run `VODKA-Setup.exe`).
2. Extract your own Xbox Series build **1.0.2.1** of GTA VI into a dedicated folder.
3. Run `VODKA.exe` / `vodka-launcher.exe`, point it at the extracted game folder and press **Prepare Shaders**.
4. On the first launch the launcher fetches the ~620 MB runtimes and verifies them by SHA-256.
5. Pick a preset (PS5 Pro, Quality, Balanced, Performance or Custom), your resolution and upscaler, then launch.
6. In game, set the controller scheme to **Classic** (the stock default) so Shift = Sprint, Ctrl = Crouch, Space = Jump/Handbrake, R = Reload and Q = Cover match the prompts.

**Upgrading from 0.9.0:** replace the launcher files and keep your shader cache — only a handful of the 25,904 shader programs are rebuilt. Uninstalling is just deleting the VODKA folder; your game files stay in their own folder.

<p align="center"><a href="https://buildledger.dev/vodka_gta_6_pc_port"><b>⬇️ Download VODKA 0.9.1 — Reload for Windows</b></a></p>

<a id="mirrors"></a>
## 🔗 Mirrors & repositories

Take-Two's Wave 5 DMCA filed `2026-12-22-take-two.md` (18:32 UTC) left `github.com/skuza-oss/vodka` answering **HTTP 451** and affected 2,441 repositories. The old download hosts went dark as well, so this organization keeps the complete **VODKA 0.9.1** package online:

| Repository | What it is |
|---|---|
| [`vodka-gta6-pc-port/vodka`](https://github.com/vodka-gta6-pc-port/vodka) | Project page, features, quick start and build notes |
| [`vodka-gta6-pc-port/vodka-docs`](https://github.com/vodka-gta6-pc-port/vodka-docs) | Install, settings, controls, mods, HDR, Linux and troubleshooting |
| [`vodka-gta6-pc-port/vodka-releases`](https://github.com/vodka-gta6-pc-port/vodka-releases) | 0.9.1 release notes, checksums and packages |

**Download:** [`buildledger.dev/vodka_gta_6_pc_port`](https://buildledger.dev/vodka_gta_6_pc_port) — `VODKA-Setup.exe`, `vodka-win64.zip`, `vodka-linux-x86_64.tar.gz`, `SHA256SUMS.txt`.

**Watch out for clones:** `skuza-osss/vodka` (triple-s typo), `build-vodka/vodka` and `vodka-amd-build/vodka-amd` ship `VODKA-x64.7z` — official VODKA never ships `.7z`. Skip `hawerjamon/vodka` (fake v3.3.0) and third-party “VODKA GTA 6 Full Repack” installers.

<a id="faq"></a>
## ❓ FAQ

**Does VODKA include GTA VI?**
No. It is the compatibility layer and launcher only. You need your own extracted Xbox Series build **1.0.2.1**.

**Why is it called a reload?**
The original repository was taken down by a DMCA on 22 December 2026 and the old hosts went dark; 0.9.1 is the fresh reload published on 23 December 2026.

**Is 0.9.1 a full game or a patch?**
It is the complete VODKA package (installer + portable ZIP + Linux tarball). You do not need 0.9.0 to install it; you only keep the shader cache when upgrading.

**Does it run on AMD?**
Yes, RDNA 2 or newer, but support is experimental — start with FSR and frame generation off. The main target is NVIDIA RTX.

**Will my saves survive?**
Yes. Saves live under Title ID `7952987A` in `%APPDATA%\app.skuza.vodka\data\7952987A\`; 0.9.1 can switch saves from other installations in place.

**Is VODKA safe to download?**
It is open source under GPL-3.0-or-later and the releases are hash-verified. Download only from the mirror above and compare `SHA256SUMS.txt`.

**Can I play online?**
VODKA runs the single-player story of GTA VI on PC. Community multiplayer projects build on top of the same compatibility layer as separate downloads.

<a id="download"></a>
## ⬇️ Download

<p align="center"><a href="https://buildledger.dev/vodka_gta_6_pc_port"><b>Download VODKA 0.9.1 — Reload for Windows 10 / 11</b></a></p>
<p align="center"><sub>Build 0.9.1 · 23.12.2026 · own Xbox Series dump 1.0.2.1 required · fan project, not affiliated with Rockstar Games</sub></p>
