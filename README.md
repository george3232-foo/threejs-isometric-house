# threejs-isometric-house

A low-poly isometric village diorama in a single HTML file — gabled cottage with
instanced roof tiles and brick coursing, transmissive glass windows, a Tudor
half-timbered gable end, animated chimney smoke, and a parked lofted sedan.
No build step, no bundler, no `node_modules`.

**Live:** https://george3232-foo.github.io/threejs-isometric-house/

## How to run

Any browser with WebGL2. `index.html` pulls three.js 0.180.0 from a CDN via an
import map, so there is nothing to install.

**Option 1 — local server (most reliable):**

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

```bash
npx serve .          # or any static server you already have
```

**Option 2 — open the file directly:** double-click `index.html`. This works in
Chrome/Chromium (the inline module imports from an https CDN, which is allowed),
but a local server is the safer path if your browser blocks it.

**Offline?** Download `three.module.js` and `BufferGeometryUtils.js` from the CDN
paths in the import map (top of `index.html`) and repoint the map at your local
copies.

The HUD in the bottom-left prints draw calls, merged material buckets,
instanced-mesh counts and triangle totals on the first frame.

## How it is put together

One file, one `<script type="module">`, read top to bottom:

| Section | What lives there |
|---|---|
| 0. Dimensions | Every measurement the model derives from — change `HX`/`HZ`/`WALL_H`/`ROOF_RISE` and the whole house follows |
| 1. Renderer / camera | Orthographic isometric rig; `viewSize` sets the zoom |
| 2. Materials | One `MeshStandardMaterial` per surface type; the bake merges per material |
| 3. Build / bake system | `bake()` merges geometry per material → ~1 draw call each. Authoring helpers: `put`, `box`, `loftGeo`, `loftZ`, `paneGeo`, `sweep`, `frameGeo` |
| §1–§7 | Roof, walls, windows, door, chimney + smoke, ground, vegetation |
| §8 | The parked sedan |
| Bake → §9 | Merge, then sun + fill lighting with the shadow frustum fitted to the model's bounding sphere |

### How to change things

- **Move the car:** `CAR_POS` and `CAR_YAW` in §8. Keep `x > 2.55` so it clears the 0.5 roof eave.
- **Repaint the car:** `M.carPaint` in the materials block.
- **Reshape the car:** the `TUB` and `CABIN` station tables. Each row is one
  cross-section: `y0`/`y1` = bottom/top, `w` = half-width, `top` = half-width
  multiplier at the section's top edge (tumblehome), `n` = corner squareness
  (4 = round, 8 = nearly rectangular). Add or move rows and the shell relofts.
- **Move trim on a curved panel:** use `loftZ(stations, x, y)`. It inverts the
  section analytically and returns the exact half-width there, so seams,
  mouldings and mirrors sit on the surface instead of floating above it or
  sinking into it.
- **Stop the spin:** delete `diorama.rotation.y += dt * 0.14` in `animate()`.
- **Shadow quality:** `sun.shadow.mapSize` in §9.

### Why it bakes

Everything is authored as ordinary named meshes, then `bake()` transforms each
geometry into diorama space and merges by material. Repeated small parts (roof
tiles, bricks, cobbles, pickets, hedge) stay as `InstancedMesh` and are skipped
by the bake. Result: a few dozen draw calls for the whole scene.

Anything added **after** `bake(diorama)` is not merged — that is how the smoke
`Points` system stays separate.

## Editing tips

- The single source of truth is section 0. Prefer deriving a new number from
  those constants over hard-coding it.
- Coplanar faces z-fight. Existing parts deliberately sink ~0.01–0.06 below
  their neighbours (the foundation and steps drop below grade for this reason);
  keep that habit.
- `flatShading: true` is on every material, so vertex normals barely matter but
  **winding does** — `loftGeo` emits CCW-from-outside triangles and caps both
  ends, so its shells render and cast shadows correctly with `FrontSide`.
