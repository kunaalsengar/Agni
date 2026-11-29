# AGNI.

### Where Nature Meets Interaction.

**Created and developed by Kunal Sengar**  
*Creative Developer & AI Engineer*

An immersive, gesture-controlled 3D environmental storytelling experience combining computer vision, real-time interaction, and particle-based visual transformations.

---

## About the Project

**AGNI.** is an interactive digital installation that transforms ecological awareness into a physical, tactile experience. Standing before a webcam with no controllers or wearable sensors, the participant opens a virtual containment cube with one hand and uses the other to fracture and reform the world within it.

Built upon the foundational TouchDesigner and MediaPipe concept of the original *karhutla-cube* project by Nani Ludiana, AGNI reimagines the presentation into a focused creative technology piece centered on minimalist visual direction, clear narrative pacing, and responsive spatial gesture control.

> **Project Status:** Currently at audit & repository setup baseline (`karhutla-cube.toe` + mirrored `python/` scripts). See [`AGNI_TECHNICAL_AUDIT.md`](AGNI_TECHNICAL_AUDIT.md) for the complete technical investigation and planned AGNI transformation roadmap.

---

## The Experience

AGNI unfolds across four sequential environmental chapters inside the interactive cube:

| Stage | Chapter | Narrative Focus |
|---|---|---|
| `01` | **Healthy Forest** | A living low-poly woodland ecosystem representing balanced biodiversity (`models/forest2.glb`). |
| `02` | **Burning Forest** | The woodland engulfed by fire, rising smoke, and glowing embers. |
| `03` | **Burnt Forest** | The stark aftermath of ash, char, and scorched terrain. |
| `04` | **Mother & Baby Orangutan** | An intimate closing scene spotlighting the wildlife directly displaced by habitat loss (`models/ape.glb`). |

---

## Features

- **Real-Time Hand Tracking:** Tracks 21 anatomical landmarks per hand directly from a live webcam feed using MediaPipe for TouchDesigner.
- **Two-Hand Gesture Interaction:** Assigns spatial cube control to one hand (`L` pose) and narrative destruction/reconstruction triggers to the opposite hand (`Fist` / `Open` palm), while rendering a live 21-point wireframe skeleton on the secondary hand.
- **Interactive 3D Cube:** Translates thumb–index midpoint and spread into real-time 3D position, scale, and clamped roll tilt (`±30°`).
- **Particle Destruction & Reconstruction:** Shatters scenes into `72,000` color-morphing particles (`3 × 24,000` bursts) when closed into a fist, then reconstructs the incoming geometry target when opened.
- **Four-Stage Environmental Storytelling:** Cycles continuously across all four ecological stages (`0 → 1 → 2 → 3 → 0`) and resets automatically when the cube gesture is released for `0.5s`.
- **Built-In Capture Hook:** Forces frame cooking on `/project1/recorder` when recording is enabled inside TouchDesigner for ProRes `.mov` output to `recordings/`.

---

## Technology Stack

