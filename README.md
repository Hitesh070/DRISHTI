# DRISHTI — Dynamic Real-time ISRO Satellite & Horizon Telemetry Interface

<p align="center">
  <img src="frontend/public/icon.png" width="128" height="128" alt="DRISHTI Logo" />
</p>

<p align="center">
  <b>Dynamic Real-time ISRO Satellite &amp; Horizon Telemetry Interface — 3D Space Situational Awareness, Conjunction Analysis &amp; Ephemeris Tracking</b><br>
  <i>Interactive 3D Earth globe, Polar Sky Dome radar, Web Worker SGP4 propagation, multi-satellite Orbit Compare &amp; Close Approaches, <code>?sat=</code> deep-links, and Vercel Serverless APIs.</i>
</p>

<p align="center">
  <a href="https://drishti-isro.vercel.app">
    <img src="https://img.shields.io/badge/Live_App-drishti--isro.vercel.app-0070F3?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
  <img src="https://img.shields.io/badge/Desktop-Electron_45-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron 45" />
  <img src="https://img.shields.io/badge/Frontend-React_18_%7C_TypeScript_5.7-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 18 TypeScript" />
  <img src="https://img.shields.io/badge/3D_Engine-Three.js_r172-black?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Astrodynamics-SGP4_%7C_CelesTrak_OMM-009688?style=for-the-badge" alt="SGP4 Ephemeris" />
  <img src="https://img.shields.io/badge/CI-GitHub_Actions_%7C_Vitest-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="CI" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="License MIT" />
  </a>
</p>

> [!NOTE]
> **Independent Astrodynamics Project**: This software is an independent engineering visualization tool and is not an official product of the Indian Space Research Organisation (ISRO). It utilizes publicly published orbital data from CelesTrak, GCAT, and verified mission metadata.

---

