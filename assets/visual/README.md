# Visual assets

## 3D asset workflow

1. **Set the style.** Keep each shared style version in `assets/visual/style/vNN/` with a concise `style-bible.md` and selected foundation images in `reference-images/`. Agree on style rules and technical budgets with the user; preserve approved versions and note which version and references each asset uses.
2. **Choose a production path.** Use a controlled, repeatable generator for asset families such as trees, rocks, and plants. For unique assets, use the concept-to-3D process below; manual or procedural modeling may suit simpler assets.
3. **Define and approve the design.** Agree on purpose, scale, visible sides, animation needs, style references, and provisional technical targets. Generate concept options; the user selects one. Generate consistent views, including an A-pose for characters when useful, and get approval before 3D generation.
4. **Create and refine the model.** Generate a 3D candidate in Meshy or model it manually/procedurally. Check silhouette, geometry, materials, and views against the style references. The user chooses whether to accept, regenerate, use Meshy's tools, or clean up in Blender. Add or adjust maps, textures, or rigging only as needed.
5. **Validate in game.** Check the asset at its intended scale, camera distance, and lighting. Check collision and performance where relevant. The user gives final approval.
6. **Save and record the asset.** Keep source files, candidates, originals, cleanup sources, and exports in `assets/visual/<asset_name>/`; use lowercase `snake_case` names and simple revision folders such as `v01/`. Preserve originals and identify the game-ready export in `game/`.

Keep the process proportional to the asset. Extra views, cleanup, maps, rigging, and technical checks are conditional—not mandatory stages for every asset.

### Style reference images

Keep each foundation reference image as an asset under `assets/visual/style/vNN/reference-images/<asset_name>/`. Use the same naming, revision, source, candidate, and metadata conventions as other visual assets, preserving originals and recording applicable generation, approval, and licensing information. Reference images guide the style of production assets; they are not game-ready assets and do not need a `game/` export.

### Asset metadata

Store a YAML record with each asset, including style reference images. Record the following where applicable; image references do not require 3D-specific fields:

- Asset ID, purpose, status, selected revision, style-bible version, foundation references, and approval decisions.
- For each generation stage: prompt, service and model/version, parameters, seed and task ID when available, input references, output paths, and date. Include applicable source and licensing information.
- Cleanup tools and meaningful edits, final export paths, and approval date.
- Technical targets separately from measured file properties: dimensions and units, axes, pivot, geometry counts, materials, texture sizes, and relevant checks. Identify the measured file and whether counts are for editable or exported geometry.

For procedural assets, also record the generator version, seed, parameters, and relevant dependencies.
