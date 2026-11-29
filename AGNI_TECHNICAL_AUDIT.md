# AGNI — Technical Audit (`karhutla-cube-main`)

**Audit Date:** November 29, 2026  
**Target Transformation:** **AGNI.** — *Where Nature Meets Interaction.*  
**Creator:** Kunal Sengar (Creative Developer & AI Engineer)  
**Audited Repository:** `/Users/kunalsengar/Documents/Agni`  
**Environment Status:** macOS (`Python 3.15.2` system binary; **TouchDesigner is not installed** on this machine; `toeexpand`/`toecollapse` CLI tools unavailable; not a Git repository).

---

## 1. Executive Summary & Binary `.toe` Limitation

`karhutla-cube-main` is a real-time interactive 3D installation built in TouchDesigner using `MediaPipe for TouchDesigner` for dual-hand webcam tracking, Python scripts for gesture state and transition orchestration, and glTF/OBJ 3D assets for four environmental storytelling scenes.

### Critical `.toe` Inspection & Synchronization Findings

1. **Binary `.toe` Inspection Limitation:**
   - `karhutla-cube.toe` (`306,778` bytes) begins with header bytes `31 30 00 04 ae 50 ...` and exhibits a Shannon entropy of **`7.9993` bits/byte** (out of `8.0`), with `0` valid `zlib` streams and no readable ASCII operator definitions.
   - Because TouchDesigner is not installed on this workstation (and `toeexpand` / `toecollapse` are absent), the internal `.toe` operator network, node parameters, GLSL shaders, particle forces, materials, camera rig, lighting, `recorder` configuration, `MediaPipe` component settings, and `over4` compositing graph **cannot be inspected or modified programmatically** with available filesystem/Python tools.
   - **Rule Compliance:** No TouchDesigner node connections or internal parameter values are guessed or fabricated in this audit; this document strictly separates **directly observed behavior** (from `python/*.py`, `README.md`, and `models/*`) from **uninspectable `.toe` internals**.

