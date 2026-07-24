# 🏃 Neural Grid Runner — 3D Pose-Controlled Maze Game

> **3D WebGL Action Maze Game Powered by MediaPipe Pose Tracking, Three.js 3D Engine, and PWA Architecture**

---

## 📌 Executive Overview

**Neural Grid Runner** (Maze Action Runner) is a web-based 3D action maze game where players navigate complex 3D grid environments using **real-time physical body gestures captured via their webcam**. 

The system tracks 33 body keypoints with **Google MediaPipe Pose**, enabling players to run, stop, and steer through 10 progressive maze sectors without physical controllers, keyboards, or touch inputs.

---

## 🛠️ How This Game Was Developed & Built

### 1. Technology Stack
- **3D Graphics Engine**: Built on **Three.js** (WebGL renderer, perspective camera system, custom lighting shaders, 3D wall geometries, and neon exit portals).
- **Biometric Computer Vision**: **Google MediaPipe Pose API** (`@mediapipe/pose` & `@mediapipe/camera_utils`) extracting 33 3D body keypoints in real time.
- **Frontend Architecture**: HTML5 + Vanilla JS compiled and bundled using **Vite**.
- **Progressive Web App (PWA)**: Includes Service Worker (`sw.js`) and Web Manifest (`manifest.json`) for full offline playability and mobile home-screen installation.
- **Typography & Aesthetics**: Cybernetic dark-mode interface styled with Google Fonts (`Space Grotesk`, `Inter`, `JetBrains Mono`).

---

### 2. Biometric Motion Engine & Gesture Math

```mermaid
flowchart TD
    A[Webcam 30 FPS Video Feed] --> B[MediaPipe Pose Estimator]
    B --> C[Extract 33 3D Body Landmarks]
    
    C --> D{Wrists #15, #16 Above Shoulders #11, #12?}
    D -- Yes --> E[Toggle Forward Run Mode]
    
    C --> F{Head/Ear Landmark Roll Angle > 30°?}
    F -- Left Tilt --> G[Steer Left Corridor]
    F -- Right Tilt --> H[Steer Right Corridor]
    
    E --> I[Three.js 3D Physics Engine & Camera Step Update]
    G --> I
    H --> I
    
    I --> J[Check Goal Portal Collision & Render Minimap HUD]
```

#### Key Movement Formulas:
1. **Forward Run Motion**:
   $$\text{Run State} = \begin{cases} \text{Active} & \text{if } y_{\text{wrist\_L}} < y_{\text{shoulder\_L}} \text{ and } y_{\text{wrist\_R}} < y_{\text{shoulder\_R}} \\ \text{Idle} & \text{otherwise} \end{cases}$$
2. **Head Steering Angle**:
   $$\theta_{\text{steering}} = \arctan2(y_{\text{nose}} - y_{\text{shoulder\_mid}}, x_{\text{nose}} - x_{\text{shoulder\_mid}})$$
   - $\theta > +30^\circ \implies \text{Turn Right}$
   - $\theta < -30^\circ \implies \text{Turn Left}$

---

### 3. Dual Project Architecture (Web & Native Python Bridge)

This project has two deployment targets developed in tandem:

1. **WebGL Browser Engine** (`maze-action-runner`):
   - Pure client-side HTML5 + Three.js + MediaPipe JS running in any modern web browser.
2. **Native Python & Godot Engine Desktop Bridge** (`body-action-runner`):
   - A companion Python bridge (`pose_emulator_app.py`, `pose_to_keys.py`) using `pyautogui` / `vgamepad` to intercept webcam pose keypoints and send virtual keystrokes directly to native desktop games or Godot WebAssembly exports (`index.wasm`, `index.pck`).

---

## 🎮 Game Modes & Maze Sectors

| Sector | Name | Grid Size | Difficulty |
| :--- | :--- | :--- | :--- |
| **01** | The Gauntlet | 11 × 11 | Beginner |
| **02** | Crossroads | 13 × 13 | Easy |
| **03** | The Labyrinth | 15 × 15 | Easy+ |
| **04** | Winding Paths | 17 × 17 | Medium |
| **05** | The Tangle | 19 × 19 | Medium+ |
| **06** | Neural Knot | 21 × 21 | Hard |
| **07** | The Abyss | 23 × 23 | Hard+ |
| **08** | Chaos Grid | 25 × 25 | Expert |
| **09** | The Web | 27 × 27 | Master |
| **10** | Infinite Void | 29 × 29 | Extreme |

---

## 🚀 How to Setup & Run Locally

Web browsers enforce strict security policies regarding camera permissions. To run the game, **you must serve it over an HTTP server**.

### Method 1: Python Built-In HTTP Server (Recommended)
```bash
# 1. Clone the repository
git clone https://github.com/Me-jithin/maze-action-runner.git
cd maze-action-runner

# 2. Start Python server
python -m http.server 8000
```
👉 Open **`http://localhost:8000`** in Chrome, Edge, or Safari.

### Method 2: Node.js / NPM HTTP Server
```bash
npx http-server -p 8000
```

---

## 🐙 Git Workflow & Repository Management

### Initializing and Pushing Updates
```bash
# 1. Clone or initialize Git
git init
git remote add origin https://github.com/Me-jithin/maze-action-runner.git

# 2. Stage & Commit changes
git add .
git commit -m "feat: Add Three.js WebGL engine, MediaPipe Pose tracking, and PWA manifest"

# 3. Push to GitHub
git push -u origin main
```

---

## 📁 Repository Directory Structure

```
maze-action-runner/
├── index.html              # Console launcher & game HUD interface
├── sw.js                   # Progressive Web App (PWA) Service Worker
├── manifest.json           # PWA Web Manifest
├── favicon.svg             # Web icon
├── character.png           # 3D Player character sprite asset
├── menu-bg.png             # Console background graphic asset
├── assets/                 # Compiled Vite production bundle
│   ├── index-bwevoefn.css  # Cyberpunk HUD styling
│   └── index-h9jjt4ca.js   # Three.js 3D engine & MediaPipe Pose tracker
├── README.md               # Architecture, Development Guide & Controls
└── .gitignore              # Git exclusion manifest
```

---

## 📜 License
MIT License — Open Source for educational, creative coding, and computer vision projects.
