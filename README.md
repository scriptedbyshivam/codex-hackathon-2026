# 🧘 Flux: Cognitive Flow-State Trainer

> A single-file, compile-free, zero-dependency cognitive wellness tool and arcade runner. Designed to combat programmer burnout and evaluate real-time attention dynamics.

---

## 📋 Project Metadata
* **Lead Developer:** Shivam Maurya
* **Selected Track:** Vibe Coding / Games / Creative
* **Project Type:** Single-File Static Web Application (Offline-First)
* **Target Audience:** Desk workers, software engineers, and digital professionals experiencing cognitive fatigue.

---

[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Web Audio API](https://img.shields.io/badge/Web_Audio-Procedural-00f0ff)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![Canvas 2D](https://img.shields.io/badge/HTML5_Canvas-DPR_Aware-ffd93d)](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)
[![Offline First](https://img.shields.io/badge/Offline_First-Yes-4ecdc4)](#)
[![Vercel Deployment](https://img.shields.io/badge/Vercel-Deployed-000000?logo=vercel&logoColor=white)](https://codex-hackathon-drab.vercel.app/)

---

## 📖 Overview

**Flux** is designed as a zero-friction "Flow-State Trainer." It serves as a high-performance gravity-flip runner integrated with real-time cognitive telemetry, interactive data visualization, and deep audio-guided meditation.

Instead of scrolling social media during work pauses, Flux invites users to play a quick, high-focus reflex game. By capturing millisecond-level input patterns, the system calculates cognitive focus metrics in real time. Upon game completion, players receive a detailed focus dynamics report and can engage in an audio-guided breathing exercise to reset their minds before returning to work.

Everything runs locally by double-clicking a single [index.html](file:///c:/Users/Shivam%20Maurya/Desktop/project-bolt-sb1-kvihrgs8/project/index.html) file. There are no assets to load, no compilers to run, and no network dependencies.

---

## 🧠 Problem Statement: Desk Burnout & Cognitive Fatigue

Modern professionals face significant mental exhaustion due to prolonged screen focus. Current wellness solutions often fall short due to:
*   **Heavy Friction:** Requirements for logins, downloads, paid accounts, or active internet connections.
*   **Passive Breaks:** Static screens fail to actively "reset" focus or measure actual cognitive recovery.
*   **Lack of Telemetry:** Users cannot quantify their fatigue levels or track reaction latency to determine if focus has truly returned.

---

## ⚙️ Technical Architecture (Zero-Dependency)

Flux is built as a 100% self-contained single-file codebase, ensuring it can run anywhere—even from a flash drive without an internet connection.

| Component | Technology | Implementation Details |
| :--- | :--- | :--- |
| **Rendering** | HTML5 Canvas 2D | Uses dynamic Device Pixel Ratio (DPR) normalization for rendering crisp, high-resolution graphics on 4K/Retina displays. |
| **Logic** | Vanilla JavaScript | ES6+ Strict Mode operating at 60 FPS utilizing `requestAnimationFrame` with delta-time (`dt`) clamping at `0.05` to prevent tunneling. |
| **Audio** | Web Audio API | 100% procedural sound (oscillators, buffers, filters); zero external audio files. |
| **Analytics** | AnalyserNode | FFT size 128 connected to master output for real-time frequency-driven sky visualizations. |
| **Storage** | localStorage | Client-side sandboxed serialization for scores, visual theme settings, and long-term focus trends. |

---

## 🎯 Core Mechanics & Scientific Telemetry

### A. Cognitive Telemetry Engine
The engine monitors physical inputs during gameplay to compute two primary attention metrics in real time:

*   **Focus Score (0-100):** Derived from reaction times. The system calculates the distance to obstacles during gravity flips:
    $$S_{focus} = \max\left(10, \min\left(100, 95 - (P_{tap} \times 4 + Var(T_r) \times 250) + \min(25, Combo \times 1.5)\right)\right)$$
    Where $Var(T_r)$ represents the statistical variance of obstacle reaction latency, and $P_{tap}$ represents panic flips (<180ms intervals).
*   **Fatigue Index (0-100):** Evaluated through tapping interval variance. High "panic-tapping" frequency indicates increased cognitive load:
    $$I_{fatigue} = \min\left(65, \frac{Var(T_f)}{15000}\right) + \min(35, P_{tap} \times 5)$$

### B. Interactive Analytics Dashboard
Upon game over, Flux transitions into a split-screen dashboard displaying:
*   **Radial Progress Gauges:** Renders focus and fatigue scores with color-coded alerts indicating cognitive wellness levels.
*   **Focus Timeline Chart:** A canvas-drawn line chart showing your focus changes second-by-second across the run, letting you see exactly when your concentration lapsed.
*   **Historic Insights:** Accessible via the `📈` button or pressing `I`, rendering a detailed progress chart comparing focus vs fatigue across your last 8 sessions.

### C. ZenGuided Box Breathing Mode
Accessed via the 🧘 button or `Z` key, this mode transitions the application into a meditative environment:
*   **Visual Coaching:** An expanding visual guide leads the user through Box Breathing (4s Inhale, 4s Hold, 4s Exhale, 4s Hold).
*   **Auditory Guide:** A synthesized $105\text{Hz}$ deep sine wave (G2 note) pulses in volume envelope sync with the breath cycle, providing a calming immersive guide.

### D. Visual Accessibility & Themes
Users can cycle through three distinct color-blind-friendly themes (T key) designed for different environmental needs:
1.  **Sunset (Classic):** Indigo, crimson, and amber twilight gradients.
2.  **Cyberpunk (High Contrast):** Neon cyan, hot pink, and dark grids for low-vision accessibility.
3.  **Zen Nordic (Muted):** Muted slate, grey mist, and frost-blue to reduce sensory overload.

---

## 🛠️ How It Was Built (The OpenAI Codex Story)

Flux was built in an iterative, multi-stage agentic loop guided by **OpenAI Codex**. The project evolved through seven major engineering milestones:

1.  **Core Game Engine:** Establishing the Canvas rendering loop, constant-velocity horizontal scrolling, gravity-flip physics, and basic AABB collision detection.
2.  **Visual Polish & Juice:** Engineering particle emitters, screen-shake triggers, motion trails, speed lines, and popup notifications.
3.  **Procedural Audio System:** Developing the WebAudio synth wrapper, procedural SFX generators, and the ahead-of-time tempo scheduler.
4.  **Mobile & State Handling:** Adding pointer event wrappers, local persistence handlers for scores, and visibility timers to pause the game automatically when switching browser tabs.
5.  **Cognitive Telemetry & Dashboard:** Writing the timing collectors and math formulas to compute attention statistics, and drawing the analytics dashboard and line graph.
6.  **Zen Mode & Accessibility Themes:** Coding the Box Breathing LFO volume-modulated synthesizer and designing the selectable color-theme configurations.
7.  **Advanced UI & Analytics Expansion:** Integrating WebAudio Analyser nodes, and building multi-run local storage serialization for tracking historic cognitive insights dashboard.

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

---

## 🔗 Project Links
*   **Live Deployment Link:** [https://codex-hackathon-drab.vercel.app/](https://codex-hackathon-drab.vercel.app/)
*   **GitHub Repository:** [https://github.com/scriptedbyshivam/codex-hackathon-2026](https://github.com/scriptedbyshivam/codex-hackathon-2026)
*   **Google Doc Project Description:** [Google Doc Link](https://docs.google.com/document/d/1-BQzJ5J4RmQKLXLNiX9MR8FtNwmu_eq48dsbi44Hj6k/edit?tab=t.0#heading=h.1zth0a3mhug3)
