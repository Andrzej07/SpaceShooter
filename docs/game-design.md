# SpaceShooter: Game Design Document

**Status:** draft for approval · **Last updated:** 2026-12-14

This document says what the game is and why it exists. It is the source of truth for gameplay decisions, and the context for every later task on the project: architecture, implementation and tuning. How the code is built is decided in a separate architecture document, which comes next.

**How to read it:** everything here was agreed during design unless it is marked **[Proposal]**. A proposal is a reasonable default chosen while writing this up. It can be changed without reopening the design.

---

## 1. Why this project exists

SpaceShooter is a **portfolio piece**. Its author has commercial game development experience, but all of that work is closed source. This project is meant to be public code that a hiring team can read, and a small game they can play.

What the project must show, in priority order:

1. **Planning and building a good game architecture.**
2. **Decent coding standards.**
3. **Responsible asset and memory management.**

The game should be **fun to play**, but gameplay design comes second to the code. **Art comes last:** only what's needed.

The project is also a place to **learn and try things out**.

## 2. Goals, non-goals, anti-goals

**Goals**
- A complete, small, replayable game: start in a menu, play a run, win or lose, keep progress, play again.
- Architecture that absorbs new content and features without rewrites. Each checkpoint should show this.
- Content that is data, not code: adding an enemy, weapon, upgrade or wave should mostly mean adding data.
- Visible care about memory: object pooling, no per-frame allocations during play, loading and unloading content per map. Backed by profiler captures.
- Presentable at every checkpoint (see §14).

**Non-goals**
- Multiplayer.
- Story, dialogue or cutscenes.
- Mobile or console builds.
- Monetization of any kind.
- Unity DOTS (Entities). The game won't reach object counts that need it. It comes back only if a real use case appears.
- Original art beyond what's needed. Assets are sourced from asset packs.

**Anti-goals: these would make the project a failure even if the game works**
- **Over-engineering.** Architecture so abstract that simple things are hard. Reviewers notice this immediately.
- **Half-built systems.** Features started and left unfinished in the repo.

## 3. Constraints

- **Team:** one developer, working with an AI assistant. **No deadline:** work happens as time allows, in checkpoints where it can stop.
- **Platform:** Windows only. A web build is a **stretch goal** (see §13).
- **Engine:** Unity 6.7 (upgraded from 6.6 during design), URP. Already in the project: Input System, UI Toolkit, VFX Graph, Shader Graph, PrimeTween.
- **Input:** keyboard and gamepad.
- **Performance:** **144 fps** on a mid-range PC at 1080p. **[Proposal]** "Mid-range" means roughly a GTX 1660 or RTX 3050 class GPU and a 6-core CPU from 2019 or later.
- **Assets:** the developer finds and adds assets as needed. **Only assets whose licence allows publishing them in a public repository** (for example CC0 or CC-BY, from sources like Kenney, Poly Pizza or OpenGameArt). Anyone must be able to clone the repo and open the project in Unity. Every asset is credited in the README. The packs currently in `Assets/External` are assumed to be Unity Asset Store packs, which can't be published. They are replaced over time and **removed from the git history before the repo goes public** (or the public repo starts fresh). The licences of code packages such as PrimeTween get the same check.
- **Existing code:** the current implementation is a stub. It is **not** a basis for the architecture, and may be replaced entirely.

## 4. The game in one paragraph

A **horizontal side-scrolling shooter** with **roguelite runs**. The player flies a fighter through **3 maps** in a fixed order, each harder than the last and each ending in a boss. The ship's **main gun** fires automatically. The player dodges, **dashes** through danger, and collects XP from destroyed enemies. Each **level-up** pauses the game and offers a choice of upgrades: new **support weapons** (up to 3), levels for weapons already owned, changes to the main gun, or ship stats. A run takes 15–20 minutes. Win or lose, the run pays out **currency**, which unlocks new main guns and support weapons for future runs.

Look: **2.5D**. 3D models, an orthographic camera looking at the play area from the side, 2D physics.

## 5. Core loops

**Moment to moment (seconds):** move to aim and to dodge. Dash through bullets or out of a crowd. Collect XP crystals. Your guns fire on their own; your job is to position the ship.

**Run (15–20 minutes):** Map 1 → Map 2 → Map 3. Level up and pick upgrades, so the build grows stronger through the run. Beat each boss to move on. Die and the run ends.

**Meta (across runs):** finish a run (won or lost), earn currency, spend it in the hangar to unlock main guns and support weapons, choose a main gun, start the next run.

## 6. The player ship

