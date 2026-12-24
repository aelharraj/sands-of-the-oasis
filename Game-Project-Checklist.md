# Game Project Checklist — Sands of the Oasis (`v1.3.0`)

Completed working checklist following [`aelharraj/GAMES_GUIDELINES/Game-Project-Checklist.md`](https://github.com/aelharraj/GAMES_GUIDELINES). Every checked box cites real automated or visual evidence; human playtesting and physical-device checks are explicitly marked **Untested** in accordance with `GAMES_GUIDELINES §11–§12 (G10)`.

---

## 1. Define the Experience

| Decision | Project Specification |
| --- | --- |
| **Game, stage, version** | **Sands of the Oasis** — 3-City Campaign (Dune Ridge Outpost → Siwa Oasis City → Khemis Pyramid City) + 14s Reference Cinematic — `v1.3.0` |
| **Player fantasy in one sentence** | Sprint across sunlit Ancient Egyptian dunes and turquoise oases as a Medjay warrior wielding a Bronze Khopesh to clear enemy garrisons, ignite sacred braziers, and unseal gates to the Great Pyramids. |
| **Target device, input and orientation** | Desktop WebGL (16:9 / wide, keyboard + mouse) and Mobile Portrait Web (`375×812`, virtual joystick + right-hand combat buttons + optional 9:16 frame). |
| **Existing engine, version and export path** | Three.js `0.183.2` + Vite `7.3.8` + `aelharraj/cinematics-skills` engine modules → static `dist/` deployed on GitHub Pages (`https://aelharraj.github.io/sands-of-the-oasis/`). |
| **What the player sees before acting** | Live sunlit Ancient Egyptian oasis panorama behind the Title Screen; upon entering play, a clear Stage Checklist card, top golden Compass, corner Minimap with nearest-objective distance, and 3D sky beacons pointing to active objectives. |
| **Main action and meaningful choice** | 3-hit Khopesh melee combo (`LMB`/`J`), Dodge Roll with i-frames (`F`), Jump (`Space`), and free route selection across perimeter avenues or dual oasis bridges to pick off enemies, ignite braziers, or heal at blue Oasis Fountains. |
| **Immediate consequence and lasting reward** | Hits trigger metallic sparks, audio feedback, and knockback; enemy wind-ups flash a bright 3D diamond telegraph (`G07`); completing all objectives in a city shatters the exit gate with a shockwave, heals `+45 HP`, saves best clear time, and permanently unlocks that city for Continue/Replay. |
| **Failure, recovery and checkpoint rules** | Reaching `0 HP` opens the Defeat screen with one-click **Retry Current City Checkpoint** (restores `100 HP`, stamina, and active city state cleanly) or **Full Restart from City 1** (`src/sim.js`). |
| **What makes a second attempt interesting** | Per-city best clear times saved in `localStorage`, replayable unlocked cities directly from the Full Objectives Map (`Tab`), optional bonus relics, and different traversal paths across Siwa Oasis's dual bridges and perimeter streets. |
| **Target frame rate and minimum device** | Target 60 FPS on modern desktop WebGL2; 30+ FPS on mid-tier mobile browsers (`devicePixelRatio` capped at `1.75`, Reduced Motion toggle available). |
| **Existing behavior to preserve** | Exact 14-second video-matched cinematic (`window.cinematic = { duration, renderAt, setPortrait }`), 100% walkable Siwa Oasis village with dual wooden bridges, non-graphic combat feedback (no blood), and CC0-only assets. |
| **Explicitly out of scope** | Multiplayer/networking, procedural infinite terrain, native Android APK/Godot port, or heavy C++/WASM third-party physics plugins. |

---

## 2. Build & Best-Practice Audit Status

### Automated & Code-Verified Checks

- [x] **Playable blockout & 3-city route geometry (`G03`):** `npm run verify:world` (`scripts/verify-world.mjs`) verifies **0 failures** across all 20 enemy patrol points, 12 objective/brazier/fountain locations, and 8 full campaign segments (Dune Ridge → NS/EW Bridges → West/East/North Siwa Roads → Pylon Temple → Khemis City → Pyramid Horizon).
- [x] **Standard screens (`SK02`):** Title Screen (with dynamic Continue button), How to Play, Play/HUD, Pause Menu, Stage Clear Modal with explicit `Next: Enter [City] →` & `Walk Through Open Gate Myself`, Full Objectives Map (`Tab`) with per-city Replay buttons, Settings, Campaign Victory / Defeat, and About / Credits implemented in `index.html`, `src/style.css`, and `src/main.js`.
- [x] **Controls & lifecycle safety (`SK03` / `§3`):** `visibilitychange` (`document.hidden`) and `window.blur` automatically pause active play, suspend audio, and clear all held keys, pointer drags, and touch joystick inputs (`clearAllInputs()`). Touch gameplay uses `touch-action: none` with `pointercancel` cleanup while modals allow `touch-action: pan-y`.
- [x] **Authoritative pure-JS simulation & idempotent rewards (`§5` / `G05`):** `src/sim.js` owns all rules and gates with zero DOM/WebGL imports; `npm test` (`tests/game-invariants.test.mjs`) passes **6/6 suites** verifying single-award idempotency, swept locked-gate crossing prevention, 3-city gate truth table, combat combo & i-frames, and **20 consecutive retry/restart cycles** with zero drift.
- [x] **Versioned save & corrupt-save recovery (`§5` / `G06`):** `src/save.js` isolates persistent unlocks/settings (`sands_oasis.save.v1`) from temporary run state, clamps invalid values, and backs up corrupt JSON to `sands_oasis.save.corrupt_backup` without throwing (verified in `npm test`).
- [x] **Separate audio controls & rate-limiting (`G07`):** `src/audio.js` separates `musicBus` and `sfxBus`, respects Pause and Mute (`M`), and rate-limits footsteps (`0.16s` min interval).
- [x] **Visual telegraphing & accessibility (`G07`):** Every enemy displays a bright pulsing 3D warning diamond (`warnMesh` in `src/enemies.js`) during attack wind-up so combat stays readable when muted or in grayscale; Settings includes **Reduced Motion** and **Camera Sensitivity**.
- [x] **Desktop (`1280×720`) & Mobile (`375×812`) visual rendering check:** Verified via headless Chromium screenshots of `dist/` (Title, Pause, Settings, Full Map, and `375×812` Mobile Play HUD — see Step 6 capture logs).
- [x] **Third-party & CC0 asset governance (`§15` / `OS09`):** Recorded in `codex.md`, `CREDITS.md`, and `THIRD_PARTY_REVIEW.md` separating shipped dependencies from research-only references.

### Pending Human & Physical-Device Checks (Honestly Untested)

- [ ] **Real human playtesting (fresh player observation, `§6` / `G10`):** **Untested (pending owner / 3–5 fresh players).** Automated invariants and headless screenshots cannot evaluate fun, pacing feel, combat timing satisfaction, or moments of first hesitation.
- [ ] **Physical mobile phone playtest (`Android / iOS` touch feel, safe areas, real GPU FPS):** **Untested (pending real phone test).** Verified visually at `375×812` in headless Chromium only; thumb reach, Safari/Chrome mobile address-bar behavior, audio unlock on iOS, and sustained real-device frame times must be checked on physical hardware.
- [ ] **Real-device frame-time profiling table (`median`, `p95`, `worst stall`, cold vs warm):** **Untested on target user hardware.** Headless SwiftShader software rendering is not representative of real GPU frame timing.

---

## 3. Verification Evidence Log

| Check | Status | Build / Tool | Evidence |
| --- | --- | --- | --- |
| Node simulation, combat, 20x retry & save recovery invariants | **PASS** | `npm test` (`tests/game-invariants.test.mjs`) | 6/6 tests passed (0 failures) |
| 3-City terrain, bridge, spawn & route walkability check | **PASS** | `npm run verify:world` (`scripts/verify-world.mjs`) | 0 water/cliff/spawn failures |
| Production static bundle build | **PASS** | `npm run build` (`vite build`) | Clean build to `dist/` |
| Desktop (`1280×720`) & Mobile (`375×812`) headless visual inspection | **PASS** | Headless Chrome against `dist/` (`shots_v6/`) | Title, Pause, Settings, Full Map & `375×812` Mobile HUD inspected |
| Physical phone & 5-player human playtest | **UNRUN** | Pending human testing | Required before final public release (`GAMES_GUIDELINES §11`) |
