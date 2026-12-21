# Inside N42-BoB: A Complete Tour of Our Unified Browser Demoscene & Shader Studio

**Disclaimer**: We used AI to help polish and structure this post, and many parts of N42-BoB were built with "vibe coding" alongside years of hands-on demoscene, shader, and systems work.


*Draft outline & comprehensive feature walkthrough — Nullpunkt 42 / Demolished (`v1.3.11`)*

---

## Hook: Stopping the Context-Switch Tax

If you have ever built a real-time shader production, music visualizer, or demoscene intro, you already know the hard part usually isn't the math in `mainImage`. It's the glue between everything else.

Normally you bounce between half a dozen disconnected tools: a shader editor, a separate camera spline script, GNU Rocket for sync curves, a synth or tracker for audio, a video player for checking pacing, a folder of post-processing snippets, and manual copy-paste into C++ or HTML5 when it is time to ship.

**N42-BoB** pulls all of that into a single browser-based production studio. Born from years of standalone tools originally written across **WPF, C++, Rust, and TypeScript**—with demoscene roots going back to the C64 era—it runs equally well for a quick single-pass Shadertoy prototype or a full multi-pass, beat-synced demo with procedural audio, volumetric lighting, overlays, 3D rigs, and native export targets.

---

## Architecture, Backends & Everyday Workflow

Before diving into individual tabs, a few studio-wide systems tie the entire workspace together:

### Three Execution Backends
- **WebGL2 Multi-Pass GLSL:** Full Shadertoy-compatible pipeline supporting `Common_Dev`, `AudioAnalyzer`, `Buffer A–D`, `Volume`, `Conductor`, `Image`, and `Song` passes.
- **n42-Engine:** OpenGL-backed shader execution paired with a CPU sequencer, preserving full **Camera Builder**, **Director**, and **Camera Preview** editing parity.
- **WebGPU TinyShade WGSL:** Compute shaders, `rgba16float` storage textures, storage buffers, atomics, and vertex/instance/fragment pipelines. WebGL2-only suites hide cleanly when WebGPU mode is active, with a one-click **Switch to WebGL2** button in the top bar.

### Pop-Out Editors, PiP & Local VS Code Folder Sync
This is designed for real multi-monitor and IDE workflows—not just trapping you inside a single textarea:
- **Detached / Pop-Out Shader Editor:** Launches as a separate browser tab or window (`?mode=detached-editor`) synchronized live with the main Workbench over `BroadcastChannel`. Includes live-sync-on-type, follow-main-pass toggle, pass creation/reordering/deletion, `iChannel0–3` filter/wrap routing, 3D volume size and WebGPU storage/vertex/instance controls, inline parameter sliders/pads, byte-size budget badge, and live compile error/log streaming.
- **Picture-in-Picture (PiP) Live Preview:** Pop the rendered canvas into a floating OS-level PiP window so the shader keeps rendering while you inspect docs, edit in another monitor, or tweak external tools.
- **Local VS Code Folder Watch & Hot-Reload:** Pick a local folder via the browser's directory picker API (`showDirectoryPicker`), edit your `.glsl` / `.wgsl` files in **VS Code** (or any external editor), and N42-BoB polls for edits every `350ms` and hot-reloads automatically—and saves edits directly back into that watched folder.

### Persistence, Checkpoints, Repository & Team Shell
- **Streamlined Repository Modal:** Unified search, filter, and backup toolbar with clean project rows and storage quota readout.
- **Per-Project Checkpoints & Undo History:** Footer **Undo** button and **History** popover backed by IndexedDB snapshots (`manual` and automatic safety checkpoints taken before switching projects, restoring earlier versions, or previewing Director house styles). Includes pin/delete, redo, and changed-part summaries (`Shaders`, `Camera`, `Sequencer`, `PostFX`, `Lights`, `Audio`, `Overlays`, `SDF`, `Fractal`, `Markers`).
- **Global Bar & Utilities:** Shared MP3/audio quick-load, non-destructive **Field Manual** modal (`/manual.html`), **Settings**, **Safe Mode** startup flag, and optional authenticated 14-day team session (`LoginGate` + `TeamAccessModal`).
- **On-Demand Discipline:** Tabs start paused until you hit **Play**, rendering on demand while idle, and automatically pause audio and Free Cam when you switch tabs.

![Workbench overview with multi-pass timeline scrubber and footer persistence controls](/assets/s2.png)

