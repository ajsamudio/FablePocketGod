# Pocket Island God

A single-file HTML5 canvas **Pocket God** clone, built for landscape mobile. No assets, no build step — everything is drawn procedurally. Just open `index.html`.

## Play

Open [`index.html`](index.html) in a browser (rotate to landscape on mobile). Or serve the folder:

```bash
npx http-server -p 8765 -c-1
```

## God Powers

| Button | Power |
| --- | --- |
| **+** | Drop a new pygmy from the sky (up to 6) |
| ✋ Hand | Grab, drag and fling pygmies — splat them on land or toss them in the sea |
| ⚡ Lightning | Arms storm mode; tap anywhere to smite with a branching bolt |
| 🌋 Volcano | Erupts for 8s, raining fireballs while the tribe panics |
| 🦈 Shark | A fin patrols the water and hunts any pygmy you throw in |
| 🌙 Night | Toggle day/night with stars and a crescent moon |

Pygmies wander, dance, blink, swim, drown (with bubbles), and sink. Each death releases a ghost. The HUD tracks population and kill count.

## Tech

- Pure vanilla JS + Canvas 2D, single `index.html`
- Procedural art and animation, physics-based fling/gravity
- Responsive letterboxing, fullscreen + orientation-lock on first touch
