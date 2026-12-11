# Questions for Grem

1. **License path** (most important). The app's headline "NR" feature uses NVIDIA DLSS 5 through an unofficial back door with modified NVIDIA files, and it has frame-gen "unlock" patches. Options: (a) V2 default uses only licensed parts; DLSS 5 NR stays as an optional, off-by-default plug-in you supply yourself (recommended); (b) keep everything as upstream; (c) remove the unlicensed parts entirely (needs your OK to delete).
2. **How the console reaches your PC.** Which capture card (Elgato model?) and does it feed OBS today? Recommended route: Veyra reads the capture card directly and sends the enhanced picture to OBS through "Veyra Virtual Camera" (already built, fewest hops, lowest delay). Alternatives: Veyra captures the OBS preview window, or we write a real OBS plugin (most work).
3. **Resolution and refresh.** What does the console output (1080p60? 4K60? 120 Hz? HDR?), and what monitor do you watch on (resolution, refresh, G-SYNC/VRR)?
4. **Play or stream?** Is the enhanced picture what you *play* on (delay matters a lot, frame gen adds delay) or only what viewers/recordings see (delay matters less)?
5. **Which console and games?** 30 fps or 60 fps games changes frame-gen quality a lot.
6. **Models and data.** OK to start with NVIDIA's licensed models only? Later, would you want custom-trained models (cloud cost, see CLOUD.md), trained on your own captures?
7. **Build order.** "Keep all features" stays the goal. OK to get the NVIDIA + capture-card path building and benchmarked first, and bring PS5/Xbox/PC streaming, subtitles, beauty and AMD paths along after?
8. **Day-1 script.** On Dec 15, OK for me to give you a small read-only PowerShell script that prints your GPU/CPU/RAM/driver/monitor/capture-card details?