- **Movement:** direct and responsive, with no drift. The ship moves where the input points and is confined to the play area. It is not pushed by collisions.
- **Main gun:** fires forward (to the right) automatically for the whole run. There is no fire button. You aim by flying.
- **Dash:** a quick burst of movement in the direction you're moving (forward if there's no input), with a brief moment of invincibility, on a short cooldown. Upgrades can add extra dash charges and shorten the cooldown.
- **Health:** a health bar. Enemy bullets and contact with enemies or asteroids cost HP. After each hit the ship is invincible for a short window and flashes. HP regenerates only through rare health pickups, level-up choices and the partial heal between maps.
- **Hitbox:** smaller than the ship's model, so near-misses feel fair.
- **Death:** at 0 HP the run ends and the results screen appears.

## 7. Weapons

### 7.1 Main gun
- Picked in the hangar before the run, from the main guns you've unlocked. It can't be changed during a run.
- Level-ups can change it: more projectiles, wider spread, piercing, fire rate, damage.

### 7.2 Support weapons
- Up to **3 slots**, filled by picking new support weapons at level-up.
- Each fires or acts **on its own**, with its own pattern.
- Each has levels. Picking it again at level-up makes it stronger. **[Proposal]** Maximum level 5.
- Support weapons don't all deal damage. **Defensive supports** live in the same slots, so defensive builds come for free.

### 7.3 Content at release **[Proposal for names and behaviours]**
The counts (3 main guns, 6 supports) are agreed. The individual weapons are a proposal.

| Main gun | Behaviour | Unlocked at start |
|---|---|---|
| Pulse Cannon | Steady single shots, good all-rounder | Yes |
| Scatter Gun | Short-range spread of pellets | No |
| Beam Laser | Continuous beam that pierces everything in a line | No |

| Support weapon | Behaviour | Type | Unlocked at start |
|---|---|---|---|
| Homing Missiles | Periodic missiles that seek the nearest enemy | Attack | Yes |
| Orbit Drones | Drones circling the ship, damaging what they touch | Attack | Yes |
| Shield Bubble | Absorbs one hit, recharges after a few seconds | Defence | Yes |
| Rear Turret | Fires backwards at enemies behind the ship | Attack | No |
| Interceptor Drone | Shoots down enemy bullets near the ship | Defence | No |
| Shockwave | Periodic area pulse around the ship that damages and pushes back | Attack / Defence | No |

**Requirement:** every weapon is built from shared, data-defined pieces (firing pattern, projectile, behaviour, stats per level). A new weapon should mostly mean new data, not new code.

## 8. Levelling and upgrades

- Destroyed enemies drop **XP crystals**. Crystals within the ship's **pickup range** are pulled in.
- When the XP bar fills, the player levels up. The game **pauses** and offers **3 random choices**, drawn from:
  - a new support weapon (only if a slot is free),
  - a level for a support weapon you own,
  - a main gun change,
  - a ship stat: speed, max HP, pickup range, dash charges or cooldown,
  - a heal.
- Upgrades last for the whole run and reset when the run ends.
- **Health pickups** drop rarely from enemies.
- **Left to the builder:** the XP curve, the exact upgrade list and values, what is offered when nothing else is available, and whether rarity tiers or rerolls are added later.

## 9. Run structure

- **3 maps in a fixed order.** Each takes 4–6 minutes including its boss. A winning run takes 15–20 minutes.
- **The map auto-scrolls.** **[Proposal]** The play area is the screen. Scrolling is only visual (background and parallax), with no terrain or walls to collide with. Enemies are sent by a **spawn director**: it spends a difficulty budget that grows over the map's duration, picking groups of enemies from the map's roster.
- **Enemy groups are authored as data:** which enemies, how many, the formation, the entry path, and what the group costs from the budget.
- When the map's time is up, the **boss** appears. Normal spawning stops or slows during the fight.
- After a boss is beaten, a **short break** screen: a summary, and a partial heal (**[Proposal]** 30% of max HP). Then the next map starts.
- **Win:** beat the Map 3 boss. **Lose:** reach 0 HP.
- The player can **pause** at any time.

## 10. Maps and enemies

