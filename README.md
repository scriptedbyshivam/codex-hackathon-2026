# 🧘 Flux: Flow-State Trainer & Micro-Break Companion

> **An Interactive Cognitive Wellness Tool & Offline-First Retro Runner Built Entirely by OpenAI Codex.**

---

[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Web Audio API](https://img.shields.io/badge/Web_Audio-Procedural-00f0ff)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![Canvas 2D](https://img.shields.io/badge/HTML5_Canvas-DPR_Aware-ffd93d)](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)
[![Offline First](https://img.shields.io/badge/Offline_First-Yes-4ecdc4)](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
[![Anti Burnout](https://img.shields.io/badge/Wellness-Anti--Burnout-ff6b6b)](#)

Flux is a single-file, compile-free, zero-dependency flow-state trainer designed to combat developer burnout and cognitive fatigue. Running completely client-side by double-clicking [index.html](file:///c:/Users/Shivam%20Maurya/Desktop/project-bolt-sb1-kvihrgs8/project/index.html), Flux calculates focus levels using real-time tapping telemetry, renders dynamic visual analytics, and provides audio-guided Box Breathing exercises to help programmers reset their minds during micro-breaks.

---

## 🎯 Hackathon Criteria Fit (The Winning Edge)

### 1. Technical Execution (50%)
*   **Zero External Assets:** The entire application resides in a single `index.html`. Every visual element, color palette, particle burst, and sound effect is generated procedurally at runtime.
*   **High Performance Loop:** A 60 FPS target loop driven by `requestAnimationFrame` with a clamped delta-time (`dt <= 0.05`) to prevent collision tunneling or frame-rate drops from breaking physics.
*   **DPR-Aware Graphics:** Dynamically adjusts rendering matrix using `ctx.setTransform(devicePixelRatio, ...)` to ensure ultra-sharp pixel fidelity on high-DPI (Retina) screens.

### 2. Impact & Problem Fit (20%)
*   **The Problem:** Developers suffer from long hours of typing, sensory fatigue, and burnout, which lowers focus.
*   **The Solution:** Flux is a cognitive diagnostic tool. Instead of wasting micro-breaks scrolling social media, developers play a fast-paced 60-second reflex round. Flux analyzes their performance trends and guides them through visual and auditory box-breathing to restore calm and focus.

### 3. Use of Codex (15%)
*   **Depth of Agentic Flow:** Flux was built through a multi-session agentic pipeline. Codex planned the architecture, implemented the physics layers, layered visual juice, synthesized WebAudio, and engineered the telemetry engine.
*   **Detailed Traceability:** Every prompting step and architecture decision is transparently documented inside [.codex/prompt_history.md](.codex/prompt_history.md) and [.codex/agent_architecture.md](.codex/agent_architecture.md).

### 4. Creativity & Originality (10%)
*   **Real-Time Telemetry:** Integrates game mechanics with cognitive science, measuring millisecond-level input variance to score human fatigue.
*   **Procedural Synth Engine:** Implements a full synthesizer, drum sequencer, and noise generator on top of the bare browser WebAudio API—delivering adaptive background scores with zero static audio files.

---

## ⚙️ How It Works (Cognitive Telemetry)

Flux acts as a passive diagnostic device by tracking three distinct input variables during play:

1.  **Obstacle Reaction Latency ($T_r$):** The precise millisecond duration between an obstacle entering the screen scroll region and the player's gravity flip.
2.  **Input Rhythm Consistency ($Var(T_f)$):** The variance in elapsed time between consecutive gravity flips. Controlled flow states produce low variance, whereas cognitive fatigue produces erratic pacing.
3.  **Panic-Tapping Frequency ($P_{tap}$):** Triggers when consecutive inputs occur within $180\text{ms}$, signaling a loss of mechanical control and heightened anxiety.

### The Telemetry Formulas

#### 🧠 Focus Score ($S_{focus}$)
Calculates focus levels out of 100:
$$S_{focus} = \max\left(10, \min\left(100, 95 - (P_{tap} \times 4 + Var(T_r) \times 250) + \min(25, Combo \times 1.5)\right)\right)$$

#### 🥱 Fatigue Index ($I_{fatigue}$)
Measures cognitive exhaustion levels:
$$I_{fatigue} = \min\left(65, \frac{Var(T_f)}{15000}\right) + \min(35, P_{tap} \times 5)$$

---

## 🚀 Key Features

*   **Flow Analytics Dashboard:** Renders split-screen analytics upon game over:
    *   *Radial Progress Gauges*: Displays Focus Score and Fatigue Index.
    *   *Timeline Line Graph*: Visualizes focus levels second-by-second across the entire run.
*   **Zen Box Breathing Mode:** Accessible with one tap (`Z` or `🧘`). Renders a breathing circle coach directing 4s inhalation, 4s hold, 4s exhalation, and 4s hold, paired with a procedurally synthesized $105\text{Hz}$ low-frequency hum.
*   **Selectable Sensory Themes:** Toggle palettes with `T` or the `🎨` button to cycle color spaces to match your focus environment:
    *   *Sunset (Classic)*: Warm amber, crimson, and deep twilight gradients.
    *   *Cyberpunk (High Contrast)*: Neon cyan, magenta, and dark grid gradients.
    *   *Zen Nordic (Muted)*: Frost teal, slate blue, and grey fjord mist gradients.
*   **Juicy Arcade Mechanics:** Features teleportation portals, expanding boss waves every 25 points, near-miss combo systems, shields, coin magnets, time freeze, and slow-motion powerups.

---

## 🎮 Controls & Interface

| Interaction | Action | Purpose |
| --- | --- | --- |
| `Space` / `↑` / `W` / Tap | **Gravity Flip** | Toggle vertical positioning ceiling / floor |
| `Z` / `🧘` button | **Zen Meditation** | Deactivate game, start Box Breathing break |
| `T` / `🎨` button | **Sensory Theme** | Cycle Sunset $\rightarrow$ Cyberpunk $\rightarrow$ Zen Nordic |
| `M` / `🔊` button | **Toggle Sound** | Mute / Unmute procedural synth engine |
| `P` / `Esc` / `⏸` button | **Pause** | Freeze game state (auto-pauses on tab blur) |
| `C` (on Game Over) | **Copy Analytics** | Share run metrics & focus stats to clipboard |

---

## 🛠️ Folder & Code Architecture

Flux is designed for clean readability, using comments to divide sections within [index.html](file:///c:/Users/Shivam%20Maurya/Desktop/project-bolt-sb1-kvihrgs8/project/index.html):

```
index.html                     the complete app (Inline CSS + JS + Canvas 2D + WebAudio)
PLANS.md                       milestone targets and initial design rules
AGENTS.md                      developer constraints for coding assistants
.codex/
  ├── prompt_history.md        chronological prompt sessions and code iterations
  └── agent_architecture.md    formulas, signal routing, and graphics math details
vercel.json                    Vercel static deploy headers
package.json                   Local development server configuration
```

---

## ⚡ Deployment & Local Run

### Double-Click Play (Zero Install)
Simply navigate to your project directory and double-click `index.html` to play fully offline.

### Local Development Server
To test using a hot-reloading dev server:
```bash
npm install
npm run dev
```

### Static Deploy (Vercel)
Flux is configured for instantaneous static hosting:
```bash
npx vercel
```
