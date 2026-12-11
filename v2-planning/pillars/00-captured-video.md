# What "captured console video" changes for every pillar

Grem's input is a console game captured as video (OBS / capture card). A game engine gives DLSS-style tech extra data every frame; a video does not.

| Engine data | Have it? | Consequence |
|---|---|---|
| Motion vectors (where each pixel moved) | No | Must be **estimated** from pixels with optical flow (NVIDIA Optical Flow hardware on the 5060, or a neural flow net). Errors show up as ghosting/smearing, worst on fast motion, particles, transparency and HUD. |
| Depth buffer | No | Needed for occlusion (what's in front). Can only be guessed (monocular depth nets). Upstream reports depth as zero (`ZeroGuidanceProvider`). |
| G-buffer (normals, albedo, roughness) | No | Ray Reconstruction and true neural GI need these. Not recoverable reliably from video. |
| Clean, un-UI'd frame | No | HUD/subtitles are baked in. Needs HUD detection and protection (upstream has `HudProtect`, `HudLock`, `SubtitleHold`). |
| Lossless input | Mostly | HDMI capture is near-lossless; OBS/stream captures may be compressed, so blocking/banding must be handled before SR. |
| Camera jitter (for temporal SR) | No | Console already applied its own upscaler/TAA. We are "re-upscaling" an already-reconstructed image. |
| Latency budget | Tight | Capture (~1 frame) + our processing + frame-gen hold-back (+1 frame) + display. Every pillar must fit inside a frame time budget. |

Bottom line: pillars 1-3 are doable at good quality on video. Pillar 4 (neural lighting) can only be "image-space relighting/enhancement", not true GI, because the 3D scene data does not exist.
