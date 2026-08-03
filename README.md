# 🧘 Flux: Flow-State Trainer & Micro-Break Companion

> A single-file, compile-free, zero-dependency cognitive wellness tool and arcade runner. Designed to combat programmer burnout and evaluate real-time attention dynamics.

---

[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Web Audio API](https://img.shields.io/badge/Web_Audio-Procedural-00f0ff)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![Canvas 2D](https://img.shields.io/badge/HTML5_Canvas-DPR_Aware-ffd93d)](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)
[![Offline First](https://img.shields.io/badge/Offline_First-Yes-4ecdc4)](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
[![Anti Burnout](https://img.shields.io/badge/Wellness-Anti--Burnout-ff6b6b)](#)

---

## 📖 Overview

**Flux** is a self-contained web application designed as an anti-burnout tool for developers and desk workers. In today's high-pressure engineering environments, continuous screen time leads to severe cognitive fatigue, repetitive stress, and loss of concentration. 

Instead of scrolling social media during work pauses, Flux invites users to play a quick, high-focus reflex game. By capturing millisecond-level input patterns, the system calculates cognitive focus metrics in real time. Upon game completion, players receive a detailed focus dynamics report and can engage in an audio-guided breathing exercise to reset their minds before returning to work.

Everything runs locally by double-clicking a single [index.html](file:///c:/Users/Shivam%20Maurya/Desktop/project-bolt-sb1-kvihrgs8/project/index.html) file. There are no assets to load, no compilers to run, and no network dependencies.

---

## 🧠 Core Wellness Systems

### 1. Real-Time Attention Telemetry
Flux measures the player's cognitive state through input telemetry. Rather than simply tracking score, the engine monitors raw interaction metrics:
*   **Obstacle Reaction Latency ($T_r$):** The precise millisecond interval between an obstacle entering the screen scroll region and the player's gravity flip.
*   **Input Rhythm Consistency ($Var(T_f)$):** The variance in time elapsed between consecutive gravity flips. A calm flow state results in a stable rhythm, while exhaustion results in highly irregular timing.
*   **Panic-Tapping Frequency ($P_{tap}$):** Counts occurrences of consecutive inputs registered within $180\text{ms}$. High panic-tapping indicates frantic, uncoordinated reactions rather than focused planning.

#### Telemetry Mathematics
The telemetry engine applies two core formulas to evaluate performance:

*   **Focus Score ($S_{focus}$):** Scales from 10 to 100 based on reaction variance and input accuracy:
    $$S_{focus} = \max\left(10, \min\left(100, 95 - (P_{tap} \times 4 + Var(T_r) \times 250) + \min(25, Combo \times 1.5)\right)\right)$$
*   **Fatigue Index ($I_{fatigue}$):** Scales from 0 to 100, evaluating tap-rhythm variance and stress panic triggers:
    $$I_{fatigue} = \min\left(65, \frac{Var(T_f)}{15000}\right) + \min(35, P_{tap} \times 5)$$

### 2. Interactive Analytics Dashboard
Upon game over, Flux transitions into a split-screen analytics layout:
*   **Radial Progress Gauges:** Renders focus and fatigue scores with color-coded alerts indicating cognitive wellness levels.
*   **Focus Timeline Graph:** A canvas-drawn line chart showing your focus changes second-by-second across the run, letting you see exactly when your concentration lapsed.

### 3. Guided Box Breathing (Zen Mode)
Clicking the 🧘 icon or pressing `Z` shifts the application into a meditation state:
*   **Visual Guide:** Renders an expanding and contracting circle guiding the user through Box Breathing cycles (4s Inhale, 4s Hold, 4s Exhale, 4s Hold).
*   **Auditory Guided Hum:** The WebAudio engine synthesizes a low-frequency $105\text{Hz}$ sine wave (G2 note) that matches the breathing cycle. The volume rises slowly during inhalation and fades out during exhalation, creating a calming, immersive experience.

### 4. Real-Time WebAudio Spectrum Visualizer
The background features an interactive frequency waveform visualizer:
*   **Audio Analyser Integration:** Reads frequencies directly from the master gain node using WebAudio `AnalyserNode`.
*   **Dynamic Sky Waves:** Renders a glowing, screen-blended audio spectrum wave in the background sky, pulsing in real time to the beats and sound effects.

### 5. Rhythm Sync Game Mode
A custom training program that tests audio-visual synchronization:
*   **Beat-Locked Spawns:** Obstacles are spawned exactly in sync with the beats of the procedural bassline.
*   **Rhythm Feedback Engine:** Checks flip timing accuracy relative to the beat and triggers floating popups (`PERFECT!`, `GREAT!`, `GOOD!`, `OFF-BEAT`) based on millisecond differences.

### 6. Historic Cognitive Insights
Tracks long-term freshness and concentration trends:
*   **Session History Storage:** Saves performance parameters (Focus, Fatigue, Score) to a local list in `localStorage` after each run.
*   **Multi-Session Trend Dashboard:** Accessible via the `📈` button or pressing `I`, rendering a detailed progress chart comparing focus vs fatigue across your last 8 sessions.

---

## 🎨 Sensory Themes (Accessibility)
To prevent sensory overload, players can cycle through three custom visual themes by pressing `T` or clicking the `🎨` button:
1.  **Sunset (Classic):** A rich gradient shifting through deep indigo, warm crimson, and amber twilight.
2.  **Cyberpunk (High Contrast):** High-contrast neon cyan, hot pink, and dark purple grids to maximize readability.
3.  **Zen Nordic (Muted):** Cool frost teal, slate blue, and grey fjord mist, designed to reduce visual strain.

---

## ⚙️ Technical Architecture

### 1. High-Performance Canvas Loop
The rendering engine is engineered using pure Canvas 2D. 
*   **DPR-Aware Scaling:** Dynamically scales the canvas based on the browser's `devicePixelRatio` to prevent blurring on high-resolution Retina screens.
*   **Delta-Time Clamping:** Calculates real time delta (`dt`) between frames, clamping it to a maximum of `0.05` seconds. This prevents physics bugs or colliders tunneling through obstacles if frames drop.

### 2. Procedural WebAudio Engine
To keep the application entirely self-contained, Flux generates all audio on the fly:
*   **Audio Synthesis:** Creates synth chimes, white-noise explosions, and power-up fanfares procedurally using standard Oscillator and Buffer nodes.
*   **Sequenced Bassline:** Schedules an 8-note synth bassline using a forward scheduler. The tempo is tied directly to the player's score via the `CFG.beat(score)` function, increasing the tempo dynamically as the game intensifies.
*   **Autoplay Compliance:** Initializes the AudioContext lazily on the first user interaction (touch, click, key press) to comply with browser safety guidelines.

---

## 🛠️ How It Was Built (The OpenAI Codex Story)

Flux was built in an iterative, multi-stage agentic loop guided by **OpenAI Codex**. The project evolved through seven major engineering milestones:

1.  **Core Game Engine:** Establishing the Canvas rendering loop, constant-velocity horizontal scrolling, gravity-flip physics, and basic AABB collision detection.
2.  **Visual Polish & Juice:** Engineering particle emitters, screen-shake triggers, motion trails, speed lines, and popup notifications.
3.  **Procedural Audio System:** Developing the WebAudio synth wrapper, procedural SFX generators, and the ahead-of-time tempo scheduler.
4.  **Mobile & State Handling:** Adding pointer event wrappers, local persistence handlers for scores, and visibility timers to pause the game automatically when switching browser tabs.
5.  **Cognitive Telemetry & Dashboard:** Writing the timing collectors and math formulas to compute attention statistics, and drawing the analytics dashboard and line graph.
6.  **Zen Mode & Accessibility Themes:** Coding the Box Breathing LFO volume-modulated synthesizer and designing the selectable color-theme configurations.
7.  **Advanced Rhythmic & Analytics Expansion:** Integrating WebAudio Analyser nodes, building multi-run local storage serialization for tracking historic cognitive insights, and coding the beat-synchronized Rhythm Sync gameplay mode.

Detailed records of each development step can be found inside [.codex/prompt_history.md](.codex/prompt_history.md) and [.codex/agent_architecture.md](.codex/agent_architecture.md).

---

## 🕹️ Controls & Keys

| Action | Keys / Input | Purpose |
| --- | --- | --- |
| **Gravity Flip** | `Space` / `↑` / `W` / Tap | Toggle vertical positioning ceiling / floor |
| **Zen Breathing** | `Z` / `🧘` button | Start Box Breathing session |
| **Cycle Theme** | `T` / `🎨` button | Cycle color themes |
| **Toggle Sound** | `M` / `🔊` button | Mute / Unmute procedural synth engine |
| **Pause Game** | `P` / `Esc` / `⏸` button | Pause game state |
| **Cognitive Insights** | `I` / `📈` button | Toggle multi-run historic focus trends dashboard |
| **Toggle Game Mode** | `R` (on Title screen) | Switch game mode between ENDLESS / RHYTHM |
| **Copy Analytics** | `C` (on Game Over) | Copy run statistics to clipboard |

---

## ⚡ Running Locally

### Quick Play
Simply download the directory and double-click `index.html` to run the application in any modern web browser.

### Local Development Server
To launch with a hot-reloading Vite dev server:
```bash
npm install
npm run dev
```
