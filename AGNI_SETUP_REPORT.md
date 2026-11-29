# AGNI — Local Environment Setup Report

**Project Directory:** `/Users/kunalsengar/Documents/Agni/`  
**Date:** November 29, 2026  
**Target Experience:** **AGNI.** (*Where Nature Meets Interaction.*)  
**Creator:** Kunal Sengar

---

## 1. Initial Environment Status

### macOS Hardware & OS Compatibility (Verified Automatically)
- **OS:** macOS `27.2.1` (Build `26B131`)
- **Architecture:** `arm64` (Apple Silicon — **Apple M5** SoC)
- **GPU:** Apple M5 integrated GPU with **Metal 4** support
- **Camera Hardware:** Built-in **MacBook Air Camera** detected (`Unique ID: 6C707041-05AC-0011-0003-000000000001`)
- **Available Disk Space:** `238 GiB` free on `/`
- **Python (System):** `/opt/homebrew/bin/python3` (`Python 3.15.2`)

### Initial Software & Project State (Before Setup)
- **TouchDesigner:** **NOT INSTALLED** (checked `/Applications`, `~/Applications`, `/opt`, Spotlight index, Homebrew Cask, and `~/Downloads`).
- **MediaPipe for TouchDesigner (`toxes/`):** **NOT PRESENT** at `/Users/kunalsengar/Documents/Agni/toxes/`.
- **AGNI Repository Files:** Present and intact (`karhutla-cube.toe`, `python/*.py`, `models/*`, `README.md`, `AGNI_TECHNICAL_AUDIT.md`, `.gitignore`).

---

## 2. TouchDesigner Installation Status

