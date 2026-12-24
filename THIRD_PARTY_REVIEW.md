# Third-Party Dependency & Asset Review (`THIRD_PARTY_REVIEW.md`)

Prepared in accordance with `aelharraj/GAMES_GUIDELINES` (`§15.1–§15.4` Third-Party Review & Security Screening).

---

## 1. Runtime & Build Dependencies (`package.json`)

| Dependency | Pinned Version | License | Browser/Runtime Compatibility | Bundle / Perf Cost | Security & Source Review | Fallback / Removal Plan | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `three` | `0.183.2` | MIT | WebGL2 / WebGL1 across modern desktop & mobile browsers; zero native binary dependencies. | Core 3D engine (~650 KB minified JS before gzip). | Official npm registry package from `mrdoob/three.js`; pinned exact version. | Core renderer; cannot be removed without changing engine. | **Approved & Shipped** |
| `vite` | `7.3.8` | MIT | Build-time only (`npm run build` / `npm run preview`); never shipped to player browser. | `0 KB` in production bundle. | Official npm package from `vitejs/vite`; pinned exact version. | Standard Rollup/ESBuild static bundler; swappable with any ESM bundler. | **Approved (Dev/Build Only)** |
| `@dimforge/rapier3d-compat` | `0.19.3` | Apache-2.0 | WebAssembly browser build, unused in active `src/` imports. | `0 KB` in built `dist/` (tree-shaken / unimported). | Official Dimforge npm package; retained from starter template. | Safe 1-line removal from `package.json` since `src/terrain.js` + `src/sim.js` own deterministic terrain, collision, and swept gate checks. | **Pinned / Unused (Removable)** |

---

## 2. External Media & 3D Asset Packs (`public/assets/library/`)

| Asset Group | Provider | License | Integrity Verification | Modifications | Commercial Release Status |
| --- | --- | --- | --- | --- | --- |
| `q-single-knight-pack-*`, `q-nature-pack-*` (13 GLB assets) | Quaternius (via pinned commit `e47a86cd...`) | CC0-1.0 | Verified via `asset-library/verified.json` SHA-256 checksums + local copy in `public/assets/library/`. | Material recoloring, Medjay hood/scarf & Khopesh bone attachment. | **Approved — Zero attribution obligation, full attribution recorded in `CREDITS.md`.** |
| `ph-industrial-sunset-puresky`, `ph-rock-face-03`, `ph-aerial-sand` | Poly Haven | CC0-1.0 | Verified via `asset-library/verified.json` SHA-256 checksums + local copy in `public/assets/library/`. | Sand terrain uses custom procedural wind-ripple canvas texture (`src/terrain.js`) instead of `ph-aerial-sand` albedo to remove tire tracks. | **Approved — Public domain (CC0-1.0), offline-ready local files.** |

---

## 3. Evaluated Candidates Rejected for Browser Bundle (`GAMES_GUIDELINES §4 / §15`)

| Candidate | Why Evaluated | Compatibility with Three.js Web Build | Decision & Native Alternative Used |
| --- | --- | --- | --- |
| **Jolt Physics** (C++) | Fast swept triggers & rigid bodies | Native C++ (requires heavy WASM wrapper) | **Not adopted.** Swept gate crossing (`isBlockedByLockedGate` in `src/sim.js`) + cylinder obstacles cover all gameplay needs at `0 KB` overhead. |
| **Terrain3D** (Godot 4 GDExtension) | Sculpted terrain & sightlines | Incompatible (Godot 4 C++ extension only) | **Not adopted.** Deterministic analytical heightfield + dual bridges in `src/terrain.js` verified by `scripts/verify-world.mjs`. |
| **Effekseer** (C++ / WASM) | Authored particle VFX | Heavy runtime + binary `.efk` authoring pipeline | **Not adopted.** Native Three.js additive slash ribbons, hit sparks, and shockwaves in `engine/game/slash-vfx.js`. |
| **Voxel Tools** (Godot C++) | Runtime voxel sculpting | Incompatible (Godot C++ module) | **Not adopted.** Authored unlockable barrier gates per city in `src/world.js`. |
| **Recast Navigation** (C++) | Complex navmesh pathfinding | Requires WASM navmesh bake | **Not adopted.** Lightweight steering, obstacle repulsion, and water/cliff avoidance in `engine/game/nav-crowd.js` + `src/enemies.js`. |

---

## 4. Offline & Privacy Posture

- **Zero external runtime CDN calls:** All GLB models, PBR maps, HDRI skies, and WAV audio load from local relative paths (`./assets/...`) bundled inside `dist/`.
- **Zero telemetry / zero external API keys:** Persistent save data is stored exclusively in browser `localStorage` (`sands_oasis.save.v1`) with schema validation and corrupt-save recovery (`src/save.js`).
