[![Published with Repocoy](./.repocoy/verified-badge.svg)](https://repo-coy.vercel.app/verify/Odum20/TekLife-repocoy)

<div align="center">
  <img src="public/favitek.png" alt="Teklife Logo" width="96" />
  <h1>Teklife</h1>
  <p><strong>KNUST 3D Virtual Campus Community</strong></p>
  <p>Explore Kwame Nkrumah University of Science and Technology (KNUST) in an interactive 3D open world with custom avatars, vehicles, emotes, and spatial proximity voice chat.</p>
</div>

![Teklife KNUST 3D Campus](public/teklife.webp)

---

## Overview

**Teklife** is a real-time 3D web application modeled around the **KNUST Kumasi campus**. Students can create or import a personalized 3D `.glb` avatar, explore campus landmarks on foot or by vehicle, customize locomotion and emote key bindings, and talk with nearby players via spatial WebSocket proximity voice chat.

> **Platform Note:** Designed for desktop viewports (`>= 1080px` width) for Three.js rendering, physics simulation, and keyboard/mouse controls.

---

## Key Features

- **KNUST 3D Open-World Campus**
  - Compressed campus terrain & architecture (`knustcampus.compressed.glb`) layered with OSM campus roads, landmarks, stadium, Wiwi river, and zone boundaries.
  - Dynamic **Tactical Radar Minimap** (`M` to toggle range) with landmark & zone callouts.
  - Switchable **Atmosphere Presets** (*Morning Mist*, *High Noon*, *Golden Hour*) in Settings.

- **Custom Avatars & Student Profiles**
  - Step-by-step student onboarding (`StudentOnboardingModal`) with **Virtual Name** and **Academic Level** (`Lvl 100` through `Lvl 600`).
  - Integrated **Avaturn** `.glb` avatar workflow with local drag-and-drop preview (`AvatarPreviewCanvas`), IndexedDB offline avatar caching, and **Firebase Auth (Google Sign-In) + Firestore / Storage** cloud persistence.
  - Overhead GTA-style stacked nameplates visible above remote students (`Virtual Name` + `Lvl` badge + live speaking indicator).

- **Character Locomotion & Rebindable Emotes**
  - Mixamo-retargeted human animations (`Idle`, `Normal Walk`, `Female Walk`, `Fast Run`, `Jump`, `Entering Car`, `Exiting Car`) with selectable **Walk Style** (`Auto`, `Standard`, `Female`).
  - **8 Campus Emotes & Gestures** (*Stretch*, *B-Boy*, *Dance*, *Call*, *Laugh*, *Dismiss*, *Look Around*, *Sit Down*) accessible via the bottom **Social Dock** or customizable keys (`1`–`8` by default) in **Settings → Key Bindings**, synchronized across multiplayer peers.

- **Drivable & Flyable Vehicles**
  - Enter and pilot campus **Cars**, **Helicopters**, and **Airplanes** powered by `cannon-es` rigid-body physics, animated door entry/exit transitions, seat switching (`X`), and third-person / cockpit first-person camera views (`V`).

- **Real-Time Multiplayer & Spatial Proximity Voice Chat**
  - Express + WebSocket (`ws` on `/ws`) server syncing player transforms, animations, vehicles, and emotes across connected peers.
  - **Proximity Spatial Voice** (`50m` audible earshot radius) supporting **Push-to-Talk (`T`)**, **Open Mic**, mute controls, and a live online student roster.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, Lucide Icons, Motion |
| **3D & Physics** | Three.js (`0.187`), `cannon-es`, Draco & Meshopt/GLTF decoders, Mixamo FBX retargeting |
| **Backend & Realtime** | Node.js, Express, `ws` WebSocket server (`server.ts`) |
| **Auth & Cloud Storage** | Firebase Auth (Google), Cloud Firestore, Firebase Storage, IndexedDB cache |

---

## Controls

| Action | Default Key |
| :--- | :--- |
| Move Forward / Backward / Strafe | `W` / `S` / `A` / `D` |
| Sprint | `Shift` |
| Jump / Vehicle Brake | `Space` |
| Enter / Exit Vehicle | `F` |
| Push-to-Talk (Voice) | `T` |
| Emotes & Gestures (1–8) | `1` – `8` *(Rebindable in Settings)* |
| Toggle Camera View (1st / 3rd Person) | `V` |
| Toggle Radar Range | `M` |
| Switch Vehicle Seat | `X` |
| Free Camera | `Shift + C` |
| Pause / Settings Menu | `Esc` |

---

## Local Development

### Prerequisites

- **Node.js** `>= 20`
- **npm** (or Bun)

### Installation & Running

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables** (optional for local dev; copy `.env.example` if needed):
   ```bash
   cp .env.example .env
   ```
   Firebase client configuration lives in `firebase-applet-config.json` with security rules in `firestore.rules`.

3. **Start the development server** (Express + Vite middleware + WebSocket server on port `3000`):
   ```bash
   npm run dev
   ```
   Open `[REDACTED_INTERNAL_URL] in a desktop browser.

### Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts `server.ts` with Vite middleware & WebSocket server on port `3000` |
| `npm run build` | Builds production client bundle into `dist/` |
| `npm start` | Serves production `dist/` and WebSocket server via `server.ts` |
| `npm run lint` | Runs TypeScript type-checking (`tsc --noEmit`) |

---

## Project Structure

```text
├── public/
│   ├── favitek.png               # Public favicon
│   ├── teklife.webp              # OpenGraph & banner artwork
│   ├── data/                     # Campus geo/zone datasets
│   ├── draco/                    # Draco mesh decoders
│   └── models/
│       ├── animations/           # Mixamo FBX human & gesture animations
│       ├── knustcampus.compressed.glb
│       └── *.glb                 # Vehicles & default character models
├── src/
│   ├── App.tsx                   # App shell, title screen, onboarding & multiplayer wiring
│   ├── components/               # HUD, SocialDock, SettingsPanel, Minimap, Onboarding UI
│   ├── engine/
│   │   ├── assets.ts             # Asset paths & gesture definitions
│   │   ├── characters/           # Local/remote avatars, FBX retargeting, animation mixer
│   │   ├── vehicles/             # Car, Helicopter, Airplane physics & camera rigs
│   │   └── world/                # CampusWorld, SkyAtmosphere, MinimapRenderer, OSM layers
│   └── services/                 # Firebase sync, IndexedDB store, WebSocket & spatial voice
├── server.ts                     # Express HTTP + WebSocket multiplayer & voice relay
├── index.html                    # Entry HTML with favicon, OpenGraph, Twitter & JSON-LD
└── firebase-blueprint.json       # Firestore schema blueprint
```