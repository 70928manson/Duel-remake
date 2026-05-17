# Legacy Architecture Analysis

## Analysis Scope

Only files under `origin/` were inspected. No original source files were
modified.

The current `.pde` files are empty, so this document cannot provide a true
code-level analysis of the legacy game. It records:

- What is confirmed by the filesystem.
- What is likely based on Processing / Processing.js conventions.
- Which questions remain blocked until the original code is restored.

## Project Structure

```text
origin/
  Body.pde
  GameSystem.pde
  KeyInput.pde
  ObjectPool.pde
  PlayerActorState.pde
  PlayerEngine.pde
  mySketch.pde
```

There are no nested directories and no detected assets.

## Main Entry File

Likely entry file: `mySketch.pde`

Reasoning:

- OpenProcessing sketches commonly use `mySketch.pde` as the main sketch tab.
- Processing sketches usually define global functions such as `setup()` and
  `draw()` in the main tab.
- Other `.pde` files are normally compiled together as additional tabs.

Confirmed limitation:

- `mySketch.pde` is empty.
- No `setup()` or `draw()` function is currently present.
- The actual entry point cannot be verified until source code is restored.

## Processing / Processing.js Architecture

### Expected Startup Flow

A typical Processing / Processing.js sketch starts like this:

1. Global variables and classes are loaded from all `.pde` tabs.
2. `setup()` runs once to configure the canvas, initialize game state, and load
   assets.
3. `draw()` runs once per frame and usually performs input processing, update
   logic, collision checks, and rendering.

Current project status:

- No startup code is visible.
- No `setup()` function is present.
- No canvas size, frame rate, asset loading, or initial state can be confirmed.

### Expected Game Loop

The original game likely used Processing's frame-driven `draw()` loop instead
of an explicit engine loop.

Likely responsibilities:

- Clear the screen.
- Read input state.
- Update player and other entities.
- Spawn or recycle objects through `ObjectPool`.
- Resolve collisions through body / hitbox data.
- Draw world objects and UI.
- Change scene or status through `GameSystem`.

Confirmed limitation:

- No actual update order can be determined.
- No timing model can be confirmed, such as `frameCount`, `millis()`, fixed
  timestep, or delta time.

### Expected Rendering

Processing rendering is usually immediate mode:

- `background()`
- `fill()`, `stroke()`, `noStroke()`
- `rect()`, `ellipse()`, `line()`, `triangle()`
- `text()`
- `image()`
- transforms such as `pushMatrix()`, `popMatrix()`, `translate()`, `rotate()`

Current project status:

- No drawing calls are present.
- No sprite or asset-based rendering can be confirmed.
- No UI drawing can be confirmed.

### Expected Input Handling

`KeyInput.pde` strongly suggests a dedicated keyboard input helper.

Likely Processing entry points:

- `keyPressed()`
- `keyReleased()`
- global `key`
- global `keyCode`

Possible design:

- Store pressed keys in booleans or a key map.
- Let `PlayerEngine` query current key state each frame.
- Avoid relying on one-frame `keyPressed` events for held movement.

Confirmed limitation:

- No key bindings are visible.
- No mouse or touch handling can be confirmed.

### Expected Game State Management

`GameSystem.pde` likely coordinated global game state.

Possible responsibilities:

- Current scene, such as title, playing, game over, or clear.
- Global score, timer, wave, HP, or status values.
- Entity collections and object pools.
- Frame-level update and render orchestration.

Confirmed limitation:

- No scenes or transitions are visible.
- Win / lose conditions are unknown.

## File-by-File Analysis

### `mySketch.pde`

Confirmed:

- Empty.

Likely role:

- Main Processing sketch tab.
- Would normally contain `setup()`, `draw()`, and possibly top-level
  `keyPressed()` / `keyReleased()` callbacks.

Porting note:

- Do not port Processing's global sketch structure line-by-line into React.
  In a remake, this file's responsibilities should become an engine bootstrap
  and canvas mount integration.

### `GameSystem.pde`

Confirmed:

- Empty.

Likely role:

- Central game coordinator.
- Scene / state manager.
- High-level update and draw sequencing.
- Score, HP, timer, or progression owner.

Porting note:

- In TypeScript, this should become a plain engine module or class, not a React
  component.

### `KeyInput.pde`

Confirmed:

- Empty.

Likely role:

- Keyboard input tracking.
- Convert Processing key events into queryable input state.

Porting note:

- Replace Processing globals with browser `keydown` / `keyup` listeners and an
  input snapshot object consumed by the engine.

### `PlayerEngine.pde`

Confirmed:

- Empty.

Likely role:

- Player control logic.
- Movement, actions, attack handling, or physics integration.
- Could consume `KeyInput` and mutate `Body` / `PlayerActorState`.

Porting note:

- Keep this as deterministic game logic in TypeScript. It should receive input
  and elapsed time as parameters instead of reading React state.

### `PlayerActorState.pde`

Confirmed:

- Empty.

Likely role:

- Player state machine.
- Possible states: idle, moving, attacking, damaged, dead, invincible, or
  cooldown.
