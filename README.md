<div align="center">

# RETRO BLASTER

A kid-friendly 2D top-down retro shooter that runs in the browser. No install needed — just open `index.html`.

**Current Version:** `v0.1.0`

</div>

## How to Play

| Control | Action |
|---|---|
| Arrow Keys / WASD | Move |
| Mouse | Aim |
| Left click or Space | Shoot once |
| Hold-fire setting | Keep shooting while the button or Space is held |
| Keys 1–4 or mouse wheel | Switch to a gun you already picked up |
| P or Esc | Pause |
| Gamepad left stick | Move |
| Gamepad right stick | Aim |
| Gamepad trigger | Shoot |
| Gamepad Start | Pause |

The game pauses by itself if you switch away from the tab.

## Features

### 5 Levels
Each level has a unique color theme, increasing difficulty, and new enemy types. Levels 3 and 5 have boss fights.

| Level | Theme | Enemies | Boss |
|---|---|---|---|
| 1 | Dark Blue | Basic | - |
| 2 | Dark Green | Basic, Speeder, Tank | - |
| 3 | Dark Purple | All types | Yes |
| 4 | Dark Red | All types (harder) | - |
| 5 | Dark Gold | All types (hardest) | Final Boss |

### 5 Enemy Types

| Enemy | HP | Speed | Behavior |
|---|---|---|---|
| Basic (red) | 1 | Medium | Beelines toward player |
| Speeder (cyan) | 1 | Fast | Zigzag movement |
| Tank (dark red) | 3+ | Slow | Large, absorbs damage |
| Shooter (purple) | 2 | Medium | Stops at range, fires back |
| Bomber (orange) | 2 | Medium | Explodes on death, area damage |

### 4 Weapons

| Weapon | Fire Rate | Bullets | Special |
|---|---|---|---|
| Pistol | Normal | 1 | Default weapon |
| Shotgun | Slow | 5 (spread) | Wide coverage |
| Machine Gun | Fast | 1 | Rapid fire |
| Laser | Medium | 1 | Pierces through enemies |

Weapon pickups appear every 3rd wave. Walk over one to add it to the guns you are carrying. The gun you had before stays. Switch with keys 1–4 or the mouse wheel.

### 5 Power-Ups

Power-ups drop when a normal enemy is defeated. The chance follows the difficulty (Easy 35%, Normal 25%, Hard 20%, Expert 12%). On your last heart, a drop is more likely and is usually a health pickup. Bosses do not drop these.

| Power-Up | Color | Effect | Duration |
|---|---|---|---|
| Health | Green | +1 HP | Instant |
| Shield | Blue | Absorb 1 hit | Until hit |
| Rapid Fire | Red | Faster fire rate | 5 seconds |
| Spread Shot | Orange | 3-bullet spread | 5 seconds |
| Speed Boost | Yellow | Faster movement | 5 seconds |

### Boss Fights (Levels 3 & 5)

- Large sprite with visible health bar
- 3 attack phases based on remaining HP
- Phase 1 (100-50%): Single shots, side-to-side movement
- Phase 2 (50-25%): Triple shots, faster movement
- Phase 3 (25-0%): Rapid fire, spawns minion enemies

### HUD

- Health bar with visual indicator (top-left)
- Level and wave counter (top-left)
- Score (top-right)
- Enemy counter (top-center)
- Current weapon display (bottom-left)
- Active buffs (bottom-center), each with a ring that shrinks as the 5 seconds run out
- SFX and music toggles, plus a volume slider for each (bottom-right)

### Audio

All sounds are procedurally generated using the Web Audio API — no audio files needed.

- 7 sound effects (shoot, hit, explosion, damage, power-up, game over, level complete)
- Background music with unique melody per level
- Independent SFX and music toggles, each with its own volume slider

## Difficulty

Easy, Normal, Hard, and Expert. Easy gives more hearts, slower enemies, and slower enemy shots. Hard and Expert do the opposite. Expert was already in the game before this release.

## Progress on this device

Nothing here uses an account or the network. The browser remembers, on this device only:

- The furthest level reached, so a cleared level can be started from the menu
- Up to 10 high scores, with 3 initials and the level reached
- 1 to 3 stars per level. One star is for clearing it. A second star is for being hit at most once. A third star is for finishing under the time shown on the summary (20 seconds for each wave, plus 35 seconds on a boss level, and longer when the difficulty sends more enemies)

The end of a level shows enemies defeated, accuracy, time, stars, and the best moment.

## Kid settings

- Hold-fire: shoot while the mouse button or Space is held. Off by default.
- Calm flashes: turns off screen shake and the bright flashes from hits and explosions.
- A yellow arrow shows where the next enemy will enter. A boss gets a "BOSS INCOMING" banner, and the health bar has marks at 50% and 25%.

## Tech Stack

- **Phaser 3.60.0** — 2D game framework
- **Web Audio API** — procedural sound synthesis
- **Single HTML file** — no build step, no dependencies to install

## Version History

| Version | Date | Changes |
|---|---|---|
| v0.1.0 | 2026-12-13 | Pause, gamepad, hold-fire, spawn warnings, boss marks, weapon switching, buff timers, kinder health drops, saved levels, local high scores, stars, level summary, volume sliders, calm flashes. The difficulty menu is what the game opens on. |
| v0.0.2 | 2026-02-28 | 5 enemy types, 4 weapons, 5 power-ups, 5 levels, boss fights, WASD support |
| v0.0.1 | 2026-02-28 | Initial release: basic gameplay, sound effects, background music |

---

## License

[MIT](LICENSE) © Minus One Labs
