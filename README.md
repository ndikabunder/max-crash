# Max Crash

A cartoon-style 3D arcade game about causing the biggest chain-reaction crash you can, inspired by the crash modes of classic arcade racers. It runs in the browser on desktop and mobile, and the whole game lives in one `index.html`.

## Features

- Hit-stop, slow motion, camera shake, dents, flying parts, explosions and skid marks
- Traffic that keeps its distance and gives way until you wreck it
- Nitro, near-miss refills, score multipliers and a high-value cash truck
- Procedurally generated music and sound effects (no audio files)
- Best score per level, saved in your browser

## Levels

Arcade interpretations of well-known places, not accurate maps.

| Level | City | Bronze | Silver | Gold |
|---|---|---|---|---|
| 9 de Julio Avenue | Buenos Aires | $14,000K | $30,000K | $48,000K |
| Arc de Triomphe | Paris | $18,000K | $36,000K | $55,000K |
| Meskel Square | Addis Ababa | $12,000K | $28,000K | $45,000K |
| Magic Roundabout | Swindon | $6,000K | $14,000K | $24,000K |
| Pregerson Interchange | Los Angeles | $7,000K | $16,000K | $28,000K |

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Steer | Left / Right or A / D | ◀ ▶ |
| Accelerate | Up, W or Space | GAS |
| Nitro | Shift or N | NOS |
| Mute | M | Speaker button |
| Retry (results screen) | Enter or R | RETRY |

You only steer until the first impact. After that, watch the chaos unfold.

## Run it

Open `index.html` in a modern browser. An internet connection is needed because [three.js](https://threejs.org/) r128 and the fonts (Bungee, Courier Prime) load from CDNs.

## Publish with GitHub Pages

1. Create a repository and upload `index.html` and `README.md`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. Save. GitHub shows the game’s address on the same page.

## Built with

HTML, JavaScript, three.js and the Web Audio API. No build step.
