# Space Raider XD

A top-down boss fighter that runs in your browser. Dodge a giant mech's lasers and homing missiles, shoot asteroids for power-ups, and see how many bosses you can beat in a row.

**[Play it in your browser](https://gregguu.github.io/space-raider-xd/)** (no install, works with a keyboard)

![The MechTitan boss firing a laser barrage at the player's ship](assets/images/screenshots/boss-laser-barrage.png)

## Why we made it

Space Raider XD was the final project for **Game Programming (420-5P6) at John Abbott College**, fall 2025. The brief was to design and build a complete game from a written proposal, using the course's small JavaScript canvas framework instead of a game engine.

For players, it's a quick, replayable challenge you can open in a browser tab and play in a couple of minutes. For us, it was practice at structuring a game that has a lot going on at once: a boss with several attacks, projectiles, asteroids, power-ups and a save system, all driven by state machines.

## How to play

| Action | Keys |
| --- | --- |
| Move | `W` `A` `S` `D` |
| Shoot | Automatic |
| Menu | `W`/`S` or arrow keys, `Enter` or `Space` to confirm |
| Save mid-fight | `H` |

The boss, the **MechTitan**, follows you along the top of the screen and switches between three attacks:

- **Laser barrage**: a stream of lasers aimed at you, with spread.
- **Missile swarm**: five homing missiles that explode on contact or after a few seconds.
- **Shield bash**: the boss turns invincible, charges down the screen and slowly pulls back.

Asteroids drift through the fight. Shoot one and it drops a power-up that lasts a few seconds:

| Power-up | Effect |
| --- | --- |
| Rapid fire | Shoot faster |
| Triple shot | Fire three bullets in a spread |
| Shield | Become invincible |
| Speed boost | Move faster |
| Screen clear | Wipe every projectile off the screen |

Beat the boss and the next round sends more of them at once. Your score is the number of bosses you defeat without dying, and your high score is saved between sessions.

## Team and my role

Built by a team of two:

- **Gregory Guzman** ([@gregguu](https://github.com/gregguu))
- **Vladyslav Ponomarchuk** ([@ponomarchuk-vladyslav](https://github.com/ponomarchuk-vladyslav))

My parts of the game:

- The **player** ship and its state machine (idle, moving, buffed, invincible, dead)
- **Power-ups**: their full lifecycle (spawning, active, blinking before they vanish, collected, expired) and the effects they apply
- **Asteroids** with random sizes, floating and breaking states, and power-up drops
- The **save and load system**: `H` saves the player, bosses, asteroids, power-ups and score to `localStorage`, and the menu offers **Continue** when a save exists
- The **victory and game over screens**, fonts and the persistent high score
- The base `Entity` class and the shared enums

## How it's built

- **No engine.** Plain JavaScript ES modules drawing on an HTML5 canvas, using the course's framework in `lib/` (game loop, input, timers, image, font and sound loading).
- **State machines everywhere.** The game moves between title, menu, play, victory and game over states (`src/states/game/`), and the player, boss, asteroids and power-ups each have their own states.
- **Factories** (`src/services/GameFactory.js`, `ProjectileFactory.js`) create game objects, which is also how a save file rebuilds the exact fight it came from (`src/services/SaveManager.js`).
- **Data-driven assets.** Images, fonts and sounds are declared in `src/config.json` and loaded at startup.

```
src/
├── entities/     Player, boss, asteroids, power-ups, projectiles
├── states/       Game, player, boss, asteroid and power-up states
├── services/     Factories, save manager, health display
├── enums/        Shared names and constants
├── config.json   Asset list
└── main.js       Entry point
```

### Design documents

The project started from a proposal with a state diagram, a class diagram and wireframes:

| State diagram | Class diagram |
| --- | --- |
| ![State diagram](assets/images/StateDiagram.png) | ![Class diagram](assets/images/ClassDiagramZoom.png) |

<details>
<summary>Wireframes</summary>

![Title screen wireframe](assets/images/wireframes/TitleScreen.png)
![Menu screen wireframe](assets/images/wireframes/MenuScreen.png)
![Game screen wireframe](assets/images/wireframes/GameScreen.png)
![Victory screen wireframe](assets/images/wireframes/VictoryScreen.png)
![Game over screen wireframe](assets/images/wireframes/GameOverScreen.png)

</details>

## Run it locally

The game loads its assets with `fetch`, so it needs to be served over HTTP rather than opened as a file.

```bash
git clone https://github.com/gregguu/space-raider-xd.git
cd space-raider-xd
npx serve .            # or: python -m http.server 8000
```

Then open the address it prints (for example `http://localhost:3000`) and press `Space` on the title screen.

## Bugs worth remembering

- **The sinking boss.** After loading a save, the boss slowly drifted down the screen. The loader used `||` to fill in missing values, which also replaced valid positions of `0`. The fix was to fill in a value only when it's actually missing.
- **The placeholder sprite.** One power-up showed a default letter instead of its image because two files used different names for the same sprite. Unifying the names fixed it.

## Credits

- Ship, boss, asteroid and background art, and several sound effects, come from [Starsector](https://fractalsoftworks.com/) by Fractal Softworks and are used for this non-commercial school project.
- Diagrams were made with [diagrams.net](https://app.diagrams.net/) and wireframes with [Krita](https://krita.org/).
- Built on the canvas framework from Vikram Singh's Game Programming course at John Abbott College.

This repository is a copy of our original class repository, kept under my account for my portfolio. See more of my work at **[gregguu.github.io](https://gregguu.github.io)**.