- Could also represent animation state.

Porting note:

- Model this as explicit TypeScript enums or discriminated unions. Avoid hidden
  global flags spread across rendering and update code.

### `Body.pde`

Confirmed:

- Empty.

Likely role:

- Spatial data for an entity.
- Position, velocity, size, radius, rectangle bounds, hitbox, or collision
  helpers.

Porting note:

- Convert to small data structures and collision functions. Keep rendering
  separate from physical body data.

### `ObjectPool.pde`

Confirmed:

- Empty.

Likely role:

- Reuse objects such as bullets, particles, enemies, effects, or damage texts.
- Processing.js projects often used pooling to reduce allocation pressure.

Porting note:

- Pooling may still be useful for many bullets or particles, but should not be
  copied mechanically. First measure complexity and object counts in the remake.

## Entity / System Breakdown

Confirmed entities:

- None. The files contain no class or object definitions.

Inferred systems:

| System | Evidence | Likely responsibilities |
| --- | --- | --- |
| Game system | `GameSystem.pde` | Scene flow, global state, orchestration. |
| Input system | `KeyInput.pde` | Keyboard state tracking. |
| Player system | `PlayerEngine.pde`, `PlayerActorState.pde` | Movement, actions, player state. |
| Body / collision system | `Body.pde` | Position, bounds, hitboxes, collision helpers. |
| Object pooling system | `ObjectPool.pde` | Reuse transient game objects. |

Not confirmed:

- Enemies.
- Bullets or projectiles.
- Effects.
- UI widgets.
- Asset registry.
- Audio manager.
- Level or wave data.

## Game Systems

### Game Loop

Status: unknown.

Likely Processing implementation:

- `draw()` drove update and render every frame.
- `GameSystem` may have exposed update / render methods called from `draw()`.

### Player Control

Status: unknown.

Likely implementation:

- `KeyInput` captured pressed keys.
- `PlayerEngine` converted input into movement or actions.
- `PlayerActorState` tracked the player's active mode.

### Enemy Behavior

Status: unknown.

No enemy file or code is present. Enemies may have been implemented inside
`GameSystem`, pooled through `ObjectPool`, or absent from the game.

### Bullet / Projectile Logic

Status: unknown.

`ObjectPool.pde` could indicate bullets or particles, but no projectile code is
visible.

### Collision Detection

Status: unknown.

`Body.pde` suggests collision-related spatial data, but no collision functions
are visible. Common Processing-era patterns would include circle overlap,
axis-aligned rectangle checks, or distance checks.

### Scoring / HP / Status Logic

Status: unknown.

`GameSystem.pde` may have owned global status, and `PlayerActorState.pde` may
have represented player state, but score / HP cannot be confirmed.

### Scene or State Transitions

Status: unknown.

Potential scenes could include title, playing, pause, game over, and clear, but
none are present in the current files.

### Asset Loading

Status: no evidence.

No assets were found and no `loadImage()`, `loadFont()`, `loadStrings()`, or
audio loading calls are present because the code files are empty.

### Audio

Status: no evidence.

No audio files or audio code were found.

## Processing API Dependencies

Not directly observable in the current empty files.

When source is restored, these Processing-specific dependencies should be
identified and isolated rather than ported line-by-line:

- Sketch lifecycle: `setup()`, `draw()`
- Global input: `key`, `keyCode`, `keyPressed()`, `keyReleased()`, `mouseX`,
  `mouseY`, `mousePressed()`
- Immediate-mode drawing: `background()`, `fill()`, `stroke()`, `rect()`,
  `ellipse()`, `line()`, `text()`, `image()`
- Matrix and style stack: `pushMatrix()`, `popMatrix()`, `translate()`,
  `rotate()`, `pushStyle()`, `popStyle()`
- Processing types: `PVector`, `PImage`, `PFont`, `color`
- Timing and randomness: `frameCount`, `millis()`, `random()`
- Canvas globals: `width`, `height`
- Asset loaders: `loadImage()`, `loadFont()`, `loadStrings()`, sound APIs

## Technical Debt and Remake Risks

Confirmed risk:

- The checked-in source files are empty, so the original game cannot be
  reconstructed accurately from this folder alone.

Likely risks once code is restored:

- Logic, rendering, and input may be tightly coupled inside `draw()`.
- Game timing may rely on frame count rather than elapsed time.
- Rendering state may be implicit through Processing globals such as fill,
  stroke, transform, and text settings.
- Collision and entity updates may mutate global arrays directly.
- Object pooling may hide lifecycle bugs through active / inactive flags.
- Processing.js-specific behavior may not match modern browser canvas behavior.

Parts that should probably be rewritten instead of translated line-by-line:

- Global `setup()` / `draw()` orchestration.
- Direct Processing drawing calls interleaved with gameplay decisions.
- Input handlers that directly mutate player state.
- Collision loops embedded inside rendering code.
- Scene transitions controlled by scattered numeric flags.
- Asset loading that depends on Processing's preload semantics.