- **Current Status:** **NOT INSTALLED — Manual Installation & License Activation Required**
- **Official Source:** [https://derivative.ca/download](https://derivative.ca/download)
- **Recommended Official Version & Compatibility:**
  - **Current Official Build Observed on Derivative:** **TouchDesigner `2025.33230`** (Sep 1, 2026) — **macOS Apple Silicon (`arm64`)** `.dmg` installer.
  - **Minimum macOS Requirement:** macOS `13` (Ventura) or higher with Apple Silicon (your Mac runs Apple M5 `arm64` on macOS `27.2.1`, satisfying all hardware/OS requirements).
  - **License Recommendation:** **Non-Commercial** license (free for personal development and learning; Derivative accounts include 10 Non-Commercial keys).
- **Why Automated Install Was Stopped Here:**
  - Derivative distributes TouchDesigner exclusively via official installers on `derivative.ca/download` requiring browser download/EULA acceptance, dragging `TouchDesigner.app` into `/Applications` (macOS administrator/Gatekeeper confirmation), and signing in to a Derivative account inside TouchDesigner to activate a Non-Commercial key.

---

## 3. MediaPipe Release & Compatibility

- **Official Repository:** [https://github.com/torinmb/mediapipe-touchdesigner](https://github.com/torinmb/mediapipe-touchdesigner)
- **Installed Release:** **`v0.6.1`** (published `2026-11-06T20:20:21Z`)
- **Archive Source:** `https://github.com/torinmb/mediapipe-touchdesigner/releases/download/v0.6.1/release.zip`
  - Verified exact byte size: `187,939,509` bytes
  - Verified SHA-256: `426f2b4e879ac4ed78aa94690c10c29122660a92e622f8f312caa98436568da7`
- **Verified Compatibility:**
  - Official release notes for `v0.6.1` explicitly confirm testing on **TouchDesigner `2023.11880` and `2025.xxxxx`** across **both macOS and Windows**, using native Apple Silicon/Metal Web Render support without extra Python installation.
  - `v0.6.1` preserves `h1..hN` hand landmark channel naming in `hand_tracking.tox` and restores a script inside `hand_tracking.tox` missing in `v0.6.0`.
- **Archive Safety Inspection:**
  - Inspected all `14` entries prior to extraction (`0` path traversal / unsafe entries; `0` scripts executed from the archive; temporary `release.zip` removed after verified extraction).

---

## 4. Installed Dependency Paths

All `11` `.tox` components from `v0.6.1` `release.zip` were extracted cleanly into `/Users/kunalsengar/Documents/Agni/toxes/` (which is excluded from Git tracking via `.gitignore`):

| Component File | Path | Verified Size |
|---|---|---|
| Main MediaPipe Runtime | `/Users/kunalsengar/Documents/Agni/toxes/MediaPipe.tox` | `186,999,348` B |
| Hand Tracking Helper | `/Users/kunalsengar/Documents/Agni/toxes/hand_tracking.tox` | `40,646` B |
| Face Tracking Helper | `/Users/kunalsengar/Documents/Agni/toxes/face_tracking.tox` | `229,614` B |
| Face Filter Example | `/Users/kunalsengar/Documents/Agni/toxes/face_filter_example.tox` | `44,894` B |
| Face Detector Helper | `/Users/kunalsengar/Documents/Agni/toxes/face_detector.tox` | `16,470` B |
| Image Classification | `/Users/kunalsengar/Documents/Agni/toxes/image_classification.tox` | `23,918` B |
| Pose Tracking Helper | `/Users/kunalsengar/Documents/Agni/toxes/pose_tracking.tox` | `6,470` B |
| Object Tracking Helper | `/Users/kunalsengar/Documents/Agni/toxes/object_tracking.tox` | `5,470` B |
| Image Segmentation | `/Users/kunalsengar/Documents/Agni/toxes/image_segmentation.tox` | `4,494` B |
| Face Mapping Example | `/Users/kunalsengar/Documents/Agni/toxes/face_mapping_example.tox` | `3,214` B |
| Image Embeddings | `/Users/kunalsengar/Documents/Agni/toxes/image_embeddings.tox` | `1,486` B |

---

## 5. Project Structure & Configuration Verification

### Configuration Findings (Phase 4 — Non-Destructive Inspection)
- **External `.tox` Reference Model:** `karhutla-cube.toe` is `306,778` bytes (`~300 KB`), confirming it does not embed the `187 MB` `MediaPipe.tox` internally and relies on `toxes/` at the project root (`/Users/kunalsengar/Documents/Agni/toxes/`). Exact `externaltox` parameter strings inside the encrypted/compressed `.toe` binary cannot be read offline without TouchDesigner.
- **Python Dependencies:** All four scripts in `python/` use only Python standard library modules (`math`, `time`) and TouchDesigner built-ins (`op`, `me`, `absTime`, `project`, `run`, `ParMode`). No external `pip` packages are required.
- **Camera Configuration:** Manual webcam selection inside the **MediaPipe** component and macOS Camera privacy permission are required on first launch. Note that `python/hand_gestures.py` sets `SWAP_HANDS = True` (verify mirrored handedness once live webcam feed is active).

### Verification Matrix (Phase 5)

| Check | Status | Category |
|---|---|---|
| macOS `27.2.1`, Apple M5 (`arm64`), Metal 4 GPU, `238 GiB` free | **Passed** | Verified automatically |
| Built-in `MacBook Air Camera` hardware detected | **Passed** | Verified automatically |
| `karhutla-cube.toe` present & untouched (`306,778` B) | **Passed** | Verified automatically |
| All 4 `models/*` assets present (`forest2.*`, `ape.*`) | **Passed** | Verified automatically |
| All 4 `python/*.py` scripts pass `python3 -m py_compile` | **Passed** | Verified automatically |
| All 11 `toxes/*.tox` files from `v0.6.1` present with exact sizes | **Passed** | Verified automatically |
| `.gitignore` prevents `toxes/` from polluting Git status | **Passed** | Verified automatically |
| `TouchDesigner.app` installed & Non-Commercial key activated | **Pending** | Requires manual installation |
| macOS Camera Privacy permission granted to TouchDesigner | **Pending** | Requires webcam permission |
| `.toe` opens cleanly in TD `2025.33230`, MediaPipe tracks hands | **Not yet verified** | Requires manual TouchDesigner testing |
| Two-hand L-pose, fist shatter/form, `over4` FPS, `recorder` export | **Not yet verified** | Requires manual TouchDesigner testing |

---

## 6. Remaining Manual Steps

1. **Download TouchDesigner (Official macOS Apple Silicon Installer):**
   - Visit [https://derivative.ca/download](https://derivative.ca/download).
   - Select **macOS Download → Apple Silicon (`arm64`)** (latest `2025.33230` build).
2. **Install `TouchDesigner.app`:**
   - Open the downloaded `.dmg` and drag **TouchDesigner** into `/Applications/`.
   - Approve any macOS Gatekeeper / administrator prompt if asked.
3. **Activate License:**
   - Launch `/Applications/TouchDesigner.app`.
   - Sign in with your Derivative account (or create a free account) and activate a **Non-Commercial** key when prompted.
4. **Grant Webcam Permission:**
   - When macOS asks *"TouchDesigner would like to access the camera"*, click **Allow** (or enable under **System Settings → Privacy & Security → Camera**).

---

## 7. Exact Instructions to Launch AGNI

Once TouchDesigner is installed and licensed:

1. Open `/Users/kunalsengar/Documents/Agni/karhutla-cube.toe` in TouchDesigner (double-click or `File → Open…`).
   - *Tip:* If TouchDesigner asks to confirm loading external `.tox` files or if `MediaPipe` shows a path warning, verify its `External .tox` parameter resolves to `toxes/MediaPipe.tox` (and `toxes/hand_tracking.tox`).
2. Locate the **MediaPipe** component inside `/project1`:
   - Choose **MacBook Air Camera** (or your connected webcam) in the camera dropdown.
   - Ensure **Detect hands** is enabled (only hand detection needs to be active).
3. Locate the `over4` TOP operator, right-click it, and click **View…** (or open its floating viewer).
4. Step in front of the camera and test the interaction:
   - Make an **L pose** (index extended, thumb out, other three fingers curled) with one hand to open, move, tilt, and scale the wireframe cube.
   - Close your **other hand into a fist** to shatter the scene into particles, then **open your hand** to reconstruct the next stage (`01 Healthy Forest` → `02 Burning Forest` → `03 Burnt Forest` → `04 Mother & Baby Orangutan`).
   - Drop the L pose for `0.5s` to reset to Stage `01`.
5. *(Optional)* Toggle **Record** on `/project1/recorder` to save ProRes `.mov` captures into `recordings/`.
