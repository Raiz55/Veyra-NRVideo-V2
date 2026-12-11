# Architecture (as built upstream)

## Frame path
```mermaid
flowchart LR
  subgraph Inputs
    CC[Capture card<br/>DirectShow / Magewell / DeckLink]
    SC[Screen / window capture]
    FILE[Video file / FFmpeg]
    RP[PS5 / Xbox / PC stream]
  end
  CC & SC & FILE & RP --> FS[FrameSource<br/>frames + timestamps + colour info]
  FS --> UP[Upload to D3D12 texture]
  UP --> GUID[Guidance: optical flow<br/>NVOF / AMD / GPU-DIS; depth = zero]
  UP --> NR[NR layers 0-4<br/>DLSS 5 NR / AMD NR ports]
  NR --> SR[SR: DLSS / RTX VSR / XeSS / FSR / NIS]
  GUID --> SR
  SR --> COL[Colour, LUT, AA, HDR / RTX TrueHDR, HUD protect]
  COL --> FG[Frame generation<br/>DLSS-G / NVIDIA VFG / RIFE / FSR / XeSS]
  GUID --> FG
  FG --> PRES[Native D3D12 window<br/>pacing, VRR, Reflex]
  FG --> VCAM[Veyra Virtual Camera → OBS]
  FG --> REC[Recording / replay / NVENC]
  COL --> EXP[Offline export]
```

## Threads and ownership (high level)
```mermaid
flowchart TB
  UI[Qt Quick UI thread] -->|settings snapshot| BR[QmlPlayerBridge]
  BR --> EC[EngineController]
  EC --> SRC[Source worker threads<br/>capture / decode]
  EC --> RT[Render thread<br/>EnhanceGraph::process on D3D12 queues]
  RT --> PS[PresentSink / VideoPresenter]
  RT --> VC[VirtualCamera producer<br/>shared-memory IPC]
  EC --> WD[EngineWatchdog]
```

Key facts:
- The UI is Qt Quick; video is a separate native D3D12 window (not drawn by Qt).
- One shared `EnhanceGraph` serves live preview, screenshots and export; List mode and Node mode both build the same graph.
- Optical flow runs once after input and is shared by SR and FG.
- Vendor features are loaded as runtime DLLs at startup; capability probes decide which backends the UI offers.
- For Grem's case the best existing route is: **Capture card → Veyra → Veyra Virtual Camera → OBS** (upstream supports this; OBS Game Capture compatibility is a setting).

Deeper maps (dependency, resource lifetime, VRAM contention between pillars) are Phase 1/4 work after we can build and profile on the 5060.
