# SpaceShooter: Architecture

**Status:** draft for approval · **Last updated:** 2026-12-14

This document describes how the game's code is built. What the game is, and why, lives in [game-design.md](game-design.md). Read that first. Section references like "GDD §13" point into it.

**How to read it:** the principles in §1 come from the developer. Everything else was proposed during the architecture discussion and agreed, unless it's marked **[Proposal]**. A proposal is a default chosen while writing this up, and can be changed without reopening the architecture.

---

## 1. Principles

These come from the developer's experience on commercial projects. Every section below follows from them.

1. **No singletons, no DI framework.** Dependencies are written out by hand and passed through constructors. Each scope has one place that builds everything it needs.
2. **Controlled startup and shutdown.** Scripts drive the flow and read top to bottom. Gameplay and input don't start until everything is ready. Shutdown leaves no errors and no dangling references. Loading a scene never starts anything by itself.
3. **Simulation separate from visuals.** The simulation doesn't know how it's drawn. The visual layer could be replaced without touching the simulation.
4. **Data separate from logic,** especially in the simulation. State is plain data. Systems are logic that acts on it.
5. **Code first.** Flow, wiring and logic live in code. Assets and the Inspector hold **data only**: tuning numbers, references to meshes, sounds and effects, content definitions. **Never wiring or logic:** no UnityEvents, no references dragged between scene objects, no behaviour configured by hand-wiring components.
6. **UI Toolkit,** with views kept separate from the data behind them.
7. **Avoid over-engineering** (GDD §2). Every abstraction must earn its place by solving a problem the game actually has.

## 2. Approaches considered

**Simulation layer: plain state plus systems (chosen)**
- **A. An existing lightweight ECS library** (Friflo, Arch, LeoECS Lite). A proven design. But a large part of the architecture would be someone else's code, so a reviewer sees less of the developer's own design, and it's a big library for a few hundred objects.
- **B. A small hand-written ECS** (entity ids, component storage, queries). Fully owned and educational. But the generic infrastructure could take longer than the game, and it runs into the over-engineering anti-goal.
- **C. Plain state plus systems (chosen).** Typed collections of plain data owned by one state object, with single-purpose system classes running in a fixed order. It gives the data/logic split the developer wants, which was the point of considering an ECS, with nothing generic to build. It's typed, easy to debug, and easy to save, test and make deterministic. The cost is less flexibility in combining abilities. If that ever hurts, C can grow into B, because data and logic are already separate.

**Other decisions**
- **DI framework:** not used. Past experience with one wasn't good, and hand-written construction is easy to follow for a game this size.
- **Reaching scene objects:** creating the camera, lights and UI root in code from data assets was considered. It's the purest code-first option, but it makes visual tuning awkward. Chosen instead: one **scene context** per scene, holding references to that scene's own objects, found once after the scene loads (§4.1a).
- **Physics:** Unity's low-level 2D physics API (2D Physics Core, `Unity.U2D.Physics` in Unity 6.7). It runs entirely from script with no GameObjects, so it fits inside the simulation. The legacy `Rigidbody2D` system was rejected because it lives on GameObjects, on the wrong side of the simulation/visual split.
- **Async:** Unity 6's built-in `Awaitable` rather than a third-party library like UniTask. It's enough for loading flows, and it's one dependency fewer.
- **Content loading:** Addressables, because they load and unload groups of content with reference counting, which is what per-map loading needs (GDD §13).

## 3. Layers and assemblies

```
            ┌──────────────────────────────────────────────┐
            │ App: entry point, game states, services      │
            └──────┬───────────────┬──────────────┬─────────┘
                   │               │              │
         ┌─────────▼──────┐  ┌─────▼────────┐  ┌──▼─────────────────────┐
         │ Simulation     │◄─┤ Presentation │  │ Persistence            │
         │ state, systems │  │ visuals, UI, │  │ save files, versioned  │
         │ physics        │  │ audio        │  │ upgrades               │
         └───────┬────────┘  └──────┬───────┘  └────────────────────────┘
                 │                  │
         ┌───────▼──────────────────▼────┐
         │ Content: definitions (data)   │
         └───────────────────────────────┘
   Arrows point at what a layer depends on. Nothing depends on App.
```

