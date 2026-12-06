# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A 3D savanna safari game ("Giraffe"): one self-contained, ~8000-line `safari.html` using three.js 0.160 (loaded from unpkg via an import map; no build step, no npm, no tests, no linter). `index.html` is only a meta-refresh redirect to `safari.html`. UI text and the loader are in German; code comments are in English.

## Running

There is no build. Serve the directory over HTTP (ES modules and the import map don't work reliably from `file://`) and open `safari.html`:

```
python3 -m http.server 8000
```

Needs network access for three.js from unpkg. Verification is manual in the browser. Press `F` in-game for the fps/draw-call/triangle read-out; `GRASS_DENSITY` is the knob if the scene is slow.

## Architecture

Everything lives in one `<script type="module">` in `safari.html`, organised as `// ---------- Section ----------` banners (grep for `^// ---` to navigate). Rough order: helpers → scene/lights → ground/terrain → grass/rocks/bushes/trees → **tile streaming** → animals (giraffe, warthog, lion, eagle, then herds, hippos, crocs, egrets, then the Maasai people) → playable puppets → hunting / mating → vehicles (jeep, helicopter) → input/state → atmosphere/weather/day-night → sound → photo mode → `animate()`.

Key design points that span many sections:

- **Endless world built from tiles.** `CHUNK = 90`-unit tiles are generated around the camera and removed behind it (`planWorld` / `streamWorld`, called every frame with a ~4 ms budget). `buildChunk` is a generator (`function*`) that yields so the work is spread over frames against `JOB.deadline`. Each tile has 3 levels of detail (`CHUNK_SEGS`, `LEVEL_NEAR/MID/FAR`), with hysteresis (`UNLOAD_AT`, `LEVEL_HYST`) and a `SKIRT` to hide cracks between differing LODs. Shared prototypes (`PROTO`) are built once and cloned with shared geometry (`cloneShared`).
- **Determinism, never `Math.random` for world content.** Tile content comes from `cellHash` / `seededRng` seeded by tile coordinates, so returning to a place reproduces the same trees and rocks. Keep this when adding anything placed on tiles (`chunkLayout` decides the plain list of what stands on a tile).
- **Terrain is a pure function.** `terrainHeight(x, z)` (based on `rawTerrain` and the water shapes in `WATERS`) plus `waterDepth`, `standHeight`, `dryness`, `earthAmount`, `grassDensity` etc. are queried by tiles, animals, tracks, dust and the camera alike. Animals and vehicles get their ground height from these, not from meshes.
- **Playable animals.** `current` is the animal under player control; the others run autonomously (giraffe/lion have "look after themselves" logic while another animal is steered). Each animal has a character record (`speed`, `phase`, `yaw`, camera settings, flags like `flying`/`vehicle`) and a `pose*` function (`poseGiraffe`, `poseLion`, `poseEagle`, `poseJeep`, `poseHeli`). Herd animals share one behaviour routine ("Herds") tuned by parameters. Animals that live in a herd or group (warthog, herd kinds, hippo, croc, Maasai) are playable as *puppets*: `puppetCharacter(...)` wraps the group's leader, `playerAnimal` points at it, and the group's own update code reads the keys for it. Adding a playable animal means touching the animal selector buttons, `Tab`/number keys (only 0–9 exist), and the per-animal help panel (`helpRows`).
- **Procedural everything.** No external assets: geometry is built in code, the giraffe coat is a GLSL shader (`COAT_GLSL`, object-space patches), fur/bark/grass textures are canvas-generated, and all sound is synthesized with Web Audio in the sound section.
- **Day/night cycle drives lighting.** `dayTime`, `sunHeight`, `dayAmount` are updated by the day/night section and read by lights, sky, headlights, fireflies, sound and weather.
- **Per-frame order** is in `animate()` at the end of the script: animals/vehicles update → camera follow → `streamWorld` → LOD updates → photo mode → render. The skydome, stars and mountain rings follow the camera each frame.
- **Hunting** (`prey`, `catchPrey(p, by)`, `revivePrey`): `by` is `'lion'`, `'croc'` or `'maasai'`. Caught animals drop out of their herd code via `a.caught` and come back later out of sight. Anything that should be huntable must be added to `prey`.
- **Maasai** (section `Maasai`): a group of five people, 5 units (≈2 m) tall, steered by `updateMaasai` with a group state (`maasaiGroup.mode`: rest / walk / hunt / feast / avoid / guard / backoff / led). They avoid the dangers listed in `maasaiDangers()` (crocs, hippos, adult buffalo, elephants), face and jab the lion, and hunt with thrown spears (`throwSpear` / `updateSpear`). Scale reference: animals are built at about 2.5 units to the metre.
