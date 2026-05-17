# Legacy Processing Game Analysis

This folder is intended to contain the original OpenProcessing / Processing.js
game source.

## Current Source Status

As inspected on 2026-05-17, `origin/` contains seven `.pde` files, but every
source file is currently `0` bytes:

| File | Size | Confirmed status |
| --- | ---: | --- |
| `mySketch.pde` | 0 bytes | Empty |
| `GameSystem.pde` | 0 bytes | Empty |
| `KeyInput.pde` | 0 bytes | Empty |
| `PlayerEngine.pde` | 0 bytes | Empty |
| `PlayerActorState.pde` | 0 bytes | Empty |
| `Body.pde` | 0 bytes | Empty |
| `ObjectPool.pde` | 0 bytes | Empty |

No image, audio, font, data, or other asset files were found under `origin/`.

Because the actual source files are empty, the original gameplay, rendering,
input handling, collision behavior, scoring, and win / lose conditions cannot
be verified from code yet. The documents in this folder separate confirmed
facts from inferred architecture based on file names and common Processing
project conventions.

## High-Level Project Overview

Confirmed:

- The project was organized as a Processing / Processing.js sketch using `.pde`
  tabs.
- The likely main sketch tab is `mySketch.pde`, following common
  OpenProcessing naming.
- The codebase appears to have been split into systems for game orchestration,
  input, player behavior, actor state, body / physics data, and object pooling.

Unknown from current files:

- Game genre.
- What the player controls.
- Main gameplay objective.
- Enemy types or behaviors.
- Projectile or bullet mechanics.
- Collision rules.
- Score, HP, status, or progression rules.
- Win / lose conditions.
- Asset loading and audio behavior.

## Important Files

| File | Confirmed role | Inferred role |
| --- | --- | --- |
| `mySketch.pde` | Empty `.pde` tab. | Likely Processing entry tab containing `setup()` and `draw()`. |
| `GameSystem.pde` | Empty `.pde` tab. | Likely central game state, update loop, scene flow, score / HP, and system coordination. |
| `KeyInput.pde` | Empty `.pde` tab. | Likely keyboard input state tracking around `keyPressed()` and `keyReleased()`. |
| `PlayerEngine.pde` | Empty `.pde` tab. | Likely player movement, action handling, and player-specific update logic. |
| `PlayerActorState.pde` | Empty `.pde` tab. | Likely player animation, finite state, status flags, or action modes. |
| `Body.pde` | Empty `.pde` tab. | Likely position, velocity, size, bounds, hitbox, or collision body data. |
| `ObjectPool.pde` | Empty `.pde` tab. | Likely object reuse for bullets, particles, enemies, or other transient objects. |

## Documentation Map

- `ARCHITECTURE.md` describes the observed project structure, Processing
  architecture expectations, inferred systems, and current analysis gaps.
- `REMAKE_NOTES.md` proposes a future React + TypeScript remake architecture
  without implementing it.

## Next Step Before a Full Port

Recover or repopulate the real `.pde` contents first. Once the files contain
code, the architecture analysis should be revisited to identify actual
functions, classes, entities, rendering calls, collision logic, state
transitions, and assets.
