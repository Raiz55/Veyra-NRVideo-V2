# Pillar 2: Neural frame generation (FG)

## In the original (exists, 9 backends)
`FrameGenerationBackend { Dlss, XeSS, Fsr, Fsr4, Vfg, Anr, AmdFrc, Rife, AmdVfg }` in `include/veyra/engine/EnhancementSettings.h`.

| Backend | Code | Fit for RTX 5060 | License status |
|---|---|---|---|
| DLSS-G / Multi Frame Generation (2/3/4/6x) | `src/ngx/DlssFgBackend.cpp` | Native on Blackwell | Public SDK OK. The RTX 30/40 unlock patches and dlssg-lite DLL are the problem (see LICENSE_REVIEW R3/R4); not needed on a 5060. |
| NVIDIA Video Frame Generation (VFX SDK, up to 8x) | `src/pipeline/VfgBackend.cpp` | Supported (VFX SDK lists compute capability 12.0) | Licensed NVIDIA SDK, made for video. Strong default candidate. |
| RIFE via ONNX Runtime + DirectML | `src/gfx/RifeDmlBackend.cpp` | Works on any DX12 GPU | Open model; good cross-vendor fallback. |
| FSR FG, XeSS FG, AMF FRC, AMD VFG (DirectML+HLSL) | `src/gfx/*`, `src/pipeline/VfgAmdDmlBackend.cpp` | FSR/XeSS run on NVIDIA; AMD ones refuse NVIDIA | Mixed. |
| "ANR" (Apex Neural Rendering FG experiment) | `src/ngx/AnrProvider.cpp` | On-demand download | Experimental, check provenance before use. |

Supporting code: frame pacing (`DisplayLockedPacing`), anti-flicker (`FgAntiFlicker`), HUD lock, dedup / 60→30 cadence detection (`SceneCadenceAnalyzer`), adaptive multiplier.

## Captured-video notes
- Interpolation needs the *next* frame, so FG adds at least one source frame of delay (16.7 ms at 60 fps). Must be measured end-to-end.
- Console 30 fps games: 30→60/120 has bigger motion gaps, more artifacts.
- HUD and subtitles must be protected or they warp.
