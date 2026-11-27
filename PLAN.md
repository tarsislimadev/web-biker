# Web Biker - Development Plan

## 1. Product Definition

Build a polished, arcade-style third-person motorcycle game set on a stylized Rio-inspired city course. The player rides through checkpoints, completes laps, and beats a countdown clock while balancing speed, steering, and crash penalties.

Assumptions:
- Desktop keyboard and gamepad are the primary input targets; mobile touch controls are included if the core implementation remains practical.
- "Rio city" means a fictionalized, recognizable setting inspired by Rio de Janeiro: coastal roads, city blocks, hills, tropical vegetation, ocean views, and color motifs. It does not require exact real-world geography.
- Arcade handling is preferred over a realistic motorcycle simulator.
- Procedural primitives and free placeholder assets are used until custom art can be introduced.
- The deliverable is a static Vite web app deployable on GitHub Pages.

## 2. Technology

- Vite
- JavaScript or TypeScript (prefer TypeScript for physics, input, and scene state)
- Three.js for rendering
- cannon-es for a raycast vehicle and world physics
- Vite built-in asset handling
- Vitest for pure logic/unit tests
- Playwright for a small browser smoke-test suite, if the project budget allows

The initial implementation will use cannon-es `RaycastVehicle` with a box chassis and two wheel raycasts. Three.js primitives provide the visible placeholders. This keeps the first playable independent of unavailable `.glb` assets.

## 3. Recommended Structure

```text
web-biker/
  index.html
  package.json
  src/
    main.ts
    app/
      Game.ts
      GameState.ts
      constants.ts
    world/
      World.ts
      Track.ts
      Terrain.ts
      RioEnvironment.ts
    vehicle/
      Motorcycle.ts
      MotorcyclePhysics.ts
      MotorcycleModel.ts
    input/
      InputManager.ts
      GamepadInput.ts
    camera/
      ChaseCamera.ts
    ui/
      HUD.ts
      StartScreen.ts
      ResultsScreen.ts
    audio/
      AudioManager.ts
    effects/
      DustSystem.ts
      CrashEffects.ts
    systems/
      CheckpointManager.ts
      RaceManager.ts
      SaveManager.ts
    assets/
      models/
      textures/
      audio/
  public/
  tests/
    unit/
    e2e/
```

Keep rendering, physics, input, and race rules in separate modules. Use a fixed-step physics loop and a separate render loop, and never couple UI DOM updates directly to the physics step.

## 4. Implementation Phases

### Phase 1 - Project and Playable Scene

1. Scaffold Vite and configure TypeScript, scripts, aliases, and static base-path handling.
2. Create the Three.js renderer, perspective camera, scene, sun, ambient lighting, fog, and shadows.
3. Add a large flat ground plane and a simple track mesh or track-following route.
4. Implement a minimal game loop with resize handling, frame-rate independence, and pause-on-tab-hide behavior.
5. Add start, restart, and basic browser error/loading states.

Acceptance:
- `npm run dev` serves the game.
- A WebGL canvas renders with no console errors.
- The scene remains responsive after resizing the browser or switching tabs.

### Phase 2 - Motorcycle Physics and Controls

1. Add a cannon-es world with gravity and broad, simple collision surfaces.
2. Create a rectangular physics chassis and four-raycast or two-wheel raycast vehicle setup.
3. Tune acceleration, braking, steering, suspension, friction, top speed, and ground recovery.
4. Implement arcade balance assistance:
   - constrain excessive chassis roll;
   - damp angular motion when airborne;
   - apply a small upright torque only while the bike is near the ground;
   - allow lean and pitch controlled by movement and weight-shift input.
5. Bind keyboard controls:
   - accelerate: `W` / `ArrowUp`
   - brake/reverse: `S` / `ArrowDown`
   - steer: `A`, `D` / `ArrowLeft`, `ArrowRight`
   - lean: `Q`, `E`
   - reset: `R`
   - pause: `Escape`
6. Add normalized gamepad input with fallback to keyboard controls.

Acceptance:
- The bike can accelerate, brake, steer, jump from an obstacle, and remain controllable.
- Reset places the bike on the nearest safe track position.
- Keyboard and gamepad inputs do not conflict or remain stuck after losing focus.

### Phase 3 - Chase Camera and Motion Feedback

1. Use a damped chase camera that follows the bike chassis.
2. Zoom and widen the FOV by current speed.
3. Add short camera shake for crashes and impacts.
4. Add a camera mode for menu/replay use that cannot obstruct the player.
5. Synchronize visual wheel and rider pose to speed, steering, braking, and airborne state.

Acceptance:
- The camera remains behind or ahead of the route without visible camera wobble.
- Speed FOV changes are capped and do not cause nausea or motion artifacts.
- Reset and respawn move the camera smoothly rather than teleporting abruptly.

### Phase 4 - Track and Rio-Inspired Environment

1. Build one complete road route with a start/finish line and 8-12 checkpoints.
2. Create a coastal/main-road route that forms a clear, closed lap.
3. Use visual primitives and reusable scene kits for:
   - road, curbs, and painted lane markings;
   - buildings and balconies;
   - hills and simple terrain;
   - palm trees and tropical vegetation;
   - ocean, beach, and distant landmark silhouettes;
   - traffic barriers and collectible areas.
4. Add wide, readable emergency shoulders and safety barriers.
5. Place ramps and checkpoints at distinct, signposted locations.
6. Sync static terrain and obstacle meshes with cannon-es collision shapes.
7. Add distant landmarks and a stylized sky gradient or low-cost sky sphere.

