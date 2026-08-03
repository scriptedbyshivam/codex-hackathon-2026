# Flux — Build Plan

A one-tap gravity-flip endless runner. Single self-contained `index.html` (inline CSS + vanilla JS + Canvas 2D + WebAudio). No backend/assets/build/network. Runs by double-clicking.

## Architecture (single file)

- `<style>`: full-viewport canvas, no-scroll, touch-action none, colour-blind palette vars.
- `<canvas id="game">`: DPR-scaled; all rendering via 2D context.
- `<script>`: IIFE module with sections:
  1. Config & constants (palette, physics, ramp formula).
  2. Audio engine (procedural SFX + looping bassline; resume on first gesture).
  3. Input (pointer + keyboard + touch; single action = flip).
  4. Game state machine: `TITLE` → `PLAYING` → `GAMEOVER`.
  5. Entities: player (with trail), obstacles (ceiling/floor gaps), particles.
  6. Loop: `requestAnimationFrame` with fixed-step accumulator; 60fps target.
  7. Rendering: background, entities, HUD, overlays.
  8. Persistence: `localStorage` best score.

## Milestones

1. **Core** — auto-run, gravity flip, obstacle spawn + collision, score, game-over. Playable.
2. **Juice** — particles (flip/near-miss/hit), screen shake, motion trail, combo system with near-miss detection.
3. **Audio** — WebAudio SFX (flip, near-miss, hit) + looping OscillatorNode bassline that intensifies with score; AudioContext resume on first tap.
4. **Screens** — Title (Tap to start + best), Playing (score + combo HUD), Game Over (score, best, copyable share text, Tap to retry).
5. **Mobile** — touch input, `devicePixelRatio` crisp scaling, pause on tab blur, responsive layout, best score in `localStorage`.

## Done when

- Double-click `index.html` → fully playable, juicy, sound-on-first-tap, mouse/keyboard/touch, saved best, no console errors.

## Assumptions

- Obstacle gap formula: `max(120, 260 − score*1.5)` px (per spec).
- Spawn spacing shrinks with score: `max(220, 520 − score*2.2)` px.
- Near-miss threshold: 14px (per spec); combo +1 per near-miss, resets on hit.
- Palette: colour-blind-friendly (Okabe-Ito-inspired): deep navy bg, amber player, teal accents, magenta hazards.
- Player x fixed; world scrolls left; constant x-speed.
- No external assets; all visuals procedural.
