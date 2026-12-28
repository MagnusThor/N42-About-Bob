# N42-BoB: Our Unified Demoscene & Shader Workbench in the Browser

![N42-BoB Workbench overview with multi-pass editor, symbol outline, and live shader preview](/assets/h2.png)

> TL;DR: N42-BoB is a unified, developer-friendly browser studio for real-time shaders, music visualizers, and demoscene productions. Code in a next-gen Workbench (with Simple Mode, pop-out editor, PiP preview, and VS Code hot-reload), then scale up on the same audio-locked clock with 3D camera rails, GNU Rocket sync, procedural PBR materials, a dual-track Scene Mixer, FragSound / Sointu VM audio, PostFX mastering, Director scene critique & profiling, Labs (including 47 non-SDF presets and 3D Verlet fiber physics), and native C++ (n42-Engine, 4k, 64k), HTML5, WebGPU, and Shadertoy exports.

[![Join the N42-BoB Discussions — Access, Q&A & Feedback](https://img.shields.io/badge/GitHub%20Discussions-Apply%20for%20Access%20%26%20Ask%20Questions-1f6feb?style=for-the-badge&logo=github)](https://github.com/MagnusThor/N42-About-Bob/discussions)

> **Want access, have a question, or want to share feedback?** [Open N42-BoB Discussions on GitHub](https://github.com/MagnusThor/N42-About-Bob/discussions) to request access, ask technical questions, or compare notes with the team.

**Disclaimer**: We used AI to help polish and structure this post, and many parts of N42-BoB were built with "vibe coding" alongside years of hands-on demoscene, shader, and systems work.

---

## 1. The Story: Why One Browser Studio Beats Eight Glued-Together Tools

If you have ever built a real-time shader production, music visualizer, or demoscene intro, you already know the hardest part rarely lives inside `mainImage`. It lives in the friction between everything else.

On a typical project, you bounce between half a dozen disconnected programs: a shader editor, a separate camera spline script, GNU Rocket for sync curves, a material lookdev tool, a node compositor, a tracker or synth for audio, a media player for checking pacing, a folder of post-processing snippets, and manual copy-paste into C++ or HTML5 when it is finally time to ship. Every context switch drains momentum and introduces subtle drift between time, camera coordinates, audio beats, and exported code.

**N42-BoB** pulls that entire production pipeline into one unified, developer-friendly browser studio—centered around a **next-generation Workbench and code editor** that integrates seamlessly with **VS Code**.

Born from years of standalone tools originally written across **WPF, C++, Rust, and TypeScript**—with demoscene roots stretching back to the **C64 era**—N42-BoB scales cleanly across both ends of the spectrum. You can flip into **Simple Mode** for a single-pass Shadertoy prototype in ten seconds, edit natively in VS Code with live hot-reload, or unlock the full studio for a multi-pass, beat-synced production complete with:

- Real-time procedural non-SDF visuals and **3D Verlet fiber physics**
- Keyframe-recorded 3D camera rails and **GNU Rocket** sync curves
- Procedural PBR materials with curvature wear masks and seamless 2D + ORM map baking
- A dual-track Scene Mixer combining a beat-snapped Timeline with a GPU Node Graph
- Integrated procedural audio (**4k Tracker**, pass-aware `Song.glsl`, and an in-browser **Sointu VM** port) plus MP3 FFT analysis
- Native C++ (`n42-Engine`, Bare-Bone, 4k, 64k), Standalone HTML5, WebGPU/TinyShade, Shadertoy JSON, and video exports

### Rock-Solid Timing & Audio-Locked Playback
One of the subtle breakthroughs in recent studio builds came from hunting down a classic browser shader bug: playback that animates smoothly for a moment, then stalls, slows down, or snaps forward. Rather than letting frame jitter and UI renders yank shader uniforms backward or forward, playback across the studio now runs on a monotonic virtual clock paired with a PLL-style audio-locked sync path during bound audio playback—and shader effects like flow motion use continuous phase accumulation (`tFlow`) instead of multiplying raw clock time by oscillating audio levels. The result is smooth, predictable motion that stays locked to the soundtrack without teleporting on bass hits.

---

## 2. Core Architecture & Developer-First Workflow

Before stepping through all thirteen studio areas, a few foundational systems tie the entire workspace together.

### Three Execution Backends
- **WebGL2 Multi-Pass GLSL:** Full Shadertoy-compatible pipeline supporting `Common_Dev`, `AudioAnalyzer`, `Buffer A–D`, `Cube A` (`samplerCube`, defaulting to Shadertoy's `1024²×6` `RGBA16F` cubemap layout), `Volume`, `Conductor`, `Image`, and `Song` passes—including `Song.glsl` `iChannel0–3` bindings directly into live rendered passes.
- **n42-Engine:** OpenFL/OpenGL-backed shader execution paired with a CPU sequencer, preserving full **Camera Builder**, **Director**, and **Camera Preview** editing parity.
- **WebGPU TinyShade WGSL:** Compute shaders, `rgba16float` storage textures, storage buffers, atomics, and vertex/instance/fragment pipelines. WebGL2-only suites tuck away cleanly when WebGPU is active, with a one-click **Switch to WebGL2** button in the top bar.

### Next-Generation Code Editing, Multi-Monitor & VS Code Integration
N42-BoB is built for developers—it never traps you inside a cramped textarea:
- **Simple Mode (Workbench Toggle):** Strip away surrounding studio racks into a focused Shadertoy-like editor and viewport with a single click—keeping full compiler, channel, and transport parity—then flip back to the full suite anytime.
- **Detached / Pop-Out Shader Editor:** Launches as a separate browser tab or window (`?mode=detached-editor`) synchronized live with the main Workbench over `BroadcastChannel`. Includes live-sync-on-type, follow-main-pass toggle, pass creation/reordering/deletion, `iChannel0–3` filter/wrap routing (including `Song.glsl`), cubemap (`128²–1024²×6`) and 3D volume sizing, WebGPU storage/vertex/instance controls, inline parameter sliders/pads, byte-size budget badge, and live compile error/log streaming.
- **Local VS Code Folder Watch & Hot-Reload:** Select a local folder via `showDirectoryPicker`, edit `.glsl` / `.wgsl` files inside **VS Code** (or any external editor) with your own extensions, keybindings, and Git workflow. N42-BoB polls for changes every **`350ms`**, hot-reloading automatically and saving studio edits straight back to disk.
- **Picture-in-Picture (PiP) Live Preview:** Float the live shader canvas in an OS-level PiP window so your visual keeps running while you code in VS Code, read docs, or monitor another app.

### Laptop-Friendly Discipline, Checkpoints & Recovery
- **On-Demand Rendering:** Viewports pause by default until you press **Play** / **Animate**, and automatically pause audio and Free Cam when you switch tabs. **Material Studio** renders strictly via dirty flags (0% idle GPU use when paused) with bounding-sphere early rejection and a **`Fast / Bal / HQ`** quality toggle. **Scene Mixer** offers **`480×270`** through **`1280×720`** presets, lazy graph branch evaluation (unselected switch/blend branches run zero shaders), cached uniform lookups, and throttled UI clock updates.
- **Unified Repository Modal:** Search, filter, inspect automatic capture thumbnails, monitor storage quota, and back up projects from one clean window.
- **Per-Project Checkpoints & Undo History:** Footer **Undo** button and **History** popover backed by IndexedDB snapshots—combining manual checkpoints with automatic safety snapshots taken before switching projects, restoring earlier versions, or previewing Director house styles. Includes pin/delete, redo, and changed-part summaries (`Shaders`, `Camera`, `Sequencer`, `PostFX`, `Lights`, `Audio`, `Overlays`, `SDF`, `Fractal`, `Markers`).
- **Global Bar & Safety Nets:** Shared studio MP3/audio quick-load, non-destructive **Field Manual** modal (`/manual.html`), **Settings**, **Safe Mode** (`#safe-mode`) startup crash recovery, and optional authenticated 14-day team sessions (`LoginGate` + `TeamAccessModal`).

![Workbench overview with multi-pass timeline scrubber and footer persistence controls](/assets/s2.png)

### Starters, Start Wizard & Shadertoy Import
Opening **New Scene / Starters / Start Wizard** gives you four tabs (**`Starters`**, **`Start Wizard`**, **`All Stages`**, and **`Import`**):
- **Full Curated Productions:** *Bio-Fractal GNU Starter* (2:00, 8 stages, 5 GNU Rocket curves), *Nullpunkt 42 Starter* (2:00, 5 cams, full stack), *D & D - Cuonjavaggi* (70s canonical reference), *Xenoflora Solitude*, *Audio Club Stage*, and *CamRig RGB Stage*.
- **Simple Shadertoy Quick-Launches:** *Plain ShaderToy Scene* (single `Image.glsl`), *ShaderToy Multi-Pass* (`BufferA` self-feedback + `Image`), *Simple SDF + FXAA* (soft shadows, AO, FXAA & ACES), and a compact *ShaderToy Size-Code* starter (`O/C` style).
- **Shadertoy Import:** Paste full Shadertoy JSON exports—preserving `Cube A` (`1024²×6` cubemaps) and `Sound` pass `iChannel0–3` render-pass bindings across imports, reloads, and cross-tab sync—or paste raw `mainImage(...)` code with automatic ES 3.00 syntax repair and channel wiring.

---

## 3. Complete Fine-Grained Studio Walkthrough (All 13 Suites)

### Suite 1: Workbench *(Next-Gen Multi-Pass Shader Editor, Simple Mode & Viewport)*
Your home base for serious live coding, debugging, and capture—engineered to feel fast, responsive, and thoroughly developer-friendly whether you stay in the browser or pair it with **VS Code**.
- **Pass Graph & Channel Routing:** Create, reorder, solo, and wire `iChannel0–3` (filter/wrap, `Cube` `128²–1024²×6` with equirectangular solo preview, `Volume` slices, WebGPU compute/storage/vertex/instance specs) across GLSL and WGSL stages.
- **Inline Parameter Controls & Vector Pads:** Comment annotations right in your shader (`/*min..max*/`, `/*int*/`, `/*toggle*/`, `/*color*/`, `/*xyz*/`, `/*cam*/`) automatically generate live sliders, color pickers, switches, and 3D XYZ/camera drag pads beside the code—no boilerplate UI wiring required.
- **Shader Coder Toolbar & Snippets:** Symbol outline with jump-to-line (current file + `Common`), shader inspector, minifier, byte-size budget badge (`4 KB` / `16 KB` / `64 KB`), and a searchable **Snippets** library packing *Dathor's Demoscene Toolkit*, *IQ SDF & Domain Ops*, *Mercury (`hg_sdf`)*, *Dave Hoskins Hashes*, *Sync Curves*, *Studio Hooks*, *Inline Controls*, and *mrange's CC0 Snippets*.
- **Viewport Diagnostics & Recording:** **Free Cam** (`WASD` + mouse), **Inspect Loupe** (magnified zoom, crisp pixel mode, lock), **Pixel Probe** (live RGBA, f32 HDR readout & NaN detector), Rule-of-Thirds and cinema aspect guides, virtual clock scrubbing, and **Live WebM / Offline 1080p60 Recording**.
- **Storyboard Contact Sheet (`Storyboard`):** Deterministically samples frames from your live engine (WebGL2, n42-Engine, or WebGPU) in **Shots** (`Mid` or `In/Mid/Out`), **Beat Grid** (every `4/8/16/32` beats), or **Even** timeline (`6–24` frames) modes. Each tile shows timecode, beat, shot label, mean luminance, and RMS contrast (highlighting dark frames), clicks straight to that frame, and exports a labeled **PNG contact sheet**.

![Workbench source view editing BufferA.glsl alongside the waveform strip and live frame telemetry](/assets/s1.png)

![Workbench Simple Mode editing BufferA.glsl with live Kaleidoscope Glasses preview and channel routing](/assets/h3.png)

![Workbench Split A/B comparison with composition guides, cinema aspect mattes, and pinned 4x loupe](/assets/h5.png)

### Suite 2: Camera *(Camera Builder & Interactive Keyframe Recorder)*
Direct your scene in 3D instead of guessing `sin(iTime)` camera vectors.
- **8 Shot Types:** `orbit`, `dolly`, `spline`, `crane`, `lissajous`, `static`, `helix`, and `beatcam` with easing curves and dual beat/seconds timing.
- **4 Look-At Tracking Modes:** `native`, `path` (independent target spline/polyline), `circle` (orbiting look target), and `ahead` (velocity look-ahead).
- **Split 3D Rail + Live Shader Preview:** Orbit around the entire 3D camera rail while watching your real shader respond side by side, with **Repeat** or **Hold Last** overflow behavior.
- **FreeCam Navigation & Interactive Keyframe Recording (`Record Path`):** Fly directly inside the Camera View to place handles (with handle picker, Look At focus, and keyboard commit `Enter` / `Shift+Enter`), or press **Record Path** while audio plays, choose **New Shot** or **Replace**, pick target keyframe density (`8` / `12` / `16`) and smoothing, then hit **Stop & Bake** to prune jitter into a clean Catmull-Rom spline shot with full undo support.
- **Helpers & Output:** **Camera Wizard**, **Director Suggestions**, **Presets**, and inspectable **GLSL Code** (`setCamera` / `setCameraFocal`).

![Camera Builder showing the 3D orbit rig, Record Path button, and Sync to Common controls](/assets/s3.png)

![Camera Builder 3D orbit rig, live shader preview, and timeline alignment bar](/assets/h1.png)

![Active FreeCam capture in Camera Builder with Stop & Bake, keyframe count toggles, and Smooth ON](/assets/s10.png)

![Camera Builder multi-shot rig (6 shots across 45s) with live Prism Reactor128 preview and camera vs. sequencer alignment](/assets/c1.png)

### Suite 3: Sequencer *(Timeline, GNU Rocket Sync Curves & Conductor)*
The BPM-locked timing spine across every suite.
- **Multi-Track Arrangement:** Timeline cues, transitions, glitch clips, camera-cut markers, and FFT Point-of-Interest markers displayed in both beat and exact `m:ss.ms` time.
- **GNU Rocket Sync Curves:** Build `Step`, `Linear`, and `Smooth` automation curves with beat snapping (`Off`, `1/4b`, `1/2b`, `1b`), editable beat/value tables, one-click boilerplates, interactive **GNU Rocket Guide**, **Rocket XML export**, and automatic injection of `n42EvalSyncTime(...)` / `n42EvalSyncBeat(...)` into `Common_Dev.glsl` / `Common_Dev.wgsl`.
- **Conductor Pass:** Generate compact `Conductor.glsl` / WGSL timeline state tables directly into your render pipeline.

![Sequencer timeline with glitch clips, FFT POI markers, and GNU Rocket sync curve integration](/assets/s5.png)

![Sequencer timeline showing FFT audio bars, 6 camera shots, 8 glitch clips, 5 sync curves, and the generated TinyShade Cinematic Conductor GLSL panel](/assets/c2.png)

### Suite 4: Mixer *(Dual-Track Scene Mixer & GPU Node Graph · Alpha)*
A real-time GPU compositor uniting VJ cue sequencing with visual node patching.
- **Concurrent Multi-Scene Engine (incl. `Cube A`):** Load `1..N` independent shader programs (from Active Editor, Built-in Presets, Saved Library, or `.json`/`.glsl` imports) with on-demand compilation, live **`Cube A` (`samplerCube` / `mainCubemap`)** cubemap support (capped up to `512²×6` for laptop VRAM/speed), and **`480×270` / `640×360` / `800×450` / `1280×720`** preview presets.
- **Timeline Track + Node Graph + A/B Crossfader:** Cut cues with beat-snapped transitions (`Cut`, `Crossfade`, `Wipe L/R`, `Radial Iris`, `Luma Key`, `Additive Flash`, `RGB Glitch`), switch live via the **A/B Crossfader Deck**, or wire scenes freely through the GPU **Node Graph**.
- **11 Node Types:** *Scene Slot*, *Timeline Track*, *Blend / Mix*, *A/B Switch*, *Transform / UV* (scale, rotate, pan, tile, mirror), *Feedback Trail* (ping-pong echo & tunnel zoom), *FX*, *Audio FFT*, *BPM LFO*, *Math Shaper* (power curve, gate, remap, quantize, invert, clamp), and *Output*.
- **11 GPU FX Shaders:** **Soft Bloom**, **Color Grade**, **Neon Edge**, **Duotone Ramp**, **Chroma Split**, **Kaleido Mirror**, **Halftone Dots**, **CRT Scanline**, **Vignette**, **Posterize**, and **Invert**.
- **6 One-Click Graph Presets:** *Timeline + Bloom*, *Audio Trails*, *Kaleido LFO*, *Multi-FX Chain*, *VJ Auto-Switch*, and *Neon Edge Tunnel*.
- **Graph Ergonomics & Pop-Out:** **Undo/Redo** (`Ctrl+Z` / `Ctrl+Shift+Z`), copy/paste/duplicate, snap-to-grid, auto-layout, interactive **Minimap**, cycle prevention, per-node **Bypass** & **Solo**, lazy branch evaluation, collapsible **Nodes / Strip / Inspector** drawers, **Fold All / Unfold All** per-node collapse (wires stay anchored), and **Pop-Out** into a **Split Bottom Sheet** or **Full Floating Window** (`Esc` or **Dock Back** to return).
- **Full Master Bind:** Click **Bind → Master Workbench** in either Timeline or Node Graph mode to flatten your entire mix—including `Audio`/`LFO`/`Math` modulation, UV transforms, all 11 FX shaders, and **Feedback Trail** baked into a real Shadertoy self-feedback `BufferA–D` pass on a free `iChannel` slot—into a single exportable multi-pass project.

### Suite 5: Lights *(Light Rig)*
Multi-light and volumetric atmosphere authoring:
- **Light Types:** Point, spot, directional, and tube lights with volumetric raymarched scattering.
- **Attachment & Motion:** Parent lights to **World**, **Camera**, or **Target**; animate with `static`, `orbit`, `hover`, or `sweep`; modulate intensity/color via GNU Rocket curves.
- **Interactive 3D Gizmos:** Preview against built-in lookdev stages or your **Current Scene**, drag gizmos directly in 3D, refine in the Inspector, and emit `Common_Dev.glsl` functions (`n42ShadeLights`, `n42TraceVolumetricLights`).

![Lights rig editor with volumetric beam controls, World/Camera/Target attachment, and Audio React](/assets/s7.png)

### Suite 6: Overlays *(Title, Intro & Credits Sequencer)*
Non-destructive typography and motion-graphics compositing:
- **Dedicated `OverlayBuf` Pass:** Composite crisp titles, credits, and lower-thirds using either the `512×512` Shadertoy `Font` texture or the zero-channel `Embedded 5×7` bitmap font.
- **Motion & Styling:** 12 reveal animations, 7 easing curves, outlines, `iFreqs` beat pulse, optional cinema bars, interactive drag/trim timeline handles, and a 10-preset Intro Library.

### Suite 7: Materials *(Material Studio — Procedural PBR Lookdev)*
Interactive 3D PBR and procedural surface design built for fast lookdev—targeting both GLSL and WGSL.
- **Cutaway Shader Ball & HDRI Control:** Defaults to a sculpted **Shader Ball** (plus *Sphere*, *Beveled Box*, *Hollow Box*, *Torus*, and *Custom SDF / `.OBJ/.STL/.GLB`*). Orbit, pan, zoom, and **rotate the studio HDRI live with `Shift + Right-Drag`**.
- **Channel View Inspector:** Floating top-left pill bar switches instantly between **`PBR`**, **`Alb`**, **`Nrm`**, **`Rgh`**, **`Met`**, **`Hgt`**, **`AO`**, **`Curv`** (Smart Mask Wear/Dirt visualizer), and **`Emi`**.
- **Smart Masks & Physically-Based Shading:** SDF Laplacian curvature drives procedural **Edge Wear / Chipping** and AO-weighted **Cavity Dirt & Dust**, paired with **Anisotropic GGX** (strength + angle), **Charlie Microfiber Sheen** (with tint), independent **Clearcoat Roughness**, thin-film **Iridescence**, **Subsurface**, and dispersive **Transmission**.
- **Material Classes, Patterns & Presets:** One-click class chips (**Standard**, **Aniso Metal**, **Optical Glass**, **Velvet/Cloth**, **Smart Wear**, **Thin-Film FX**), real **SDF silhouette displacement**, **11 procedural patterns** (including **Hex Armor**, **Micro Scratch**, **Pebble Grain**, and **Ridged Strata**), and **22 curated presets** across 5 filter categories (including **`Fabric`**) with live shaded sphere swatches.
- **5 Studio HDRI Backdrops:** *Softbox*, *Sunset*, *Industrial*, *Darkroom*, and *Neon* with live rotation and exposure controls—or toggle straight to your active **Light Rig**.
- **Built-In Live Modulation:** Drive emissive, displacement, edge wear, iridescence, bump, pattern mix, or roughness via **`beat_kick`**, **`lfo_sin`**, **`lfo_tri`**, **`lfo_pulse`**, or any **GNU Rocket Sync Curve**.
- **Bake 2D Maps (`512 / 1024` Seamless + ORM):** One-click offscreen WebGL2 baker with live **`512 / 1024`** resolution and **`Seamless: ON / OFF`** C1-smooth toroidal blending, exporting **Albedo, Normal, Roughness, Height, and packed ORM (`R=AO · G=Rough · B=Metal`) PNGs** for external 3D engines and DCC tools.
- **Full GLSL & WGSL Export Parity:** Compact **Tiny** single/pack exports or modular `N42MatSample` structs featuring **Anisotropic GGX** (`n42GGXAniso`), **Edge Wear & Cavity Dirt** (`n42ShadeMaterialCurv`), **Charlie Sheen**, independent **Clearcoat Roughness**, and `n42DisplaceDist` displacement synced across `n42ShadeMaterial` and `n42ShadeMaterialWithLights`.

### Suite 8: PostFX *(PostProcess Lab)*
Non-destructive, stack-based mastering rack for GLSL and WGSL:
- **Modular Effects Stack:** FXAA, Chromatic Aberration, Exposure/Contrast/Color Grade, ACES Filmic tonemapping, Karis-average bloom, anamorphic streaks, halation, CRT/VHS lenses, vignette, film grain, and cinema letterbox.
- **Safe Scene Promotion & Sync:** Automatically promotes single-pass `Image` scenes to an intermediate buffer when required, and every effect parameter can bind to a **GNU Rocket Sync Curve**.

![PostFX split-screen Before/After comparison and Temp_PostProcess.glsl sandbox](/assets/s6.png)

![PostFX FX Rack with Before/After split comparison, input buffer bindings, and Temp_PostProcess.glsl](/assets/h4.png)

![Inline FXAA and dithering code in Image.glsl sampling BufferC](/assets/s8.png)

### Suite 9: FragSound *(Procedural Synth, Tracker, Sointu VM & FFT Analyzer)*
Sample-accurate music authoring and external track analysis right on the same timeline:
- **Layer Arranger & Pass-Aware `Song.glsl`:** Multi-track `mainSound` composer locked to the visual clock, with Shadertoy-compatible `iChannel0–3` bindings reading live `Buffer`, `Volume`, and `Cubemap` render passes.
- **4k Tracker:** Pattern-based tracker workflow for tight, compact demoscene arrangements.
- **Sointu VM:** Faithful TypeScript port of `vsariola/sointu` running directly in the browser—complete with bundled example tracks, `.yml`/`.wasm` import, live patch rack, pattern score, `sync` probe injection, FFT binding, and direct **Sync → Rocket** curve export.
- **MP3 / External Audio Mode:** Drop in any track and run **Cooley-Tukey FFT Peak & POI** detection to surface Sub Drops, Tension Risers, Perc Snaps, Breakdowns, and Harmonic Shifts as timeline markers.

![FragSound MP3 / Audio analyzer showing 16 detected POIs and Send 16 -> Sequencer](/assets/s4.png)

### Suite 10: Director *(Live Scene Critique, Scene Vision, AudioAnalyzer & Profiler)*
Your technical and artistic co-director:
- **Live Composition Critique:** Rule-of-Thirds overlays, luminance/clipping warnings, contrast pacing, and practical direction prompts.
- **Multi-Frame Scene Vision & Pass Profiler:** Automated frame-set audits, per-pass timing, and `4 KB` / `64 KB` byte-budget breakdowns.
- **AudioAnalyzer Builder & House Styles:** Generates ping-pong FFT passes and lets you preview or apply look styles safely behind automatic pre-preview checkpoints.

---

### Suite 11: Labs *(Alpha — Renamed from 3D Lab to Four Unified Sub-Labs)*

Because this suite grew well beyond 3D geometry to house SDFs, fractals, character rigs, and now **non-SDF analytic & physics-driven procedural graphics**, **3D Lab** has been renamed to **`Labs`**. It unifies four specialized laboratories:

#### 11A. Pose & Motion Rig
19-joint skeletal mocap with `VideoTrackerPanel`, motion conditioning (smoothing, ground-floor clamping, root-centering, stride, trim, quantization), an articulated 3D viewport, and an **Export Studio** modal supporting BVH, C/C++ Header, Rust, GLSL Low-Poly, Binary Blob, and JSON.

#### 11B. SDF Model Designer
CSG primitive modeling with smooth boolean operations, Mirror X, `.OBJ`/`.STL`/`.GLB` → SDF conversion, direct raymarch picking and dragging, and organized **Shape / Motion / GLSL** tabs.

![3D Lab SDF Model Designer with CSG stack, symmetry, and deformation controls](/assets/s9.png)

#### 11C. Fractal DE Lab
20 Ingo starters, editable custom `de(vec3 p)` distance estimators, Free Cam + Project Camera Rig integration, **Params / Merge / GLSL** tabs, and `RGBA16F` merge support.

#### 11D. Procedural Lab *(Fine-Grained Deep Dive)*
The newest centerpiece of N42-BoB—built for **non-SDF** light streams, optical fibers, conduits, analytic patterns, ribbons, kinetic math fields, and live **3D Verlet strand physics** engineered for a clean, contemporary demoscene look rather than a flat retro shader.

- **Spacious Resizable Studio Layout:** Shrink the live preview to make serious room for knobs and GLSL code. Quick-size presets (`S = 28%`, `M = 36%` default, `L = 56%`) plus a draggable splitter bar persisted between sessions (`n42-procedural-preview-pct-v1`).
- **Six Dedicated Sub-Tabs:** **`Presets`**, **`Designer`**, **`Physics`**, **`FX Layers`**, **`Code Hooks`**, and **`Full GLSL`**.

##### 47 Non-SDF Presets Across 7 Categories
Every preset runs completely without raymarched SDFs and supports live shaping, camera control, audio binding, and GLSL customization:
1. **Fibers & Tubes (10):** *Optical Fibers*, *Neon Tubes*, *Line Array*, *Catenary Cables*, *Braided Conduit*, *Glass Conduits*, *Woven Strings*, *Radial Fiber Fan*, *Flat Ribbons*, and *String Curtain*.
2. **Rivers (4):** *Lightstream River*, *Braided Streams*, *Twin Deck*, and *Data Comets*.
3. **Lanes (10):** *Sine Waves*, *Cyber Pillars*, *Light Arches*, *Saw Blades*, *Double Helix*, *ECG Heartbeat*, *Circuit Trace*, *Rolling Rings*, *Aurora Curtains*, and *Lantern Reeds*.
4. **Landscapes (5 — clean horizons, no retro moon/sun):** *Stepped Canyon*, *Alpine Ridges*, *Wireframe Ocean*, *City Corridor*, and *Ripple Plain*.
5. **Tunnels (4):** *Cyber Rib Tunnel*, *Hex Conduit*, *Stream Pipe*, and *Prism Corridor*.
6. **Analytic (6):** *Warp Starfield*, *Horizon Grid*, *Plasma Silk*, *Polar Mandala*, *Digital Cascade*, and *Equalizer Horizon*.
7. **Experimental / Kinetic (8):** *Liquid Caustics*, *Curl Flow Field*, *Lissajous Ribbon*, *Moiré Optics*, *Voronoi Mosaic*, *Hyperbolic Web*, *Magnetic Field*, and *Silk Kaleido*.

##### Contemporary Shading & 10 Curated Palettes
- **10 Curated Palettes (+ Custom 4-Stop Picker):** Led by four low-saturation / high-contrast cinema palettes—***Obsidian***, ***Titanium Ice***, ***Tungsten Noir***, and ***Opal Chrome***—alongside *Cyber Blue*, *Ember Crimson*, *Acid Emerald*, *Ultraviolet*, *Arctic Silver*, and *Golden Hour*, plus a live 4-stop (`deep` / `main` / `bright` / `accent`) custom editor.
- **Upgraded Shading Pipeline:** The preview renderer applies **ACES filmic tone mapping** roll-off so hot highlights stay creamy and dimensional instead of clipping to flat white. Key **Fibers & Tubes** shaders (*Optical Fibers*, *Neon Tubes*, *Line Array*) layer atmospheric scatter haze, depth-of-field blur, anisotropic dual-lobe specular highlights, RGB chromatic edge dispersion, and obsidian ridge occlusion.

##### Visual Curve & Camera Editor
Shape any preset far beyond its starting silhouette without touching math:
- **Interactive SVG Path Pad:** Drag **Bend**, **Sweep**, and **Wave** directly on the visual curve canvas.
- **Asymmetry Profile & Camera XY Pad:** Reshape left/center/right density balance and offset camera framing visually.
- **6 Curve Quick Presets:** *Straight*, *Sweep Right*, *Sweep Left*, *S-Curve*, *Hard Drift*, and *Asym Wide*.

##### Designer Knob Deck (Multi-Column Parameter Studio)
Go deep with fine-grained visual shaping grouped cleanly inside the expanded right pane:
- **Motion & Density:** Flow speed, strand/lane density, vertical spread, thickness, and seed variation.
- **Optics, Symmetry & Warp:** `zoomScale`, `glowScale`, `kaleidoSides`, `barrelWarp`, `twistAmount`, `waveWarpAmp`, `waveWarpFreq`, `mirrorX`, and `mirrorY`.
- **Color & Grade:** `hueShift`, `saturation`, `contrast`, `gamma`, and `blackFloor`.
- **Audio Band Matrix:** `audioReact`, `audioSubGain`, `audioMidGain`, `audioHighGain`, and `audioPump`.
- **Atmosphere & Rhythm:** `scanlineAmt`, `vignette`, `grainAmt`, `strobeSpeed`, and `pulseSharpness`.
- **Perspective & Camera Rig:** Smooth transitions between manual pad framing and the active Project Camera Rig (`iCamPos` / `iCamTar` / `iCamRoll` / `iCamFocal` + `#define useCamRigTool`).

##### Real-Time 3D Verlet Fiber & Strand Physics (`Physics` Tab)
Toggle on live physics right inside Procedural Lab to replace static analytic strands with a true simulated 3D bundle reacting in real time to forces, collisions, audio, and your pointer:
- **Architecture:** Zero-allocation TypeScript **Verlet solver** simulating up to **`20` strands × `28` nodes** in 3D, packed every frame into an **`RGBA32F` GPU data texture** (`NEAREST` + `texelFetch`) with position and per-node strain/energy in the alpha channel.
- **Physics Controls:**
  - `strandCount` (`4–20`) & `thickness` (`0.4–2.4`)
  - `tension` (`0.05–1.0` constraint stiffness & rest pull)
  - `damping` (`0.01–0.28` velocity decay)
  - `gravity` (`-1.5–1.5`) & `windTurbulence` (`0–2.0`)
  - `camCollisionRadius` (`0.15–1.8`) — strands wrap and deflect smoothly around the camera lens
  - `boundsSize` (`0.9–3.6`) & `bounce` (`0.0–0.9`) — colliding against scene bounds
  - `audioImpulse` (`0–2.0`) — bass and transients pluck the bundle physically
  - `showCollider` toggle, **`Pluck`** impulse trigger, **`Reset`** button, and live **pointer repulsion wake** right over the preview canvas
- **4 Anchor Pin Modes:** `ends` (suspended span), `left` (cantilever whip), `top` (hanging curtain), and `free_center` (radial 3D tether).
- **4 Modern Material Looks:** `glass_optics`, `monolith_tubes`, `chrome_silk`, and `plasma_whips`.
- **Clean Workbench Export Fallback:** When exporting a physics-enabled setup into the multi-pass Workbench, Procedural Lab automatically emits an analytic `fiber_bundle` fallback so the target Workbench project compiles cleanly with zero errors.

##### Decoupled FX Layers
Background polish is intentionally separated from the core shape generators so you can mix and match cleanly:
- Sky Backdrop & Floor Tint
- Sky Stars *(replacing retro sun/moon discs)*
- Horizon Stream
- Sparks Grid
- Sky Bokeh Discs
- **Streaking Flyers** *(explicitly off by default—opt in only when you want them)*

##### Inline Code Hooks + Full GLSL Editing
Procedural Lab bridges visual tweaking and raw GLSL coding without forcing an either/or choice:
- **`Code Hooks` Tab:** Three side-by-side `<GlslCodeMirrorEditor />` slots that execute **in tandem with every Designer slider**:
  1. **Pre-Main Helpers:** Define custom utility functions, noise helpers, or constants.
  2. **Coordinate / Time Warp Hook:** Transform `q` and `tFlow` before the shape evaluates.
  3. **Post / Additive Layer Hook:** Sculpt, grade, mask, or layer extra glow onto `col`.
  Includes an instant **ON/OFF A/B toggle**, **Clear All**, an **in-scope variable strip**, and one-click **`CUSTOM_GLSL_HOOK_SNIPPETS`**.
- **`Full GLSL` Tab:** Flip between **`Auto`** (live generated code updating as you move knobs) and **`Live Edit`** (hand-tuned shader code) with **Reset**, **Copy**, and quick snippets.

##### Shared Studio Audio & Full Workbench/Sequencer Sync
- **Bind Audio:** Bind the shared studio soundtrack directly into Procedural Lab with Mute toggle, live 4-band FFT meter, continuous `tFlow` playback, and per-band Audio Band Matrix shaping.
- **Camera Rig & Sequencer Parity:** Scrub bar with Camera Builder shot cut markers, Spacebar play/pause, live `iSync` evaluation, and one-click **`appendProceduralPassToWorkbench`** (with `ensureCameraRig` and `preserveSequencer` options so pushing a procedural pass never clobbers your existing edit).

---

### Suite 12: Optimize *(Refactoring, Conversion & Size Prep)*
Keep shaders clean, portable, and ready for tight byte budgets:
- **Original vs. Optimized Diff:** Inspect active code side by side against refactored drafts before committing a single line.
- **Cleanup & Extraction:** Deterministic and AI-assisted GLSL/WGSL cleanup, *BoB-ify* Shadertoy conversion, Common/Camera/Glitch extraction, and size squeezing.

### Suite 13: Exports *(Lower-Right Footer)*
Ship your production everywhere without hand-rewriting boilerplate:
- **Native C++ Runners:** `n42-Engine (C++ Runner)` (`Single-File .cpp`, `main.cpp`, `EmbeddedShaders.h`), `n42-runner Bare-Bone (Plain)`, `n42-runner 4k Engine`, and `n42-runner 64k Engine`.
- **Web & Browser Bundles:** `NullPack VFS Bundle`, `Standalone HTML5 Demo` *(with embedded `Font` atlas generation so typography overlays render offline)*, and `WebGPU HTML` / `TinyShade TS`.
- **Shadertoy & Raw Source:** `Shadertoy Multi-Pass` JSON, `Standalone Shadertoy (Clean)`, `Raw Shaders (GLSL / WGSL)`, and `TinyShade Conductor`.
- **Assets & Project Data:** `FragSound Audio WAV`, **Material 2D PBR Maps (`512 / 1024` Seamless + ORM PNG)**, `SDF Shape Scene`, `GNU Rocket XML`, `Animation Motion` (BVH, C/C++, Rust, GLSL, Binary, JSON), and full **Repository & Snapshot** JSON archives.

---

## 4. End-to-End Walkthrough Recipe: A Modern Audio-Reactive Production in 10 Minutes

Here is how all the pieces snap together in a real session:

1. **Seed the Project (`Starters`):** Launch a clean production starter (or paste an existing Shadertoy JSON export via **Import**) and drop your soundtrack into the global bar so every suite shares one audio clock.
2. **Analyze the Track (`FragSound` → `Sequencer`):** Run **Cooley-Tukey FFT Peak & POI** detection on your MP3 (or arrange a live **4k Tracker** / **Sointu VM** track and click **Sync → Rocket**). Sub drops, risers, and breakdowns appear automatically on the timeline.
3. **Author Non-SDF Hero Visuals (`Labs` → `Procedural Lab`):** Shrink the preview to **M (36%)**, filter by **Fibers & Tubes**, pick *Optical Fibers* with the ***Obsidian*** palette, and drag the **Visual Curve Editor** into an *S-Curve*. Toggle **FX Layers** to keep Sky Bokeh subtle and **Streaking Flyers** off.
4. **Add Real Physics & Custom Code (`Physics` + `Code Hooks`):** Open **Physics**, enable the 3D Verlet solver with `chrome_silk`, pin mode `ends`, raise `audioImpulse`, and move your pointer over the preview to watch the strands part smoothly around the collider sphere. Jump to **Code Hooks** and drop in a subtle radial vignette or domain ripple alongside your Designer knobs.
5. **Push to Workbench (`Workbench`):** Click to append the procedural pass straight into the main Workbench with **Camera Rig** and **Sequencer** preserved—then toggle **Simple Mode** off, pop out the **Detached Editor** on a second monitor, or point **VS Code** at the local watched folder for live `350ms` hot-reload.
6. **Direct the Camera (`Camera`):** Hit **Record Path** while the music plays, fly smoothly past the fibers with FreeCam, and press **Stop & Bake** to turn your performance into a clean Catmull-Rom spline shot.
7. **Lookdev & Mastering (`Materials` → `PostFX`):** If your multi-pass scene includes an SDF centerpiece, sculpt its surface on the **Shader Ball** (inspecting **`PBR / Nrm / Curv`** and rotating the HDRI with `Shift+Right-Drag`), then stack Karis bloom, halation, subtle grain, and ACES roll-off inside **PostFX** wired to Rocket curves.
8. **Remix with Live Feedback (`Mixer`):** Pop out the **Node Graph**, route your Workbench scene through **Audio FFT → Feedback Trail → Neon Edge → Soft Bloom**, preview at `640×360`, and click **Bind → Master Workbench** to flatten the feedback pass cleanly into your shader graph.
9. **Audit & Pacing Check (`Storyboard` + `Director`):** Open **Storyboard** in **Beat Grid** mode to inspect luminance and shot rhythm across the entire track, export a PNG contact sheet, and run **Director** to spot clipping or byte-budget hotspots.
10. **Ship (`Exports`):** Pick **Standalone HTML5 Demo**, **Shadertoy Multi-Pass JSON**, **n42-Engine C++ Runner**, or **Offline 1080p60 WebM/Video**—and save a pinned **Checkpoint** in the footer before calling it a wrap.

---

## 5. Screenshots

| Screenshot | Suite / View | Highlights |
| :--- | :--- | :--- |
| ![h1](/assets/h1.png) | **Camera Builder** | 3D orbit rig, live shader preview, shot list, and camera vs. sequencer alignment bar |
| ![h2](/assets/h2.png) | **Workbench (Hero)** | Multi-pass shader editor, symbol outline, pass tabs, and live viewport |
| ![h3](/assets/h3.png) | **Workbench (Simple Mode)** | Focused `BufferA.glsl` editing with `iChannel0–3` routing and Kaleidoscope Glasses preview |
| ![h4](/assets/h4.png) | **PostFX Rack** | Before/After split comparison, active FX stack, channel bindings, and `Temp_PostProcess.glsl` |
| ![h5](/assets/h5.png) | **Workbench Diagnostics** | Split A/B comparison, composition guides, cinema mattes, and pinned 4× loupe |
| ![c1](/assets/c1.png) | **Camera Builder (Multi-Shot)** | 6-shot camera list (`helix`, `orbit`, `beatcam`, `dolly`, `crane`), 3D orbit rig, live *Prism Reactor128* preview, and `Repeat 3×` alignment bar |
| ![c2](/assets/c2.png) | **Sequencer & Conductor** | Audio FFT ruler, shots & cuts, glitch FX clips, GNU Rocket sync curves, and live **TinyShade Cinematic Conductor** (`GLSL` / `Buffer Pass` / `C++.h` / `WGSL`) output |
| ![s1](/assets/s1.png) | **Workbench Source View** | `BufferA.glsl` editing alongside waveform strip and live frame telemetry |
| ![s2](/assets/s2.png) | **Workbench Overview** | Multi-pass timeline scrubber and footer persistence controls |
| ![s3](/assets/s3.png) | **Camera Rig & Path** | 3D orbit rig, `Record Path` action, and `Sync to Common` controls |
| ![s4](/assets/s4.png) | **FragSound Analyzer** | MP3 FFT peak/POI detection (16 POIs) and `Send 16 -> Sequencer` |
| ![s5](/assets/s5.png) | **Sequencer Timeline** | Glitch clips, FFT POI markers, and GNU Rocket curve integration |
| ![s6](/assets/s6.png) | **PostFX Split Sandbox** | Before/After comparison and `Temp_PostProcess.glsl` editing |
| ![s7](/assets/s7.png) | **Lights Rig** | Volumetric beam controls, World/Camera/Target attachment, and Audio React |
| ![s8](/assets/s8.png) | **Image.glsl Post** | Inline FXAA and dithering code sampling `BufferC` |
| ![s9](/assets/s9.png) | **SDF Model Designer** | CSG stack, symmetry, and deformation controls |
| ![s10](/assets/s10.png) | **FreeCam Capture** | Active keyframe recording with `Stop & Bake`, density toggles, and smoothing |

---

## 6. Credits & References

### BoB is built by
- **Dathor aka Bagzy**, **PCrush**, **Kaista**, **Gargamel**, **Arthur Tent**

---

### Snippets & Foundations
Built on the shoulders of generous demoscene engineers and open-source tools:
- **dathor**, **PCrush** & **Gargamel** — Various coding, snippets, and creation of the application merged into BoB.
- **mrange** — CC0 size-code snippets and glowmarching techniques ([mrange's CC0 shader snippets gist](https://gist.github.com/mrange/2dff1cfe69ecda11a9c061d6dcfc9e18))
- **Inigo Quilez (IQ)** — Signed distance functions, domain operations, and Shadertoy conventions
- **Mercury (`hg_sdf`)** — Modular SDF primitives and domain manipulation helpers
- **Dave Hoskins** — Hash and procedural noise functions
- **Veikko Sariola (`sointu`)** — Modular software synthesizer architecture ported to the browser

[![Apply for Access / Ask Questions on GitHub Discussions](https://img.shields.io/badge/GitHub%20Discussions-Join%20the%20Conversation-1f6feb?style=for-the-badge&logo=github)](https://github.com/MagnusThor/N42-About-Bob/discussions)