Each box is an assembly (`.asmdef`). The references between assemblies enforce the rules, so breaking a rule means a compile error, not a code review comment.

| Assembly | Contains | May reference | Must not reference |
|---|---|---|---|
| `SpaceShooter.Content` | Runtime definitions (plain C#), authoring ScriptableObjects, the conversion between them | Unity engine | Any other game assembly |
| `SpaceShooter.Simulation` | Simulation state, systems, events, input commands, physics integration | Content, `Unity.Mathematics`, Unity's 2D physics API | Presentation, App. By convention also no GameObjects, MonoBehaviours, `Time` or `UnityEngine.Random` (checked in code review and by tests) |
| `SpaceShooter.Presentation` | Entity views, pooling, effects, UI presenters and view-models, and the two presentation services `AudioService` and `UiService` (created and owned by App) | Simulation (read only), Content | App |
| `SpaceShooter.Persistence` | Save data types, serialization, version upgrades | Content (for ids) | Simulation, Presentation, App |
| `SpaceShooter.App` | Entry point, game state machine, services, composition of everything else | Everything above | — |
| `SpaceShooter.Editor` | Custom inspectors, content validation, tools | Content, others as needed | — (editor only) |
| `SpaceShooter.Tests.EditMode` / `.PlayMode` | Tests | What they test | — |

**[Proposal]** Code lives under `Assets/Scripts/<AssemblyName>/`, with namespaces matching assembly names (`SpaceShooter.Simulation`, …).

## 4. App: entry point, game states and lifetimes

### 4.1 Entry point
- The project has a **Boot scene**, which is always the first scene, in the editor too (**[Proposal]** an editor hook redirects Play to Boot, then jumps to the state you were working on, where practical).
- Boot contains **one entry-point MonoBehaviour, `GameEntryPoint`**, alongside its scene context (§4.1a). It creates the `App` and is the **only script that receives Unity's update calls** (`Update`, plus `LateUpdate` if something needs it; `FixedUpdate` isn't needed because the simulation steps itself, §5.3). It forwards them to the app. No other class in the game has its own update loop.
- Boot also holds what has to exist for the whole session and can't reasonably be made in code: the main camera, the audio listener, the UI root.

### 4.1a Reaching scene objects: scene contexts
- **Every scene has exactly one scene context:** a MonoBehaviour on a root object (`BootSceneContext`, `GameplaySceneContext`). It holds serialized references to objects **in its own scene only**: the camera, lights, the UIDocument, the background.
- These references count as **data**. They describe what the scene contains, and they never connect systems to each other. A scene context has no update loop and no logic beyond exposing its references.
- **Code finds a context once, right after the scene loads,** by searching only that scene's root objects (`SceneService` returns the context with the loaded scene). There's no project-wide search and no global access. From there, the context's references are passed to whoever needs them, through constructors, like any other dependency.
- In Boot, `GameEntryPoint` can sit on the same object as `BootSceneContext`, or reference it directly.
- A missing or incomplete context is an error at load time, with a clear message, not a null reference later.

### 4.2 Services
The app creates a handful of **services** that live for the whole session, in a fixed order, and disposes them in reverse order on quit:

| Service | Job |
|---|---|
| `SaveService` | Loads and writes the save file (§8) |
| `SettingsService` | Volume, bindings and display settings, applied and saved |
| `ContentService` | Loads and releases Addressables content, builds runtime definitions (§6) |
| `InputService` | Owns the input actions, switches between menu and gameplay controls |
| `AudioService` | Plays sounds and music through pooled audio sources. *Lives in Presentation* |
| `SceneService` | Loads and unloads scenes additively, as awaitable steps |
| `UiService` | Shows and hides screens on the UI root. *Lives in Presentation* |

**Where services live:** App creates and owns every service, but a service's class lives in the lowest assembly that uses it. `AudioService` and `UiService` are only used by presentation code, so they live in Presentation. That keeps the rule "nothing depends on App" true without adding interfaces just to get around it.

