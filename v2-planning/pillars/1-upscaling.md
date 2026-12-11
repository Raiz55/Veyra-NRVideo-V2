# Pillar 1: Neural upscaling (SR)

## In the original (exists)
| Backend | Code | Neural? | License status |
|---|---|---|---|
| DLSS Super Resolution / DLAA (public DLSS SDK 310.9.16) | `src/ngx/DlssSrBackend.cpp` | Yes (transformer) | Licensed SDK. Motion vectors come from optical-flow guidance, not engine. |
| RTX Video Super Resolution (NGX VSR + VFX SDK `nvVFXVideoSuperRes`) | `src/ngx/VideoSrBackend.cpp`, `src/pipeline/VfxSrBackend.cpp` | Yes | Licensed SDK. Built for video, so the best fit for captured input. Modes include Denoise and Deblur. |
| Intel XeSS SR | `src/gfx/XessSrBackend.cpp` | Yes | Licensed. |
| AMD FSR 3 / FSR 4 SR | `src/gfx/FsrSrBackend.cpp`, `Fsr4SrBackend.cpp` | FSR4 yes (RDNA4 only) | MIT / AMD. |
| AMD Video SR via AMF | `src/gfx/AmfVideoSrBackend.cpp` | — | AMD only. |
| NIS, Lanczos-2, "Smart SR", dual SR, SR supersample | `src/pipeline/NisScaler.cpp`, shaders | No | Open. |

## Gaps / ideas to measure (Phase 2+)
- Pick per-source best default for console capture (likely RTX VSR at 1080p→1440p/4K). Measure, don't assume.
- Optical-flow quality drives DLSS SR ghosting. Compare NVOF vs neural flow.
- Pre-SR de-blocking for compressed sources.
- Metrics: PSNR/SSIM/LPIPS vs a native-res capture where possible, plus flicker (temporal) metric.
