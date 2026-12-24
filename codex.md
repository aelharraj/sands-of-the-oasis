# Sands of the Oasis — Project Guide (`codex.md`)

Persistent engineering and design guide for **Sands of the Oasis** (`v1.3.0`), maintained in accordance with `aelharraj/GAMES_GUIDELINES` (`Game Design and Playtesting v1.3`).

---

## 1. Player Fantasy & Core Experience

- **One-sentence fantasy:** Run across sunlit Ancient Egyptian desert dunes as a hooded Medjay protector, wield a Bronze Khopesh against desert raiders and warlords, ignite sacred oasis braziers, and unseal gates across three connected cities leading to the Great Pyramids.
- **Playable modes:**
  1. **3-City Action-Exploration Campaign (Primary):**
     - **City 1 — Dune Ridge Outpost (`z = +55 .. -34`):** Defeat 3 Ridge Scouts and claim 2 Sun Seals (Ruins & Half-Buried Sphinx) to unseal the Ridge Pass Gate down to Siwa Oasis.
     - **City 2 — Siwa Oasis City (`z = -34 .. -152`):** Explore 100% of the oasis settlement across dry perimeter avenues and dual intersecting arched wooden bridges over the turquoise lagoon. Light 3 Sacred Village Braziers (West Bazaar, East Red-Canopy Bank, North Promenade), defeat 4 Oasis Raiders, and claim the Temple Key to unseal the Pylon Temple Gate.
     - **City 3 — Khemis Pyramid City (`z = -196 .. -274`):** Cross the torch-lit canyon road into the neighboring city of Khemis, activate 2 Bazaar Obelisk Seals, and defeat 2 Royal Guards + the Khemis Warlord Captain (boss HP bar) to unseal the Grand Pyramid Exit Gate.
  2. **14-Second Cinematic Sequence (`window.cinematic`):** Deterministic camera and runner track recreating the reference vertical desert-to-oasis showcase (`t = 0.0..14.0s`) with interactive timeline scrubbing and optional 9:16 portrait preview frame.
  3. **Eagle Viewpoint (`V`):** 360-degree elevated synchronization orbit over the current city.

---

## 2. Architecture & File Boundaries

Simulation rules are strictly separated from rendering, input, and persistence so core invariants run in pure Node.js without WebGL or DOM (`GAMES_GUIDELINES §5`):

| File | Responsibility | Notes |
| --- | --- | --- |
| `src/config.js` | Named tunable constants (`GAME_META`, `PLAYER_CONFIG`, `CAMERA_CONFIG`, `CITY_CHECKPOINTS`, `DEFAULT_SETTINGS`) | Single source of truth; no scattered magic numbers. |
| `src/sim.js` | Authoritative pure-JS run simulation (`createRunSimulation`) | Idempotent single-award relic/brazier/kill events, 3-city gate truth table, swept locked-gate check, safe checkpoint retry & full restart. Zero DOM/WebGL imports. |
| `src/save.js` | Versioned persistent storage (`sands_oasis.save.v1`) | Separates persistent unlocks/best times/settings from temporary run state; clamps invalid schema fields; backs up corrupt JSON to `sands_oasis.save.corrupt_backup` and recovers cleanly. |
| `src/terrain.js` | Deterministic heightfield, water mask, steep cliff mask, dual bridge deck geometry | Shared by runtime physics, enemy navigation, `scripts/verify-world.mjs`, and `tests/game-invariants.test.mjs`. |
| `src/world.js` | 3-city procedural + verified CC0 Three.js world builder | Sunlit dunes, Ruins & Sphinx, Siwa Oasis lagoon/bridges/houses/red canopy/Pylon Temple, Khemis City, 3 distant Pyramids, 3D sky beacons, animated barriers. |
| `src/character.js` | Medjay character rig (`KnightCharacter.glb` + Bronze Khopesh attachment, cloth scarf/hood, ground clamping, sand puffs) | Uses world-space `bone.attach()` to absorb `HumanArmature` scale `100.0`. |
| `src/enemies.js` | Patrol/chase/windup/swing AI + high-contrast 3D attack warning diamond (`warnMesh`) | Visual diamond telegraph cues every strike for muted and grayscale play (`G07`). |
| `src/map.js` | Live corner Minimap + expandable Full Objectives Map (`Tab`) | Renders terrain/lagoon/bridges/gates/seals/braziers/enemies + nearest-objective guidance line. |
| `src/audio.js` | Web Audio API music + procedural SFX engine | Separate `musicBus` and `sfxBus`, pause ducking/suspension, mute toggle (`M`), and `0.16s` footstep rate limiting. |
| `src/main.js` | Screen state machine, Three.js loop, controls, focus/visibility auto-pause, HUD binding | Wires Title, How to Play, Play/HUD, Pause, Stage Clear (`Next`), Settings, Full Map (with city replay buttons), Campaign End/Defeat, About/Credits. |
| `engine/*` | Engine modules from `aelharraj/cinematics-skills` (`timeline.js`, `cinematography.js`, `post.js`, `game/combat.js`, `game/slash-vfx.js`, `game/nav-crowd.js`, `game/stages.js`) | Preserves `window.cinematic = { duration, renderAt, setPortrait }`. |