**Services are passed explicitly** to whoever needs them, as constructor parameters. There is no global lookup or service locator. **[Proposal]** If a game state needs many services, they can be grouped in a small `AppServices` record passed to states only. Systems and presenters still receive only the specific services they use.

### 4.3 Game state machine

```
MainMenu ⇄ Hangar ──► Run ──► Results ──► Hangar
   ▲                                         │
   └─────────────── (back / quit) ───────────┘
```

- Each state is a plain C# class with `Awaitable EnterAsync()`, `Tick(...)` and `Awaitable ExitAsync()`.
- The state machine only switches states. Switching awaits the old state's exit, then the new state's enter. Ticking only happens between those.
- **Enter reads top to bottom.** For example, `RunState.EnterAsync`:
  1. load the gameplay scene (additively),
  2. load shared run content, then the first map's content,
  3. warm up the object pools,
  4. build the simulation, the visual layer and the HUD by hand, passing dependencies through constructors,
  5. switch input to gameplay controls and start ticking.
- **Exit reverses it.** Everything a state creates is registered with a **[Proposal]** small `DisposableStack` helper, which disposes it in reverse order of creation. That's how teardown stays clean without each class remembering what to undo.
- **Scenes** hold only what can't reasonably be made in code: for example, the gameplay scene's lighting and background camera setup. Nothing in a scene starts itself. Menus don't need scenes: their UI is shown by the UI service on the persistent UI root.

### 4.4 Inside a run
A run is longer-lived than a map, so it gets two levels of state:

- **`RunSession`**: plain data that lasts the whole run. Main gun, support weapons and their levels, upgrades, player level and XP, HP, currency earned, the random seed. This is "the run's state as plain data" from GDD §12.1, so resuming runs could be added later.
- **`MapSession`**: created when a map starts, disposed when it ends. It owns the map's simulation world, the physics world, the visual layer for that map, and the map's loaded content.

`RunState` has its own small set of phases: *Playing → LevelUp (simulation paused, choice screen shown) → Playing → … → BossDefeated → MapBreak → next map … → Finished*. Pause works the same way as LevelUp: the simulation stops ticking, and only the UI and input stay live.

## 5. Simulation

### 5.1 The world state
- **`SimWorld`** owns all simulation state: the player, enemies, projectiles, pickups, asteroids, the spawn director's state, the current tick, the random number generator, the event buffer and the physics world.
- State is **plain data**: structs (or plain classes where a struct is awkward) with **no logic** beyond trivial helpers.
- Each kind of object lives in its own **store**: a fixed-capacity collection with **stable handles** (index plus generation). A stale handle, pointing at something that has since been removed and replaced, is detected, never silently reused. Adding and removing after warm-up allocates nothing. **[Proposal]** One small generic store type serves every kind. That's the only generic infrastructure in the simulation.

### 5.2 Systems
- A **system** is a class that does one job: `PlayerMovementSystem`, `DashSystem`, `WeaponFiringSystem`, `ProjectileSystem`, `EnemyMovementSystem`, `EnemyAttackSystem`, `CollisionSystem`, `DamageSystem`, `PickupSystem`, `ExperienceSystem`, `SpawnDirectorSystem`, `BossSystem`, `CleanupSystem`, and so on.
- Systems hold **no gameplay state** of their own. They may hold read-only references (content definitions) and reusable scratch buffers.
- **`Simulation`** owns the systems and calls them **in an explicit order, written out in code**, once per tick. The order is part of the design, and reading that one method tells you what happens in a tick. **[Proposal]** The order:
  1. read the input command,
  2. player movement and dash,
  3. enemy and projectile movement, spawning (director, weapons firing),
  4. physics step,
  5. collisions → damage → deaths → drops and XP,
  6. level-up check, cleanup of dead and off-screen objects.
- **Behaviour comes from data choosing among code.** For example, an enemy definition picks a movement pattern (straight, sine, follow path, flock, keep distance, orbit) and an attack pattern, with parameters. The code for each pattern lives in the relevant system. Data never contains scripts or logic.

