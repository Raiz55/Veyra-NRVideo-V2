# Cloud GPU recommendation

**Short answer: no cloud GPU is needed now.** Building, profiling and benchmarking must happen on the RTX 5060, because that is the target and the numbers only count on that card. Cloud GPUs are datacenter cards, usually Linux and headless, and can't run the Windows DLSS/VFX display path the same way.

## When cloud would help
Only if we train or distill our own models (pillar 3 denoiser, pillar 4 image-space relighting, or a custom flow/FG model). Then use a hybrid: train in the cloud, run and measure locally.

## Provider: RunPod (recommended if needed)
Per-second billing, no commitment, on-demand Secure Cloud prices on 2026-12-11 ([RunPod pricing](https://www.runpod.io/gpu-cloud/pricing)):

| GPU | $/hour |
|---|---|
| RTX 4090 24 GB | 0.89 |
| L40S 48 GB | 1.09 |
| RTX 5090 32 GB | 1.39 |
| A100 80 GB PCIe | 2.09 |
| H100 80 GB PCIe | 2.89 |

## Rough cost estimates (guesses until we size the models)
| Job | Likely GPU | Hours | Cost |
|---|---|---|---|
| Distill a small video denoiser/deblocker | RTX 4090 | 20-60 | ~$20-55 |
| Fine-tune a frame interpolation model on console footage | RTX 4090 / L40S | 30-100 | ~$30-110 |
| Train an image-space relighting model (pillar 4) | A100 80 GB | 100-300 | ~$210-630 |

Rules if we use it: a spending cap set in the account before any job, ephemeral instances deleted after use, no secrets stored on them, datasets with clear licenses (your own captures are ideal).
