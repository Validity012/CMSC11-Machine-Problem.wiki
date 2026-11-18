# Architecture

The game is one C program split into modules. Each module has a `.c` file in `src/` and a matching header in `include/`. `main()` creates a single `game_t` and passes it by address.

## Project structure

```
CMSC11-Machine-Problem/
├── CMakeLists.txt       build configuration, raylib discovery
├── docs/                project documents, one folder each
│   ├── proposal/        proposal.md, proposal.pdf
│   ├── playbook/        scrum-playbook.md, scrum-playbook.pdf
│   ├── quick-guide/     team-quick-guide.md, team-quick-guide.pdf
│   └── reports/         YYYY-MM-DD-status-report.pdf
├── src/                 .c source files
│   ├── main.c           entry point and main loop dispatch
│   ├── game.c           game state, level flow, win and lose logic
│   ├── player.c         movement, jumping, gliding, hearts, lives, items
│   ├── enemy.c          walkers, hazards, stomp detection, Goalie boss
│   ├── projectile.c     toothpaste shots, Goalie projectiles, cooldowns
│   ├── level.c          level loading, tile map, collision checks
│   ├── bubble.c         bubble placement, popping, 1UP tracking
│   ├── render.c         world, sprites, HUD, menus, cutscene
│   ├── audio.c          background music and sound effects
│   ├── input.c          console launcher and validated input
│   └── save.c           save/load and high scores
├── include/             matching .h files
├── Assets/
│   ├── sprites/         pixel art
│   └── music/           music and sound effects
├── levels/              level1.txt, level2.txt, level3.txt
└── installer/           Inno Setup script
```

## What each module does

| Module | Responsibility |
| --- | --- |
| `main.c` | Entry point and main loop dispatch |
| `game.c` | Game state, level flow, win and lose logic |
| `player.c` | Movement, jumping, gliding, hearts, lives, items |
| `enemy.c` | Walkers, hazards, stomp detection, Goalie boss |
| `projectile.c` | Toothpaste shots, Goalie projectiles, cooldowns |
| `level.c` | Level loading, tile map, collision checks |
| `bubble.c` | Bubble placement, popping, 1UP tracking |
| `render.c` | World, sprites, HUD, menus, cutscene |
| `audio.c` | Background music and sound effects |
| `input.c` | Console launcher and validated input |
| `save.c` | Save, load, and high scores |

## Data files

| File | Direction | Contents |
| --- | --- | --- |
| `level1.txt` to `level3.txt` | read | text tile maps with enemy and bubble positions |
| `lee_save.txt` | read and write | current level, hearts, lives, bubbles popped, item flags, elapsed time |
| `lee_scores.txt` | read and write | time and bubble total for each completed run |

## Code standards

The course grades procedural C, so the rules are strict:

- **snake_case** for every variable, array, and function.
- **4-space indentation**, applied consistently.
- A **comment header before every function** stating its purpose, parameters (by value or by address), and return value.
- **No global variables.** All state lives in the single `game_t` variable in `main()` and is passed by address. Only `#define` and `const` constants are global.
- Pointers, structs, and arrays for game objects, with `->` for field access through pointers.
- `scanf` return values are always checked, and `flush_input_buffer()` clears stdin before later reads.
- Zero compiler warnings with `-Wall -Wextra`.

## Adding a module

1. Create `src/name.c` and `include/name.h`.
2. Add both to `CMakeLists.txt`.
3. Put any new state inside `game_t`. Do not add a file-scope variable.
4. Initialize it in the setup path that `main()` calls, and free anything the module allocates.

## Documents

Each document owns a folder under `docs/` and holds its Markdown source and the PDF generated from it: `docs/proposal/`, `docs/playbook/`, `docs/quick-guide/`. Status reports go in `docs/reports/` and have no Markdown source. Build steps are on [Build and run](Build-and-run).

## Where a decision gets recorded

A choice that changes this page, such as the level file format or the collision approach, goes into a decision record using the layout on the [Templates](Templates) page, then gets linked here.
