# 🏃 Neural Grid Runner — 3D Pose-Controlled Maze Game

> **Body-Controlled 3D WebGL Maze Runner Game Powered by MediaPipe Pose Biometric Tracking & Web Audio**

---

## 📌 Executive Overview

**Neural Grid Runner** (Maze Action Runner) is a web-based 3D action maze game where the player controls character movement through **physical body movements and head gestures captured in real time via their webcam**.

Using **Google MediaPipe Pose Tracking**, the game maps 33 body keypoints into real-time gameplay actions—allowing players to walk, run, and steer through 10 progressively complex maze sectors without touch or keyboard inputs.

---

## ✨ Features & Game Mechanics

- 🧍 **Touch-Free Biometric Tracking**: Powered by MediaPipe Pose tracking across 33 keypoints.
- 🏃 **Wrist Height Walk Engine**: Raising both wrists above shoulder height toggles forward movement on/off.
- ↔️ **Head Tilt Steering**: Tilting your head left or right (30° baseline threshold) steers your avatar through maze corridors.
- 🌀 **10 Progressive Maze Sectors**:
  - **Level 1**: The Gauntlet (11×11)
  - **Level 3**: The Labyrinth (15×15)
  - **Level 5**: The Tangle (19×19)
  - **Level 7**: The Abyss (23×23)
  - **Level 10**: Infinite Void (29×29 Extreme)
- 🗺️ **Real-Time Minimap & HUD**: Displays current coordinates, timer, active status, level difficulty, and biometric tracking feed overlay.
- ⌨️ **Keyboard Fallback Overrides**: `<W>` to toggle walk, `<A>` / `<D>` or `<Left>` / `<Right>` arrows to steer.
- 📱 **Progressive Web App (PWA)**: Includes offline Service Worker (`sw.js`) and PWA web app manifest.

---

## 🏗️ System Architecture & Biometric Gesture Mapping

```mermaid
flowchart TD
    A[Webcam Video Stream] --> B[MediaPipe Pose Tracking Engine]
    B --> C[33 Body Keypoints Extraction]
    
    C --> D{Wrist Keypoints #15, #16 > Shoulder Height #11, #12?}
    D -- Yes --> E[Toggle Walk/Run Forward Movement Mode]
    
    C --> F{Head & Ear Landmarks Angle Tilt > 30°?}
    F -- Left Tilt --> G[Steer Left Corridor]
    F -- Right Tilt --> H[Steer Right Corridor]
    
    E --> I[3D Game World & Physics Render Loop]
    G --> I
    H --> I
    
    I --> J[Check Goal Portal Collision & Update Minimap HUD]
```

### Biometric Gesture Definitions

| Action | Biometric Motion | Keyboard Fallback |
| :--- | :--- | :--- |
| **Toggle Walk / Idle** | Raise both wrists above shoulder height | `<W>` |
| **Steer Left** | Tilt head left relative to shoulder axis | `<A>` or `←` |
| **Steer Right** | Tilt head right relative to shoulder axis | `<D>` or `→` |
| **Exit Portal Goal** | Reach green neon exit ring | N/A |

---

## 🚀 Quickstart: Running Locally

Browsers enforce WebRTC security policies on camera access, requiring a local HTTP server.

### Option 1: Python HTTP Server (Recommended)
```bash
# 1. Navigate to the project folder
cd c:/Users/JITHIIN/Downloads/maze-action-runner

# 2. Launch HTTP server
python -m http.server 8000
```
👉 Open **`http://localhost:8000`** in Google Chrome, Microsoft Edge, or Safari.

### Option 2: Node.js / NPM
```bash
npx http-server -p 8000
```

---

## 🎮 Interface & HUD Elements

- **Minimap System**: Displays real-time top-down position relative to maze walls and the exit portal.
- **Biometric Tracking Overlay**: Shows skeletal keypoint lines overlaid on live camera feed.
- **Camera Calibration Gate**: Automatically sets neutral head tilt baseline upon launching simulation.
- **Level Completion Screen**: Displays completion time, rank, and proceed controls.

---

## 📁 Repository Directory Structure

```
maze-action-runner/
├── index.html              # Main HTML5 game shell & UI screens
├── sw.js                   # Progressive Web App (PWA) Service Worker
├── manifest.json           # PWA installation manifest
├── favicon.svg             # Game icon
├── character.png           # 3D Player character sprite asset
├── menu-bg.png             # Console launcher background graphic
├── assets/                 # Bundled JavaScript & CSS build files
│   ├── index-bwevoefn.css  # UI Styling & HUD theme
│   └── index-h9jjt4ca.js   # MediaPipe Pose & WebGL game loop
├── README.md               # Documentation & Architecture Overview
└── .gitignore              # Git exclusion rules
```

---

## 📜 License
MIT License — Open Source for interactive web applications.
