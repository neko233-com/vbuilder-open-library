# vbuilder-open-library

External test model library for [`neko233-com/vbuilder`](https://github.com/neko233-com/vbuilder).

**Design rule (zero bloat in git):**
- This git repository contains **only metadata and `.vbuilder` source scripts** (`manifest.json`, `README.md`, `sources/`). It is tiny to clone.
- All binary meshes (`.glb`, `.obj`, `.stl`, `.ply`) and `.zip` bundles live **only on GitHub Release `models-v1`** (ignored by `.gitignore`).
- Downloads must be verified against the exact SHA-256 hashes in `manifest.json`.

## Use with vbuilder

In a `vbuilder` checkout (or any vbuilder project manifest `assets/external.json` pointing at the release URLs):

```powershell
# Fetch all models with SHA-256 verification into a gitignored cache folder (default .cache/assets)
pwsh scripts/fetch-assets.ps1 -Manifest https://raw.githubusercontent.com/neko233-com/vbuilder-open-library/main/manifest.json -CacheDir build/ext-assets

# Verify cached files without network
pwsh scripts/fetch-assets.ps1 -Manifest assets/external.json -CacheDir build/ext-assets -VerifyOnly

# Inspect / project-check fetched external models
pwsh scripts/fetch-assets.ps1 -Manifest assets/external.json -CacheDir build/ext-assets
```

Manifest schema: `vbuilder.assets/1`. Each entry in `items` has `name`, `url` (HTTPS or `file://`), `sha256`, `bytes`, `format`, `min_faces`, and `require_watertight`. `require_watertight: false` marks the intentionally open mesh used for negative topology tests.

## Contents

- `anime-character.glb` — teal twin-tails anime sailor figurine (`--scene`, 45 named parts, PBR materials).
- `level-blockout.glb` — cross-canal level blockout (castle, village, pine forest, market docks, bridges).
- `stress-highpoly.glb` — ~199k-face high-poly stress model.
- `level-blockout.obj` — OBJ text export of the level blockout (all parts watertight on round-trip, 1.26 MB).
- `open-sheet.obj` — deliberately open sheet (non-watertight) for negative checks.
- `vbuilder-test-models-1.0.0.zip` — all of the above in one archive (verified via `bundle` in `manifest.json`).
