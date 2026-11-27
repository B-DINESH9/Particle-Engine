# ✨ Particle Engine — 3D Interactive Particle Visualizer

A high-performance, real-time 3D particle engine that morphs **12,000 particles** between an animated 3D Fibonacci sphere, flowing RGB chroma-wave text, and full-color uploaded images — with live microphone audio reactivity and interactive cursor physics. Built with vanilla JavaScript and the HTML5 Canvas API in a single self-contained file.

🔗 **Live Demo:** [https://b-dinesh9.github.io/Particle-Engine/](https://b-dinesh9.github.io/Particle-Engine/)

---

## 🎬 Overview

Particle Engine starts as a rotating 3D rainbow sphere made of 12,000 glowing particles. As you type, upload an image, or turn on your microphone, the particles dynamically transform and react in real time:

- **Type any phrase** to morph particles into crisp, multi-line text shimmering with an animated **RGB Chroma Wave**.
- **Upload any image or logo** (`🖼️`) to reconstruct it out of 12,000 color-matched particles using the image's exact RGB pixel colors.
- **Enable live audio reactivity** (`🎤 Audio`) so voice, music, or ambient sound makes the particles pulse, expand, speed up, and bump to the beat.
- **Interact directly with your mouse** — hover to repel particles, click and drag to magnetically grab and paint with them, or double-click anywhere to reset back to the 3D sphere.

All particle states are stored in `Float32Array` typed arrays for smooth 60 FPS performance with minimal garbage collection overhead.

---

## 🚀 Features

| Feature | Description |
|---|---|
| **12,000 Particles** | High-density rendering for sharp text legibility and detailed full-color image formations |
| **True 3D Perspective Engine** | 3D coordinate system with perspective camera projection (`FOV = 550`, `CAMERA_Z = 600`) |
| **3D Fibonacci Sphere** | Golden-angle (`PHI`) distribution with continuous Y-axis rotation, orbital wobble, and rainbow hue cycling |
| **Real-Time Text Morphing** | Particles morph letter-by-letter as you type with automatic multi-line word wrapping and adaptive sizing |
| **RGB Chroma Wave** | Formed text glows with a smooth, flowing `hsla` rainbow wave across the canvas |
| **Full-Color Image Upload** | Upload any image (`image/*`); particles scale up to 70% of the viewport and match original RGB pixel colors |
| **Smart Background Filtering** | Automatically filters solid white backgrounds (`r, g, b > 240`) with an automatic fallback for mostly-white images |
| **Microphone Audio Reactivity** | Web Audio API (`AnalyserNode`) reacts to live sound volume — driving particle size, wave speed, rotation, and beat bump |
| **Repel & Drag-to-Paint** | Hover over formed shapes to gently repel particles, or hold click and drag to magnetically swirl and paint them |
| **Retina Support & Zero Dependencies** | Full `devicePixelRatio` scaling in a single standalone `index.html` file — no build tools or packages required |

---

## 📦 Getting Started

### Try Online

Open the live deployment directly in your browser:

👉 **[https://b-dinesh9.github.io/Particle-Engine/](https://b-dinesh9.github.io/Particle-Engine/)**

### Run Locally

1. **Clone the repository**

   ```bash
   git clone https://github.com/B-DINESH9/Particle-Engine.git
   cd Particle-Engine
   ```

2. **Open `index.html` in your browser**

   You can double-click `index.html` to open it directly, or run a local static server (recommended for microphone permissions in all browsers):

   ```bash
   npx serve ./
   ```

   *(Note: Modern browsers require `https://` or `localhost` to grant microphone access for `🎤 Audio`.)*

---

## 🎮 Usage & Controls

### UI Controls

| Control | Effect |
|---|---|
| **Text Input (`type a phrase here...`)** | Morphs particles into the typed phrase in real time (up to 100 characters); clearing returns to the 3D sphere |
| **🖼️ Image Upload Button** | Opens a file picker (`accept="image/*"`) and morphs particles into the uploaded image with matched RGB colors |
| **🎤 Audio Button** | Toggles live microphone input via Web Audio API so particles react to voice and music |

### Mouse Controls

| Action | Effect |
|---|---|
| **Move cursor over formed text/image** | Gently repels nearby particles within a `120px` radius |
| **Click and drag (`mousedown`)** | Magnetic grab / drag-to-paint mode — pulls and swirls particles along your cursor path |
| **Double-click anywhere** | Resets particles back to the rotating 3D sphere and clears active text/image inputs |

---

## 🏗️ Technical Architecture

### Rendering Pipeline

```
Text / Image / Mic Input
  → Off-screen Canvas Sampling (sampleTextPositions / sampleImagePositions / extractPixels)
  → Fisher-Yates Shuffle → 3D Target Coordinates & RGB Buffers
  → Spring-Damper Physics + Audio & Mouse Forces
  → Perspective 3D Projection → HTML5 Canvas Render Loop
```

### Core Systems

#### 1. Particle Data (`Float32Array` × 17)

All 12,000 particles store state in contiguous typed arrays:

| Arrays | Purpose |
|---|---|
| `px`, `py`, `pz` | Current 3D particle position |
| `vx`, `vy`, `vz` | Current 3D velocity |
| `tx`, `ty`, `tz` | Target 3D position (sphere, text, or image) |
| `ox`, `oy`, `oz` | Original Fibonacci sphere positions |
| `hue`, `phase` | Per-particle base hue and orbital wobble phase |
| `imgR`, `imgG`, `imgB` | Sampled RGB color channels when in image mode |

#### 2. Text & Image Sampling

- **Text (`sampleTextPositions`)**: Renders wrapped lines onto an off-screen canvas using `900` weight `Arial Black, Arial, sans-serif`, then samples pixels (`step = 2`) where alpha `> 120`.
- **Images (`sampleImagePositions`)**: Fits the uploaded image within `70%` of viewport width and height, computes an adaptive sampling step (`Math.max(1, Math.floor(Math.sqrt(area / (N * 0.8))))`) to distribute 12,000 particles across the image, skips solid white backgrounds (`r > 240 && g > 240 && b > 240`) unless fewer than 100 pixels remain, and shuffles target assignments with Fisher-Yates for organic transitions.

#### 3. Physics & Interaction

Each animation frame applies spring attraction toward rotated 3D targets, optional audio speaker-bump displacement (`currentVolume > 30`), mouse repulsion (`REPEL_RADIUS = 120`, `REPEL_FORCE = 8`) or magnetic drag (`isMouseDown`), and velocity damping (`0.82`):

```javascript
const sp = appState === 0 ? 0.02 : 0.025;
vx[i] += (targetX - px[i]) * sp;
vy[i] += (targetY - py[i]) * sp;
vz[i] += (targetZ - pz[i]) * sp;

vx[i] *= 0.82;
vy[i] *= 0.82;
vz[i] *= 0.82;
```

#### 4. 3D Perspective Projection

```javascript
const scale = FOV / (pz[i] + CAMERA_Z);
const sx = px[i] * scale + CX;
const sy = py[i] * scale + CY;
```

---

## ⚙️ Customization

You can adjust engine behavior directly in `index.html`:

- **Particle Count**: `const N = 12000;` (lower to `5000`–`8000` for older mobile devices, or raise for even denser images)
- **Mouse Repel Radius & Force**: `const REPEL_RADIUS = 120;` and `const REPEL_FORCE = 8;`
- **Camera Depth**: `const FOV = 550;` and `const CAMERA_Z = 600;`
- **Image Scale**: `Math.min((cW * 0.7) / img.width, (cH * 0.7) / img.height)` inside `sampleImagePositions`

---

## 📁 Project Structure

```
Particle-Engine/
├── index.html    # Complete self-contained application (HTML, CSS, JS)
└── README.md     # Project documentation
```

---

## 🌐 Browser Support

| Browser | Status |
|---|---|
| Chrome 90+ | ✅ Full support |
| Edge 90+ | ✅ Full support |
| Firefox 88+ | ✅ Full support |
| Safari 15+ | ✅ Full support |
| Mobile Browsers | ⚠️ Works; consider lowering `N` if frame rate drops on older devices |
