# Credits & Asset Attribution (`CREDITS.md`)

**Project:** Sands of the Oasis (`v1.3.0`)  
**Studio / Maintainer:** DigiDreamDev (`aelharraj`)  
**Engine Framework:** Built on modules from [`aelharraj/cinematics-skills`](https://github.com/aelharraj/cinematics-skills) (branch `feature/game-production-skills`)

---

## 1. Shipped Runtime Libraries

| Package | Version | Author / Source | License | Usage in Game |
| --- | --- | --- | --- | --- |
| `three` | `0.183.2` | Three.js Authors — https://threejs.org / https://github.com/mrdoob/three.js | MIT | 3D WebGL renderer, PBR materials, GLTF loader, skeletal animation mixer, post-processing passes. |
| `vite` | `7.3.8` | Evan You & Vite Contributors — https://vite.dev | MIT | Dev server and static ES module production bundler (`dist/`). |
| `@dimforge/rapier3d-compat` | `0.19.3` | Dimforge — https://rapier.rs | Apache-2.0 | Pinned in starter template `package.json` (not imported in active production bundle; see `THIRD_PARTY_REVIEW.md`). |

---

## 2. Shipped 3D Models, PBR Materials & HDRI Assets (All CC0-1.0)

Every external asset below was fetched via `aelharraj/cinematics-skills` (`asset-library/verified.json`) with SHA-256 checksum verification and is commercially reusable under **CC0 1.0 Universal (Public Domain Dedication)**.

### Quaternius 3D Models
- **Creator:** Quaternius — https://quaternius.com
- **License:** CC0-1.0
- **Pinned Mirror Commit:** `trebeljahr/quaternius-showcase@e47a86cdc6a7c57ea8c8e515602953da2e24c50e`
- **Shipped Files (`public/assets/library/`):**
  - `q-single-knight-pack-knightcharacter` (`KnightCharacter.glb`) — Rigged humanoid base for the Medjay protagonist and desert enemies. **Modifications:** Recolored materials to desert linen/bronze, overlaid procedural Medjay hood/scarf and enemy turbans, attached procedural curved Bronze Khopesh sword (`src/character.js`, `src/enemies.js`).
  - `q-single-knight-pack-shortsword` (`ShortSword.glb`) — Verified reference sword asset in local library.
  - `q-nature-pack-palmtree-1`, `q-nature-pack-palmtree-2`, `q-nature-pack-palmtree-3`, `q-nature-pack-palmtree-4` — Oasis date palms instanced/placed around Siwa Oasis lagoon and Khemis City (`src/world.js`).
  - `q-nature-pack-bush-1`, `q-nature-pack-bush-2`, `q-nature-pack-grass`, `q-nature-pack-grass-short` — Oasis bank foliage and reeds.
  - `q-nature-pack-rock-1`, `q-nature-pack-rock-2`, `q-nature-pack-rock-3` — Desert boulders and canyon pass outcrops.

### Poly Haven HDRI & PBR Textures
- **Creator:** Poly Haven — https://polyhaven.com
- **License:** CC0-1.0
- **Shipped Files (`public/assets/library/`):**
  - `ph-industrial-sunset-puresky` — Golden-hour desert sunset sky HDRI used for image-based lighting (`PMREMGenerator`) and sunlit sky ambiance (`src/world.js`).
  - `ph-rock-face-03` — Sandstone rock PBR albedo/normal/roughness maps applied to desert ruins, monoliths, Sphinx, Pylon Temple, and pyramids.
  - `ph-aerial-sand` — Verified sand PBR pack stored locally; terrain surface uses a custom procedural wind-rippled desert sand canvas texture + normal map (`src/terrain.js`) to ensure clean dune ripples without beach tire tracks.

### Original & Procedural Project Assets
- **Architecture & Landmarks (`src/world.js`):** Procedural Egyptian mudbrick houses, dual arched wooden oasis bridges, red-canopy market tent, Great Pylon Temple, Half-Buried Sphinx, Khemis Bazaar, Three Distant Pyramids, Sacred Braziers, Healing Fountains, and glowing City Exit Gates — original project code.
- **Audio (`public/assets/audio/oasis-score.wav`, `src/audio.js`):** Original synthesized Hijaz-D desert ambient score (generated from `engine/score.py` parameters) and procedural Web Audio API combat/footstep/gate SFX — original project assets.

---

## 3. Research & Design References Only (NOT Shipped Dependencies)

In accordance with `aelharraj/GAMES_GUIDELINES` (`OS09`), external projects reviewed during research and skill creation (`feature/game-production-skills`) are listed separately here. **None of the following libraries are bundled, executed, or shipped in `Sands of the Oasis`:**

- **Jolt Physics** (https://github.com/jrouwe/JoltPhysics) — Studied for swept trigger and fixed-timestep collision concepts; implemented conceptually via deterministic swept segment checks in `src/sim.js`.
- **Terrain3D** (https://github.com/TokisanGames/Terrain3D) — Studied for sightline-first desert terrain shaping (Godot 4 plugin; not compatible with Three.js web runtime).
- **Effekseer** (https://github.com/effekseer/Effekseer) — Studied for readable melee slash arcs and spark/shockwave VFX; implemented natively in Three.js via `engine/game/slash-vfx.js`.
- **Voxel Tools** (https://github.com/Zylann/godot_voxel) — Studied for destructible/authored gate openings (Godot plugin; not used).
- **Recast Navigation** (https://github.com/recastnavigation/recastnavigation) — Studied for obstacle avoidance and crowd steering; implemented as lightweight JS steering + obstacle repulsion in `engine/game/nav-crowd.js`.
- **Game Design & Playtesting Framework** (`aelharraj/GAMES_GUIDELINES`, v1.3) — Methodology reference guiding screen architecture, invariants, accessibility, and documentation.
