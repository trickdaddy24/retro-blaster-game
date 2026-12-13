# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] — 2026-12-13

### Added
- The game opens on a menu. Pick a difficulty and any level you have already cleared. Easy, Normal, Hard, and Expert stay.
- Pause with P, Esc, or a gamepad Start button. The menu has Resume, Restart level, and the hold-fire and calm-flashes settings. Leaving the tab pauses the game too.
- Gamepad play: left stick moves, right stick aims, a trigger shoots.
- Hold-to-fire setting. The usual click or Space shot stays the default.
- A yellow arrow at the edge of the screen before each enemy enters, including boss helpers. The boss gets a "BOSS INCOMING" banner, and the health bar has marks at half and a quarter.
- Guns you pick up are kept for the level. Switch with keys 1–4 or the mouse wheel.
- Rapid Fire, Spread Shot, and Speed Boost show a shrinking ring for the 5 seconds they last.
- Health drops show up more often on the last heart. The usual drop chance now follows the difficulty. Bosses still do not drop a random power-up.
- This browser remembers the furthest level, up to 10 scores with 3 initials, and 1 to 3 stars per level. The level-end card shows enemies defeated, accuracy, time, stars, and the best moment.
- Separate volume sliders for sound effects and music.
- Calm flashes turns off screen shake and the bright flashes from hits and explosions.

### Fixed
- VERSION and the README said 0.0.2. The game file in the working tree was already marked 0.0.5 and contained a difficulty menu, but the game started straight in a level, so that menu never opened. The menu is wired up here, and the version on the menu, in VERSION, and in the README is 0.1.0.
- Turning the music off at the end of a level no longer leaves the next level silent when music was on.
- A bomber no longer adds its score twice when it explodes.

## [0.0.2] — 2026-06-01

### Added
- Initial documented baseline: README, LICENSE (MIT © Minus One Labs), and VERSION.
