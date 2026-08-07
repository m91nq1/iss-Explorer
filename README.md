# 🚀 ISS Explorer

[![Live Demo](https://img.shields.io/badge/Live%20Demo-https%3A%2F%2Fiss--explorer--2026--v2.web.app-brightgreen?style=for-the-badge&logo=firebase)](https://iss-explorer-2026-v2.web.app/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.3-646CFF?style=for-the-badge&logo=vite)](https://vitejs.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-0.183-black?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore%20%26%20Hosting-FFCA28?style=for-the-badge&logo=firebase)](https://firebase.google.com/)

An interactive, 3D animated web application simulating microgravity exploration, lunar science, and life aboard the International Space Station (ISS). Built with **React 19**, **Three.js**, **Cannon-es**, **Framer Motion**, and **Firebase**.

🔗 **Live Website**: [https://iss-explorer-2026-v2.web.app/](https://iss-explorer-2026-v2.web.app/)

---

## 🌟 Key Features

### 🌍 Cupola Experience & 3D Earth
- **360° Interactive Earth View**: Rendered with high-fidelity textures and interactive 3D hotspot markers.
- **Hotspot Projection**: Projects 3D world coordinates onto the 2D DOM screen space in real time.

### 🔭 Interactive 3D Solar System Lab
- **Real-Time Planetary Physics**: Simulated orbital motion and rotation using **Three.js**.
- **Planet Data Telemetry**: Click any planet to reveal real-time scientific telemetry (surface temperature, gravity, diameter, and astronomical facts).
- **Smooth Speed Controls**: Tuned rotation and revolution rates for clear observation.

### 🌔 Moon Exploration & Artemis Roadmap
- **Apollo 11 Legacy**: Interactive telemetry grid highlighting historical milestones (Sea of Tranquility landing, 1/6th gravity, fuel descent statistics).
- **Artemis Program Timeline**: Step-by-step roadmap from **Artemis I (2022)** through **Artemis III (2027)** and future **South Pole Base Camp (2030+)**.
- **Lunar Scientific Instruments**: Accordion breakdown of active instruments (**NSS**, **LEMS**, **LMS**, **LISTER**, **LPV**, **LDA**).
- **In Situ Resource Utilization (ISRU)**: Analysis of oxygen extraction from regolith, water ice mining at lunar poles, and Helium-3 fusion potential.

### 🎮 Mission Training (Games Hub)
Interactive mini-simulations for astronaut skill mastery:
1. 🛰️ **Asteroid Slingshot** — Gravitational trajectory interceptor game.
2. 🧑‍🚀 **EVA Rescue** — Microgravity crew retrieval mini-game.
3. 🚪 **Storm Lockdown** — Emergency hatch sealing & radiation lockdown.
4. 🚀 **Asteroid Belt Run** — High-speed debris field navigation.
5. 🛡️ **Debris Shield** — Magnetic shield array deployment.
6. 🔧 **Tool Recovery** — Microgravity tether tool retrieval.
7. ⭐ **Star Map Align** — Celestial constellation silhouette alignment.

### 📡 Mission Control & Real-Time Firebase Integration
- **Live Form Uplink**: Integrated with **Firebase Firestore** to record user messages (`messages` collection) in real time.
- **Direct Contact**: Direct communication uplink channel configured for `Ljmginqi0.1@gmail.com`.

### ♿ Accessibility & Performance Tiering
- **Performance Quality Modes**: High, Balanced, and Low quality presets adjusting DPR, particle counts, and rendering budgets.
- **Reduced Motion Support**: Detects `prefers-reduced-motion` settings to fallback smoothly for users prone to motion sickness.

---

## 🛠️ Tech Stack

- **Frontend**: [React 19](https://react.dev/), [Vite](https://vitejs.dev/)
- **3D Graphics & Physics**: [Three.js](https://threejs.org/), [Cannon-es](https://github.com/pmndrs/cannon-es)
- **Animations & Micro-interactions**: [Framer Motion](https://www.framer.com/motion/), [Anime.js](https://animejs.com/)
- **Backend & Hosting**: [Firebase Firestore](https://firebase.google.com/docs/firestore), [Firebase Hosting](https://firebase.google.com/docs/hosting)
- **Styling**: Modern CSS with HSL variables, glassmorphism, and responsive grid layouts

---

## 💻 Getting Started Locally

### Prerequisites
- Node.js `v18.x` or higher
- npm `v9.x` or higher

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/iss-explorer.git
   cd iss-explorer
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Start the Development Server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:5173](http://localhost:5173) in your browser.

4. **Build for Production**
   ```bash
   npm run build
   ```

---

## 🔥 Firebase Configuration & Deployment

### Deployment to Firebase Hosting

1. Install Firebase CLI globally (if not installed):
   ```bash
   npm install -g firebase-tools
   ```

2. Authenticate and select project:
   ```bash
   firebase login
   firebase use iss-explorer-2026-v2
   ```

3. Build and deploy:
   ```bash
   npm run build
   firebase deploy
   ```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
# iss-Explorer