---

## 3. Tunable Gameplay Constants (`src/config.js`)

| Constant | Value | Meaning |
| --- | --- | --- |
| `PLAYER_CONFIG.walkSpeed` / `sprintSpeed` | `6.0` / `9.4 m/s` | Base jog and sprint movement speeds. |
| `PLAYER_CONFIG.rollSpeed` / `rollDuration` / `rollInvulnDuration` | `8.4 m/s` / `0.58 s` / `0.55 s` | Dodge roll burst and invulnerability window (`F` key / `ROLL` touch button). |
| `PLAYER_CONFIG.slashDamageNormal` / `slashDamageFinisher` | `24` / `36` | 3-hit Khopesh combo damage (hit 3 is heavy finisher). |
| `PLAYER_CONFIG.slashReachNormal` / `slashReachFinisher` | `3.1 m` / `3.5 m` | Forward melee arc reach with `4.8 m` soft target-assist. |
| `PLAYER_CONFIG.stageClearHeal` | `+45 HP` | Automatic health restoration on city gate unlock. |
| `CAMERA_CONFIG.baseFovWide` / `baseFovPortrait` | `47°` / `60°` | Responsive FOV widening for narrow portrait viewports. |

---

## 4. Controls, Lifecycle & Accessibility

- **Desktop:** `W A S D` / Arrows move, `Shift` sprint, `Left Click` / `J` / `Enter` Khopesh 3-hit combo, `F` Dodge Roll (i-frames), `Space` Jump, `Right-Drag` or `Q / E` camera orbit, `Tab` Full Objectives Map & City Replay, `Esc` Pause / close modals, `V` Eagle Viewpoint, `C` 14s Cinematic Replay, `M` Mute.
- **Touch / Mobile (`375×812` supported):** Virtual left joystick (`pointerId` capture + `pointercancel` cleanup), right-thumb `SLASH`, `ROLL`, `JUMP`, `RUN` buttons, `touch-action: none` on the 3D viewport while modals remain vertically scrollable (`touch-action: pan-y`).
- **Focus & Tab Safety:** Both `visibilitychange` (`document.hidden`) and `window.blur` clear all held keyboard, mouse-drag, and touch inputs (`clearAllInputs()`), auto-pause active play, and suspend Web Audio cleanly.
- **Accessibility & Comfort:** Separate Music & SFX volume sliders, Mute toggle, Camera Sensitivity slider (`0.4x–2.2x`), Reduced Motion toggle (disables sprint FOV zoom, camera bob, and Title background pan), high-contrast 3D `!` diamond telegraph above winding-up enemies, and non-graphic spark/shockwave hit feedback (no blood/gore).

---

## 5. Setup, Verification & Deployment Commands

```powershell
# Install dependencies (pinned exact versions in package.json)
npm install

# Run automated pure-JS simulation, combat, save-recovery & checkpoint invariants (6 suites)
npm test

# Verify 100% of enemy spawns, seals, braziers, fountains, bridges & 3-city routes
npm run verify:world

# Production build (outputs static bundle to dist/)
npm run build

# Local preview server (serves dist/ on port 4173)
npm run preview
```

### QA Inspection URL Parameters

- `/?screen=title` — Title screen over sunlit oasis.
- `/?play=1&spot=siwa` — Playable Siwa Oasis City checkpoint (City 2).
- `/?play=1&spot=khemis` — Playable Khemis Pyramid City checkpoint (City 3).
- `/?play=1&spot=pause` — Pause menu state.
- `/?play=1&spot=settings` — Settings modal state.
- `/?play=1&spot=map` — Expanded Full Objectives Map with city replay buttons.
- `/?capture&t=10.5` — Headless deterministic cinematic frame capture mode.

---

## 6. Known Limits & Rollback Notes

- **Untested on physical mobile devices / human playtesters:** All current checks are automated Node invariants (`npm test`), terrain/route geometry validation (`verify-world.mjs`), and headless Chromium screenshots (`1280×720` and `375×812`). Real physical-phone touch ergonomics and 5-player fresh human playtesting remain pending owner testing (see `Game-Project-Checklist.md`).
- **Rapier3D package status:** `@dimforge/rapier3d-compat` is listed in `package.json` from the base starter template, while active collision/swept gates use deterministic heightfield + cylinder + swept segment math (`src/terrain.js`, `src/sim.js`) for instant boot and Node testability; removing `@dimforge/rapier3d-compat` is a safe one-line cleanup if bundle footprint needs trimming.
- **Rollback:** Previous live GitHub Pages deployment (`v1.2`, commit `8f01c73` on `aelharraj/sands-of-the-oasis`) can be restored at any time via `git revert` on the Pages repo.
