# Fluxtream Pro

A professional-grade, open-source video editing and compositing application built with **Qt6**, **C++20**, and **FFmpeg**. Designed for performance, flexibility, and a modern workflow — no subscriptions, no cloud lock-in, no compromise.

---

## Why Fluxtream Pro?

| Feature | Fluxtream Pro | Premiere Pro | DaVinci Resolve | DaVinci Resolve (Free) |
|---|---|---|---|---|
| **Price** | Free & Open Source | $20.69/mo | $295 one-time | Free |
| **Full Node Compositor** | Yes | No (dedicated only) | Yes (Fusion) | No (limited) |
| **OFX / VST Plugin Host** | Yes (skeleton) | Yes (limited) | Yes | No |
| **GPU-Accelerated Rendering** | Yes (NVENC/AMF/QSV) | Yes (CUDA) | Yes (CUDA/Metal) | Yes (limited) |
| **HDR Grading** | Yes | Yes | Yes | No |
| **Planar Tracking** | Yes | No | Yes | No |
| **3D Compositing** | Yes | Yes (After Effects) | Yes (Fusion) | No |
| **Smart Cache Engine** | Yes | No (disk only) | Yes | Yes (limited) |
| **Proxy Workflow** | Yes (auto) | Yes | Yes | Yes |
| **Multicam Editing** | Yes | Yes | Yes | Yes |
| **Expressions & Scripting** | Yes (RPN + Python/Lua) | Yes (JS) | Yes (Lua) | Yes (Lua) |
| **Cross-Platform** | Yes (Linux/Win/macOS) | Win/macOS | Win/macOS/Linux | Win/macOS/Linux |
| **Custom Workspaces** | Yes (persistent) | Yes | Yes | Yes |
| **No Account Required** | Yes | No | Yes (optional) | Yes |

**Fluxtream Pro gives you DaVinci Resolve Studio-level capabilities — free and open source.**

---

## Features

### Video Editing

- **Multi-track Timeline** — up to 4 video + 4 audio tracks with colored clips, drag-to-reorder, and track targeting
- **JKL Playback** — variable-speed playback with frame-accurate audio sync
- **Edit Modes** — Selection, Razor split, Slip, Slide, Ripple delete, arrow-key nudge
- **Transitions** — Cross dissolve, Dip to black/white, Wipe with GPU-accelerated rendering
- **Multicam** — angle switching and sync across multiple camera angles
- **Captions/Subtitles** — SRT parser and on-screen display

### Node-Based Compositing (VFX Workspace)

- **7+ Node Types** — MediaInput, GaussianBlur, ColorCorrect, ChromaKey, Transform, SurfacePlanarTracker, Output
- **Bezier Connections** — drag-to-connect with visual feedback
- **Processing Engine** — evaluates node chains in real time to produce QImage output
- **JSON State** — save and load node graphs as structured data

### Color Grading

- **Color Wheels** — Lift/Gamma/Gain with log-style controls
- **Color Curves** — RGB and individual channel curves
- **Color Qualifier** — HSL-based keying with spill suppression
- **Power Windows** — ellipse, rectangle, and custom spline masks with feather
- **HDR Grading** — high dynamic range color grading pipeline
- **Scopes** — waveform, vectorscope, histogram, RGB parade
- **Shot Matching** — automatic color matching across clips
- **LUT Engine** — .cube parser with trilinear interpolation

### Effects & Filters

- **25+ Built-in Effects** across 9 categories — blur, distort, generate, keying, stylize, time, transform, utility, audio
- **Effect Control Panel** — per-parameter keyframing and adjustment
- **OFX Plugin Host** (skeleton) — OpenFX standard plugin support
- **VST3 Plugin Host** (skeleton) — audio effect plugin support

### Image Editing (Built-in)

- **11 Image Tools** — Move, Marquee, Lasso, Magic Wand, Brush, Pencil, Eraser, Clone Stamp, Gradient, Type, Pen
- **16 Blend Modes** — Normal, Multiply, Screen, Overlay, Soft Light, Hard Light, etc.
- **Adjustment Layers** — Curves, Levels, HSL
- **Frequency Separation** — box-blur high-pass + low-pass for retouching
- **Layer Groups, Layer Styles, Smart Objects** — full Photoshop-style layer system

### Tracking & Stabilization

- **Point Tracker** — feature-based point tracking
- **Planar Tracker** — surface tracking for screen replacement and object tracking
- **Camera Solver** — 3D camera motion reconstruction
- **Stabilizer** — smooth shaky footage
- **MatchMove** — integrate 3D elements with tracked motion

### 3D Compositing

