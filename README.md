Here is a professional, ready-to-use `README.md` file for your project. You can copy and paste this directly into your repository.

-----

# ✨ 3D Hand-Gesture Particle System

A real-time, interactive 3D particle simulation that morphs into different mathematical shapes based on hand gestures detected via webcam. Built with **Three.js** for rendering and **Google MediaPipe** for computer vision.

-----

## 🎮 Demo & Features

The system tracks your hand in real-time (using GPU acceleration) to control 8,000+ individual particles.

  * **Shape Morphing:** Change the particle cloud into complex shapes (Sphere, Heart, Saturn, Flower) simply by holding up fingers.
  * **Physics Interaction:**
      * **Implosion:** Pinch your thumb and index finger to suck particles inward.
      * **Explosion:** Stretch your hand wide to scatter particles outward with chaotic noise.
      * **Equilibrium:** Relax your hand to return particles to their stable floating state.
  * **Smooth Transitions:** Uses Linear Interpolation (Lerp) to ensure movements are fluid and organic, avoiding jittery tracking artifacts.
  * **Dynamic Coloring:** Particles shift hues based on velocity and expansion intensity.

-----

## 🕹️ Controls / Gestures

Ensure your hand is visible to the camera.

| Gesture | Action | Visual Effect |
| :--- | :--- | :--- |
| **1 Finger Up** | Morph Shape | 🌐 Sphere |
| **2 Fingers Up** | Morph Shape | ❤️ Heart |
| **3 Fingers Up** | Morph Shape | 🪐 Saturn (Planet + Ring) |
| **4 Fingers Up** | Morph Shape | 🌸 Abstract Flower |
| **Pinch (Thumb+Index)** | Physics | **Implode:** Particles shrink/darken |
| **Wide Stretch** | Physics | **Explode:** Particles burst/flash white |
| **Relaxed Hand** | Physics | **Stable:** Particles float gently |

-----

## 🚀 Installation & Setup

**Note:** Due to browser security restrictions regarding Webcams and ES Modules, **you cannot simply double-click the `index.html` file.** You must run it through a local server.

### Option A: VS Code (Easiest)

1.  Open the project folder in **VS Code**.
2.  Install the **"Live Server"** extension.
3.  Right-click `index.html` and select **"Open with Live Server"**.

### Option B: Node.js

1.  Open your terminal in the project folder.
2.  Run:
    ```bash
    npx serve
    ```
3.  Open the localhost link provided (usually `http://localhost:3000`).

### Option C: Python

1.  Open your terminal in the project folder.
2.  Run:
    ```bash
    python -m http.server
    ```
3.  Go to `http://localhost:8000`.

-----

## 🛠️ Configuration

You can tweak the physics and visuals by modifying the constants at the top of the `<script>` tag in `index.html`:

```javascript
// Number of particles (Lower this if lagging)
const PARTICLE_COUNT = 8000; 

// Size of individual dots
const PARTICLE_SIZE = 0.15; 

// How fast shapes transform (Lower = Smoother/Slower)
const MORPH_SPEED = 0.05; 
```

## 🧠 How It Works

1.  **Vision:** `MediaPipe HandLandmarker` analyzes the webcam feed \~30 times per second to find 21 skeletal points on the hand.
2.  **Logic:**
      * **Finger Counting:** Compares the Y-coordinates of finger tips vs knuckles.
      * **Pinch Detection:** Calculates the Euclidean distance between the Thumb Tip and Index Tip.
3.  **Rendering:** `Three.js` manages a `BufferGeometry` where every vertex is updated every frame.
      * When a gesture changes, a new `targetPositions` array is calculated using parametric math equations.
      * The render loop interpolates current positions to target positions.

## 🤝 Contributing

Feel free to fork this project and add new shapes\! Look for the `calculateTargetShape` function to add your own mathematical formulas.

## 📄 License

This project is open-source. Feel free to use it for personal or educational purposes.