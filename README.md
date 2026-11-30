<img src="web/public/brand/og-image.jpg" alt="RideShield AI" width="720">

# RideShield AI

**Real-time helmet detection for two-wheeler riders.** Custom-trained YOLO models that run on the edge: fully inside the browser (WebGPU / WebAssembly, no frame ever leaves the device) and as an offline Windows app with alerts and logs.

**Live demo: [rideshield-ai.vercel.app](https://rideshield-ai.vercel.app)** · **Windows app: [Releases](https://github.com/taqi-ai/RideShieldAI/releases)**

> **1st Prize, InnovateX 2026** (Chandigarh University, Uttar Pradesh with Grant Thornton Bharat, 38 teams) and **3rd place, Sci Fusion Nexus 2026**. I led the AI/ML pipeline: dataset preparation in Roboflow, YOLO training and model optimisation.

## Highlights

- **Custom dataset:** about 700 images annotated in Roboflow (`helmet` / `nohelmet`); YOLO11 trained and improved over a YOLOv8 baseline.
- **Three models shipped:** YOLO26n (5.1 MiB, default on the web), YOLOv8s and YOLO11m, switchable at runtime.
- **Privacy by design:** the web app runs ONNX Runtime Web on WebGPU with a WebAssembly fallback. There is no inference server.
- **Offline desktop app:** PyQt6 instrument-cluster UI, camera alerts with snapshots and spoken warnings, SQLite event logs, packaged with PyInstaller.

**Tech stack:** Python · Ultralytics YOLO (v8 / 11 / 26) · PyTorch · Roboflow · OpenCV · ONNX Runtime Web · WebGPU · TypeScript · Vite · PyQt6 · SQLite

## Architecture

```
Roboflow dataset ──▶ Ultralytics training ──▶ .pt weights (models/)
                                                │
                     ┌──────────────────────────┴───────────────────────┐
                     ▼                                                  ▼
        ONNX export (web/public/models)                    Desktop app (main.py, src/)
        Browser: ONNX Runtime Web                          Ultralytics on local CPU/GPU
        WebGPU ▸ WASM fallback, webcam or video            camera ▸ alerts ▸ SQLite log
        hosted free on Vercel, no backend                  packaged with PyInstaller
```

The repository keeps both versions of the product, which share the same trained model family:

| Part | Folder | What it is |
|---|---|---|
| Web experience | [`web/`](web/) | Public website with an in-browser test drive. The YOLO model runs on the visitor's device with ONNX Runtime Web. No backend, free to host. Live at https://rideshield-ai.vercel.app |
| Desktop app (offline) | `main.py`, `src/`, `models/`, `start.bat` | PyQt6 instrument-cluster app that runs Ultralytics YOLO on a local camera and logs events to SQLite. See [Desktop app](#desktop-app-offline-version). |

The name is **RideShield AI**. The helmet logo comes from `ai assets/logo full.png`. The web app has day and night themes, each with its own logo. To change the logo, replace the sheet and run `.venv\Scripts\python.exe web/scripts/build_brand_assets.py`; it rewrites `web/public/brand` (logos, favicons, social image). Identity text is in `web/src/config/brand.ts`.

## Web experience

Routes: `/` landing page with a live detector, `/test-drive` full cockpit (webcam or uploaded video, model switcher), `/project` what exists and what has not been measured, `/on-bike` the original on-bike idea (the project's main differentiator, not yet built as hardware), `/roadmap` future scope with honest Built, Simulated, Planned and Exploring labels, and `/trailer` (placeholder until the film is added).

```bash
cd web
npm install
npm run dev        # http://localhost:5173
npm run build      # typecheck, production build, 25 MiB per-file check
npm run preview    # serve the production build locally
```

- **Privacy:** webcam frames and uploaded videos are processed in the browser and never uploaded. There is no inference server.
- **Engine:** WebGPU when the browser supports it, WebAssembly otherwise. `/test-drive?backend=wasm` forces WebAssembly.
- **Models:** a switcher in the test drive chooses between YOLO26n (default, 9.6 MiB), YOLOv8s (42.7 MiB) and YOLO11m (76.9 MiB). They are exported from the weights in `models/` into `web/public/models`; re-export with `npm run export:model` from `web/`. Only the selected model is downloaded.
- **Counters:** boxes are counted per frame, and unique riders are counted separately with a simple tracker. Nothing shown is simulated; the gauges show measured model throughput, not vehicle speed.
- **Hosting:** live on Vercel Hobby (free) at https://rideshield-ai.vercel.app. Cloudflare Pages Free works only with the smallest model (its settings are documented). Build settings, how to add the trailer, model sizes and known limits are in [`web/DEPLOYMENT.md`](web/DEPLOYMENT.md).

### What has and has not been verified

Verified: the browser model gives the same detections as the PyTorch weights on test photos; uploaded-video analysis works on WebGPU and WebAssembly from the production build; denied-camera and invalid-file messages; no horizontal scroll at phone width.

Verified on the live Vercel site: direct load of `/test-drive`, cross-origin isolation, WebGPU engine and model loading.

Not yet verified: live webcam capture, trailer fullscreen, Safari and Firefox, real phones, and a Cloudflare Pages deployment.

## Desktop app (offline version)

The original RideShield AI desktop software is kept in this repository and is separate from the website. It runs on one computer with a local camera, uses the YOLO weights in `models/` directly through Ultralytics, and needs no internet connection to run detection. You only need internet once, to install the Python packages.

**Run it (Windows):**

```bash
start.bat          # creates .venv, installs requirements.txt, then runs main.py
```

Or by hand: `python -m venv .venv`, `.venv\Scripts\activate`, `pip install -r requirements.txt`, `python main.py`.

**What it does** (from the source in `src/`):

- Splash screen, then a full-screen "TFT cluster" dashboard with custom-drawn dials, helmet status, engine control, ride information, system alerts and a live camera feed with detection boxes.
- Pages for Live Monitor, Fleet Analytics, Event Stream, Rider Safety Center, Settings and an Engineering Console (CPU, memory, GPU and model status).
- Settings for confidence threshold (0.30 to 0.90), model file (any `.pt` in `models/`), camera resolution, safety mode (Monitor Only, Smart Lock Mode, Strict Enforcement) and alert delay.
- When no helmet is seen for the configured delay it raises an alert, saves a snapshot to `assets/captures/` and speaks a warning. Voice uses the Windows speech synthesizer through PowerShell, so spoken alerts work on Windows only.
- Detections, events, alerts, sessions and settings are stored in a local SQLite file, `database/rideshield.db`.

**Models:** `yolo11m.pt` is the default. Choose `helmet_yolo26n.pt` or `best.pt` in Settings. All three detect `helmet` and `nohelmet`.

**Files:** `main.py` (entry point), `src/` (UI, detection thread, alert and audio systems, database), `assets/` (images and stylesheet), `models/` (weights), `requirements.txt` (PyQt6, opencv-python, numpy, ultralytics, psutil, py-cpuinfo).

**Windows download.** A packaged build (no Python needed) is published as `RideShield-Windows.zip` on the [Releases page](https://github.com/taqi-ai/RideShieldAI/releases) and linked from the site's Download page. Unzip it and run `RideShield.exe`. The build is unsigned, so Windows SmartScreen may warn on first run (More info, then Run anyway). Check the SHA-256 shown on the Download page if you want to verify the file. In the packaged app the database and alert snapshots are stored in `%APPDATA%\RideShieldAI`.

**Build it yourself:** `powershell -ExecutionPolicy Bypass -File packaging\build_windows.ps1` (needs `.venv` with the requirements installed). It uses PyInstaller, writes `dist\RideShield-Windows.zip` and prints the size and SHA-256 to put in `web/src/config/download.ts`.

**Full screen:** the app opens full screen. Press Esc or F11 once to switch between full screen and a maximised window.

**Licence note:** detection uses Ultralytics YOLO, which is AGPL-3.0. Redistributing the packaged app means passing the same terms on to the people who receive it.

### Website versus desktop

| | Website (`web/`) | Desktop app |
|---|---|---|
| Runs on | Any modern browser | Windows computer with Python |
| Input | Webcam or uploaded video | Local camera |
| Inference | In the browser (WebGPU or WebAssembly) | Ultralytics on the local CPU or GPU |
| Needs internet | To open the site | Only to install packages |
| History | This session only | Saved to a local SQLite database |
| Alerts | On-screen events | On-screen, snapshots and voice |

## Models

All three weights in `models/` have the classes `helmet` and `nohelmet`, and all three are available in both the website and the desktop app.

| Weights | Architecture | Size | Browser ONNX (fp32) | Default in |
|---|---|---|---|---|
| `helmet_yolo26n.pt` | YOLO26n | 5.1 MiB | 9.6 MiB | Website |
| `best.pt` | YOLOv8s | 21.5 MiB | 42.7 MiB | |
| `yolo11m.pt` | YOLO11m | 38.6 MiB | 76.9 MiB | Desktop app |

Out of the box the website and the desktop app use different models, so their results can differ. Pick the same model in both to compare. The two bigger ONNX files are over Cloudflare Pages Free's 25 MiB file limit; they are fine on Vercel (see `web/DEPLOYMENT.md`).

## Licence

Detection uses Ultralytics YOLO, which is AGPL-3.0 (or a paid enterprise licence). Publishing the weights and a site built on them carries the same obligations.

## Project skills

`.claude/` and `.agents/` hold Claude Code skills used for design, motion and workflow. They are tooling only and are not part of the product.
