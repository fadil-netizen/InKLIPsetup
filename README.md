# InKLIP — Ultra-Fast Pro Video Editor UI (Phase 1) + C++20 Engine Contract (Phase 2)

**InKLIP** is a lightweight, zero-dependency, professional Non-Linear Video Editor (NLE) built for instantaneous startup, responsive multi-track editing, real-time 60fps Canvas compositing, and seamless Phase 2 integration with a native **C++20** rendering backend (FFmpeg + Vulkan/CUDA/NVENC + WebView2 IPC).

## Quick Start

1. **Start the Studio UI Server** (zero npm dependencies required):
   ```powershell
   node server.mjs
   ```
   Or double-click `start.bat` on Windows.
2. Open **http://127.0.0.1:4173** in your browser.

## Key Features (Phase 1 UI)

- **Obsidian Studio Pro Layout**: Resizable dock splitters (persisted to `localStorage`), 4 workspace modes (`Edit`, `Color`, `Audio`, `Export`).
- **Media Pool & Real Local Import**: Drag-and-drop MP4/WebM/MOV, MP3/WAV, and PNG/JPG/WebP files directly from disk with auto-extracted video thumbnails and Web Audio decoded waveform peaks.
- **Multi-Track Non-Destructive Timeline**:
  - High-DPI adaptive time ruler with markers & smooth click/drag scrubbing.
  - Video, Overlay/PiP, Title/HUD, and Audio tracks with `Eye` (Visibility), `Mute`, `Solo`, and `Lock` controls.
  - Drag clips across time & tracks, trim left/right edges, magnetic snapping (`N`), Razor split (`C`), Ripple Delete (`Shift+Del`), Undo/Redo (`Ctrl+Z` / `Ctrl+Y`).
- **Real-Time 60fps Preview Compositor**:
  - Multi-layer bottom-to-top compositing, blend modes, transforms, transitions (`Cross Dissolve`, `Dip to Black/White`, `Slide`, `Wipe`, `Zoom`), and animated titles.
  - **Color Grading**: Interactive 3-way Color Wheels (`Lift`, `Gamma`, `Gain`), primary sliders, LUT presets, Before/After **Split FX** compare, Safe Zones overlay, PNG Frame Snapshot, and real-time **RGB Parade / Histogram Scopes**.
- **Pro Audio Mixer Console**: Channel strips per track + Master bus with vertical dB faders, Mute/Solo, and live VU metering.
- **Export Studio**: Download real browser-rendered `.webm` preview clips OR compile/export exact C++20 `.render-job.json` timeline graphs.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Space` | Play / Pause |
| `J` / `K` / `L` | Reverse / Pause / Fast Forward |
| `Left` / `Right` | Step 1 Frame Back / Forward |
| `V` / `C` | Select Tool / Razor Tool |
| `S` | Split Selected Clip at Playhead |
| `N` | Toggle Magnetic Snapping |
| `M` | Add Timeline Marker |
| `Del` / `Shift+Del` | Delete / Ripple Delete |
| `Ctrl+D` | Duplicate Selected Clip |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `=` / `-` / `Shift+Z` | Zoom In / Out / Fit Timeline |
| `?` | Show All Shortcuts |

## Phase 2: C++20 Render Engine Bridge

The UI communicates through `ui/js/engineBridge.js`, which produces a structured JSON-RPC `TimelineGraph` matching `engine/include/inklip_engine.hpp` 1:1.

To compile and test the C++20 engine stub locally:

```powershell
mkdir engine/build -Force
g++ -std=c++20 -Wall -Wextra -I engine/include engine/src/engine_stub.cpp -o engine/build/inklip_engine_stub.exe
.\engine\build\inklip_engine_stub.exe --capabilities
```
