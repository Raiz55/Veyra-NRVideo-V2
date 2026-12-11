# Pillar 3: Neural denoising

## In the original
There is **no dedicated neural video denoiser** (no "path-traced noise" exists in captured video anyway). What exists:
- RTX Video SR **Denoise / Deblur** modes (neural, NVIDIA) via `VideoSrBackend` (modes 8-15 on VSR 1.8.3).
- Magpie / Anime4K bilateral video denoise (`VideoDenoiseSettings`, luma/chroma), non-neural.
- `NrTemporalPass` (temporal residual history, default off), FFmpeg deinterlace.
- DLSS Ray Reconstruction cannot be used: it needs albedo, normals, roughness and depth per frame (upstream notes this in `docs/CAPTURE_FPS_AUDIO_REPORT_2026-10-27.md`).

## What "denoising" means for us
For captured video, noise = compression artifacts (blocking, ringing, mosquito noise), capture-card noise, film grain, banding. Targets:
- A temporally stable, motion-compensated neural denoiser/deblocker (candidates: small distilled model on TensorRT-RTX / ONNX Runtime; licensed RTX VSR denoise as baseline).
- Measure with flicker + LPIPS on real Grem captures. Datasets and model licenses TBD (QUESTIONS Q6).
