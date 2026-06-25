<p align="center">
  <img src="https://img.shields.io/badge/MediaPipe-Hands-00ffcc?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/WebAudio-API-ff003c?style=for-the-badge&logo=webrtc&logoColor=white" />
  <img src="https://img.shields.io/badge/Canvas-2D-3333ff?style=for-the-badge&logo=html5&logoColor=white" />
</p>

<h1 align="center">🖐️ HandConnect — Neon Aura AR</h1>

<p align="center">
  <strong>A real-time hand tracking augmented reality experience powered by MediaPipe and Web Audio.</strong><br/>
  Track your hands, create neon light trails, trigger shockwaves with pinch gestures, and watch lightning arc between your fingertips — all in the browser.
</p>

<p align="center">
  <a href="https://selfabhijeetkumar.github.io/HandConnect/">🚀 Try the Live Demo</a>
</p>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🖐️ **Real-Time Hand Tracking** | Detects up to 2 hands with 21 landmarks each using MediaPipe Hands |
| 🌈 **5 Neon Themes** | Rainbow, Cyberpunk, Lava, Ocean, and Galaxy — switch on the fly |
| ⚡ **Lightning Arcs** | Electric bolts jump between your fingertips when two hands come close |
| 💥 **Pinch Shockwaves** | Pinch your thumb and index finger to trigger expanding ripple effects |
| 🔊 **Reactive Audio** | Dynamic hum that responds to hand proximity + zap sounds on pinch |
| ✨ **Particle System** | Sparks continuously stream from all 10 fingertips with physics simulation |
| 🎭 **Matrix Rain Background** | Animated Katakana matrix rain that reacts to hand movement speed |
| 🌀 **Mandala Geometry** | Sacred geometry patterns drawn between all 10 fingertips of both hands |
| 📊 **Live HUD** | Real-time FPS counter, gesture detection, and hand spread percentage |

---

## 🛠️ Tech Stack

- **[MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html)** — ML-powered hand landmark detection
- **HTML5 Canvas 2D** — Multi-layer rendering with composite blend modes
- **Web Audio API** — Procedural sound synthesis (oscillators, gain nodes)
- **Vanilla JavaScript** — Zero dependencies, zero build tools
- **Glassmorphism UI** — Frosted glass panels with backdrop-filter blur

---

## 🚀 Getting Started

### Prerequisites
- A modern browser (Chrome, Edge, or Firefox recommended)
- A webcam

### Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/selfabhijeetkumar/HandConnect.git
   cd HandConnect
   ```

2. **Open `index.html`** in your browser
   ```bash
   # Option 1: Direct open
   open index.html

   # Option 2: Use a local server (recommended for camera access)
   npx serve .
   ```

3. **Grant camera permission** when prompted and click **"Enter Experience"**

> [!NOTE]
> Some browsers require HTTPS or localhost for camera access. If the camera doesn't work, try using a local dev server.

---

## 🎮 How to Use

| Action | Effect |
|--------|--------|
| **Show one hand** | Neon skeleton overlay with sparking fingertips |
| **Show two hands** | Rainbow gradient lines + lightning arcs between fingers |
| **Pinch** (thumb + index) | Shockwave ripple + zap sound effect |
| **Open/Close hand** | Gesture detection (Open Hand / Fist) displayed in HUD |
| **Move hands fast** | Matrix rain accelerates, background reacts |
| **Bring hands close** | Audio hum intensifies, lightning becomes more frequent |

---

## 🎨 Themes

| Theme | Color Palette |
|-------|---------------|
| 🌈 **Rainbow** | Full HSL spectrum cycling |
| 🤖 **Cyberpunk** | Electric red `#ff003c` + Cyan `#00f0ff` |
| 🌋 **Lava** | Warm oranges and deep reds |
| 🌊 **Ocean** | Cool teals and aqua blues |
| 🌌 **Galaxy** | Deep purples and violet hues |

---

## 📁 Project Structure

```
HandConnect/
└── index.html     # Single-file application (HTML + CSS + JS)
```

Yes, the entire app is a **single HTML file** — no build tools, no bundlers, no frameworks. Just open and run.

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-effect`)
3. Commit your changes (`git commit -m 'Add amazing new effect'`)
4. Push to the branch (`git push origin feature/amazing-effect`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  Made with 💜 by <a href="https://github.com/selfabhijeetkumar">Abhijeet Kumar</a>
</p>