### 5.3 Ticking and time
- The simulation runs on a **fixed tick**. **[Proposal]** 60 ticks per second. `GameEntryPoint` accumulates real time and runs as many ticks as are due each frame. If the game falls far behind, the backlog is capped so it doesn't spiral.
- Time in the simulation is **tick count × tick length**. The simulation never reads Unity's `Time`.
- **Pausing** simply means not ticking.

### 5.4 Physics
- Each `MapSession` creates its **own physics world** through 2D Physics Core and **steps it manually**, once per tick, from inside the simulation. Unity's automatic physics simulation is off. Destroying the world at map end cleans up every body in one go.
- Simulation objects that need physics store a **body handle**. Each body carries its owner's simulation handle as custom data, so contacts can be traced back to simulation objects.
- **Real physics where the design wants it** (GDD §10): asteroids collide and bounce as dynamic bodies. Everything else (the player, enemies, projectiles) is moved by the simulation and uses physics for **contacts and queries only**. The player is never pushed (GDD §6).
- Collision filtering (who can hit whom) is configured in code from data.
- **The builder must verify** the exact 2D Physics Core API for Unity 6.7 against the docs before writing physics code: creating and stepping worlds, custom body data, contact reporting, filtering. The API is young, and it was renamed in Unity 6.5.

### 5.5 Input
- Input actions are defined in the `.inputactions` asset, with a **generated C# class**. Code reads actions through it, with no `InputActionReference` fields wired in the Inspector.
- Every frame, `InputService` samples the actions into a small **`PlayerCommand` struct** (move direction, dash pressed). The simulation consumes one command per tick. A dash press is latched until a tick consumes it, so short presses between ticks aren't lost.
- The simulation never sees the Input System. It only sees commands, which makes tests trivial.

### 5.6 Events: how the simulation talks outward
- The simulation writes **events** into a buffer as things happen: spawned, destroyed, hit, damaged, picked up, levelled up, boss phase changed, map finished, player died.
- Events are **plain structs** that carry handles and values, never objects or callbacks. The buffer is reused: no allocations.
- The buffer accumulates over all ticks run in a frame. The presentation layer and the run's flow logic read it once per frame, then it's cleared.
- **Nothing outside the simulation can change simulation state**, except through commands (input, level-up choices) that the simulation applies on its next tick.

