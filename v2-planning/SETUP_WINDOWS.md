# Windows software setup for Grem's PC

**Do not install anything before Tue 2026-12-15 7:15 AM ET.** On that day, install in this order. Every link below is the vendor's official page. "Verified" = I checked the version on the official page on 2026-12-11; otherwise take the newest version the page offers.

## RTX 5060 facts (from NVIDIA)
- 3,840 CUDA cores, 2.50 GHz boost, 8 GB GDDR7, Blackwell, DLSS 4 with Multi Frame Generation, AV1 encode ([NVIDIA RTX 5060 guide](https://www.nvidia.com/en-gb/geforce/news/ultimate-guide-to-5060/)).
- RTX 50 Tensor Cores support FP4, FP8, FP16, BF16, TF32, INT8 ([RTX Blackwell whitepaper](https://images.nvidia.com/aem-dam/Solutions/geforce/blackwell/nvidia-rtx-blackwell-gpu-architecture.pdf)).
- The whitepaper says DLSS 4 frame generation replaced *hardware* optical flow with an AI model. Whether the NVIDIA Optical Flow SDK hardware path performs well on the 5060 must be measured.
- Not stated on NVIDIA's pages: memory bus/bandwidth, TGP, NVENC/NVDEC count. We will read them off the card with `nvidia-smi -q` on day 1 instead of guessing.

## Required (to build the existing app)
| # | Software | Why | Official link |
|---|---|---|---|
| 1 | Git for Windows (includes Git LFS) | Version control; DLSS SDK uses LFS | https://git-scm.com/download/win |
| 2 | GitHub CLI `gh` | Sign in, fork/PR from terminal | https://cli.github.com/ |
| 3 | Visual Studio 2022 Community, workload **"Desktop development with C++"** (tick MSVC v143, Windows 11 SDK 10.0.26100, C++ CMake tools for Windows) | C++ compiler, Windows/D3D12 SDK, DXC shader compiler, CMake + Ninja. Upstream builds with VS2022 and Windows SDK 10.0.26100. | https://visualstudio.microsoft.com/downloads/ (2022 is under "Older downloads" if 2026 is the default) |
| 4 | Qt 6.8 LTS (open-source), component **MSVC 2022 64-bit** (upstream uses 6.8.3) | The UI framework. Needs a free Qt account. Open-source Qt is LGPL/GPL, compatible with GPL-3.0. | https://www.qt.io/download-open-source · [install guide](https://doc.qt.io/qt-6.8/qt-online-installation.html) |
| 5 | Python 3.11 (64-bit) | Upstream build/packaging scripts run with `py -3.11` | https://www.python.org/downloads/windows/ |
| 6 | vcpkg | Builds FFmpeg (the only vcpkg dependency) | https://github.com/microsoft/vcpkg |
| 7 | Rust (rustup), 1.88+ | Builds libdovi for Dolby Vision (or we turn that option off) | https://rustup.rs/ |
| 8 | NVIDIA DLSS SDK **310.9.16** (verified latest, released 16 Oct) | DLSS SR / Frame Generation headers + signed runtimes | https://github.com/NVIDIA/DLSS/releases |
| 9 | NVIDIA Video Effects SDK (Core + Video Frame Generation, Video Super Resolution features) | NVIDIA VFG and VSR backends. SDK lists compute capability 12.0 (RTX 50) as supported. Needs a free NGC account. | https://catalog.ngc.nvidia.com/orgs/nvidia/teams/maxine/collections/maxine_vfx_sdk · [install docs](https://docs.nvidia.com/maxine/vfx/latest/WindowsVFXSDK/InstalltheVFXSDK.html) |
| 10 | NVIDIA Optical Flow SDK (upstream pins 5.0.7) | Motion estimation for SR/FG on video | https://developer.nvidia.com/optical-flow-sdk |
| 11 | Latest NVIDIA Game Ready or Studio driver (you have 621.47) | Runtime for everything NVIDIA | https://www.nvidia.com/en-us/drivers/ |

## Optional now, needed later
| Software | Why | When | Official link |
|---|---|---|---|
| CUDA Toolkit **13.5** (verified latest, Nov 2026) | Custom CUDA kernels, TensorRT. Upstream only needs CUDA driver headers. | Phase 4+ | https://developer.nvidia.com/cuda-downloads |
| PIX on Windows | D3D12 GPU captures and timing | Phase 2 | https://devblogs.microsoft.com/pix/download/ |
| NVIDIA Nsight Systems / Nsight Graphics | CPU/GPU timeline, GPU frame debugging | Phase 2 | https://developer.nvidia.com/nsight-systems · https://developer.nvidia.com/nsight-graphics |
| RenderDoc | Frame debugger | Phase 2 | https://renderdoc.org/ |
| PresentMon | Measures FPS, 1% lows, latency of the app window | Phase 1 baseline | https://github.com/GameTechDev/PresentMon |
| OBS Studio (you likely have it) | Your streaming setup | Now | https://obsproject.com/ |
| TensorRT for RTX / ONNX Runtime | Running our own neural models fast on the 5060 | Phase 4+ | https://developer.nvidia.com/tensorrt |
| gitleaks | Blocks accidental secret commits | Phase 1 | https://github.com/gitleaks/gitleaks |

Nothing here needs a password shared with me. GitHub access uses a scoped token you can revoke at github.com → Settings → Developer settings.
