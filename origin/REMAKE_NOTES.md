# Future React Remake Notes

This document proposes a future remake direction only. It does not implement
React components, TypeScript modules, or project scaffolding.

## Guiding Architecture

React should own application UI and lifecycle around the game, not the
per-frame simulation.

React responsibilities:

- Page layout.
- Main menu, pause menu, settings, help, and game over screens.
- Mounting and unmounting the game canvas.
- Passing configuration into the game engine.
- Displaying low-frequency UI snapshots such as score, HP, scene, or settings.

Game engine responsibilities:

- Main loop.
- Input snapshots.
- Entity updates.
- Collision detection.
- Scoring and status changes.
- Rendering to a canvas.
- Asset and audio management.

The engine should run outside React state updates. React should not call
`setState` every frame.

## Recommended Technology Direction

Because the current source files are empty, the rendering complexity of the
original game cannot be measured yet.

Recommended default:

- Use React + TypeScript.
- Use the browser Canvas 2D API directly.
- Keep all gameplay logic in plain TypeScript modules.
- Use React only as the shell that mounts the canvas and displays menus / UI.

When to consider p5.js instead:

- The recovered code is heavily built around Processing drawing primitives.
- The goal is to preserve the original visual behavior quickly.
- The game relies on many Processing-style helpers, transforms, colors, or
  asset behaviors.

Recommendation based on current evidence:

- Prefer Canvas API + TypeScript unless restored code shows deep Processing API
  dependence. The file list suggests a small custom engine that can likely be
  modeled more cleanly in plain TypeScript.

## Proposed Engine Boundaries

### `Game`

Owns the simulation lifecycle:

- `start()`
- `stop()`
- `update(dt)`
- `render(ctx)`
- scene transitions
- high-level coordination

### `Input`

Owns browser keyboard state:

- `keydown` / `keyup` listeners.
- pressed key map.
- frame snapshots consumed by update logic.

### `World`

Owns active game objects:

- player.
- enemies, if present.
- bullets or projectiles, if present.
- effects.
- score, HP, timers, and scene-local state.

### `Systems`

Plain functions or small classes:

- player control system.
- enemy behavior system.
- projectile system.
- collision system.
- scoring / damage system.
- cleanup / pooling system.

### `Renderer`

Draws current world state:

- background.
- entities.
- effects.
- debug overlays when needed.

Rendering should read world state, not own gameplay rules.

### `Assets`

Owns loading and lookup:

- images.
- sprite sheets.
- fonts.
- audio buffers.
- JSON or level data, if added later.

## Data Flow

Suggested frame flow:

```text
requestAnimationFrame
  -> compute dt
  -> input.snapshot()
  -> game.update(dt, inputSnapshot)
  -> game.render(canvasContext)
  -> optionally publish low-frequency UI snapshot to React
```

React UI updates should be throttled or event-based:

- scene changed.
- score changed.
- HP changed.
- pause toggled.
- settings changed.

Avoid mirroring the entire game world in React state.

## Possible Future Folder Structure

Do not create this structure yet.

```text
src/
  app/
    App.tsx
    GameCanvas.tsx
    menus/
    hud/
  game/
    Game.ts
    loop.ts
    config.ts
    input/
      KeyboardInput.ts
      InputSnapshot.ts
    world/
      World.ts
      SceneState.ts
    entities/
      Player.ts
      Body.ts
      Projectile.ts
      Enemy.ts
    systems/
      playerControl.ts
      enemyBehavior.ts
      projectiles.ts
      collisions.ts
      scoring.ts
      pooling.ts
    render/
      CanvasRenderer.ts
      drawPlayer.ts
      drawEffects.ts
    assets/
      AssetLoader.ts
      manifest.ts
    audio/
      AudioEngine.ts
  tests/
    game/
```

## Mapping From Legacy Files

| Legacy file | Future TypeScript equivalent |
| --- | --- |
| `mySketch.pde` | `GameCanvas.tsx` for mounting plus `game/loop.ts` for animation frame control. |
| `GameSystem.pde` | `game/Game.ts`, `game/world/World.ts`, and scene state modules. |
| `KeyInput.pde` | `game/input/KeyboardInput.ts` and `InputSnapshot.ts`. |
| `PlayerEngine.pde` | `game/systems/playerControl.ts` and `game/entities/Player.ts`. |
| `PlayerActorState.pde` | `game/world/SceneState.ts` or `game/entities/PlayerState.ts`. |
| `Body.pde` | `game/entities/Body.ts` plus `game/systems/collisions.ts`. |
| `ObjectPool.pde` | `game/systems/pooling.ts`, only if profiling or gameplay needs pooling. |

## What Not To Port Line-by-Line

Avoid direct translation of:

- Processing global lifecycle into React component state.
- `draw()` as a large all-in-one update and render function.
- Input callbacks that directly mutate entities.
- Collision checks mixed into rendering code.
- Scene flags represented only by numbers or loose strings.
- Processing rendering state as implicit global state.

Rewrite these into explicit modules with clear inputs and outputs.

## Step-by-Step Remake Plan

1. Restore the original `.pde` source contents.
2. Re-run the architecture audit and replace inferred notes with code-backed
   findings.
3. Identify real entities, states, assets, controls, scoring, and win / lose
   rules.
4. Decide Canvas API vs p5.js after measuring how Processing-specific the
   recovered rendering code is.
5. Define TypeScript model types for player, body, projectiles, enemies, and
   scene state.
6. Build the engine loop and input system separately from React.
7. Port or rewrite gameplay systems one at a time, starting with deterministic
   logic before rendering polish.
8. Add focused tests for collision, player state transitions, scoring, and
   object lifecycle.
9. Add React shell screens and HUD after the engine can run standalone.
10. Compare behavior against the original game and tune timing, controls, and
    visual output.

## Open Questions For The Restored Source

- What is the exact player objective?
- What are the controls?
- Does the game use enemies, bullets, or both?
- Are bodies circles, rectangles, or custom shapes?
- Does game timing rely on `frameCount` or elapsed time?
- Are there external images, sounds, or fonts missing from `origin/`?
- What are the original win and lose states?
- Which parts of the original behavior must be preserved exactly?
