# 2D Wireframe Wave Survival

A top-down C++ survival shooter with a custom entity-component engine, built for the **2023–2024 Ubisoft Toronto NEXT Programming Challenge**. The starter kit can only draw 2D lines and text. Everything between the keyboard and those lines—sparse-set ECS, collision and rigid-body physics, charge-shot combat, enemy waves, and scene flow—is custom code.

<img src="GameplayScreenshot.png" width="800" alt="Screenshot of the wireframe survival arena with the player, enemy tanks, and projectiles">

---

## Contents

1. [Why this exists](#why-this-exists)
2. [Restrictions](#restrictions)
3. [The game](#the-game)
4. [Controls](#controls)
5. [Build and run](#build-and-run)
6. [Architecture](#architecture)
7. [Application loop and scenes](#application-loop-and-scenes)
8. [Entity-component system](#entity-component-system)
9. [Custom math](#custom-math)
10. [Rendering](#rendering)
11. [Physics and collision](#physics-and-collision)
12. [Events as components](#events-as-components)
13. [Combat and gameplay](#combat-and-gameplay)
14. [Design choices](#design-choices)
15. [Project layout](#project-layout)
16. [Documentation](#documentation)

---

## Why this exists

NEXT is Ubisoft Toronto’s annual competition for Ontario students and recent graduates. The 2024 Programming Challenge asked each entrant to build a C++ game over a single weekend on the supplied API. The theme was **“firing projectiles”**—think Angry Birds or Worms—and entries were judged on how well they innovated on that classic formula. Submissions closed **January 21, 2024 at 11:59 PM EST**.

I built the engine in the weeks before the jam. From November 30, 2023 to January 18, 2024 the repository grew a sparse-set component store, a registry, systems, AABB and circle collision, event components, and an entity factory. The challenge weekend, January 19–21, went into the game itself: the player, buttons, damage, tank and homing enemies, wave spawning, the arm system, audio, and the menu and death scenes.

My take on the theme: projectiles are full physical entities. They have health and damage, they bounce off walls, they collide with each other, and holding the trigger longer makes them bigger, faster, tougher, and deadlier. Enemy shells obey the same rules, so shots can be traded out of the air.


---

## Restrictions

Entries had to be built on the API Ubisoft supplied. The kit provides:

- The application loop (`Init`, `Update`, `Render`, `Shutdown`)
- `App::DrawLine` and `App::Print` (plus sprites, which this game does not use)
- Keyboard, mouse, and controller input
- WAV playback through DirectSound

It works in a **1024 × 768** virtual resolution with the origin at the bottom left, and it caps updates at **60 FPS**. Mouse positions are converted into the same virtual space, so aiming works at any window size.

It does not provide entities, scenes, collision, physics, or any notion of a game object. Those limits define the engine’s shape. Every object is an ID with data attached. Every visible shape is a handful of `App::DrawLine` calls. [Starter settings](GameTest/App/AppSettings.h) · [Starter API](GameTest/App/app.cpp)

---

## The game

You are a circle with a cannon arm in a walled arena. Enemies roll in from the right in waves, and the goal is simple: survive as long as you can.

- **Waves.** A new wave arrives every **7.5 s**: two tanks and one homing enemy. Each wave rolls a random stat multiplier between **1.0 and 1.5**. The opening wave uses a 0.8 scale and spawns on screen so the fight starts immediately.
- **Tanks** are a box hull with a round turret mounted in front. They drive steadily left and lob charged shells at you.
- **Homing enemies** are hexagons that accelerate straight at you and deal damage on contact.
- **Walls.** Eight destructible wall segments line the top and bottom of the arena. They block and bounce shots until they are shot apart.
- **Health.** Everything with health regenerates slowly and fades from white to red as it takes damage.
- **Death.** When you die, the death screen shows how long you survived, with **Restart** and **Exit** buttons.

---

## Controls

| Input | Action |
| --- | --- |
| **W / A / S / D** | Move |
| **Mouse** | Aim the cannon arm |
| **Left mouse** (hold / release) | Charge, then fire. The arm turns red while charging and yellow while reloading |
| **Left click** on a button | Start, Restart, or Exit from the menu and death screens |
| **Esc** | Quit |
| **Up Arrow** | Toggle the starter kit’s timing overlay (on by default in Debug builds) |

---

## Build and run

1. Open [GameTest.sln](GameTest.sln) in Visual Studio 2022 with the **Desktop development with C++** workload, **MSVC v143**, and a **Windows SDK (10.0)**.
2. Select **Release | x64** (or **Debug | x64**) and build. A post-build `xcopy` step copies the x64 `freeglut.dll` into `x64\Release\` next to the executable. Use the x64 configurations: the Win32 configurations link with the Console subsystem, which does not match the starter kit’s `wWinMain` entry point.
3. Sounds load from `.\Audio\`, so the working directory must be `GameTest/`. That is Visual Studio’s default (`$(ProjectDir)`). To launch from PowerShell instead:

```powershell
Set-Location GameTest
& ..\x64\Release\GameTest.exe
```

---

## Architecture

The starter kit owns the window and the outer loop. The game owns scenes, entities, and systems between those callbacks.

```mermaid
flowchart LR
    StarterKit[Starter kit] --> Callbacks[Init Update Render Shutdown]
    Callbacks --> SceneManager[SceneManager singleton]
    SceneManager --> ActiveScene[Active scene]
    ActiveScene --> Registry[Registry]
    Registry --> Pools[Component pools]
    Registry --> Systems[Systems]
    Systems --> Pools
    Systems --> StarterKit
```

| Layer | Responsibility |
| --- | --- |
| Starter kit | Window, timing, input polling, 2D line/text drawing, WAV playback |
| `GameTest.cpp` | Forwards the four callbacks to the scene manager |
| Scene manager | Owns the single active scene; swaps scenes on request |
| Scene | Owns a registry; decides which systems run and in what order |
| Registry | Entity IDs, one sparse-set pool per component type, system instances |
| Systems | Physics, damage, enemies, arms, player input, buttons, timers, rendering |
| Factory | Builds every entity type from reusable component recipes |
| Utilities | `vec2` / `vec3` / `vec4` and a static `utils` math helper |

[Entry point](GameTest/GameTest.cpp) · [Scene manager](GameTest/src/Core/SceneManager.h)

---

## Application loop and scenes

### Host loop

The starter kit’s FreeGLUT idle callback measures elapsed time with `QueryPerformanceCounter` and calls `Update` at most 60 times a second, passing the delta in **milliseconds**. `PlayScene` divides by 1000 so every system works in seconds. `Render` is called from the display callback after the screen is cleared. [Win32 loop](GameTest/App/main.cpp) · [Game callbacks](GameTest/GameTest.cpp)

### Scenes

`SceneManager` is a lazily created singleton holding one `Scene*`. `loadScene<T>()` shuts down and deletes the current scene, constructs the new one, and calls `init()`. An overload, `loadScene<T>(float)`, forwards a value to the new scene’s constructor; that is how the survival time reaches the death screen.

```mermaid
flowchart LR
    Menu[MenuScene] -->|Start| Play[PlayScene]
    Play -->|Player dies| Death[DeathScene]
    Death -->|Restart| Play
    Menu -->|Exit| Quit[Exit process]
    Death -->|Exit| Quit
```

- `MenuScene` — title, goal, and control hints as labels; Start and Exit buttons. Runs only the button and render systems.
- `PlayScene` — the arena. Runs all eight systems.
- `DeathScene` — “YOU DIED”, the time survived, and Restart and Exit buttons.

Every scene owns its own `Registry`, so a scene switch throws away every entity at once. Each scene registers all 17 component pools, which lets any system or factory function run in any scene. [Play scene](GameTest/src/Core/PlayScene.cpp) · [Menu scene](GameTest/src/Core/MenuScene.cpp) · [Death scene](GameTest/src/Core/DeathScene.cpp)

### Frame order during play

```mermaid
flowchart TD
    A[Starter Update] --> B["STimer: advance timers and timer label"]
    B --> C["SPlayer: WASD force and mouse aim"]
    C --> D["SEnemy: wave timer, tank and homing steering"]
    D --> E["SButton: click checks"]
    E --> F["SArm: charge, fire, reload"]
    F --> G["SPhysics: cull, detect, resolve, integrate"]
    G --> H["SDamage: apply damage, regen, tint, delete dead"]
    H --> I[Starter Render]
    I --> J["SRender: shapes, then labels, then arms"]
```

Input and AI write accelerations and arm state first. Physics then turns those into motion and collision events in the same frame, and damage settles the consequences before anything is drawn.

---

## Entity-component system

### Goal

Systems should touch only the data they need, and new kinds of objects should be new combinations of existing data rather than new classes. An entity is just an ID. Each component type lives in its own packed array.

### Entities

An `Entity` is a `std::uint32_t`. The registry pre-fills a `std::deque` free list with IDs **1–255** (`MAX_IDS = 256`). Creating an entity pops from the front; deleting one strips every component it owns and pushes the ID onto the back, so freed IDs are recycled in first-in, first-out order. ID `0` is never issued; the factory treats it as “create a new entity”. [Registry](GameTest/src/Core/Registry.h)

### Sparse-set storage

Each `ComponentArray<T>` keeps three structures:

| Structure | Role |
| --- | --- |
| Sparse array | Entity ID → dense slot. Preallocated to `MAX_IDS` entries |
| Dense array | Packed owner IDs |
| Component array | Packed `T` values at the same slots |

**Lookup.** `hasComponent` checks that the ID is in range, that its sparse entry points inside the dense array, and that the dense owner matches. The owner check matters because unused sparse entries hold `0`, which is also a valid slot.

**Add.** Append the ID and value to the packed arrays and point the sparse entry at the new slot.

**Remove.** Swap the target with the last packed entry in both the dense and component arrays, swap the two sparse entries to match, then pop the tail. The pool stays packed with no holes.

This is the same storage model used by EnTT. Insertion, removal, and lookup are constant time, and every component of one type sits contiguously in memory. [Component storage](GameTest/src/Core/ComponentArray.h)

### Type-erased pools

Pools are stored as `shared_ptr<IComponentArray>` in an `unordered_map` keyed by `typeid(T).name()`. The interface exposes only `hasComponent` and `removeComponent`, which is exactly what `deleteEntity` needs to strip an entity of every component without knowing any types. Typed access casts back with `std::static_pointer_cast<ComponentArray<T>>`. Systems are stored in a second map the same way. [Pool interface](GameTest/src/Core/IComponentArray.h)

### Queries

`getEntities<Ts...>()` returns the IDs that own every listed component. It walks the live entity list and expands the parameter pack into an array of `hasComponent<Ts>(id)` results, keeping an entity only if every entry is true. Calling it with no types returns every live entity.

```cpp
for (const auto element : registry.getEntities<CTimer, CLabel>())
{
    CLabel& label = registry.getComponent<CLabel>(element);
    const CTimer& timer = registry.getComponent<CTimer>(element);
    label.text = "Timer: " + std::to_string(timer.timer);
}
```

`clearEntities<T>()` and `clearComponents<T>()` build on the same query to wipe every entity, or every component, of one type. That is how per-frame event entities are discarded.

### Components

There are 17 component types. All are plain structs with defaulted constructors. [Components](GameTest/src/Components/Components.h)

| Component | Data |
| --- | --- |
| `CTransform` | Position |
| `CRigidbody` | Velocity, acceleration, drag, elasticity |
| `CBoxCollider` | Half extents, offset |
| `CCircleCollider` | Radius, segment count, offset |
| `CRender` | Line color |
| `CLabel` | Text, offset |
| `CHealth` | Health, max health, regen rate, dead flag |
| `CDamage` | Damage dealt on contact |
| `CPlayer` | Move speed |
| `CEnemyTank` | Move speed |
| `CEnemyHoming` | Move speed |
| `CArm` | State, rotation, length, cooldown, projectile force / radius / health / damage, fire flag |
| `CTimer` | Elapsed seconds |
| `CWave` | Wave cooldown, difficulty multiplier |
| `CButton` | Type (Start / Exit), bounds, clicked flag |
| `CCollisionEvent` | Entity A, entity B, minimum translation vector, normal |
| `CDamageEvent` | Target, damage |

### How entities are composed

The factory builds every entity in the game. Builders layer on top of each other: `createPlayer` calls `createCircle` with its own ID, then adds the player-specific components to the same entity. [Entity factory](GameTest/src/Core/Factory.cpp)

| Object | Components |
| --- | --- |
| Player | Transform, render, circle collider, player, rigid body, health, timer, arm |
| Tank | Transform, render, box collider (hull), circle collider (turret), health, damage, tank, rigid body, timer, arm |
| Homing enemy | Transform, render, circle collider, health, damage, homing, rigid body |
| Projectile | Transform, render, circle collider, damage, health, rigid body |
| Wall | Transform, render, box collider, health |
| Button | Transform, render, box collider, label, button |
| Label | Transform, render, label |
| Game timer | Timer, label, transform, render |
| Wave controller | Timer, wave |
| Collision event | Collision event |
| Damage event | Damage event |

A wall is a box with health and no rigid body, so it is static but destructible. A projectile is a circle with health, damage, and a rigid body, so it moves, hurts, and can be destroyed. The behavior falls out of the combination.

### Systems

There are eight systems. Each is a class of static functions deriving from an empty `ISystem` tag; the registry stores one instance per type so scenes can look them up by type. [Systems](GameTest/src/Systems/Systems.h)

| System | Queries | Job |
| --- | --- | --- |
| `STimer` | Timer; timer + label | Advance every timer; update the on-screen survival clock |
| `SPlayer` | Player | WASD acceleration, left-mouse fire flag, aim at the mouse |
| `SEnemy` | Wave; tank; homing | Spawn waves on a timer; aim and drive tanks; steer homing enemies |
| `SButton` | Button | Hit-test clicks; load `PlayScene` or exit |
| `SArm` | Arm | Charge / fire / reload state machine; spawn projectiles |
| `SPhysics` | Transform; box; circle; rigid body; collision event | Off-screen culling, collision detection and response, integration |
| `SDamage` | Damage event; health | Apply damage, regenerate, tint, delete the dead, trigger the death scene |
| `SRender` | Render; label; arm | Draw collider shapes, text, and arm lines |

---

## Custom math

The starter kit has no math types, so the engine brings its own. [Vectors](GameTest/src/Util/Vectors.h) · [Utilities](GameTest/src/Util/Utils.h)

| Type | Used for |
| --- | --- |
| `vec2` | Positions, velocities, extents, collision normals and MTVs |
| `vec3` | RGB colors |
| `vec4` | Rectangles (`x`, `y`, `w`, `h`) |

All three provide component-wise `+ - * /`, scalar `*` and `/`, and the compound-assignment forms.

The static `utils` class supplies the rest: `clamp` (between bounds, to `[0, 1]`, or a vector to a maximum length), `lerp` for scalars and vectors, `distance` and `squaredDistance`, `magnitude` and `length` with squared variants, `normalize`, `dot`, `project` (vector projection, used by collision response), `sign`, and the `deg2Rad` / `rad2Deg` constants.

---

## Rendering

### Colliders

There are no sprites. `SRender` draws every entity that has a `CRender` from its collider shape, so what you see is exactly what collides:

- **Boxes** become four `App::DrawLine` calls around the center and half extents.
- **Circles** become an N-sided polygon from the collider’s segment count. The player and projectiles use 10 sides; homing enemies use 6, which is why they read as hexagons.
- **Tanks** own both a box and a circle, so they draw as a hull with a turret.

`CRender` carries only a color. [Render system](GameTest/src/Systems/SRender.cpp)

### Health as color

Each frame, `SDamage` rewrites the color of anything with health to `(1, h, h)`, where `h` is current health over max health. Full health is white. As health drops, green and blue drain out and the shape turns red. Damage feedback needs no extra UI.

### Arms and text

After shapes, `SRender` prints every label with `App::Print`, then draws each arm as a line from its turret along its rotation. The arm line is white while idle, red while charging, and yellow while reloading, so both your own state and every enemy’s next shot are readable at a glance.

---

## Physics and collision

`SPhysics::update` runs four steps in order: cull, detect, resolve, integrate. [Physics system](GameTest/src/Systems/SPhysics.cpp)

### Culling

Anything more than **200 px** outside the 1024 × 768 arena is removed. An entity with health is marked dead instead of deleted directly, so it goes through the normal death path in `SDamage`.

### Detection

Detection checks every box pair, every box–circle pair, and every circle pair. A pair is skipped if neither side has a rigid body, so walls never test against walls.

| Pair | Test |
| --- | --- |
| Box–box | AABB overlap on both axes. The axis with the smaller overlap gives the normal and the minimum translation vector |
| Box–circle | Clamp the circle center into the box to find the closest point; compare that distance to the radius |
| Circle–circle | Center distance versus summed radii |

Every hit becomes a `CCollisionEvent` entity holding the two IDs, the minimum translation vector, and the normal.

### Response

All bodies are treated as equal mass.

**Both bodies dynamic.** Each moves half the MTV apart. The relative velocity is projected onto the collision normal, scaled by the average elasticity, and applied in opposite directions. With an elasticity of 1 the bodies swap their normal velocities; with 0.5 they end up matching.

**One body dynamic.** It takes the full MTV, and its velocity loses `elasticity ×` its normal component. So an elasticity of 1 cancels motion into the surface, and 2 is a perfect mirror bounce.

| Body | Drag | Elasticity | Result |
| --- | --- | --- | --- |
| Player | 0.65 | 0.9 | Slides along walls with almost no bounce |
| Tank | 0.99 | 1.35 | Heavy damping, mild bounce |
| Homing enemy | 0.99 | 1.2 | Heavy damping, mild bounce |
| Projectile | 0 | 1.7 | Never slows down; rebounds at 70% of its normal speed |

After resolving each contact, the resolver checks for damage: if one side has `CDamage` and the other has `CHealth`, it spawns a `CDamageEvent`.

### Integration

Each rigid body uses semi-implicit Euler with exponential drag:

```cpp
rigidbody.velocity += rigidbody.acceleration * dt;
rigidbody.velocity *= pow(1 - rigidbody.drag, dt);
transform.pos += rigidbody.velocity * dt;
rigidbody.acceleration = {0, 0};
```

Raising `(1 - drag)` to the power of `dt` makes damping frame-rate independent: a drag of 0.65 removes 65% of velocity per second regardless of how the second is sliced. Acceleration is cleared every step, so input, AI, and firing all work by adding force for the current frame.

---

## Events as components

Collision detection should not know about damage, and damage should not know about scene changes. Instead of callbacks, events are data: short-lived entities that carry a single event component.

```mermaid
flowchart LR
    Detect[Narrow phase] --> CollisionEvt[CCollisionEvent entities]
    CollisionEvt --> Resolve[resolveCollisions]
    Resolve --> DamageEvt[CDamageEvent entities]
    DamageEvt --> Apply[SDamage applies damage]
    Apply --> HealthNode[CHealth]
    HealthNode --> Cleanup[deleteDead]
    Cleanup -->|Player died| DeathScene[DeathScene]
```

1. Detection creates one `CCollisionEvent` entity per contact.
2. `resolveCollisions` iterates them, separates and bounces the bodies, spawns `CDamageEvent` entities where damage applies, then deletes every collision event with `clearEntities<CCollisionEvent>()`.
3. `SDamage` iterates the damage events, subtracts health, plays `hitHurt.wav`, and clears them the same way.

Events never outlive the frame that created them. Each stage is a plain query over one component type, and producers and consumers only share a struct definition. Event entities draw from the same ID pool as everything else. [Collision event](GameTest/src/Components/CCollisionEvent.h) · [Damage system](GameTest/src/Systems/SDamage.cpp)

---

## Combat and gameplay

### The arm system

Every shooter—player and tank alike—owns a `CArm` and a `CTimer`, and `SArm` runs the same state machine for all of them. [Arm system](GameTest/src/Systems/SArm.cpp)

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> SHOOTING: Fire held
    SHOOTING --> RELOADING: Fire released and projectile spawned
    RELOADING --> IDLE: Timer passes cooldown
```

The timer resets on every transition. When the shot is released, the time spent charging becomes a multiplier:

```cpp
const float multipler = utils::clamp(timer.timer, 0.5f, 2.0f);
```

That multiplier scales the projectile’s **radius, force, health, and damage** together. A tap fires a small, weak shot at half strength. A two-second charge fires one at double size, speed, durability, and damage. The projectile spawns just beyond the turret’s edge along the arm’s rotation, and its launch force is applied as one frame of acceleration.

The player sets the fire flag from the left mouse button. Tanks set it automatically: an idle tank starts charging, holds for a quarter of its cooldown, then fires.

### Aiming and movement

- **Player.** WASD adds acceleration on each axis; the arm points from the player’s center to the mouse with `atan2`. [Player system](GameTest/src/Systems/SPlayer.cpp)
- **Tanks.** Accelerate left every frame. The turret aims at the player, but the angle is clamped to **75°–285°**, a 210° arc facing forward, so tanks cannot fire backward.
- **Homing enemies.** Accelerate along the normalized direction to the player. [Enemy system](GameTest/src/Systems/SEnemy.cpp)

### Damage, regeneration, and death

`SDamage` runs three passes. [Damage system](GameTest/src/Systems/SDamage.cpp)

1. **Resolve events.** Subtract each damage event from its target and play the hit sound.
2. **Update health.** Mark anything at or below zero as dead and play `death.wav`, rewrite the health tint, then regenerate (default **1 HP per second**) clamped to max health.
3. **Delete the dead.** Remove every dead entity. If one of them was the player, read the survival clock and load `DeathScene` with it.

Damage happens on every frame of contact, so a homing enemy pressed against you keeps hurting until you move or kill it. Because projectiles carry both health and damage, two shots that meet damage each other, and a charged shot can punch through a weaker one.

### Stats

The player spawns at `(100, 100)`. Each wave rolls a multiplier `m` between 1.0 and 1.5; the opening wave uses `0.8 × m` and spawn positions scaled by 0.8. [Play scene](GameTest/src/Core/PlayScene.cpp) · [Enemy system](GameTest/src/Systems/SEnemy.cpp)

| | Player | Light tank | Heavy tank | Homing |
| --- | --- | --- | --- | --- |
| Body | Circle r 24, 10 sides | Box 20 × 8, turret r 10 | Box 30 × 10, turret r 15 | Circle r 20m, 6 sides |
| Health | 150 | 50m | 75m | 20m |
| Contact damage | — | 10m | 10m | 10m |
| Acceleration | 1000 | 200 | 150 | 600m |
| Shot force | 50,000 | 15,000m | 20,000m | — |
| Shot radius | 20 | 10m | 10m | — |
| Shot health | 30 | 25m | 30m | — |
| Shot damage | 30 | 20m | 30m | — |
| Arm length | 35 | 30 | 40 | — |
| Reload (s) | 0.8 | 5m | 6m | — |

Box sizes are half extents. Player shot values are scaled again by the 0.5–2.0 charge multiplier.

The arena walls are eight boxes with **129 × 30** half extents and **175** health: four along the top edge and four along the bottom.

---

## Design choices

These decisions shaped the engine more than any single algorithm:

**Sparse sets over inheritance.** Players, tanks, walls, and projectiles share positions and shapes and diverge everywhere else. Packed per-type pools keep each system’s data together, and new object types are new component combinations rather than new subclasses.

**Events as data rather than callbacks.** Collisions and damage are entities with one component. Producers and consumers never reference each other, and the order of `update` calls in the scene is the whole event pipeline.

**Colliders as the render geometry.** Under a lines-only API, drawing the collider directly keeps visuals and physics in agreement and removes a whole layer of art data.

**Stateless static systems.** Systems hold no data. Everything lives in components, so a scene switch that drops the registry resets the game completely.

**Factories that compose builders.** `createBox` and `createCircle` are the base recipes. Every gameplay builder starts from one of them and adds components to the same ID, so a stat tweak is a function argument rather than a new class.

**A fixed 256-ID pool sized for the jam.** The game is a single arena of walls, one player, a few waves of enemies, and their shots. A small fixed pool keeps each sparse array at 256 entries per component type and makes ID recycling a simple queue.

**Scene-local registries.** Each scene owns its world. Restarting is just loading `PlayScene` again; only the survival time crosses the boundary, passed through the scene constructor.

---

## Project layout

```text
GameTest.sln
UbisoftNextDocumentation.pdf      System and component overview submitted with the entry
GameTest/
├── GameTest.cpp                  Init / Update / Render / Shutdown → SceneManager
├── stdafx.h                      Precompiled header, Entity type, MAX_IDS
├── src/
│   ├── Core/                     Registry, ComponentArray, scenes, SceneManager, factory
│   ├── Components/               The 17 component structs
│   ├── Systems/                  The 8 systems and the ISystem tag
│   └── Util/                     vec2 / vec3 / vec4 and utils math helpers
├── App/                          Ubisoft starter kit (loop, drawing, input, DirectSound)
├── Audio/                        hitHurt.wav, death.wav
├── glut/                         FreeGLUT headers, libs, and DLLs (Win32 and x64)
└── stb_image/                    Image loader bundled with the starter kit
```

---

## Documentation

[UbisoftNextDocumentation.pdf](UbisoftNextDocumentation.pdf) is the write-up submitted with the entry. It summarizes the engine, the three scenes, and every system and component.