### Starters, Start Wizard & Import
Opening **New Scene / Starters / Start Wizard** offers four clean tabs (**`Starters`**, **`Start Wizard`**, **`All Stages`**, and **`Import`**):
- **Curated Full Productions:** *Bio-Fractal GNU Starter* (2:00, 8 stages, 5 GNU Rocket curves), *Nullpunkt 42 Starter* (2:00, 5 cams, full stack), *D & D - Cuonjavaggi* (70s canonical reference), *Xenoflora Solitude*, *Audio Club Stage*, and *CamRig RGB Stage*.
- **Simple Shadertoy Quick-Launches:** *Plain ShaderToy Scene* (single `Image.glsl`), *ShaderToy Multi-Pass* (`BufferA` self-feedback + `Image`), *Simple SDF + FXAA* (soft shadows, AO, FXAA & ACES), and a compact *ShaderToy Size-Code* starter (`O/C` style).
- **Shadertoy Import:** Paste full Shadertoy JSON exports or raw `mainImage(...)` code with automatic ES 3.00 syntax repair and channel wiring.

---

## Complete Tab-by-Tab Feature Overview

### 1. Workbench *(Multi-Pass Shader Editor & Live Viewport)*
The central live-coding and preview workspace:
- **Full Pass Graph Management:** Edit, reorder, configure, and bind channels (`iChannel0–3`, filter/wrap, `Volume` depth slices, WebGPU compute/storage/vertex/instance specs) across GLSL and WGSL stages.
- **Inline Controls & Mini Vector Pads:** Comment annotations (`/*min..max*/`, `/*int*/`, `/*toggle*/`, `/*color*/`, `/*xyz*/`, `/*cam*/`) generate live sliders, color pickers, switches, and 3D XYZ/camera drag pads right beside the code.
- **Shader Coder Toolbar:** Symbol outline with jump-to-line (current file + `Common`), shader inspector, minifier, byte-size budget readout (`4 KB` / `16 KB` / `64 KB`), and a searchable **Snippets** library featuring *Dathor's Demoscene Toolkit*, *IQ SDF & Domain Ops*, *Mercury (`hg_sdf`)*, *Dave Hoskins Hashes*, *Sync Curves*, *Studio Hooks*, *Inline Controls*, and *mrange's CC0 Snippets*.
- **Viewport Diagnostics & Capture:** **Free Cam** (`WASD` + mouse), **Inspect Loupe** (magnified zoom + crisp pixel mode + lock), **Pixel Probe** (live RGBA, f32 HDR values & NaN check), Rule-of-Thirds & cinema aspect guides, virtual clock scrubbing (with or without audio), and **Live WebM / Offline 1080p60 Recording**.
- **Contact Sheet & Beat-Grid Storyboard (`Storyboard`):** Deterministically samples frames from the live preview engine (WebGL2, n42-Engine, or WebGPU) in **Shots** (`Mid` or `In/Mid/Out`), **Beat Grid** (every `4/8/16/32` beats), or **Even** timeline (`6–24` frames) mode. Displays timecode, beat, shot label, mean luminance, and RMS contrast (highlighting dark frames), supports click-to-seek on any tile, and exports a labeled **PNG contact sheet**.

![Workbench source view editing BufferA.glsl alongside the waveform strip and live frame telemetry](/assets/s1.png)

### 2. Camera *(Camera Builder & Interactive Keyframe Recorder)*
Visual 3D camera direction synced directly to your shader:
- **8 Shot Types:** `orbit`, `dolly`, `spline`, `crane`, `lissajous`, `static`, `helix`, and `beatcam`, with easing curves and dual beat/seconds timing.
- **Look-At Tracking Modes:** `native` (shot default), `path` (independent target spline/polyline), `circle` (orbiting look target), and `ahead` (velocity look-ahead).
- **Split 3D Rail + Live Shader Preview:** Orbit around the full 3D camera rail while watching the real shader output side by side; choose **Repeat** or **Hold Last** sequence overflow behavior.
- **FreeCam Navigate in Preview:** Fly inside the Camera View to place any position or aim handle directly, with handle picker, Look At focus, and keyboard commit (`Enter` / `Shift+Enter`).
- **Interactive Camera Keyframe Recorder (`Record Path`):** Hit **Record Path**, fly live through your scene with optional auto-play synced to the music, pick **New Shot** or **Replace**, target keyframe count (`8` / `12` / `16`), and smoothing, then hit **Stop & Bake** to prune jitter, smooth motion, simplify the flight, and bake a Catmull-Rom spline shot with full undo support.
- **Guided Helpers:** **Camera Wizard**, **Director Suggestions**, **Presets** browser, and inspectable **GLSL Code** tab (`setCamera` / `setCameraFocal`).

![Camera Builder showing the 3D orbit rig, Record Path button, and Sync to Common controls](/assets/s3.png)

![Active FreeCam capture in Camera Builder with Stop & Bake, keyframe count toggles, and Smooth ON](/assets/s10.png)

