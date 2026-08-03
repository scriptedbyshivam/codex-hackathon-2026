# OpenAI Codex Technical Architecture Notes - Flux

This document describes the technical architecture and programming patterns implemented by **OpenAI Codex** during the development of **Flux**.

---

## 1. Single-File Architecture
To ensure the game runs instantly by double-clicking, all dependencies, styles, configurations, and scripts are self-contained inside [index.html](file:///c:/Users/Shivam%20Maurya/Desktop/project-bolt-sb1-kvihrgs8/project/index.html).

- **Styles**: Inline `<style>` block resets layout, hides overflows, locks the viewport for mobile play, and configures the touch action (`touch-action: none`) to prevent double-tap zooming.
- **Script IIFE**: Code is encapsulated inside an Immediately Invoked Function Expression (IIFE) to prevent global namespace pollution and ensure strict mode (`"use strict"`).

---

## 2. DPR-Aware Canvas 2D Game Loop
The rendering engine uses HTML5 Canvas 2D with dynamic Device Pixel Ratio scaling for ultra-crisp resolution on high-DPI (Retina) screens.

```javascript
function resize() {
  DPR = Math.min(window.devicePixelRatio || 1, 3);
  W = window.innerWidth;
  H = window.innerHeight;
  cvs.width = W * DPR;
  cvs.height = H * DPR;
  ctx.setTransform(DPR, 0, 0, DPR, 0, 0); // Normalize scaling
  // ...
}
```

### Delta Time (dt) Clamping
To prevent colliders from tunneling through thin obstacles when frames drop, the delta time is capped at `0.05` seconds (equivalent to a minimum 20 FPS rendering threshold).
```javascript
let dt = (now - lastTime) / 1000;
if (dt > .05) dt = .05; // Clamped physics step
```

---

## 3. WebAudio Synthesis & Scheduling
To avoid using asset files, all audio is generated procedurally.

### Audio Node Graph
```
OscillatorNode (Sine/Triangle/Sawtooth/Square) \
                                                 ---> GainNode (Volume Envelope) ---> AudioContext.destination
BufferSource (White Noise generator)           /
```

### Ahead-of-Time Beat Scheduler
A high-precision music scheduler polls at 25ms intervals, queuing up synthesizer notes just before they are played to maintain perfect tempo synchronization, even during main-loop frame drops.
- As the player's score increases, the interval formula `CFG.beat(score)` decreases, dynamically increasing the tempo.

---

## 4. Entity Component Model
The game manages lightweight JavaScript object structures for all dynamic entities (obstacles, coins, power-ups, portals, particles, popups, and motion trails).

### Physics Equations
- **Velocity**: `vy += g * GRAVITY * dt`
- **Position**: `y += vy * dt`
- **Rotational Inertia**: Tied directly to vertical velocity to create a natural flight banking effect: `rot = clamp(vy / 800, -0.5, 0.5)`

---

## 5. Collision & Near-Miss Mechanics
- **Collisions**: Checked frame-by-frame using Axis-Aligned Bounding Box (AABB) intersection overlays.
- **Near-Miss detection**: Triggers if the player's horizontal position passes the obstacle boundary, the player has not hit the obstacle, and the vertical clearance distance is within the combo boundary:
  ```javascript
  const clear = Math.min(playerTop - obstacleGapY, (obstacleGapY + obstacleGap) - playerBottom);
  if (clear < CFG.NEAR) { // CFG.NEAR = 14px
    // Trigger Combo increment, burst, sound and popup
  }
  ```

---

## 6. Cognitive Flow Telemetry (Anti-Burnout Math)
To measure attention dynamics, Codex programmed mathematical estimators evaluating Focus and Fatigue in real-time.

### Focus Score Formula
Focus is evaluated out of 100 based on reaction latency variance and panic-tapping.
$$Focus = 95 - (PanicFlips \times 4 + Var(Reactions) \times 250) + \min(25, Combo \times 1.5)$$
- **Reaction Time**: Evaluated at the instant of a flip:
  $$ReactionTime = \frac{DistanceToOncomingObstacle}{Speed}$$
- **Variance ($Var$)**: Represents rhythm instability. Highly variable reaction windows denote low concentration.

### Fatigue Index Formula
Fatigue is evaluated out of 100 based on timing variance in tap intervals and rapid consecutive flips (panic clicks):
$$Fatigue = \min(65, \frac{Var(Intervals)}{15000}) + \min(35, PanicFlips \times 5)$$
- If the player panic-taps (<180ms intervals), the Fatigue score climbs quickly.

---

## 7. Zen Guided Breathing Audio Synthesis
During Zen Mode, a low-frequency hum is generated procedurally to guide box-breathing exercises.
- **Oscillator**: A G2 note (`105Hz` sine wave) triggers a soothing deep hum.
- **LFO Volume Modulation**: An envelope follows a 4-second box-breathing cycle:
  - **Inhale (4s)**: Volume linearly ramps from $0$ to $0.18$.
  - **Hold (4s)**: Volume stays steady at $0.18$.
  - **Exhale (4s)**: Volume linearly ramps down from $0.18$ to $0$.
  - **Hold (4s)**: Volume stays silent at $0$.
- **Nodes**:
  ```
  Oscillator (105Hz Sine) ---> GainNode (Breathing Envelope) ---> MasterGain ---> AudioContext
  ```

---

## 8. WebAudio Spectrum Analysis (Visualizer)
A frequency analyzer node is connected directly to the master gain path to drive real-time background visualizations.
- **Node Routing**:
  ```
  Sound Sources (SFX / Bass) ---> MasterGainNode ---> AnalyserNode (FFT Size 128) ---> Speakers
  ```
- **Spectrum Rendering**: The rendering loop retrieves current frequency bin byte data using `analyser.getByteFrequencyData()`. A dynamic mountain-like waveform shape is calculated and screen-blended (`ctx.globalCompositeOperation = 'screen'`) in the background sky layer, scaling each bar's height based on frequency amplitudes.

---

## 9. Rhythm Synchronization Mechanics
In Rhythm Sync mode, gameplay obstacles are synchronized to the music.
- **Beat Spawning**: When the beat scheduler triggers a note, it calls `spawnRhythmOb(beatTime)`. To make the obstacle reach the player's horizontal coordinate (`playerX`) exactly at the millisecond the note plays:
  $$\Delta t_{beat} = t_{beat} - t_{current}$$
  $$X_{spawn} = playerX + Speed \times \Delta t_{beat}$$
- **Rhythm Feedback Math**: When a gravity flip occurs, the system evaluates the absolute time difference between the current audio context time and the nearest obstacle's scheduled beat time:
  $$\text{Timing Difference} = |t_{current} - t_{beat}|$$
  - **Perfect**: $\text{Difference} < 80\text{ms}$
  - **Great**: $\text{Difference} < 160\text{ms}$
  - **Good**: $\text{Difference} < 260\text{ms}$
  - **Off-Beat**: $\text{Difference} \ge 260\text{ms}$

---

## 10. Local Session History Serialization
To track cognitive freshness over multiple sessions, Flux saves historical metrics in the browser's sandbox.
- **Data Shape**:
  ```json
  {
    "score": 45,
    "focus": 88,
    "fatigue": 22,
    "date": 1782974910243
  }
  ```
- **Serialization**: Appended to a JSON list serialized in `localStorage` under key `flux_history` upon death. The list size is capped at the last 8 runs to prevent memory storage bloating.


