# Escape the Forbidden Island

A browser-based 3D third-person action-adventure survival game. A young man wakes on the shore of a mysterious jungle island; the only way out is a wooden boat on the far riverbank — and six progressively harder stages, each guarded by its own monster, stand in between.

## How to run

```bash
npm install
npm run dev
```

Then open **http://localhost:5173** in your browser (desktop recommended).

Other scripts:

```bash
npm run build     # production build into dist/
npm run preview   # preview the production build
```

No install needed if you just want to play: **`index.html` can also be opened directly** in a browser — the whole game is one self-contained page.

## Controls

| Input | Action |
|---|---|
| W / A / S / D | Move (relative to camera) |
| Mouse | Third-person camera (pointer lock — click the game to capture the mouse) |
| Shift | Sprint |
| Space | Jump |
| Left Mouse Button | Sword attack (3-hit combo) |
| Hold Left Mouse Button, or F | Heavy attack |
| Right Mouse Button (hold) | Block |
| Q | Dodge / roll (with i-frames) |
| E | Interact (shrines, gates, the escape boat) |
| Tab or L | Lock-on targeting |
| Esc or P | Pause menu |
| Touch (phone/tablet) | On-screen joystick and buttons for move, camera, attack, heavy, block, dodge, jump, interact, lock-on and pause |

## Levels and bosses

1. **The Forgotten Shore** — tutorial shore. Boss: **Small Forest Beast** (fast, weak).
2. **The Dense Jungle** — thick vegetation, narrow paths; learn dodging. Boss: **Giant Wild Boar** (powerful charging attacks).
3. **The Ancient Ruins** — abandoned stone structures and spike traps. Boss: **Ancient Stone Guardian** (slow, extremely durable).
4. **The Dark Forest** — fog and limited visibility. Boss: **Shadow Panther** (fast, unpredictable).
5. **The Cursed Swamp** — muddy terrain and poisonous water. Boss: **Swamp Demon** (poison and area damage).
6. **The Final River Passage** — the last stretch to the river. Boss: **Ancient Jungle Guardian** (multi-phase final boss).

Defeat the final guardian, reach the boat, press **E**, and escape.

## Features

- Opening cinematic, main menu (Start / Continue / stage select), How to Play, and Settings (graphics quality Low/Medium/High, volume, mouse sensitivity, invert Y, mute).
- Real melee combat: 3-hit combos, heavy attack, block, dodge-roll i-frames, lock-on, health and stamina, stagger, damage numbers and hit particles — attacks genuinely damage enemies, and enemies damage you back.
- Monster AI with idle/patrol/detect/chase/attack/stagger/death states, telegraphed attacks and boss health bars.
- Stage progression with vine gates, healing shrines, checkpoints, pause menu, game-over/retry and victory screens, and a boat escape cinematic ending in "You Escaped the Forbidden Island".
- Synthesized audio: jungle ambience, birds, footsteps, sword swings, monster growls, impacts and boss drums (no audio files needed).

## Honest limitations

- This is a **stylized low-poly procedural Three.js single-page build** — it is **not** a React / TypeScript / React Three Fiber / Rapier project, and the art is **not realistic PBR**. Vite here simply serves the self-contained `index.html`.
- Progress **does not auto-save across reloads**. Continue works within a session; to keep progress between visits, use the copy/paste **Progress save code** in Settings.

## Proof / test summary

- **107/107 headless checks passed**, covering: menu and settings, movement / sprint / jump / dodge / block / lock-on / pause, combo and heavy attacks, death and retry, a full 6-level playthrough with damage dealt both ways, final boss phases, stage unlocks, the boat escape through to the victory state, and save-code restore.
- **Not verified on real hardware:** pointer-lock mouse feel and audible audio output — those need a real playtest on your machine.
