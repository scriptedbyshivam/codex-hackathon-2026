# Flux: Flow-State Trainer & Micro-Break Companion

A one-tap gravity-flip endless runner and cognitive trainer. Built entirely in a self-contained `index.html` — no backend, no build steps, no external assets, no network required. Just double-click the file and start your flow state.

**Why Flux?**
Desk workers and developers suffer from cognitive fatigue and burnout. Flux acts as an interactive **micro-break companion**: it calculates your **Focus Score** and **Fatigue Index** using real-time tap telemetry and, if fatigue is detected, invites you into a **Zen breathing session** to help reset your mind.

![Flux](https://img.shields.io/badge/tool-Flux-f0b429) ![offline](https://img.shields.io/badge/offline-yes-56b4e9) ![audience-wellness](https://img.shields.io/badge/wellness-anti--burnout-4ecdc4)

## Play & Train

1. Open `index.html` in any modern browser (double-click the file).
2. **Tap / Click / Space** to flip gravity floor↔ceiling and dodge the gaps.
3. Survive — gaps tighten and spawns speed up as your score climbs.
4. **Near-miss** (within 14px, no hit) builds your **combo**; a collision resets it.
5. **M** toggles sound, **P / Esc** pauses, **T** cycles themes, **Z** toggles Zen Box Breathing. Your best score and preferences persist locally.

### Features

- **Cognitive Flow Telemetry** — real-time monitoring of play data (reaction latency to obstacles, tap rhythm variance, panic-tapping triggers) to calculate a Focus Score and Fatigue Index.
- **Visual Analytics Dashboard** — Game Over renders a custom splitscreen Canvas dashboard featuring radial dial gauges and a timeline line graph plotting focus changes over time.
- **Zen Guided Breathing** — visual pulsing circle coach (Box Breathing: 4s inhale, 4s hold, 4s exhale, 4s hold) synchronized with procedural low-frequency binaural hums via WebAudio.
- **Sensory Themes** — cycle between *Sunset*, *Cyberpunk*, and *Zen Nordic* themes to adjust colors and background gradients to suit your focus needs.
- **Day/Night cycle** — sky transitions through Dawn → Day → Dusk → Night as you score, with parallax mountains, stars at night, sun/moon, and drifting weather particles.
- **Paper airplane player** — a hand-drawn paper airplane with rotation tied to velocity, motion trail, and flip-flash feedback.
- **Coins** — collect spinning coins in the gaps for bonus score.
- **Power-ups** — grab hexagonal pickups:
  - **Shield (S, teal)** — absorbs one collision.
  - **Magnet (M, red)** — pulls nearby coins toward you for several seconds.
  - **Time Stop (T, blue)** — freezes all obstacles and pickups in place.
  - **Slow-mo (D, green)** — slows the world for a few seconds.
- **Portals** — swirling orange rings that teleport you to the opposite side of the screen.
- **Moving obstacles** — after score 12, some hazards drift up and down.
- **Boss waves** — every 25 points, a warning flash precedes a rapid-fire wave of larger, moving obstacles. Survive it for an achievement.
- **Combo meter** — near-miss chains grow a combo bar; resets on hit.
- **Milestones** — every 10 points triggers a flash + fanfare.
- **Achievements** — 7 unlockable achievements with on-screen banner notifications.
- **Top 5 scores** — your best five runs persist locally and show on Game Over.
- **Run stats** — Game Over shows coins collected, max combo, and time survived.
- **Juice** — particles, screen shake, motion trail, speed lines, floating score popups, portal flash, boss warning.
- **Procedural audio** — WebAudio SFX + a looping bassline that quickens with score.

### Controls

| Action | Keys / Input |
| --- | --- |
| Flip gravity | Tap · Click · `Space` · `↑` · `W` |
| Zen Breathing Break | `Z` (or the on-screen 🧘 button) |
| Cycle Theme | `T` (or the on-screen 🎨 button) |
| Mute / unmute | `M` (or the on-screen 🔊 button) |
| Pause / resume | `P` / `Esc` (or the on-screen ⏸ button) |
| Copy share text | `C` (on Game Over) |

### Prerequisites

**None.** No login, no API key, no backend, no network. Runs fully offline.

## 3-minute static deploy (Vercel)

```bash
# from this folder
npx vercel        # link + deploy a preview
npx vercel --prod # promote to production
```

Or drag-and-drop the folder onto [vercel.com/new](https://vercel.com/new).
`vercel.json` is included — it serves `index.html` as a static site with sane
security headers and clean URLs. Any static host (Netlify, GitHub Pages,
Cloudflare Pages, S3) works the same way: upload the folder, point the root at
`index.html`.

## Reskin

Everything visual lives in two spots in `index.html`:

- **`CFG`** — gameplay tuning (speed, gravity, gap/spacing formulas, sizes).
- **`COL`** — the colour palette object. Change these hex values to reskin the
  whole game (player, hazards, background, accents, HUD). The palette is
  colour-blind-friendly by default (Okabe-Ito-inspired: amber, vermilion, sky
  blue, bluish-green, yellow).

To change the feel:

- **Faster/harder**: raise `CFG.SPEED` or `CFG.GRAVITY`, or shrink the floor of
  `CFG.gap` / `CFG.spacing`.
- **Floatier jump**: lower `CFG.GRAVITY` or raise `CFG.LAUNCH`.
- **Audio vibe**: edit the `SEQ` bassline frequencies in the `Audio` section,
  or the `sfx` envelopes (`blip`/`noise`).

## How Codex built this

Codex followed a short plan (`PLANS.md`) and built the game in milestones. The complete development logs, prompting sessions, and technical design notes are documented in the [Codex folder](.codex/):

1. **Core** — auto-run + fixed player x, gravity flip on input, obstacle spawning with a score-driven gap formula (`max(120, 260 − score*1.5)`) and shrinking spawn spacing, AABB collision, score-on-pass, game over. See [.codex/prompt_history.md](.codex/prompt_history.md) for full context.
2. **Juice** — particle bursts on flip / near-miss / hit, a motion trail, screen shake on death, and a combo counter that grows on near-misses (within 14px) and resets on hit.
3. **Audio** — a tiny WebAudio engine: procedural SFX (flip, near-miss, pass, hit) plus a looping `OscillatorNode` bassline whose tempo ramps with score. `AudioContext` is created lazily and resumed on the first tap to satisfy browser autoplay rules.
4. **Screens** — Title (Tap to start + best), Playing (score + combo HUD), and Game Over (score, best, "NEW BEST!", copyable share text via `C`, Tap to retry). Tab blur pauses.
5. **Mobile** — `pointerdown` + touch with `touch-action:none`, DPR-scaled canvas for crisp rendering at any pixel ratio, safe-area insets, and `localStorage` for the best score and mute preference.

For a deeper dive into code blocks, see the [Technical Architecture Notes](.codex/agent_architecture.md).

## Files

```
index.html                     the entire game (inline CSS + JS + Canvas 2D + WebAudio)
PLANS.md                       build plan + milestones + assumptions
AGENTS.md                      guidance for AI coding agents
.codex/prompt_history.md       OpenAI Codex agent prompt sessions and history
.codex/agent_architecture.md   technical implementation details & architecture
vercel.json                    static hosting config
```