### 3. Sequencer *(Timeline, GNU Rocket Sync Curves & Conductor)*
BPM-locked arrangement and modulation hub:
- **Multi-Track Arrangement:** Timeline cues, transitions, glitch clips, camera-cut alignment, and FFT Point-of-Interest markers synced to beat and exact `m:ss.ms` time.
- **GNU Rocket Sync Curves:** Create `Step`, `Linear`, and `Smooth` automation tracks with beat snap (`Off`, `1/4b`, `1/2b`, `1b`), editable beat/value tables, one-click curve boilerplates, interactive **GNU Rocket Guide**, **Rocket XML export**, and automatic injection of `n42EvalSyncTime(...)` / `n42EvalSyncBeat(...)` into `Common_Dev.glsl` / `Common_Dev.wgsl`.
- **Conductor Pass Generation:** Push compact `Conductor.glsl` / WGSL timeline state tables directly into your shader pipeline.

![Sequencer timeline with glitch clips, FFT POI markers, and GNU Rocket sync curve integration](/assets/s5.png)

### 4. Mixer *(Scene Mixer · Alpha)*
Multi-scene live compositor and timeline arranger:
- **Multiple Concurrent Scenes:** Load `1..N` independent shader programs (from Active Editor, Built-in Presets, Saved Library, or `.json`/`.glsl` imports) with on-demand compilation.
- **Two Mixing Modes:** Beat-snapped **Timeline Cue Mode** for arranged demos, or **Live A/B Crossfader Deck** for live performance switching.
- **Master Bind:** Click **Bind → Master Workbench** to flatten your multi-scene arrangement into a unified Shadertoy-compatible project.

### 5. Lights *(Light Rig)*
Dedicated multi-light and volumetric atmosphere designer:
- **Light Types:** Point, spot, directional, and tube lights with volumetric raymarched scattering.
- **Attachment & Animation:** Attach lights to **World**, **Camera**, or **Target**, animate with `static`, `orbit`, `hover`, or `sweep` motion, and modulate intensity/color via GNU Rocket curves.
- **Interactive 3D Viewport:** Preview on built-in stages or your **Current Scene** with direct 3D viewport drag gizmos, Inspector panel, and `Common_Dev.glsl` **GLSL** output (`n42ShadeLights`, `n42TraceVolumetricLights`).

![Lights rig editor with volumetric beam controls, World/Camera/Target attachment, and Audio React](/assets/s7.png)

### 6. Overlays *(Title, Intro & Credits Sequencer)*
Non-destructive typography and motion-graphics pass:
- **Dedicated `OverlayBuf` Pass:** Renders layered text elements over your live scene using either the `512×512` Shadertoy `Font` texture or zero-channel `Embedded 5×7` bitmap font.
- **Motion & Styling:** 12 reveal animations, 7 easing curves, outlines, `iFreqs` beat pulse, optional cinema bars, interactive timeline drag/trim handles, and a 10-preset Intro Library.

### 7. Materials *(Materials Studio)*
Interactive 3D PBR and procedural surface designer (GLSL & WGSL):
- **Real-Time Preview Controls:** Still-by-default orbit/pan/zoom viewport with Animate and Turntable toggles across selectable preview shapes (*Sphere*, *Beveled Box*, *Hollow Box*, *Torus*, *Custom SDF/Mesh*).
- **Presets & Dual Export:** 16 curated presets (*Glass/Refract*, *Metal*, *Fresnel*, *Surface/Organic*), **Controls** and **Code** tabs, exporting either compact inline functions or full N42 material structs (`n42EvalMaterial`, `n42ShadeMaterialWithLights`).

### 8. PostFX *(PostProcess Lab)*
Non-destructive, stack-based mastering rack for GLSL and WGSL:
- **Modular Effects Stack:** FXAA, Chromatic Aberration, Exposure/Contrast/Color Grade, ACES Filmic tonemapping, Karis-average bloom, anamorphic streaks, halation, CRT/VHS lenses, vignette, film grain, and cinema letterbox.
- **Safe Scene Promotion:** Automatically promotes single-pass `Image` scenes to a scene buffer when needed so your base shader stays clean and editable.
- **Sync-Ready:** Every slot supports **GNU Rocket Sync Curve** modulation.

![PostFX split-screen Before/After comparison and Temp_PostProcess.glsl sandbox](/assets/s6.png)

![Inline FXAA and dithering code in Image.glsl sampling BufferC](/assets/s8.png)