- **Real-Time Visual Engine:** Derivative TouchDesigner (`.toe`)
- **Computer Vision:** [MediaPipe for TouchDesigner](https://github.com/torinmb/mediapipe-touchdesigner) (`toxes/`, external dependency)
- **Interaction & State Logic:** Python (embedded inside the TouchDesigner project, with readable copies in [`python/`](python/))
- **3D Environments & Particle Targets:** Binary glTF 2.0 (`.glb`) render meshes and `trimesh`-exported Wavefront `.obj` shape targets in [`models/`](models/)

---

## How It Works

### 1. L-Shaped Cube Control (`python/hand_gestures.py`)
- Scans active tracked hands (`h1`, `h2`) for an extended index finger (`tip > pip × 1.12`), curled middle/ring/pinky fingers, and abducted thumb (`d(thumb_tip, index_mcp) > 0.55 × palm`).
- Requires a thumb–index normalized spread of at least `0.06` held across `4` consecutive frames (`L_HOLD_FRAMES`) before revealing the cube.
- Maps thumb–index midpoint to X/Y world coordinates, spread distance (`× 1.35`) to cube scale, and finger vector angle to Z-axis roll (`±30°`).
- Dropping the L pose clears active burst particles and resets the story back to Stage `01` after `0.5s` (`RESET_AFTER`).

### 2. Fist State Machine (`python/fist_state_machine.py`)
- Remains inactive until the filtered cube visibility reaches `>= 0.3` (`/project1/cubefilt`).
- Combines MediaPipe's gesture-classifier fist channel (`/project1/fistmax`) with a 2D landmark curl fallback on the non-L hand (`>= 3` fingers with `tip_dist < pip_dist × 1.05`).
- Applies temporal hysteresis (`> 0.45` for `3` frames with a `0.6s` cooldown to close; `< 0.25` for `4` frames to open) to avoid accidental triggers.

### 3. Particle Transitions & Scene Progression (`python/transitions.py`)
- **Shatter (`begin()`):** Triggered on fist close. Hides the outgoing scene over `~0.55s` (`DUR × SPLIT`), spawns `24,000` particles in each of `/project1/burst_a`, `/project1/burst_b`, and `/project1/burst_c` (`72,000` total) mapped onto the outgoing `*_shape.obj` mesh, and morphs particle RGB over `1.1s`.
- **Reconstruct (`finish()`):** Triggered on fist open. Advances the scene counter `(cur + 1) % 4`, loads the next `*_shape.obj` target into `/project1/form/pform`, and reveals the incoming 3D environment.

---

## Installation and Setup

### Prerequisites
- **[Derivative TouchDesigner](https://derivative.ca):** Free Non-Commercial license is supported. *(Note: The exact authoring TouchDesigner build number is stored inside the binary `.toe` container and has not yet been verified via live TouchDesigner execution in this environment.)*
- **Webcam & GPU:** Any standard webcam with system camera permissions granted to TouchDesigner.
- **MediaPipe for TouchDesigner (`toxes/`):** **Not bundled** in this repository and must be installed separately.

### Setup Steps

1. **Clone this repository:**
   ```bash
   git clone https://github.com/kunaalsengar/Agni.git
   cd Agni
   ```

2. **Install MediaPipe for TouchDesigner:**
   - Download `release.zip` from [torinmb/mediapipe-touchdesigner/releases](https://github.com/torinmb/mediapipe-touchdesigner/releases).
   - Extract the archive and copy its `toxes/` directory into the root of this repository (`Agni/toxes/`).

3. **Open the TouchDesigner project:**
   - Launch TouchDesigner and open [`karhutla-cube.toe`](karhutla-cube.toe).
   - *(Note: Python scripts currently execute from DATs embedded inside the `.toe` file; [`python/`](python/) contains readable copies. See [`AGNI_TECHNICAL_AUDIT.md`](AGNI_TECHNICAL_AUDIT.md) for details.)*

4. **Configure webcam & permissions:**
   - Allow camera access if prompted by macOS or Windows.
   - Inside the **MediaPipe** component in TouchDesigner, select your webcam device. Only **Detect hands** needs to be enabled.

5. **Run the experience:**
   - Right-click the `over4` operator and select **View…** to open the live interactive viewport.
   - *(Optional)* Toggle **Record** on `/project1/recorder` to capture ProRes `.mov` output to `recordings/`.

---

## Project Structure

```text
Agni/
├── AGNI_TECHNICAL_AUDIT.md       # Deep technical audit & transformation roadmap
├── README.md                     # AGNI project documentation
├── karhutla-cube.toe             # TouchDesigner project network (baseline binary)
├── .gitignore                    # Excludes .DS_Store, caches, recordings, and toxes/
├── models/
│   ├── forest2.glb               # Low-poly forest 3D environment (52,480 verts, 18,153 tris)
│   ├── forest2_shape.obj         # Particle target mesh for Scenes 01–03 (10,644 verts)
│   ├── ape.glb                   # Mother & baby orangutan model (1,196 verts, 628 tris)
│   └── ape_shape.obj             # Particle target mesh for Scene 04 (324 verts)
└── python/
    ├── hand_gestures.py          # L-pose detection, cube position/scale/roll, reset logic
    ├── fist_state_machine.py     # Debounced fist close/open state machine
    ├── hand_skeleton.py          # Script SOP drawing 21-landmark skeleton on non-L hand
    └── transitions.py            # 4-stage scene switcher, particle burst/form & color morph
```

*(External directories installed/created at runtime and excluded via [`.gitignore`](.gitignore): `toxes/` for MediaPipe `.tox` components and `recordings/` for exported video captures.)*

---

## Credits and Attribution

AGNI preserves full credit for the upstream open-source project, tracking framework, and 3D assets it builds upon:

- **Original Project Foundation:** *karhutla-cube* by **Nani Ludiana** ([@naniludiana](https://github.com/naniludiana)) — original TouchDesigner architecture, gesture concept, and environmental story.
- **Hand Tracking Framework:** [MediaPipe for TouchDesigner](https://github.com/torinmb/mediapipe-touchdesigner) by **Torin Blankensmith**.
- **Forest Environment Model:** ["Low poly forest"](https://sketchfab.com/3d-models/low-poly-forest-1d0772bc627940f6873f96b55e0e8980) by [konstaintin](https://sketchfab.com/konstaintin), licensed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) (metadata embedded in [`models/forest2.glb`](models/forest2.glb)).
- **Orangutan Model:** "Ape" by **Poly by Google**, licensed under CC BY (attributed in the upstream project README; verify specific license version link prior to third-party redistribution).

---

## Creator

**Kunal Sengar**  
*Creative Developer & AI Engineer*  
GitHub: [https://github.com/kunaalsengar](https://github.com/kunaalsengar)

---

## Future Improvements

The following upgrades are scoped in [`AGNI_TECHNICAL_AUDIT.md`](AGNI_TECHNICAL_AUDIT.md) and are **planned** (not yet implemented):

- **TouchDesigner Working Copy & Sync:** Duplicate [`karhutla-cube.toe`](karhutla-cube.toe) to a dedicated `agni.toe` working copy (leaving the original untouched) and bind TouchDesigner DATs directly to `python/*.py` via `Sync to File`.
- **Gesture Robustness:** Add L-pose exit-grace hysteresis (preventing single-frame tracking dropouts from clearing active particles), thumb–index angle validation, handedness-neutral tilt mapping, and L-hand isolation in `/project1/fistmax`.
- **Continuous Particle Handoff:** Replace the immediate burst clear inside `finish()` with phased shatter-to-form attraction and smoother documentary easing instead of overshoot pop.
- **Higher-Density Wildlife Silhouette:** Generate a uniformly surface-sampled point cloud target for Scene `04` to close the vertex density gap between `ape_shape.obj` (`324` verts) and `forest2_shape.obj` (`10,644` verts).
- **AGNI Visual Direction & Benchmarking:** Introduce minimal obsidian/charcoal/emerald/ember stage typography (`01`–`04`), subtle gesture lock/transition luminance cues, graceful missing-webcam states, and live hardware FPS/latency profiling.
