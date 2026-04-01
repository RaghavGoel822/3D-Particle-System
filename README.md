# 🌌 Interactive 3D Particle System (`cosmos.html`)

A mesmerizing, real-time interactive 3D particle simulation powered by **Three.js** and **MediaPipe Hand Tracking**. Control a universe of 15,000 glowing particles using just your hand gestures through your webcam!

## ✨ Features

- **Real-Time Hand Tracking:** Uses Google's MediaPipe AI models to detect hand landmarks instantly.
- **Dynamic 3D Particle System:** A performance-optimized Three.js simulation running 15,000 particles simultaneously with additive blending.
- **Gesture-Based Morphing:**
  - ✊ **Fist (0 Fingers):** Mystic Cube / Elastic Cuboid (morphs dynamically based on hand position).
  - ☝️ **1 Finger:** Heart.
  - ✌️ **2 Fingers:** Flower.
  - 🤟 **3 Fingers:** Saturn (with planetary rings).
  - 🖐️ **4 Fingers:** Fireworks (featuring explosive particle physics and simulated gravity).
  - ✋ **5 Fingers:** Pentagon Prism.
- **Interactive Controls:**
  - 🌈 **Move Hand Horizontal/Vertical:** Dynamically scrubs through a vibrant HSL color mapping.
  - 🤏 **Pinch Gesture:** Collapses the entire particle system inwards, acting like a gravitational singularity.
- **Responsive Design:** Automatically adjusts to window resizing without distorting the scene.

## 🚀 How to Run

Because this project requests access to your webcam (`navigator.mediaDevices.getUserMedia`), it must be served from a secure context (`https://` or `localhost`). You cannot just double-click the HTML file to open it in a browser `file://` scheme.

### Option 1: Live Server (VS Code)
1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension by Ritwick Dey.
3. Right-click on `cosmos.html` and select **"Open with Live Server"**.

### Option 2: Python HTTP Server
Open a terminal in the project directory and run one of the following commands:
- Python 3.x: `python -m http.server 8000`
- Node.js (via npx): `npx serve-handler`
Then navigate to `http://localhost:8000/cosmos.html` in your web browser.

## 🛠️ Technologies Used

- **HTML5 / CSS3:** Structure and clean UI overlay.
- **JavaScript (ES6):** Core animation loop and logic interpolation.
- **[Three.js (r128)](https://threejs.org/):** The WebGL rendering framework driving the heavy lifting of 3D points.
- **[MediaPipe Hands](https://developers.google.com/mediapipe):** Google's on-device machine learning solution for fast, robust hand and finger tracking.

## 🎮 Controls Summary

| Gesture / Action       | Visual Effect                             |
| ---------------------- | ----------------------------------------- |
| **Close hand (Fist)**  | Particle constellation becomes a Cube/Cuboid   |
| **Raise 1 Finger**     | Interpolates into a Heart shape           |
| **Raise 2 Fingers**    | Interpolates into a Flower contour        |
| **Raise 3 Fingers**    | Interpolates into the planet Saturn       |
| **Raise 4 Fingers**    | Sparks a continuous Fireworks display     |
| **Raise 5 Fingers**    | Interpolates into a layered Pentagon Prism|
| **Pinch fingers**      | Constricts entire particle field inwards  |
| **Move hand**          | Shifts particle hue via lerp smoothly     |

## ⚠️ Troubleshooting

- **"Camera Error" Log:** Ensure your webcam is not being used by another application (like Zoom or Teams) and that you granted browser permissions when prompted.
- **Loading indefinitely:** Check your browser's Developer Console (`F12`). A strict CORS policy or AdBlocker might be blocking the MediaPipe Model loading from `cdn.jsdelivr.net`.
