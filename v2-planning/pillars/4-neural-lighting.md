# Pillar 4: Neural lighting (GI, reflections, shadows)

## In the original
The headline "NR" feature is NVIDIA **DLSS 5 Neural Rendering** (`nvngx_dlssnr.dll`, NGX Feature 18). DLSS 5 is NVIDIA's photoreal "neural rendering" pass that re-renders lighting/materials on the final frame. Upstream calls it through an undocumented interface with a borrowed application ID and community-modified DLLs (see LICENSE_REVIEW R1/R2). Up to four NR layers, strength up to 5, picture-control correction, HUD protection region, AMD ports via ZLUDA/HIP (lmxxf, RedDuke, RDNA3 worker).

So: the closest thing to pillar 4 exists, but it rests on an unlicensed path.

## Reality check for captured video
True neural GI / neural radiance caching needs the 3D scene (geometry, lights, materials). A console video has none. What is feasible:
1. **Image-space neural relighting / "remaster" filter** (what DLSS 5 NR does on video): learn a mapping from game frames to "better lit" frames. Needs a model + training data.
2. Guided by estimated depth and normals from monocular nets (cost: VRAM + ms).
3. Licensed DLSS 5 NR, if/when NVIDIA publishes an SDK we can legally use.

Open decision for Grem (QUESTIONS Q1, Q6): keep DLSS 5 NR as an optional, user-supplied plug-in, and/or build our own image-space model (would need cloud training).
