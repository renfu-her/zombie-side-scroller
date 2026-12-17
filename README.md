# Zombie Side-Scroller Adventure

[繁體中文說明](README.zh-TW.md)

A 16:9 Mario-like side-scrolling pixel game: a human survivor runs, jumps,
crouches and rolls through five zombie-infested levels, built with the
[pixelcore](https://github.com/xikhar/pixelcore) skill.

Play in the browser: https://renfu-her.github.io/zombie-side-scroller/

Current version: **v0.1.0** (2026-12-17)

Companion games, each in its own cross-linked repo:
[Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks),
[Taiwan Night Market FPS](https://github.com/renfu-her/taiwan-night-market-fps),
and [Taipei 101 Pixel City](https://github.com/renfu-her/taipei-101-pixel-city).

## Demo screenshots

![Main menu](screenshots/demo-menu.jpg)

![Gameplay](screenshots/demo-gameplay.jpg)

Browser screenshots of the hosted game: main menu, then level 1 gameplay.

## How it plays

- Run, jump, crouch and roll (roll through low passages and dodge), and
  stomp zombies on the head, Mario-style.
- **One-way floating platforms**: pass under them, jump up through them,
  land on top, and press crouch + jump to drop back through.
- **Random terrain every run**: platforms, crates, pits, weapons, medical
  packs and zombie positions are generated randomly each game, always
  guaranteed passable. Boss arenas also vary per level and per run.
- Muted backgrounds: each level uses 2–3 low-saturation tones so the
  characters, zombies, weapons and HUD stay clear.
- Defeated zombies and bosses fall and vanish in smoke — no corpses left
  behind. Dropped medical packs and ammo stay.
- **Healing**: medical packs (+1♥) in every level, always one before the
  boss, and zombies can drop them. Full-health pickup gives score instead.

## Weapons

- **Auto attack is on by default** and can be turned off in the menu or
  pause screen (1P and 2P separately). Auto attacks the nearest enemy in
  range; it never moves or jumps for you. Off means manual attack.
- Starting weapon: a **knife that never breaks** (unlimited melee).
- Advanced weapons are picked up into a backpack you can switch through,
  and **every one has a cap**: pistol 24, shotgun 12, SMG 60, rifle 16,
  crossbow 14, flamethrower 80, grenades 6, chainsaw 50. When one runs
  out you automatically switch back to the knife.

## Five levels, five bosses

1. **Abandoned Hospital** — Giant Nurse Zombie (throws syringes, charges)
2. **Subway Platform** — Conductor Zombie (summons minions, dashes)
3. **Abandoned School** — Principal Zombie (throws books, ground slam)
4. **Midnight Mall** — Butcher Zombie (big cleaver, spins)
5. **Underground Lab** — Zombie King (poison barrage, summons, enrage)

Each level has its own background music (hospital eerie piano, subway
electronic, school nostalgic, mall neon, lab synth; boss fights speed
up). **Background music and character/voice sounds are separate toggles**,
both on by default, in the main and pause menus.

Beating the final boss pops **Congratulations!** from the centre of the
screen, then **Winner** and the staff credits, with your score and
play-again / main-menu buttons.

## Controls

| Action | 1P | 2P |
| --- | --- | --- |
| Move | A / D | ← / → |
| Jump | W | ↑ |
| Crouch / roll | S | ↓ |
| Attack (manual) | F | L |
| Switch weapon | Q | . |
| Pause | Space / Esc | Space / Esc |

1P and 2P wear different colours with 1P/2P labels, each with their own
weapon backpack and Auto setting. The game fills about 80% of the browser
width at 16:9, centred, and scales down on phones with touch buttons.

## How to run

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

Or play the hosted version:
https://renfu-her.github.io/zombie-side-scroller/

## Changelog

- **2026-12-17 — v0.1.0**: first release. 16:9 side-scroller with
  run/jump/crouch/roll and stomping, weapon Auto on by default with an
  off switch, unbreakable starting knife, eight capped advanced weapons,
  healing medical packs, five levels with five distinct bosses and five
  different background-music themes, separate music and character-sound
  toggles, 1P/2P, and the Congratulations! / Winner ending. Same-day
  playtest refinements included before release: finer 1920×1080 graphics,
  defeated zombies and bosses vanishing in smoke with no corpses,
  one-way floating platforms passable from below, muted 2–3-tone
  backgrounds, randomly generated terrain each run, and per-level
  randomly varying boss-area terrain.

## How it was built

Ren specified the game piece by piece: humans vs zombies, side-scrolling
16:9, Mario-like jumping, Auto weapons that can be switched off, an
unbreakable starting knife, capped advanced weapons, five levels with a
different boss each, Winner plus an English congratulations at the end,
run/jump/crouch-roll movement, 1P/2P, and background music separated from
character sounds. Healing, a different music theme per level, finer
graphics, zombies vanishing when defeated, one-way platforms (from a
marked screenshot), muted background colours, random terrain, and
varying boss terrain were added from his playtest corrections the same
day. Built as a single HTML file with plain Canvas 2D and Web Audio
synthesized music and sounds, following the
[pixelcore](https://github.com/xikhar/pixelcore) skill.

Verified with browser screenshots of the menu and gameplay and automated
logic tests: run/jump/crouch/roll, knife never breaking, weapon caps and
switching back to the knife, Auto on/off, healing and its cap, medical
pack before every boss, all five bosses and level progression, the
Congratulations/Winner/credits ending, 2P controls, pause, separate
music/sound toggles, five different music themes, defeated zombies and
bosses vanishing and being removed, one-way platform pass-through from
below / landing on top / dropping through, and 150 random-terrain seeds
(5 levels × 30) checked passable with varying boss arenas. Driving feel,
touch feel and sound feel were not hand-tested.

## Credits

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