## Table of Contents
- [1. Project Title & Overview](#1-project-title--overview)
- [2. Overview](#2-overview)
  - [Problem Statement](#problem-statement)
  - [Proposed Solution](#proposed-solution)
  - [Project Objectives](#project-objectives)
  - [Intended Applications & Use Cases](#intended-applications--use-cases)
- [3. Key Features](#3-key-features)
- [4. System Architecture](#4-system-architecture)
- [5. Technology Stack](#5-technology-stack)
- [6. Repository Structure](#6-repository-structure)
- [7. Hardware Requirements](#7-hardware-requirements)
- [8. Software Requirements](#8-software-requirements)
- [9. Installation and Setup](#9-installation-and-setup)
- [10. Usage Instructions](#10-usage-instructions)
- [11. System Workflow](#11-system-workflow)
- [12. API Documentation](#12-api-documentation)
- [13. Results and Demonstration](#13-results-and-demonstration)
- [14. Configuration](#14-configuration)
- [15. Troubleshooting](#15-troubleshooting)
- [16. Future Improvements](#16-future-improvements)
- [17. Contributing](#17-contributing)
- [18. License](#18-license)
- [19. Acknowledgements and References](#19-acknowledgements-and-references)
- [20. Author / Project Maintainer](#20-author--project-maintainer)

---

## 1. Project Title & Overview

**DRISHTI** (*Dynamic Real-time ISRO Satellite & Horizon Telemetry Interface*, `v1.1.1+`) is a dual-target (Web + Windows Electron 45 desktop) Space Situational Awareness (SSA) platform built for tracking Indian spacecraft, deep-space missions, and orbital debris. Combining **Three.js r172**, **React 18**, **Web Worker SGP4 propagation (`sgp4Worker.ts`)**, and **stateless Vercel Serverless APIs (`api/`)**, it renders true-scale 3D orbital mechanics, topocentric Polar Sky Dome radar passes, `?sat=` direct satellite deep-links, and multi-satellite close-approach conjunction analytics.

---

## 2. Overview

### Problem Statement
Standard orbital tracking applications suffer from three recurring shortcomings:
1. **Distorted Non-Linear Scales**: Satellite altitudes are exaggerated by 5× to 20×, distorting true orbital proportions between Low Earth Orbit (LEO) and Geostationary Orbit (GEO).
2. **Cluttered Global Catalogs**: Raw catalogs mix thousands of unrelated objects without mission heritage, Indian/ISRO ownership filtering, or deep-space context.
3. **Lack of Conjunction & Ground-Link Context**: Basic trackers omit multi-satellite separation distance calculations, collapsible close-approach warnings, Polar Sky Dome azimuth/elevation radar, and ISTRAC ground-station link geometry.

### Proposed Solution
ISRO Orbit Watch solves these limitations through:
- **True Physical Proportionality**: Renders satellite altitudes strictly to scale relative to Earth's equatorial radius ($1.0\text{ unit} = 6,378.137\text{ km}$), with smooth camera framing between LEO, MEO, GEO ($35,786\text{ km}$), and `DeepSpaceScene.tsx`.
- **Automated Indian & Global Catalog Pipeline**: Python ingestion scripts (`refresh_india_catalog.py`, `refresh_isro_catalog.py`, `sync_isro_missions.py`) sync CelesTrak GP/OMM elements and GCAT records (`206` in-orbit / `822` total cataloged Indian/ISRO records, plus `catalog-global.json` and `catalog-debris.json`).
- **Off-Thread SGP4 & Serverless APIs**: Runs SGP4 propagation in a dedicated Web Worker (`sgp4Worker.ts`) for smooth `10x–3600x` time-lapse playback, while exposing stateless REST endpoints (`/api/health`, `/api/satellites`, `/api/passes`) via `satellite.js` 7.2.0.

### Project Objectives
- Maintain deterministic SGP4 propagation accuracy verified by automated smoke tests (`npm run check:orbit`) and Vitest unit tests (`npm test`).
- Provide responsive desktop and mobile HUD experiences (collapsible Close Approaches, mobile HUD toggle, multi-provider GPS fallback).
- Support both instant web deployment on Vercel and offline-capable portable Windows `.exe` builds via Electron 45.

### Intended Applications & Use Cases
- Real-time orbital tracking and pass scheduling over Indian ISTRAC or custom observer coordinates.
- Multi-satellite constellation comparison (`Orbit Compare`, up to 3 spacecraft) and conjunction screening (`Close Approaches`).
- Aerospace education, mission history exploration (`CatalogPage`, `RecapPage`), and programmatic REST queries.

---

## 3. Key Features

- **High-Fidelity 3D Earth & Deep Space Views (`Globe.tsx`, `DeepSpaceScene.tsx`)**:
  - 4K NASA Blue Marble day/night textures, volumetric cloud layer, ocean specular map, and starfield.
  - Real-time GMST Earth rotation, 10° ground footprint rings, 1-orbit forward ground tracks, and ISTRAC telemetry link beams.
- **Polar Sky Dome Radar & Pass Predictor (`SkyDomeView.tsx`)**:
  - Topocentric azimuth/elevation sky dome with station presets, hover readout pill, decluttered GEO/proximity-spaced labels, `Next Passes` table, and pass alerts.
- **Orbit Compare & Conjunction Analyzer (`RightHud.tsx`)**:
  - Track up to 3 spacecraft simultaneously with live 3D separation distance and collapsible `Close Approaches` screening.
- **Smooth Time-Lapse Playback (`TimeBar.tsx`)**:
  - `requestAnimationFrame`-driven playback from real-time `1x` up to `10x–3600x` time-lapse.
- **Dedicated Pages & Deep-Links (`TopNav.tsx`, `pages/`)**:
  - `/dashboard` (`DashboardPage`), `/sats` (`CatalogPage` with decayed-object badges), `/recap` (`RecapPage` mission archive), and `?sat=` shareable deep-links to focus specific spacecraft directly.
- **Stateless Vercel Serverless APIs (`api/`)**:
  - `GET /api/health`, `GET /api/satellites`, and `GET /api/passes` with strict input validation and security headers (`vercel.json`).

---

## 4. System Architecture

```mermaid
flowchart TD
    subgraph DataIngestion ["Automated Catalog Pipeline (scripts/)"]
        CT["CelesTrak GP/OMM &amp; GCAT SATCAT"] -->|"2-Hr Rate-Limited Fetch"| PySync["refresh_india_catalog.py<br/>sync_isro_missions.py"]
        PySync --> JSONData["frontend/public/data/<br/>catalog.json, isro-objects.json, meta.json"]
    end

    subgraph ServerlessAPI ["Vercel Serverless Functions (api/)"]
        API["api/health.ts, api/satellites.ts, api/passes.ts<br/>(ESM satellite.js 7.2.0)"]
        JSONData --> API
    end

    subgraph FrontendCore ["React 18 + Three.js r172 (frontend/src/)"]
        Worker["sgp4Worker.ts<br/>(Off-Thread SGP4 Propagation)"]
        Globe["Globe.tsx &amp; DeepSpaceScene.tsx"]
        Sky["SkyDomeView.tsx &amp; RightHud.tsx<br/>(Pass Predictor &amp; Close Approaches)"]
        Pages["DashboardPage, CatalogPage, RecapPage"]
        Worker --> Globe
        Worker --> Sky
        JSONData --> Pages
    end

    subgraph DesktopShell ["Electron 45 Desktop Host (desktop/main.cjs)"]
        Electron["Portable Windows .exe<br/>(electron-builder)"]
        FrontendCore --> Electron
    end
```

### Astrodynamics & Mathematical Modeling

#### 1. Simplified General Perturbations (SGP4)
Ingests two-line elements and OMM state records, accounting for secular and periodic gravitational perturbations ($J_2, J_3, J_4$), atmospheric drag ($B^*$), and third-body lunisolar gravity:

```math
\mathbf{r}_{\text{TEME}}(t), \quad \mathbf{v}_{\text{TEME}}(t) = \text{SGP4}\left(\text{TLE}, \; t - t_0\right)
```

#### 2. TEME to Earth-Centered Earth-Fixed (ECEF) Rotation
Rotates state vectors from the True Equator, Mean Equinox (TEME) inertial frame into the rotating Greenwich geographic frame using Greenwich Mean Sidereal Time ($\theta_{\text{GMST}}$):

```math
\mathbf{r}_{\text{ECEF}} = \mathbf{R}_z(\theta_{\text{GMST}}) \, \mathbf{r}_{\text{TEME}}
```

```math
\begin{bmatrix}
x_{\text{ECEF}} \\
y_{\text{ECEF}} \\
z_{\text{ECEF}}
\end{bmatrix}
=
\begin{bmatrix}
\cos\theta_{\text{GMST}} & \sin\theta_{\text{GMST}} & 0 \\
-\sin\theta_{\text{GMST}} & \cos\theta_{\text{GMST}} & 0 \\
0 & 0 & 1
\end{bmatrix}
\begin{bmatrix}
x_{\text{TEME}} \\
y_{\text{TEME}} \\
z_{\text{TEME}}
\end{bmatrix}
```

#### 3. Geodetic Sub-Satellite Point (WGS-84 Ellipsoid)
Transforms Cartesian ECEF coordinates into geodetic latitude ($\phi$), longitude ($\lambda$), and ellipsoidal altitude ($h$) over the WGS-84 reference ellipsoid ($a = 6378.137\text{ km}$, $f = 1 / 298.257223563$).

---

## 5. Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & 3D** | React `18.3.1`, TypeScript `~5.7.2`, Three.js `^0.172.0`, `d3-geo` (`^3.1.1`), `topojson-client`, `world-atlas`, `lucide-react` |
| **Astrodynamics** | `satellite.js` (`^6.0.1` frontend / `^7.2.0` root & serverless API), Web Worker (`sgp4Worker.ts`) |
| **Serverless & Hosting** | Vercel Serverless Functions (`api/*.ts`), SPA rewrites & security headers (`vercel.json`) |
| **Desktop Packaging** | Electron `^45.2.3`, `electron-builder` (`^26.0.12`) |
| **Data Pipeline** | Python `3.10+`, CelesTrak GP/OMM & GCAT SATCAT |
| **Testing & CI** | Vitest `^5.1.2` (`orbit.test.ts`, `api.test.ts`), Node smoke test (`scripts/orbit_smoke.mjs`), GitHub Actions (`.github/workflows/ci.yml`, `refresh-data.yml`) |

---

## 6. Repository Structure

```text
ISRO-Orbit-Watch/
├── .github/workflows/
│   ├── ci.yml                       # CI: orbit smoke test, Vitest suite & production web build
│   └── refresh-data.yml             # Automated orbital catalog refresh workflow
├── api/                             # Stateless Vercel Serverless APIs (ESM)
│   ├── health.ts                    # GET /api/health
│   ├── passes.ts                    # GET /api/passes
│   ├── satellites.ts                # GET /api/satellites
│   └── package.json                 # {"type": "module"} for satellite.js 7.2.0
├── desktop/
│   └── main.cjs                     # Electron 45 main process & IPC host
├── docs/                            # API, Architecture, Data Sources, Deployment, Security, SRS, Testing & Validation docs
├── frontend/
│   ├── public/
│   │   ├── data/                    # Bundled Indian, ISRO, Global & Debris JSON catalogs
│   │   ├── textures/                # NASA Blue Marble 4K textures, specular, clouds & night-sky
│   │   ├── icon.png                 # App icon
│   │   └── og-preview.png           # Open Graph social preview
│   ├── src/
│   │   ├── __tests__/               # Vitest unit tests (api.test.ts, orbit.test.ts)
│   │   ├── components/              # DeepSpaceScene, LeftHud, RightHud, SkyDomeView, TimeBar, TopNav
│   │   ├── pages/                   # CatalogPage, DashboardPage, RecapPage
│   │   ├── workers/sgp4Worker.ts    # Off-thread SGP4 propagation worker
│   │   ├── App.tsx                  # Main telemetry shell & responsive HUD
│   │   ├── Globe.tsx                # Three.js 3D Earth globe & ground tracks
│   │   ├── orbit.ts                 # SGP4, GMST & pass prediction engine
│   │   └── missionProfiles.ts       # Verified ISRO mission summaries
│   ├── package.json
│   └── vite.config.ts
├── resources/icon.ico               # Windows portable executable icon
├── scripts/
│   ├── orbit_smoke.mjs              # Automated SGP4 smoke test
│   ├── refresh_india_catalog.py     # CelesTrak GP/OMM fetcher & SATCAT filter
│   ├── refresh_isro_catalog.py      # ISRO catalog updater
│   └── sync_isro_missions.py        # Official ISRO mission metadata sync
├── CHANGELOG.md
├── LICENSE                          # MIT License
├── package.json                     # Root scripts & electron-builder config
├── requirements.txt                 # Python dependencies
├── vercel.json                      # Vercel build, rewrites & security headers
└── README.md                        # Master repository documentation
```

---

## 7. Hardware Requirements

| Component | Minimum Specification | Recommended Specification |
| :--- | :--- | :--- |
| **Processor** | Dual-Core x86_64 @ 2.0 GHz | Quad-Core Intel Core i5 / AMD Ryzen 5 |
| **Memory (RAM)** | 4 GB RAM | 8 GB RAM |
| **Graphics (GPU)** | WebGL 2.0 capable integrated GPU | Dedicated NVIDIA / AMD GPU |
| **Storage** | 500 MB free disk space | 1 GB free SSD storage |

---

## 8. Software Requirements

- **Node.js**: `v22.x` (matches `.github/workflows/ci.yml`) with `npm`.
- **Python**: `3.10+` (for catalog refresh scripts).
- **OS**: Windows 10/11 (64-bit) for Electron `.exe` builds; any modern browser for the Vercel web app.

---

## 9. Installation and Setup

### 1. Clone the Repository
```powershell
git clone https://github.com/Hitesh070/DRISHTI.git
cd DRISHTI
```

### 2. Install Dependencies
```powershell
npm install
npm run install:app
pip install -r requirements.txt
```

### 3. Build Web Bundle
```powershell
npm run build:web
```

---

## 10. Usage Instructions

### Run Web Development Server
```powershell
npm run dev:web
```
Or open the live deployment at [drishti-isro.vercel.app](https://drishti-isro.vercel.app).

### Launch Electron Desktop App
```powershell
npm start
```

### Package Portable Windows Executable (`.exe`)
```powershell
npm run dist:win
```

### Run Verification & Tests
```powershell
npm run check:orbit
npm test
```

### Refresh Orbital Catalogs
```powershell
python scripts/refresh_india_catalog.py
```

---

## 11. System Workflow

```mermaid
sequenceDiagram
    autonumber
    participant Pipeline as "refresh_india_catalog.py"
    participant CelesTrak as "CelesTrak / GCAT"
    participant Store as "frontend/public/data/"
    participant Worker as "sgp4Worker.ts"
    participant Scene as "Three.js Globe and SkyDomeView"

    Pipeline->>CelesTrak: "Query active GP/OMM orbital records"
    CelesTrak-->>Pipeline: "Return JSON / OMM elements"
    Pipeline->>Store: "Write validated catalog.json and meta.json"
    Store->>Worker: "Load active TLE/OMM state vectors"
    loop Playback Loop (1x to 3600x)
        Worker->>Worker: "Propagate TEME, GMST rotation and WGS-84"
        Worker->>Scene: "Update 3D positions, ground footprints and passes"
    end
```

---

## 12. API Documentation

All endpoints are deployed as stateless Vercel Serverless Functions under `/api/*` (see [docs/API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md)):
- **`GET /api/health`**: Returns service status, UTC timestamp, `catalogCount`, and `inOrbitCount`.
- **`GET /api/satellites`**: Filters spacecraft by `q` (name/NORAD/COSPAR), `orbit` (`LEO`/`MEO`/`GEO`/`HEO`), `inOrbit`, `limit` (`1..200`), and `offset`.
- **`GET /api/passes`**: Computes upcoming SGP4 pass predictions for an in-orbit spacecraft over observer coordinates.

---

## 13. Results and Demonstration

- **Automated CI Pipeline (`.github/workflows/ci.yml`)**: Runs `npm run check:orbit`, `npm test` (Vitest `orbit.test.ts` & `api.test.ts`), and `npm run build:web` on every push and pull request to `main` and `beta`.
- **Catalog Coverage (`v1.1.1+`)**: Tracks `206` in-orbit payloads across `822` cataloged Indian/ISRO records alongside optional global and debris views.

---

## 14. Configuration

- **Vercel Routing & Security Headers**: `vercel.json` configures SPA rewrites (`/dashboard`, `/recap`, `/sats`) and sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `Referrer-Policy: strict-origin-when-cross-origin`.
- **Serverless ESM**: `api/package.json` sets `{"type": "module"}` for `satellite.js` `7.2.0` compatibility on Node 22/26.

---

## 15. Troubleshooting

| Issue | Probable Cause | Resolution |
| :--- | :--- | :--- |
| **Black globe / WebGL failure** | Hardware acceleration disabled | Enable GPU acceleration in browser/Electron settings (`desktop/main.cjs`). |
| **CelesTrak `HTTP 429 Too Many Requests`** | Refresh script run within 2-hour cooldown | Wait for cooldown; the app automatically falls back to `frontend/public/data/catalog.json`. |
| **Pass predictor shows no passes** | High elevation mask or geostationary target | Lower minimum elevation threshold or select a LEO/MEO spacecraft. |

---

## 16. Future Improvements

- [ ] **Orbital Decay Forecasting**: Numerical drag integration estimating atmospheric re-entry windows for decaying LEO payloads.
- [ ] **Solar Panel Illumination Angles**: Real-time Sun-vector incidence calculation for active satellites.
- [ ] **Inter-Satellite Cross-Link Geometry**: Optical/RF line-of-sight modeling between NavIC nodes.

---

## 17. Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/orbital-decay-model`.
3. Verify `npm run check:orbit`, `npm test`, and `npm run build:web` pass.
4. Open a Pull Request.

---

## 18. License

This project is licensed under the [MIT License](LICENSE).

---

## 19. Acknowledgements and References

- **CelesTrak** (Dr. T.S. Kelso) & **GCAT** for General Perturbations (GP) and satellite catalog data.
- **NASA Earth Observatory** for Blue Marble Next Generation textures.
- **David A. Vallado** (*Fundamentals of Astrodynamics and Applications*) and **`satellite.js`** for SGP4 propagation.
- **ISRO Bhoonidhi & Upagrah Archives** for mission metadata verification.

---

## 20. Author / Project Maintainer

- **Developer**: Hitesh V S
- **GitHub**: [@Hitesh070](https://github.com/Hitesh070)