Acceptance:
- A new player can see and follow the full route without a minimap.
- The physics collision surface visually matches the track.
- The game maintains a stable frame rate on a representative desktop GPU.

### Phase 5 - Race Systems and HUD

1. Implement ordered checkpoint detection to prevent shortcut skipping.
2. Add a 3-2-1 countdown and race start state.
3. Track elapsed time, remaining time, lap, speed, best lap, and crash count.
4. Detect finish, invalid route, timeout, and crash-reset states.
5. Add a responsive HUD for speed, timer, checkpoint progress, and race status.
6. Add start, pause, race complete, retry, and no-progress/timeout panels.
7. Persist the best lap and settings in `localStorage`.

Acceptance:
- Skipping a checkpoint has no effect.
- Crossing finish before/after all checkpoints produces the correct result.
- Best lap and settings survive a page reload.
- HUD values remain readable at desktop and narrow viewport sizes.

### Phase 6 - Art, Animation, and Effects

1. Replace the chassis and wheel primitives with a low-poly motorcycle `.glb`.
2. Replace rider primitives with a low-poly rider `.glb`, if suitable licensed assets are available.
3. Add a small animation mixer for idle, acceleration, braking, lean, and crash states.
4. Create a dust/smoke particle pool for acceleration and slip.
5. Add impact flashes, skid marks, or a short screen vignette for crashes.
6. Fade and pool effects instead of allocating per frame.
7. Add engine and tire audio with capped volume and speed/RPM-based pitch.

Acceptance:
- No GLTF load failure blocks the fallback primitive bike.
- Particle and audio allocations remain bounded during a full race.
- All external art and audio have licenses recorded in `public/licenses/`.

### Phase 7 - Polish and Verification

1. Add preloading and a single loading/progress UI.
2. Add key and gamepad remapping only if time remains after core requirements.
3. Add accessibility options for reduced motion, text size, and muted audio.
4. Profile physics and draw calls; batch static world geometry and avoid per-frame allocations.
5. Test common viewport sizes and WebGL fallback behavior.
6. Produce a small set of deterministic unit tests for race and input logic.
7. Run a browser smoke test from start through one complete lap.

Acceptance:
- Core race is completable in a keyboard browser session.
- Build completes with strict TypeScript and no lint errors.
- Unit tests pass.
- Smoke test passes when Playwright is included.

## 5. Physics and Track Rules

- Use SI-ish cannon-es units: chassis mass in kilograms, road dimensions in meters.
- Keep physics time fixed at 1/60 seconds and cap maximum substeps.
- Store gameplay coordinates in Three.js/cannon-es world coordinates.
- Use raycasts or axis-aligned colliders for checkpoints, and never infer race progress from raw speed.
- Keep ramps wide and gently sloped; reject terrain data that creates impossible or excessively sharp transitions.
- On crash/reset, restore the last valid ordered checkpoint with a neutral chassis velocity.

The bike should feel responsive but forgiving:

| State | Behavior |
|---|---|
| Grounded | Strong steering and tire grip |
| Accelerating | Slight rear lift/lean and reduced steering sharpness |
| Braking | Stable front pitch and moderate steering correction |
| Airborne | Limited rotation control and preselected landing pose |
| Crashed/overturned | Short lockout followed by reset prompt or automatic respawn |

## 6. Visual Direction

Use a bright, stylized "sports broadcast" palette:
- warm afternoon sunlight;
- deep blue ocean and teal accents;
- white, gray, yellow, green, and coral track signage;
- high contrast checkpoint arches and route markers;
- bold, condensed HUD typography;
- low-poly geometry with clean shadows and a modest fog distance.

Avoid copying exact private or trademarked logos and obtain/review any landmark models or photographs used.

## 7. Asset and License Strategy

The project will not fetch assets at runtime without consent or clear attribution. Initial assets can be:
- Three.js primitives and generated geometry;
- hand-created low-poly scene pieces;
- CC0/CC-BY models and textures with source metadata;
- synthesized Web Audio tones instead of third-party engine recordings.

For every `.glb`, `.gltf`, texture, and audio file, record origin and license in `public/licenses/README.md`.

## 8. Testing Strategy

Unit tests:
- ordered checkpoint advancement;
- lap completion;
- timeout and finish precedence;
- input normalization;
- respawn selection;
- best-lap persistence;
- camera speed-to-FOV clamping.

Browser checks:
- game boots without WebGL or asset errors;
- the player can start, pause, reset, and retry;
- keyboard and gamepad input do not leave stuck controls;
- a scripted test route passes one complete lap;
- resize from desktop to narrow viewport.

Manual checks:
- steering does not flip the bike on moderate turns;
- ramps land within the road;
- the route remains readable at high speed;
- crash reset returns to the correct checkpoint;
- both sound and music remain optional and muted by default if browser autoplay is restricted.

## 9. Build and Deliverables

Commands to add:
- `npm run dev`
- `npm run build`
- `npm run preview`
- `npm run test`
- `npm run test:e2e` (when Playwright is added)

Deliverables:
- playable game loop;
- one complete Rio-inspired lap;
- keyboard and gamepad support;
- chase camera and HUD;
- checkpoint, timer, lap, crash, and reset systems;
- pause/start/results screens;
- license inventory for generated or third-party assets;
- concise README with controls and setup instructions.