### 5.7 Determinism: designed in, not promised
- Fixed tick, simulation-owned **seeded random number generator** (**[Proposal]** a small xorshift-style generator written into the state, so it's saved and copied with it), no reading Unity's clock, and systems in a fixed order.
- Given the same seed and the same commands, a run plays out the same on the same machine. Tests rely on this.
- **Full replays are not a goal.** Nothing is built for them now. The design simply doesn't rule them out.

## 6. Content

### 6.1 Authoring and runtime definitions
- Content is authored as **ScriptableObject assets that hold data only**: `WeaponAsset`, `ProjectileAsset`, `EnemyAsset`, `EnemyGroupAsset`, `UpgradeAsset`, `UnlockAsset`, `MapAsset`, `ShipAsset`.
- When content loads, `ContentService` converts the assets into **read-only plain C# definitions** (`WeaponDefinition`, `EnemyDefinition`, …). These are the only content types the simulation sees. The simulation never touches a `UnityEngine.Object`.
- **Visual data is separate.** View definitions hold meshes, materials, effects and sounds, keyed by the same content id. The simulation doesn't know a mesh exists, which is what keeps the visuals swappable.
- Every content item has a **stable string id**, written in the asset and checked for uniqueness by the validator. Saves refer to content by these ids (unlocks, for example), so ids must never change once released.
- **[Proposal]** Polymorphic data (an enemy's movement pattern and its parameters, for example) uses `[SerializeReference]` with small serializable parameter classes. Each parameter class pairs with code in a system.

### 6.2 Editor tooling
- Custom inspectors where they genuinely help (for example, previewing an enemy group's formation, or editing an asteroid's collider shape like the current tool does).
- A **content validator**, runnable from a menu and before builds: missing references, duplicate ids, enemy groups no map uses, upgrades pointing at missing weapons, and so on.

### 6.3 Loading and memory (GDD §13)
- **Addressables groups:**
  - **Shared:** loaded when a run starts and released when it ends. The player ship, weapons, pickups, asteroids, common effects.
  - **One group per map:** that map's enemies, boss and background. Loaded when the map starts, released when the map ends.
  - Menu and hangar content is small and stays loaded for the session.
- `ContentService` tracks every handle it opens and releases them all when the owning scope is disposed. Leaked handles are reported as errors in development builds.
- **Object pools are created and warmed up during loading,** sized from data (expected counts per map), so nothing is instantiated mid-fight.
- **No per-frame allocations during gameplay.** This is checked with the Profiler, and **[Proposal]** guarded by a play-mode test that runs a short scripted map and checks the GC allocation count stays at zero after warm-up.

## 7. Presentation

### 7.1 Visuals
- For every simulation object that has a visual, the visual layer keeps a **view**: a pooled GameObject made from the object's view definition.
- **Views are dumb.** A view is a MonoBehaviour that only holds references to its own transforms, renderers and effects, and exposes simple methods (set pose, flash, play hit effect). It has no update loop and no gameplay logic.
- Each frame, the visual layer:
  1. reads the frame's simulation events: creates views for spawned objects, returns destroyed ones to pools, triggers effects and sounds,
  2. updates every live view's pose, **interpolating** between the last two ticks so motion is smooth at 144 fps with a 60 Hz simulation.
- **Visuals never write simulation state.** Effects code sits behind small interfaces, so VFX Graph could be swapped out for a web build (GDD §13).
- Pools use Unity's `ObjectPool`, owned and created in code by the visual layer, never configured as scene components.

### 7.2 UI
- **UI Toolkit.** One UXML/USS pair per screen (main menu, hangar, HUD, level-up choice, pause, map break, results, settings).
- Each screen has a **presenter**, a plain C# class created by the game state, and a **view-model**, a plain C# class with bindable properties (`[CreateProperty]` and change notification) that UXML binds to. That's the same mechanism as the current HUD label, with plain classes instead of ScriptableObjects.
- **The HUD reads the simulation like the visual layer does:** state and events in, view-model updates out. The simulation doesn't know the UI exists.
- **Presenters talk upward through plain C# events,** for example `StartRunRequested` or `UpgradeChosen(int index)`. The game state that created the presenter subscribes to them and acts. Presenters never reference game states, which live in App. Choices that affect the simulation become commands.
- **[Proposal]** Screens are cached and shown or hidden by `UiService`, not rebuilt each time.

### 7.3 Audio
- `AudioService` plays sounds from simulation events (through the presentation layer) and music per state or map, using pooled audio sources. Volumes come from settings, through an audio mixer.

## 8. Persistence

- The save file holds **meta-progression** (currency, unlocks), **settings**, and **statistics** (**[Proposal]**: runs played, best result). Mid-run state is never saved (GDD §12.1). The currency earned so far is committed at each break between maps and at the end of a run.
- **Format:** JSON, written with Unity's Newtonsoft JSON package (`com.unity.nuget.newtonsoft-json`). Unity's built-in `JsonUtility` can't handle dictionaries, and it makes versioned upgrades awkward.
- **Versioning:** every save stores a `version` number. Loading reads the raw JSON, runs it through a chain of upgrade steps (v1 → v2 → … → current), then reads it into the current save types. Each upgrade step is a small class with its own tests.
- **Safe writes:** write to a temporary file, then replace the old file, so a crash mid-write can't corrupt the save. **[Proposal]** The previous save is kept as a backup.
- **Location:** `Application.persistentDataPath`.
- A missing or unreadable save never crashes the game. It falls back to a fresh save (backing up the unreadable file) and logs a warning.

## 9. Testing

- **Edit-mode tests for the simulation** form the bulk. They build a `SimWorld` from test content, feed scripted commands with a fixed seed, run ticks and check state and events. Examples: "a projectile that hits an enemy deals its damage and is removed", "dash grants invincibility for its duration", "the spawn director never exceeds its budget".
- **Edit-mode tests for persistence:** each version upgrade step, safe-write behaviour, recovery from a corrupt file.
- **Play-mode tests for flow:** "boot → hangar → run → abandon → results → hangar with no errors or leaked handles", plus the zero-allocation check (§6.3).
- **Content validation** runs as a test too, so broken content fails the test run.
- **The builder must verify** that 2D Physics Core worlds can be created and stepped inside edit-mode tests. If they can't, physics-dependent tests move to play mode.

## 10. Coding standards

- An **`.editorconfig`** at the repo root captures the existing style: tabs for indentation, `camelCase` private fields without prefixes, `PascalCase` for types, methods and properties, braces on their own lines. Rider and Visual Studio both read it.
- One type per file. File and folder names match types and namespaces.
- Simulation code avoids LINQ, closures and boxing on hot paths (they allocate). Other code can use whatever reads best.
- **[Proposal]** Nullable reference types turned on in the Simulation, Content and Persistence assemblies, where everything is plain C#.
- Comments explain *why*, not *what*. Each assembly gets a short README of its responsibilities.

## 11. Third-party dependencies

| Dependency | Used for | Licence note |
|---|---|---|
| PrimeTween | Tweens in the presentation layer | Free to use, but its licence forbids redistributing its source or `.tgz` in a public project. Public projects must install it as an **NPM package** (scoped registry). It is currently committed as a tarball under `Assets/External/PrimeTween` and `Packages/manifest.json` points at a tarball path that doesn't exist. **Before the repo goes public**, switch to the NPM install and remove the tarball from the repo and its history. |
| Newtonsoft JSON (`com.unity.nuget.newtonsoft-json`) | Save files | Unity package, MIT licence |
| Addressables (`com.unity.addressables`) | Content loading | Unity package |

New dependencies need a reason, and a licence that allows a public repo (GDD §3).

## 12. The current code

Per GDD §3, the stub is not a basis for the architecture. Concretely:
- **Replaced:** all scripts in `Assets/Scripts`, the `Game` scene (replaced by Boot and a gameplay scene), and the `AsteroidsConfiguration` asset (its data moves into content assets).
- **Kept, as assets or reference:** the space background shader and skybox material, the asteroid destruction VFX, the engine particle and wing trail prefabs, the input actions asset (with a generated C# class added), the UI Toolkit setup (panel settings, theme, styles). The asteroid collider editing in `AsteroidConfigurationWindow` is a useful reference for the new content inspector.
- **Asset packs** are replaced over time with freely licensed ones (GDD §3). The architecture doesn't care which models are used, since view definitions point at them.

## 13. Checkpoint 1 in architectural terms

GDD §14 defines checkpoint 1, the skeleton. What it means for the code:

- **Built for real:** assemblies and `.editorconfig`, the entry point, services (save, settings, content, input, scene, UI; audio can be minimal), the state machine with MainMenu, Hangar, Run and Results, `RunSession` and `MapSession`, the simulation core (world, stores, tick, events, commands, physics world) with player movement, dash, HP, main gun, one enemy type, asteroids, collisions and damage, the visual layer with pooling and interpolation, a basic HUD, results screen, currency saved with versioning, edit-mode tests for the simulation and save, and the flow play-mode test.
- **Present but minimal:** the hangar (one gun, nothing to buy), content validation (a few checks), Addressables groups (shared plus one map).
- **Checkpoint-1 stand-ins [Proposal]:** with no boss yet, the map ends on a timer and counts as a win. The pause menu has only resume and abandon (the flow test needs abandon). HP is copied from `RunSession` into `SimWorld` when a map starts and back when it ends. The fixed-tick accumulator belongs to the run, so pausing simply stops it.
- **Not yet:** level-ups, support weapons, spawn director (checkpoint 1 can use a simple timed spawner), bosses, unlocks, settings screen. These arrive in checkpoints 2 and 3 without changing the structure above. That's the claim checkpoint 2 has to prove.

## 14. Left to the builder

- Exact class and method names beyond those named here.
- Data layouts inside stores, and whether a given kind uses a struct or a class.
- The details of each movement pattern, attack pattern and system.
- How the editor Play-from-Boot redirect works.
- The exact 2D Physics Core, Addressables and UI Toolkit binding APIs, verified against Unity 6.7 docs.
- Tuning values (GDD §16).