### 9. FragSound *(Procedural Synth, Tracker, Sointu VM & Audio Analyzer)*
Complete audio studio built directly into the timeline:
- **Layer Arranger:** Multi-track procedural `Song.glsl` (`mainSound`) composer with sample-locked sync to the visual clock.
- **4k Tracker:** Pattern-based tracker workflow for tight, compact demoscene synth arrangements.
- **Sointu VM:** Modular software synthesizer running and rendering right inside the browser.
- **MP3 / External Audio Mode:** Drop in external tracks and run **Cooley-Tukey FFT Peak & POI** analysis to detect Sub Drops, Tension Risers, Perc Snaps, Breakdowns, and Harmonic Shifts for driving visuals and sequencer cues.

![FragSound MP3 / Audio analyzer showing 16 detected POIs and Send 16 -> Sequencer](/assets/s4.png)

### 10. Director *(Live Scene Criticism, Scene Vision, AudioAnalyzer & Profiler)*
Technical and artistic co-director tools:
- **Live Composition Critique:** Rule-of-Thirds overlays, luminance/clipping checks, contrast pacing, and quick direction suggestions.
- **Multi-Frame Scene Vision:** Automated frame-set audits across your timeline.
- **Pass Profiler & Byte Budget Audit:** Per-pass timing and `4 KB` / `64 KB` size breakdowns.
- **AudioAnalyzer Builder:** Generates ping-pong FFT audio analysis passes feeding shader visuals.
- **House-Style Previews:** Preview and apply visual look adjustments safely, with automatic pre-preview checkpoints so you can always revert.

### 11. 3D Lab *(Alpha — Three Unified Sub-Tools)*
A dedicated 3D asset and geometry workspace with three modes:
- **Pose & Motion Rig:** 19-joint skeletal mocap with `VideoTrackerPanel`, motion conditioning (smoothing, ground-floor, root-centering, stride, trim, quantization), articulated 3D viewport, and dedicated **Export Studio** modal (BVH, C/C++ Header, Rust, GLSL Low-Poly, Binary Blob, JSON).
- **SDF Model Designer:** CSG primitive builder with smooth boolean ops, Mirror X, `.OBJ`/`.STL`/`.GLB` → SDF conversion, direct raymarch picking & viewport dragging, and **Shape / Motion / GLSL** inspector tabs.
- **Fractal DE Lab:** 20 Ingo starters, editable custom `de(vec3 p)` distance estimators, Free Cam + Project Camera Rig integration, **Params / Merge / GLSL** tabs, and RGBA16F merge support.

![3D Lab SDF Model Designer with CSG stack, symmetry, and deformation controls](/assets/s9.png)

### 12. Optimize *(Refactoring, Conversion & Size Prep)*
Prepare working shaders for cleaner code or tight release budgets:
- **Original vs. Optimized Draft View:** Compare active shaders side by side against refactored drafts before applying.
- **Cleanup & Extraction:** Deterministic and AI-assisted GLSL/WGSL cleanup, *BoB-ify* Shadertoy conversion, Common/Camera/Glitch extraction, and size squeezing.

### 13. Exports *(Lower-Right Footer)*
Package your production for browser, Shadertoy, native C++, or video delivery:
- **Native C++ Runners:** `n42-Engine (C++ Runner)` (`Single-File .cpp`, `main.cpp`, `EmbeddedShaders.h`), `n42-runner Bare-Bone (Plain)`, `n42-runner 4k Engine`, and `n42-runner 64k Engine`.
- **Web & Browser Bundles:** `NullPack VFS Bundle`, `Standalone HTML5 Demo`, and `WebGPU HTML` / `TinyShade TS`.
- **Shadertoy & Raw Source:** `Shadertoy Multi-Pass` JSON, `Standalone Shadertoy (Clean)`, `Raw Shaders (GLSL / WGSL)`, and `TinyShade Conductor`.
- **Assets & Data:** `FragSound Audio WAV`, `SDF Shape Scene`, `GNU Rocket XML`, `Animation Motion` (BVH, C/C++ Header, Rust, GLSL Low-Poly, Binary Blob, JSON), and full **Repository & Snapshot** JSON archives.

---

## Credits & References

### BoB is build by
- **dathor**, **PCrush**, **Kaista**, **Gargamel**, **Arthur Tent**, and **Panta**

---

### Snippets
- **dathorÄÄ - Varios of snippets, 
- **mrange** — CC0 size-code snippets and glowmarching techniques ([mrange's CC0 shader snippets gist](https://gist.github.com/mrange/2dff1cfe69ecda11a9c061d6dcfc9e18)).
- **Inigo Quilez (IQ)** — Signed distance functions, domain operations, and Shadertoy conventions.
- **Mercury (`hg_sdf`)** — Modular SDF primitives and domain manipulation helpers.
- **Dave Hoskins** — Hash and procedural noise functions.

