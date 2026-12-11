# License review (2026-12-11)

Not legal advice. This is an engineering read of the license files and NVIDIA's published terms.

## Verdict

**Veyra's own code is GPL-3.0-only. For personal use there is no restriction on studying, modifying, or running it.** GPL obligations start only if Grem gives copies to anyone else; then the full source of the modified program must be offered under GPL-3.0, and the notices kept.

- `LICENSE`: GNU GPL v3. `NOTICE.md`: "GPL-3.0-only", Copyright (c) 2026 Likely7 and Veyra contributors.
- `NOTICE.md` adds a GPL section 7 permission to link with NVIDIA RTX SDKs (DLSS/NGX), NVIDIA VFX / Video Frame Generation / Optical Flow SDKs, CUDA driver headers, Intel XeSS, AMD FidelityFX, AMD AMF, DirectML / ONNX Runtime and WebView2. That permission covers Veyra's code only; it does **not** grant rights to the vendor binaries.
- The PS5 Remote Play module (chiaki-ng) is **AGPL-3.0-only** plus OpenSSL exception (`licenses/remoteplay`). Builds that include it carry AGPL terms too. Grem's console-via-OBS use case may not need this module at all.
- `THIRD_PARTY_NOTICES.md` (~1,500 lines) lists every ported component. Most ported code is MIT, BSD, or GPL-3.0, all compatible with GPL-3.0.

## Attribution we must keep

1. Keep `LICENSE`, `NOTICE.md`, `THIRD_PARTY_NOTICES.md`, `licenses/`, and every per-folder `LICENSE.txt` / `VEYRA_ORIGIN.md` (e.g. `src/ngx/transfusion/LICENSE.txt`, `src/ngx/compat/*LICENSE.txt`, `third_party/*/VEYRA_ORIGIN.md`).
2. Keep "Copyright (c) 2026 Likely7 and Veyra contributors" and add our own line for changed files.
3. Mark modified files with a short "modified by ... on date" note (GPL-3.0 section 5a).
4. Do not re-license. V2 stays GPL-3.0-only (AGPL where the Remote Play module is built).
5. Note: upstream README warns that `veyra-nrv[.]com` is a fake site serving a trojan. Only use the official GitHub releases.

## Red flags (need Grem's decision before Phase 1)

These are not GPL problems. They are problems with **NVIDIA's (and others') terms for the binaries the app loads**. NVIDIA's RTX SDKs license says you may not "reverse engineer, decompile or disassemble", may not "modify" the SDK, and may not "bypass, disable, or circumvent any technical limitation" (sections 4(a), 4(b), 4(d), [RTX SDKs License](https://developer.download.nvidia.com/gameworks/NVIDIA-RTX-SDKs-License-23Jan2023.pdf)).

| # | What the app does | Where | Risk |
|---|---|---|---|
| R1 | The headline "NR" feature calls NVIDIA's **DLSS 5 Neural Rendering** runtime (`nvngx_dlssnr.dll`, NGX Feature 18) through an undocumented interface, using a hard-coded **application ID that belongs to someone else** ("signed snippet application ID" `0x0876232C`). NVIDIA has not published a DLSS 5 SDK; developers on NVIDIA's own forum are still asking for access as of Oct-Nov 2026 ([forum](https://forums.developer.nvidia.com/t/official-dlss-5-neural-rendering-sdk-access-for-a-custom-d3d12-online-game/387382)). Upstream's own spec admits a runtime in the driver "is not the same as having headers, an Application ID, a call contract, or distribution rights." | `src/ngx/DlssNrRuntimeAdapter.cpp`, `include/veyra/ngx/DlssNrRuntimeAdapter.h` | High. Unlicensed use; can break with any driver update. |
| R2 | Default NR runtime is a **community-modified NVIDIA DLL** (Lecram 310.8.3, signature "HashMismatch"); RTX30 slot is ShortFuse SF-v2 (unsigned); 310.9.16 SF build also unsigned. | `runtime/experimental/...` (not in Git) | High. Modified NVIDIA binary. |
| R3 | **Frame-gen unlock patches**: patches NVIDIA's DLSS-G DLL in memory to enable multi-frame gen on RTX 30/40, plus `NvapiArchSpoof`. Ships 29 optimized kernel files whose authors state **no license is granted**. | `src/ngx/AdaMfgUnlock.cpp`, `AmpereMfgUnlock.cpp`, `DlssgTransfusion.cpp`, `NvapiArchSpoof.cpp`, `runtime/experimental/dlssg-kernels/` | High, but **not needed on an RTX 5060**: Blackwell has native multi-frame gen and upstream already skips these on RTX 50. |
| R4 | DLSS-G "performance mode" DLL copied out of the NVIDIA App model cache. | `runtime/experimental/dlssg-lite/` | Medium. Unmodified and signed, but redistribution not granted. |
| R5 | Intel XeSS multi-frame unlock (in-memory byte patches). | `src/gfx/XessMfgUnlock.cpp` | Medium. Not relevant to an NVIDIA card. |
| R6 | Xbox streaming and PSN sign-in are unofficial. | `src/xbox`, `src/remoteplay` | Account/ToS risk. Not needed for capture-card input. |

**Clean, licensed NVIDIA paths that exist in the code and suit an RTX 5060:** DLSS Super Resolution via the public DLSS SDK 310.9.16 ([NVIDIA/DLSS](https://github.com/NVIDIA/DLSS)); NVIDIA Video Effects SDK (Video Frame Generation, Video Super Resolution); RTX Video SDK (VSR, TrueHDR); NVIDIA Optical Flow SDK; NVENC. Plus fully open options: RIFE through ONNX Runtime + DirectML, FSR (MIT), NIS, the Magpie/Anime4K denoiser.

## Recommendation

For V2, keep R1-R5 code in the tree (GPL lets us; deleting needs Grem's OK anyway) but **build V2's default path on licensed components only**, and treat DLSS 5 NR as an optional, user-supplied, off-by-default plug-in until NVIDIA publishes an SDK. That keeps Grem on safe ground, makes the app stable across driver updates, and lets us measure the clean path against the original. Grem decides (see QUESTIONS.md Q1).
