# Project map (upstream commit 4be50a1)

~258 MB repo, 302 commits. Lines of code: C++ ~215k (.cpp) + ~63k (.h), QML ~54k, HLSL ~15k, Python ~68k (build/test/acceptance scripts). Windows 11 x64, C++20-style, CMake ≥3.24 + Ninja, Qt 6.8 (upstream uses 6.8.3 msvc2022_64), D3D12.

| Path | LOC | What it does |
|---|---|---|
| `src/pipeline/` | 24.9k | **The enhancement graph.** `EnhanceGraph.cpp` (7.5k lines, the core) chains NR → SR → colour → HDR → FG. NR layers, temporal passes, HUD protect/lock, AMD NR, VFG backends, anti-alias. |
| `src/engine/` | 21.8k | App engine: `EngineController.cpp` (7.1k), presenter, export queue, recorder, replay buffer, virtual camera producer, presets, watchdog. |
| `src/ngx/` | 9.4k | NVIDIA NGX: DLSS SR, DLSS-G, DLSS 5 NR adapter, RTX Video SR, TrueHDR, NVOF, and the RTX30/40 unlock patches. |
| `src/gfx/` | 7.2k | D3D12 device, present sink, FSR/FSR4/XeSS/AMF backends, RIFE (DirectML), pacing. |
| `src/guidance/` | 0.4k | Motion/depth providers for SR/FG: NVIDIA/AMD optical flow, GPU DIS flow, zero provider. |
| `src/source/` | 14.0k | Inputs: capture card (DirectShow), Magewell, DeckLink, Elgato/AVerMedia control, screen capture, files, PS5/Xbox/Moonlight sessions. |
| `src/sink/` | 5.6k | Outputs: NVENC/MF encoders, WASAPI audio, HDMI bitstream. |
| `src/media/` | 3.8k | FFmpeg demux/decode/deinterlace. |
| `src/virtualcam/` | 0.2k (+`third_party/obs_virtualcam`) | "Veyra Virtual Camera" DirectShow device for OBS. |
| `src/ui/` + `qml/` | 29.8k + 39.6k | Qt Quick UI and the C++ bridge (`src/ui/bridge/*.cpp`, one file per domain). |
| `src/remoteplay`, `src/xbox`, `src/moonlight` | ~5.5k | Console/PC streaming clients (AGPL for Remote Play). |
| `src/beauty/` | 2.2k | Face detect/mesh "beauty" filter (ONNX/TFLite lite runtimes). |
| `shaders/` | 16.3k | HLSL compute shaders for every pass. |
| `include/veyra/` | 41k | Headers mirroring `src/`. |
| `tests/` | 77k | Unit, integration (GPU), QML, perf, remoteplay tests. |
| `scripts/`, `tools/` | 68k / 19k | Build/acceptance/packaging Python, harnesses (`nr_harness`, `fg_harness`, `qt_probe`). |
| `third_party/` | 21k | Vendored small libs (obs_virtualcam, soundtouch, gpu-dis, lmxxf, redduke). |
| `linux/obs/` | 0.4k | Simple Linux OBS filter (LUT/grade/FXAA/sharpen only, no neural). |
| `docs/` | 625 files in `docs/history` | Mostly Chinese dev logs. Entry: `docs/README.md`, `docs/CURRENT_STATUS.md`. |
| `.github/workflows/` | — | `windows-build.yml`, `obs-filter-checks.yml`, `vrr-profile-checks.yml`, etc. |

Runtime DLLs/models (NVIDIA NGX runtimes, VFX, DLSS NR, etc.) are **not in Git**; they come from release packages under `runtime/`.

Hot files for targeted reads: `src/pipeline/EnhanceGraph.cpp`, `include/veyra/engine/EnhancementSettings.h`, `include/veyra/guidance/IGuidanceProvider.h`, `src/engine/VideoPresenter.cpp`, `src/engine/VirtualCamera.cpp`, `src/source/CaptureCardSource.cpp`.