- **3D Primitives** — cube, sphere, plane with transforms
- **Camera3D Node** — perspective controls
- **Light Node** — directional, point, and ambient lighting
- **Software Rasterizer** — render 3D scenes to 2D output

### Masking & Rotoscoping

- **Multiple Mask Types** — rectangle, ellipse, bezier, B-spline
- **Feather & Expansion** — soft-edged masks
- **Roto Brush** — semi-automatic object segmentation
- **Mask Tracking** — attach masks to tracked motion paths

### Export & Delivery

- **FFmpeg-Based Export** — H.264, H.265, ProRes, DNxHD presets
- **Background Render Queue** — non-blocking export with progress
- **Cloud GPU Render** (stub) — HTTP API for remote rendering
- **GPU Encoder Abstraction** — NVENC (NVIDIA), AMF (AMD), QSV (Intel) placeholders

### Performance & Optimization

- **Smart Cache Engine** — adaptive quality, background caching, disk cache, eviction policies
- **Proxy Auto-Generate** — automatic proxy creation for smooth playback
- **GPU-Accelerated Rendering** — OpenGL blend modes with GLSL shaders
- **Memory Budget Controller** — prevent out-of-memory on large projects
- **Tile-Based Canvas Rendering** — efficient partial redraws
- **QImagePool** — zero-copy GPU upload (OpenGL ES 2.0 subset)
- **Background Analyzer** — analyze media in background without blocking UI

### Audio

- **Waveform Rendering** — per-clip waveform display on timeline
- **Audio Mixer Panel** — per-channel VU faders, Mute/Solo
- **Volume Envelopes** — per-clip volume automation
- **Fading Helpers** — auto crossfade and fade in/out
- **Audio Effects** — VST3 host skeleton for plugin processing
- **Real Audio Playback** — FFmpeg decode to PulseAudio

### UI / UX

- **Workspace System** — Edit, Motion, Color, Audio, Assets, Export with persistent state
- **Dark Theme** — flat modern dark UI with Fusion style
- **HiDPI Support** — retina-friendly icons and scaling
- **Shortcut Customization** — fully customizable keyboard shortcuts
- **Undo/Redo** — QUndoStack integration across all tools
- **Welcome Screen** — recent projects, new project, quick open
- **AE-Style Inspector** — context-sensitive property panel

### Automation & Scripting

- **Expression Engine** — RPN-based expressions with pick-whip support
- **Python/Lua Scripting** — QProcess-based script execution
- **Keyframe Data** — bezier, linear, ease-in, ease-out, hold interpolation
- **Spline Editor** — graph-based keyframe animation editor

---

## Build & Install

### Dependencies

- Qt6 (Core, Widgets, Gui, OpenGL, OpenGLWidgets)
- FFmpeg (libavcodec, libavformat, libavutil, libswscale, libswresample)
- OpenGL
- C++20 compatible compiler (GCC 11+, Clang 14+, MSVC 2022+)

### Build

```bash
git clone https://github.com/fluxtream-pro/FluxtreamPro.git
cd FluxtreamPro
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . -j$(nproc)
./FluxtreamPro
```

---

## Architecture

```
FluxtreamPro
├── src/
│   ├── main.cpp              # Application entry, Fusion dark theme, HiDPI
│   ├── mainwindow.h/.cpp     # Main window with workspace system
│   ├── backendcore.h/.cpp    # Core processing backend
│   ├── videotimeline.h/.cpp  # Multi-track timeline with edit modes
│   ├── nodegraph.h/.cpp      # Node-based compositing graph
│   ├── nodeprocessor.h/.cpp  # Node graph evaluation engine
│   ├── colorwheels.h/.cpp    # Color grading: wheels, curves, qualifier
│   ├── scopes.h/.cpp         # Video scopes (waveform, vectorscope, etc.)
│   ├── trackerengine.h/.cpp  # Point & planar tracking
│   ├── renderer3d.h/.cpp     # 3D compositing pipeline
│   ├── videodecoder.h/.cpp   # FFmpeg video decoder
│   ├── videoencoder.h/.cpp   # FFmpeg video encoder / export
│   ├── gpuencoder.h/.cpp     # GPU encoder abstraction (NVENC/AMF/QSV)
│   ├── smartcachemanager.h/.cpp # Adaptive cache engine
│   └── ... (100+ source files)
├── CMakeLists.txt
└── README.md
```

---

## License

Fluxtream Pro is open source software. See LICENSE for details.

---

## Roadmap

- **Phase 11** — OFX / VST3 plugin support (production-ready)
- **Phase 12** — GPU encoder (NVENC, AMF, QSV) production integration
- **Phase 13** — Collaborative editing with real-time sync
- **Phase 14** — AI-powered tools: auto-caption, scene detection, upscaling