2. **How `.toe` and `python/*.py` Are Synchronized:**
   - `README.md` explicitly documents: *"The Python logic lives inside the `.toe` file. Readable copies are in `python/`."*
   - Inspecting all four scripts in `python/` shows **no external module import shim or TouchDesigner `syncfile` reference** in the code itself.
   - **Implication:** Editing `python/*.py` on disk **does NOT automatically update** the Python scripts running inside `karhutla-cube.toe`. To synchronize updates, the DAT operators inside the `.toe` file must either be configured in TouchDesigner to load/sync from external `.py` files (via each DAT's `File` + `Sync to File` parameters, or an external module loader) or manually updated inside TouchDesigner IDE.

---

## 2. File Inventory

| Path | Size | Format / Stats | Role in Current Project |
|---|---|---|---|
| `karhutla-cube.toe` | `306,778` B | Binary TouchDesigner project (high entropy `7.9993` b/B) | Master executable TouchDesigner network containing embedded Python DATs, scene geometries, materials, fire/smoke/ash effects, particle systems, and compositing. |
| `README.md` | `2,527` B | Markdown (`52` lines) | Setup guide, control reference, and third-party attribution for `karhutla-cube`. |
| `python/hand_gestures.py` | `4,306` B | Python (`125` lines) | Readable copy of `/project1/handexec` (`onFrameStart`): L-pose detection, cube position/scale/tilt calculation, reset timer, skeleton & recorder cook triggers. |
| `python/fist_state_machine.py` | `1,769` B | Python (`45` lines) | Readable copy of `/project1/fistsm` (`onFrameStart`): debounced fist close/open state machine using `fistmax` CHOP + landmark curl fallback. |
| `python/hand_skeleton.py` | `1,404` B | Python (`33` lines) | Readable copy of `/project1/skel/bones` (`onCook`): Script SOP drawing 21 landmarks as 6 polylines for the non-cube hand. |
| `python/transitions.py` | `5,277` B | Python (`169` lines) | Readable copy of `/project1/trmod`: scene progression (`0..3`), `k(scenes)`/`vis(scenes)` blend curves, `burst_a/b/c` shatter & `form` reconstruction triggers, color morphing (`pcol`), and stacked overrides. |
| `models/forest2.glb` | `4,954,448` B | glTF 2.0 binary (`160` nodes, `96` meshes, `52,480` verts, `18,153` tris, `9` materials, `2` PNG textures, `0` animations) | Primary 3D forest environment rendered inside the cube for scenes 0–2 (`Low poly forest` by `konstaintin`, Sketchfab-12.66.0). |
| `models/forest2_shape.obj` | `685,811` B | ASCII Wavefront OBJ (`10,644` verts, `18,153` faces, `0` normals, `0` UVs, `# trimesh`) | Particle shape target/source mesh for scenes 0–2. |
| `models/ape.glb` | `44,172` B | glTF 2.0 binary (`1` node `Geo_Ape`, `1` mesh, `1,196` verts, `628` tris, `1` material `lambert2SG`, `1` PNG texture `Tex_Ape`, `0` animations) | Wildlife final scene (Scene 04: mother & baby orangutan; generated via `obj2gltf`). |
| `models/ape_shape.obj` | `20,541` B | ASCII Wavefront OBJ (`324` verts, `628` faces, `0` normals, `0` UVs, `# trimesh`) | Particle shape target/source mesh for Scene 04 (`ape`). |

### Missing External Directories Expected at Runtime
- `toxes/` — Not present in repository; `README.md` requires downloading `release.zip` from `torinmb/mediapipe-touchdesigner` and placing `toxes/` in the project root.
- `recordings/` — Not present in repository; `README.md` indicates `recorder` outputs ProRes `.mov` captures here.

---

## 3. Existing Architecture

### 3.1 Observed TouchDesigner Operator Contract

Every operator path, parameter, and channel directly referenced across `python/*.py` and `README.md` is documented below:

| Operator Path | Observed Usage & Type Contract | Referenced In |
|---|---|---|
| `/project1/handexec` | Execute DAT running `onFrameStart(frame)`; stores `l_hand`, `l_cnt`, `was_show`, `off_since`; exposes `_pt`, `_d`, `_right_hand` via `.module`. | `hand_gestures.py`, `fist_state_machine.py:8`, `hand_skeleton.py:12` |
| `/project1/fistsm` | Execute DAT running `onFrameStart(frame)`; stores `state` (`'open'` / `'closed'`), `cnt`, `last`. | `fist_state_machine.py`, `hand_gestures.py:119` |
| `/project1/trmod` | Text DAT Python module; provides `begin()`, `finish()`, `go()`, `k(scenes)`, `vis(scenes)`, `pcol(i, c)`, `_clear()`, `DUR`, `SPLIT`. | `transitions.py`, `hand_gestures.py:113,122`, `fist_state_machine.py:35` |
| `/project1/skel/bones` | Script SOP running `onCook(scriptOp)`; force-cooked every frame by `handexec`. | `hand_skeleton.py`, `hand_gestures.py:59` |
| `/project1/null9` | CHOP exposing MediaPipe landmark channels `<h>:<landmark>:x`, `<h>:<landmark>:y`, `<h>:Rightness`, `<h>:Leftness` for `h in ('h1', 'h2')`. | `hand_gestures.py:63`, `fist_state_machine.py:9`, `hand_skeleton.py:11` |
| `/project1/hand_tracking/helpers` | CHOP/COMP exposing `h1:hand_active` and `h2:hand_active` boolean/float flags (`>= 0.5`). | `hand_gestures.py:64`, `fist_state_machine.py:9`, `hand_skeleton.py:11` |
| `/project1/cubectl` | CHOP storing raw cube transform controls: `value0` (X), `value1` (Y), `value2` (scale), `value3` / `['show']` (`0`/`1`), `value4` (Z-roll tilt in `[-30, 30]`). | `hand_gestures.py:65,94-100`, `hand_skeleton.py:14` |
| `/project1/cubefilt` | Filtered cube control CHOP read via `['show'].eval()` to gate fist detection (`>= 0.3`). | `fist_state_machine.py:30` |
| `/project1/fistmax` | CHOP exposing MediaPipe fist confidence channel `[0]` (combined via `max()` with landmark curl fallback). | `fist_state_machine.py:33` |
| `/project1/scene` | CHOP storing active scene index in `par.value0` and channel `['v']` (`0..3`, or `-1` during shatter-to-open gap). | `hand_gestures.py:118`, `transitions.py:22,53,67` |
| `/project1/trans` | CHOP storing transition `start` (`par.value0` / `['start']` in `absTime.seconds`) and `prev` (`par.value1` / `['prev']`, `-1` or `0..3`). | `hand_gestures.py:115-117`, `transitions.py:8,23,58,71,149` |
| `/project1/burst_a`, `burst_b`, `burst_c` | 3 particle-shatter containers, each containing `shape` (File In SOP), `shapex` (Transform SOP), `particle1` (Particle SOP with `resetpulse`, `birthcount`, `birthpulse`), and materials `/project1/burst_{a,b,c}_mat`. | `transitions.py:5,37-49,92-103,127-130,157-164` |
| `/project1/form` | Reconstruction particle container with `shape`, `shapex`, `pform` (Particle SOP with `resetpulse`, `birthpulse`), and materials `/project1/form_mat`, `/project1/form2_mat`. | `transitions.py:107-118,122-124,140-144` |
| `/project1/recorder` | Recording operator with `par.record`; force-cooked on frame start when active. | `hand_gestures.py:60-62`, `README.md:35` |
| `MediaPipe` & `over4` | Referenced in `README.md`: MediaPipe COMP ("Detect hands" enabled) and `over4` output viewer TOP. | `README.md:32-35` |

### 3.2 Uninspectable `.toe` Subsystems (Cannot Be Verified Without TouchDesigner)

The following components reside exclusively inside `karhutla-cube.toe` and **cannot be inspected** without TouchDesigner:
- Internal node layout of `/project1/hand_tracking` and MediaPipe `.tox` version/settings (mirroring, smoothing, max hands, confidence thresholds).
- Exact inputs to `/project1/fistmax` (whether it checks both hands or excludes the L-pose hand).
- `/project1/cubefilt` filter type/lag duration and how `cubectl` channels drive the wireframe cube and scene parent transforms.
- Camera lens/FOV/depth setup, PBR/Phong lighting, environment map, and rendering TOPs feeding `over4`.
- Particle simulation physics inside `burst_a/b/c` and `form` (turbulence, forces, drag, lifespan, point sprites/instancing, glow/post-processing).
- Scene-specific visual effects (fire, volumetric/2D smoke, rising ash, burnt material overrides on `forest2.glb` across scenes 0, 1, and 2).
- `recorder` codec/path configuration and UI text overlays (if any).

### 3.3 Data & Control Flow (Observed)

```
Webcam -> [MediaPipe COMP (toxes/)]
             |-> /project1/null9 (x, y, Rightness, Leftness per landmark h1/h2)
             |-> /project1/hand_tracking/helpers (h1/h2 hand_active)
             |-> /project1/fistmax (gesture model fist score)
                    |
                    v
      /project1/handexec (onFrameStart)
        |-- Cooks /project1/skel/bones (draws skeleton of non-L hand)
        |-- Cooks /project1/recorder (when par.record is active)
        |-- Detects L-pose on h1/h2 -> writes /project1/cubectl (x, y, scale, show, roll)
        |-- Calls _reset_check(show) -> clears particles on L drop; resets to scene 0 after 0.5s gone
                    |
                    v
      /project1/fistsm (onFrameStart)
        |-- Gated by /project1/cubefilt['show'] >= 0.3
        |-- Combines max(fistmax[0], _landmark_fist())
        |-- Open -> Closed (3 frames > 0.45, 0.6s cooldown): trmod.begin() -> burst 3x24,000 particles
        |-- Closed -> Open (4 frames < 0.25): trmod.finish() -> form next scene (0->1->2->3->0)
```

---

## 4. Technical Dependencies

| Dependency | Version / Details Observed | Status in Repo |
|---|---|---|
| **TouchDesigner** | Derivative TouchDesigner (build version stored inside binary `.toe`, unreadable without TD). Non-Commercial license supported per `README.md`. | **Required external runtime** (not installed on current system). |
| **MediaPipe for TouchDesigner** | By Torin Blankensmith (`github.com/torinmb/mediapipe-touchdesigner`). Expects `toxes/` folder in repo root; "Detect hands" mode enabled. | **Missing** (`toxes/` not bundled; must be installed separately). |
| **Python (TD Embedded)** | Standard library (`math`, `time`) + TouchDesigner API (`op`, `me`, `absTime`, `project`, `run`, `ParMode`). | Scripts exist in `python/` and embedded in `.toe`. |
| **3D Assets & OBJ Generator** | `forest2.glb` (`Sketchfab-12.66.0`), `ape.glb` (`obj2gltf`), `*_shape.obj` (exported via `trimesh`). | Included in `models/`. |
| **Hardware** | Webcam (color video feed) + GPU supporting TouchDesigner 3D rendering and 72k particle simulation. | External hardware required for live verification. |

---

## 5. Existing Functionality

1. **Two-Hand Gesture Tracking (`hand_gestures.py`, `fist_state_machine.py`):**
   - **Cube Control (L-Pose):** Scans `h1` and `h2` for an active hand with index finger extended (`tip_dist > pip_dist * 1.12`), middle/ring/pinky curled, and thumb abducted (`d(thumb_tip, index_mcp) > 0.55 * palm`). Requires `4` consecutive frames (`L_HOLD_FRAMES`) and thumb-index distance `>= 0.06` (`MIN_SPREAD`) to open the cube.
   - **Cube Spatial Mapping:** Midpoint of thumb tip and index tip drives X `(mx - 0.5) * 4.1` and Y `(0.5 - my) * 2.3`. Thumb–index distance scales the cube (`dist * 4.1 * 1.35`). Thumb–index angle tilts the cube roll `-(ang - 45) * 0.5` clamped to `±30°`.
   - **Auto-Reset:** Dropping the L-pose for `>= 0.5s` (`RESET_AFTER`) resets `scene` to `0`, clears burst particles, and resets `fistsm` state to `'open'`.
   - **Fist State Machine:** When `cubefilt['show'] >= 0.3`, evaluates `max(fistmax[0], _landmark_fist())`. Requires `3` frames `> 0.45` (plus `0.6s` cooldown) to trigger `trmod.begin()`, and `4` frames `< 0.25` to trigger `trmod.finish()`.
2. **Non-L Hand Skeleton (`hand_skeleton.py`):**
   - Constructs 21 landmark points in 2D (`z = 0`) connected into 6 open polylines (5 finger chains + 4-knuckle palm bridge), suppressing the hand currently assigned to `l_hand` while `cubectl['show'] > 0.5`.
3. **Narrative Scene Progression & Transitions (`transitions.py`):**
   - **Four Scenes (`N_SCENES = 4`):** `0` (Healthy Forest), `1` (Burning Forest), `2` (Burnt Forest), `3` (Mother & Baby Orangutan), looping back to `0`.
   - **Geometry Scaling to Unit Cube:**
     - `forest2_shape.obj` (`bbox` size `9.87 × 5.70 × 10.02`, center `[1.425, 3.357, 0.119]`) scaled by `0.095` and offset `(-1.425*0.095, -0.3192, -0.12*0.095)` centers tightly inside a `~0.94` unit volume.
     - `ape_shape.obj` (`bbox` size `29.11 × 49.02 × 77.89`, center `[0.0, 0.300, 0.0]`) scaled by `0.012`, offset `(0, -0.0036, 0)`, and rotated `ry = -90°` centers within `~0.93` unit width.
   - **Shatter (`begin()`):** Sets `scene = -1`, stores `from_scene` and `pending`, spawns `24,000` particles per container (`72,000` total across `burst_a/b/c`), morphs particle RGB over `MORPH_TIME = 1.1s`, and eases out the outgoing 3D model over `DUR * SPLIT = 0.552s`.
   - **Reconstruct (`finish()`):** Sets `scene = nxt`, resets `burst_a/b/c`, pulses `form/pform`, updates `form_mat`/`form2_mat` colors, and brings in the incoming 3D model over `DUR * (1 - SPLIT) = 0.648s` using overshoot easing `_back()`.
4. **Recording:** Force-cooks `/project1/recorder` per frame when `recorder.par.record` is enabled.

---

## 6. Current Limitations

### 6.1 Gesture & State-Machine Limitations
1. **Zero Drop-Debounce & Immediate Particle Wipe on 1-Frame L Flicker (`hand_gestures.py:84-88, 120-123`):**
   - `L_HOLD_FRAMES = 4` debounces cube *opening*, but there is **no exit grace period**. A single dropped/misclassified MediaPipe frame sets `show = 0` immediately and executes `M2._clear()`, abruptly deleting all active shatter particles even when the L-pose was only lost for `< 0.5s`.
   - If L recovers within `0.5s`, `fistsm` remains `'closed'` while burst particles are gone; opening the fist then transitions without particles.
2. **Stale `l_hand` Storage & Asymmetric Hand Assignment (`hand_gestures.py:21-39, 76-77`, `fist_state_machine.py:10-26`):**
   - `me.store('l_hand', h)` is never cleared when `h` becomes `None`.
   - `hand_gestures.py` allows **either** hand to make the L (`_ANY_HAND_L`), whereas `_right_hand_label()` relies on `Rightness`/`Leftness` with `SWAP_HANDS = True`. If `l_hand` was never stored or stays stale, `_landmark_fist()` can skip the wrong hand.
   - `_landmark_fist()` returns immediately on the first non-`right` active hand in `('h1', 'h2')` rather than evaluating all candidate non-L hands cleanly.
3. **Potential `fistmax` Cross-Hand Interference (`fist_state_machine.py:33`):**
   - `v = max(op('/project1/fistmax')[0].eval(), _landmark_fist())`. If `/project1/fistmax` inside `.toe` computes the maximum MediaPipe `Closed_Fist` probability across *both* hands without excluding the L-pose hand, curling fingers on the L-pose hand could falsely push `fistmax` above `0.45`. *(Exact wiring inside `.toe` unverified.)*
4. **2D-Only L-Pose Check Without Angle Verification (`hand_gestures.py:41-56`):**
   - `_is_L` evaluates wrist-to-tip vs. wrist-to-pip distances solely in 2D image space. Tilting a partially closed hand toward the camera causes foreshortening that can pass the `1.12` ratio without forming a genuine L angle between thumb and index vectors.
5. **Right-Hand Bias in Cube Tilt (`hand_gestures.py:97-98`):**
   - `-(ang - 45) * 0.5` assumes the thumb points right/down and index points up (`~45°`). Making an L-pose with the *other* hand mirrors the angle (`~-45°`), driving `-( -45 - 45 ) * 0.5 = +45°` directly against the `+30°` clamp.
6. **Hardcoded `16:9` Projection & Opposite Y-Sign (`hand_gestures.py:3, 94-96`, `hand_skeleton.py:25`):**
   - Viewport scaling uses hardcoded constants (`ASPECT = 16 / 9`, `4.1`, `2.3`). `hand_gestures.py` uses `(0.5 - my) * 2.3` while `hand_skeleton.py` uses `(y - 0.5) * 2.3`, which can misalign skeleton coordinates if camera/SOP spaces change.

### 6.2 Particle & Visual Limitations
7. **Hard Discontinuity Between Shatter and Reconstruction (`transitions.py:75-76`):**
   - `finish()` pulses `form/pform` and immediately calls `_clear()` on `burst_a/b/c` in the same frame. Instead of shattered particles smoothly coalescing into the next environment, the `72,000` burst particles abruptly disappear while a separate `form` particle group spawns.
8. **33× Vertex Density Gap for `ape_shape.obj` (`models/ape_shape.obj` vs. `models/forest2_shape.obj`):**
   - `forest2_shape.obj` provides `10,644` vertices, whereas `ape_shape.obj` provides only `324` vertices (`628` faces). Vertex-based particle emission/attraction onto `ape_shape.obj` is severely under-sampled compared to the forest scenes, risking sparse or clustered silhouette reconstruction.
9. **Overshoot Pop on Model Reveal (`transitions.py:15-19, 29`):**
   - `_back()` applies `c1 = 1.70158` back-out easing on scene scale/blend `k(scenes)`, producing a toy-like bouncy overshoot rather than a weighted, documentary-grade organic reveal.
10. **Stacked Monkey-Patching in `transitions.py` (`transitions.py:92-169`):**
    - `_form`, `_shape`, and `begin` are redefined/wrapped multiple times in sequence (`_orig_form`, `_orig_form2`, `_orig_shape`, `_orig_shape2`, `_orig_begin`), executing dead code (e.g., setting `ry = 90` then overwriting `-90`; setting static RGB then overwriting with `pcol()` expressions).

### 6.3 Reliability, Error Handling & Branding Limitations
11. **Minimal Fault Tolerance:**
    - `hand_gestures.py`, `fist_state_machine.py`, and `transitions.py` assume `/project1/null9`, `hand_tracking/helpers`, `cubefilt`, `fistmax`, `cubectl`, `scene`, `trans`, `trmod`, and `fistsm` exist and return valid channels on every frame. Missing `toxes/`, uninitialized webcam, or null operator references will raise unhandled Python exceptions inside TouchDesigner.
12. **Original Branding & License Verification Gaps:**
    - Project filenames, README, and narrative context use `karhutla-cube` branding rather than `AGNI.`.
    - `models/forest2.glb` embeds full `CC-BY-4.0` attribution in glTF `asset.extras`, whereas `models/ape.glb` omits author/license fields in its glTF metadata (`README.md` credits *"Ape" by Poly by Google, CC BY* — exact CC BY version URL should be documented and verified).

---

## 7. Potential Improvements

1. **Identity & Presentation (AGNI.):** Establish minimal obsidian/charcoal/forest-green/ember-amber visual system, bespoke wordmark/title card/stage indicators (`01`–`04`), and complete attribution preserving original creators.
2. **Unified & Fault-Tolerant Python Architecture (`python/`):**
   - Consolidate monkey-patched logic in `transitions.py` into clean, readable functions.
   - Add defensive operator/channel lookup helpers (`safe_op`, `safe_eval`) and graceful degraded states (no webcam, missing `toxes/`, single-hand tracking, tracking dropout).
   - Introduce explicit TouchDesigner `File` / `Sync to File` DAT binding inside the `.toe` working copy so `python/*.py` acts as the single source of truth.
3. **Gesture & Interaction Refinement:**
   - Add exit-grace hysteresis (`L_EXIT_FRAMES` / brief hold window) so 1–3 frame tracking blips do not wipe particles or collapse the cube.
   - Normalize roll tilt dynamically per detected hand orientation/handedness (or compute relative to initial L grab angle) so left and right hands behave identically.
   - Add thumb–index vector angle validation (`~45°–125°`) alongside normalized distance checks to prevent accidental L triggers.
   - Apply exponential smoothing / velocity damping to cube position, scale, and roll, and decouple `burst` particle clearing from instant cube flicker.
   - Exclude the active L-hand cleanly in both `_landmark_fist()` and TouchDesigner's `fistmax` CHOP routing.
   - Subtle cinematic micro-feedback inside the cube/frame (soft ember/reticle pulse on L lock, subtle tension glow on fist charge, gentle settle indicator on scene completion).
4. **Particle Continuity & Asset Refinement:**
   - Generate a uniformly surface-sampled high-density target mesh/point cloud for `ape_shape.obj` (e.g., `~8,000–12,000` points using `trimesh`/Poisson sampling) matching `forest2_shape.obj` density while preserving `ape.glb`.
   - Replace abrupt `_clear()` on `finish()` with phased fade/handoff or unified particle attraction between shatter (`burst_*`) and reconstruction (`form`), and swap bouncy `_back()` easing for smooth cubic/quintic documentary easing.
   - Refine color palette across scenes 0–3 to align with AGNI's obsidian, forest emerald, fire orange, ember amber, and warm ash tones.

---

## 8. Compatibility Risks

| Risk Area | Description | Mitigation |
|---|---|---|
| **TouchDesigner Version Skew** | The exact TD build that authored `karhutla-cube.toe` is unknown. Opening in a newer/older TD build (e.g., TD 2022 vs. 2023 vs. 2025) may trigger operator warnings, Python version differences (`3.9` vs `3.11`), or deprecation notices (e.g., Particle SOP vs POPs). | Preserve untouched `karhutla-cube.toe` backup; document tested TD build explicitly in `README.md`; keep standard Python 3.9+ compatible syntax. |
| **Missing `MediaPipe for TouchDesigner` (`toxes/`)** | Without matching `release.zip` installed in `toxes/`, `MediaPipe` COMP inside `.toe` fails to load or track hands. | Document exact download/setup steps and graceful fallback status overlay when MediaPipe CHOP channels are absent. |
| **Cross-Platform / Webcam Mirroring** | `SWAP_HANDS = True`, `ASPECT = 16/9`, and webcam horizontal flip vary across macOS/Windows webcams and `MediaPipe` COMP settings. | Parameterize mirroring/aspect in a centralized config module or TD Custom Parameters instead of magic constants. |
| **Execute DAT Frame Order** | `handexec` and `fistsm` both hook `onFrameStart`. If `fistsm` runs before `handexec` in a modified `.toe`, `l_hand` may lag by 1 frame. | Have a single frame-orchestrator callback or read a synchronized CHOP/storage reference deterministically. |
| **Headless Editing Gap** | Because `.toe` cannot be safely edited outside TouchDesigner, Python edits on disk will remain decoupled until linked inside TouchDesigner IDE. | Separate repository-level Python/asset/doc engineering from documented in-TouchDesigner `.toe` steps, and clearly flag what requires live TD testing. |

---

## 9. Recommended Implementation Order

1. **Stage 0 — Safety & Backup (Post-Approval):**
   - Preserve `karhutla-cube.toe` completely untouched (or store a verified read-only archive copy in `backups/karhutla-cube.toe.orig` while leaving the original intact) and initialize `agni.toe` as the working TouchDesigner project copy once opened in TouchDesigner.
2. **Stage 1 — Python Architecture & Gesture/Transition Logic (`python/`):**
   - Clean up `transitions.py` (remove stacked monkey-patching, replace `_back()` overshoot, prepare smooth shatter-to-form handoff parameters).
   - Harden `hand_gestures.py`, `fist_state_machine.py`, and `hand_skeleton.py` (exit grace period, thumb–index angle validation, symmetrical hand-agnostic tilt, centralized config/guards, consistent Y-axis/aspect parameterization, automated unit tests for pure Python state & geometry logic).
3. **Stage 2 — 3D Shape Target & Asset Optimization (`models/`):**
   - Verify `ape.glb` licensing details; generate a denser, uniformly surface-sampled `ape_shape.obj` (non-destructive new variant or backed-up replacement) so Scene 04 particle formation matches forest density.
4. **Stage 3 — TouchDesigner `.toe` Integration & Creative Direction (Requires TouchDesigner IDE):**
   - Copy `karhutla-cube.toe` → `agni.toe`.
   - Bind internal Python DATs (`handexec`, `fistsm`, `trmod`, `skel/bones`) to `python/*.py` with `Sync to File` enabled.
   - Install `toxes/` (`mediapipe-touchdesigner`).
   - Apply AGNI visual identity (typography, obsidian/charcoal/emerald/ember palette, minimal title & stage `01–04` typography, volumetric smoke/ember tuning, continuous shatter-to-form particle forces, subtle gesture feedback cues, `fistmax` L-hand exclusion).
5. **Stage 4 — Documentation & Attribution (`README.md`, `AGNI_*.md`):**
   - Finalize `README.md`, `AGNI_ARCHITECTURE.md`, `AGNI_CREDITS.md`, and `AGNI_CHANGELOG.md`, accurately documenting verified vs. hardware-dependent steps.
6. **Stage 5 — Hardware & Performance QA:**
   - Run automated Python syntax, import, asset-path, and gesture state-machine tests locally.
   - Run live TouchDesigner + webcam benchmarks (FPS, MediaPipe latency, 72k particle frame times, tracking loss recovery, ProRes recording) before claiming live metrics.