**Rosters [Proposal]:** each map has its own roster, built mostly from its own enemy types. Asteroids appear on every map as a hazard. A few earlier enemies come back on later maps as filler (for example, drones alongside Map 3's fighters). Maps don't accumulate every earlier enemy, so per-map content stays meaningful for loading and unloading (§13), and Map 3's busiest moments stay predictable for the frame-rate target. Enemies, like weapons, are built from data pieces: how they move, how they attack, and their stats. **Elite** versions of any enemy are larger, tougher, visibly tinted, and drop more XP and currency.

### Map 1: Asteroid Belt (easy)
- **Asteroids:** drift across the screen and bounce off each other with real physics. Large ones split into smaller ones when destroyed.
- **Explosive asteroids:** explode when destroyed, damaging everything nearby. They can be used against enemies. **[Proposal]** The explosion also hurts the player.
- **Drones:** small fighters that cross the screen on simple paths and fire the occasional single shot.
- **Boss: Mining Rig.** A huge asteroid with mining turrets bolted on. The turrets can be destroyed one by one. **[Proposal]** In phase 2 the core is exposed and it throws asteroid chunks.

### Map 2: Hive Nebula (medium)
- **Swarmers:** insects that flock together and chase the player. Weak, they damage on contact, and come in groups (dozens, not hundreds).
- **Spitters:** insects that keep their distance and fire slow aimed shots.
- **Boss: Hive Queen.** A scaled-up insect that spawns swarms and spits volleys. **[Proposal]** In phase 2 it spawns faster and charges across the screen.

### Map 3: Minefield (hard)
- **Fighters:** enemy fighters (using the fighter models not used for the player) that fly in formations and fire bursts.
- **Mines:** drift slowly. When the player gets close, they arm with a visible warning and explode after a short delay. They can be shot.
- **Boss: Carrier.** A large ship assembled from fighter parts. It launches fighter squadrons and fires broadside bullet patterns. **[Proposal]** In phase 2 it also lays mines.

**Bosses in general:** a visible health bar, 2 phases, and a large XP and currency payout. Exact attack patterns are left to the builder.

## 11. Meta-progression and saving

- **Currency [Proposal: called "Scrap"]** is earned from kills, map clears and boss kills, and is kept even when the run is lost. **[Proposal]** It is counted automatically, not picked up, to keep the screen clear.
- It's spent in the hangar on a **simple unlock list**, not a skill tree: main guns and support weapons, possibly a second ship later.
- **No permanent stat boosts.** Balance stays about skill and build choices.
- **Saving:** progress and settings are saved to a local file. The save format is **versioned**, and old saves are upgraded to the current format when loaded.
- **Left to the builder:** unlock prices and the currency payout rates.

## 12. Screens, controls and presentation

### 12.1 Screen flow

```
Main menu ──► Hangar ──► Run ─────────────────────────────► Results ──► Hangar
  Play         pick main gun   Map 1 → break → Map 2 → break → Map 3     win/lose, stats,
  Settings     unlock list     (level-ups pause the game)               currency earned
  Quit         start run
```

- **Pause menu** during a run: resume, settings, abandon run, quit to desktop. Abandoning and quitting both end the run and pay out the currency earned so far.
- **Closing the game mid-run** (including a crash): runs can't be resumed. Earned currency is saved at each break between maps, so a crash loses at most the current map's earnings. **[Proposal]** The run's state is kept as plain data, so resuming runs could be added later without a rewrite.
- **Settings:** master, music and sound effects volume. Key rebinding for keyboard and gamepad. **[Proposal]** Display mode and resolution.
- **HUD [Proposal]:** HP bar, XP bar and level, dash cooldown, the 3 support slots, currency earned this run, and the boss health bar during boss fights.

UI is built with UI Toolkit, which is already set up in the project.

### 12.2 Controls **[Proposal for bindings]**

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | WASD / arrow keys | Left stick / d-pad |
| Dash | Space | South button (A / Cross) |
| Pause | Esc | Start |
| Menus | Arrow keys, Enter, Esc | D-pad, South, East |

### 12.3 Readability
The screen can get busy, so threats must stay easy to read:
- Enemy bullets are the **brightest, highest-contrast** things on screen, and there are few of them.
- The player's own shots are **dimmer**, so they don't hide threats.
- Big enemy attacks are **telegraphed** before they hit.
- Damage taken is always clear: the ship flashes, the HP bar reacts.

### 12.4 Art and audio
- **Art:** 2.5D, using freely licensed 3D models (§3). The current packs (3 fighter models, flying insects, mines, bombs, missiles, and two asteroid packs) show the kind of assets the maps in §10 need, but they will be replaced with freely licensed equivalents. Bosses can be assembled from existing parts where possible. The developer sources anything missing.
- **Effects:** VFX Graph, PrimeTween, shaders. Effects code is kept **swappable**, because VFX Graph is the main obstacle to a web build (§13).
- **Audio:** sourced sound effects and one or two music tracks. Only what's needed.

## 13. Technical requirements that come from the design

These are about what the game must achieve, not how the code is built. The architecture document decides the how.

- **144 fps** on the mid-range PC from §3, at 1080p, during the busiest moments of Map 3.
- **No per-frame memory allocations** during gameplay. Frequently created objects (projectiles, enemies, pickups, effects) are pooled.
- **Per-map content** is loaded when the map starts and unloaded after. **[Proposal]** Shared content stays loaded for the whole run: the player ship, weapons, pickups, asteroids, common effects and UI. Per-map content is the map's own enemies, its boss and its background.
- **Data-driven content** with reasonable editor tooling for designers: weapons, enemies, enemy groups, upgrades and unlocks.
- **Automated tests** for gameplay logic.
- **Profiler captures** for the performance and memory claims, kept with the project documentation.
- **Web build (stretch goal):** attempted only after the main game is complete, and only if a quick test shows acceptable performance. Known obstacle: VFX Graph needs WebGPU in the browser, which Unity still labels experimental.

## 14. Build order and checkpoints

**Checkpoint rule:** every checkpoint ends with
- a Windows build that runs,
- an updated README,
- no half-built systems.

If work stops at any checkpoint, the repo is ready to show.

**Build order: walking skeleton.** The whole game loop is built first, thinly, then deepened.

1. **Skeleton.** Main menu → hangar (one main gun, nothing to buy yet) → one short map with movement, dash, HP, the main gun, one enemy type and asteroids → results → currency saved to disk. Test setup in place. The ship's movement, dash and gun get real care, so even this thin version feels good to play.
2. **Run depth.** XP and level-ups, support weapons, the upgrade system, the spawn director. Asteroid Belt complete with its boss.
3. **Meta depth.** The unlock list, more guns and supports to unlock, settings. **First point worth showing publicly:** README with a gameplay video. Before the repo goes public, all non-redistributable assets are replaced and removed from the git history (§3).
4. **Map 2: Hive Nebula.** Its enemies, boss and more weapons.
5. **Map 3: Minefield.** The remaining content, then balancing the full run.
6. **Polish.** Audio, game feel, final README, video and profiler write-up. Web build as a stretch goal.

### Approaches considered

**Build order**
- **A. Walking skeleton (chosen).** Every checkpoint from the first is a complete game. The big-picture architecture (screen flow, save data, content loading) exists from day one, and every later checkpoint shows it absorbing new features without rewrites. The cost is a thin first checkpoint, which is offset by giving the ship's feel real care from the start.
- **B. Vertical slice.** Gameplay first, menus, saving and unlocks after. You learn early whether the game is fun, but checkpoints 1–2 aren't a complete game, and the save and screen-flow architecture arrives after gameplay code has settled around its absence.
- **C. Systems first, content last.** Dropped: nothing showable for a long time, and it invites the over-engineering this project wants to avoid.

**Other decisions recorded during design**
- **Run structure:** endless score attack and a handmade campaign were considered. The short roguelite run was chosen: its upgrade and unlock systems show off architecture best, and it needs the least art.
- **Weapons:** one weapon per run and a collection of auto-firing weapons were considered. Main gun plus support weapons was chosen: the player stays in control of their main firepower, and builds still vary a lot.
- **Survival:** one-hit kills with lives and bombs, and a recharging shield over hull, were considered. Health bar plus dash was chosen: fair on busy screens, with a skill to master.
- **Assets:** keeping licensed packs out of the public repo, with placeholders for anyone who clones it, was considered. Only freely licensed assets was chosen: simpler, anyone can open the project, and every asset can be credited openly.
- **Quitting mid-run:** resumable runs (saving the whole run state at each break between maps) were considered. Treating a quit as abandoning was chosen: a 15–20 minute run doesn't need resuming, and the save system stays smaller.
- **Platform:** a web build as the main way to play was considered. Windows was chosen because a browser limits DOTS and VFX Graph. DOTS was later dropped anyway, so VFX Graph is the remaining obstacle.
- **DOTS:** considered for high object counts, then dropped. Realistic object counts don't need it.

## 15. Portfolio presentation

What a reviewer should find in the repository:
- A README with a gameplay video or GIFs, how to play, and a link to the build.
- Architecture notes: the architecture document, plus a short "how it fits together" overview.
- Profiler captures backing the performance and memory claims.
- Readable code with consistent standards and tests.

## 16. Left to the builder and the architecture phase

**Builder (implementation and tuning):**
- All tuning numbers: speeds, HP, damage, cooldowns, XP curve, budgets, prices, payouts.
- Exact enemy movement and attack patterns, and boss attack patterns within the sketches above.
- The final upgrade list and values.
- The look of the UI.
- Names (including the game's title; "SpaceShooter" is a working title).

**Architecture phase (next):**
- How the code is structured: game states and screen flow, how gameplay systems talk to each other, how content data is defined and edited.
- How content is loaded and unloaded (for example, whether to use Addressables).
- Whether the simulation should be **deterministic** (fixed timestep, seeded randomness). It would make gameplay code easier to test and makes replays possible.
- How the save system and its version upgrades work.
- What, if anything, survives from the current stub implementation.
