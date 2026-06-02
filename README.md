<div align="center">

# RETRO BLASTER

A kid-friendly 2D top-down retro shooter that runs in the browser. No install needed — just open `index.html`.

**Current Version:** `v0.0.2`

</div>

## How to Play

| Control | Action |
|---|---|
| Arrow Keys / WASD | Move player |
| Mouse | Aim |
| Left Click | Shoot |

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

Weapon pickups appear every 3rd wave. Walk over them to equip.

### 5 Power-Ups

Power-ups drop randomly (20% chance) when enemies are defeated.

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
- Active buffs (bottom-center)
- SFX/Music toggles (bottom-right)

### Audio

All sounds are procedurally generated using the Web Audio API — no audio files needed.

- 7 sound effects (shoot, hit, explosion, damage, power-up, game over, level complete)
- Background music with unique melody per level
- Independent SFX and Music toggle buttons

## Tech Stack

- **Phaser 3.60.0** — 2D game framework
- **Web Audio API** — procedural sound synthesis
- **Single HTML file** — no build step, no dependencies to install

## Version History

| Version | Date | Changes |
|---|---|---|
| v0.0.2 | 2026-02-28 | 5 enemy types, 4 weapons, 5 power-ups, 5 levels, boss fights, WASD support |
| v0.0.1 | 2026-02-28 | Initial release: basic gameplay, sound effects, background music |

---

## License

[MIT](LICENSE) © Minus One Labs
