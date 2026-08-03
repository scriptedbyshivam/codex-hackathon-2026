# AGENTS.md

Guidance for AI coding agents (Codex, Claude, etc.) working on **Flux**.

## Product

Flux is a one-tap gravity-flip endless runner that lives entirely in a single
`index.html`. No backend, no build step, no external assets, no network. It
must run by double-clicking the file.

## Architecture

- **One file**: `index.html` — inline `<style>` + inline `<script>` (IIFE).
- **Rendering**: Canvas 2D, DPR-aware (`ctx.setTransform(DPR, …)`), `requestAnimationFrame` loop with a clamped `dt`.
- **Audio**: WebAudio, created lazily and resumed on the first user gesture (browser autoplay policy). Procedural SFX via `OscillatorNode`/`BufferSource`; looping bassline via a `setInterval` scheduler that reads `CFG.beat(score)` so the tempo ramps with score.
- **State machine**: `TITLE → PLAYING → GAMEOVER` (plus `PAUSED` on tab blur).
- **Persistence**: `localStorage` keys `flux_best` and `flux_mute`.

## Game rules (do not regress)

- Player auto-runs at constant x-speed (`CFG.SPEED`); x position is fixed, the world scrolls.
- One input (tap / click / Space / ArrowUp / W) flips gravity floor↔ceiling.
- Obstacle gap = `max(120, 260 − score*1.5)` px (spec).
- Spawn spacing shrinks with score: `max(230, 540 − score*2.4)` px.
- Near-miss = player passes within `CFG.NEAR` (14px) of an obstacle edge without colliding → combo +1, particle burst, SFX. Combo resets on hit.
- Best score saved to `localStorage`.

## Conventions

- Keep it a single self-contained file. Do not add imports, external scripts, or build tooling to the game itself.
- Add/keep section comments (`Config · Audio · Input · State · Entities · Loop · Render · Persist`).
- No external assets — all visuals are procedural Canvas drawing; all audio is procedural WebAudio.
- Colour-blind-friendly palette only (no purple/indigo).
- Keep `index.html` readable; prefer editing existing sections over adding new ones.

## Non-goals

- No frameworks, no bundlers, no npm dependencies for the game.
- No network calls, no analytics, no accounts.

## Verifying

1. Open `index.html` by double-clicking — game must load with no console errors.
2. Tap/Space to start; flip to dodge; confirm score increments, combo grows on near-miss, sound plays on first tap, best persists across reload.
3. Blur the tab → game pauses; refocus → resumes.

## Deploy

Static hosting only (see README). `vercel.json` is included for Vercel.
