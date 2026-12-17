# How the Brickadia converter tools actually build prefabs

Studied Dec 17, 2026 from primary sources: the tools' own repos (source code, not just READMEs) and the community knowledgebase. Companion to prefab-reverse-engineering.md, which covers the file formats. This file covers the algorithms: how an image, a heightmap, and a 3D model each become bricks, and how the result is packaged into a loadable .brz.

Every step names its source. Steps visible only in source code say which file shows them. Steps I could not pin down are marked UNDETERMINED, never guessed.

## Units primer (needed to read any of the math below)

- 1 stud = 10 world units. (heightmap2brz src/util.rs: `UNITS_PER_STUD = 10.0`, "A 1x1 brick is 10 units on a side.")
- A procedural brick's stored size (BrickSize) is in HALF units (half extents): a size of (5, 5, 6) is 10 x 10 x 12 world units. A shape with z = k is 2k units high. (heightmap2brz src/opt/terrain.rs, module doc: "The BrickSize values of a procedural brick are HALF extents.")
- A brick's stored position is its CENTER, in whole world units. So a brick of size-count s on an axis, placed at voxel/pixel index p with per-step size-count c, sits at center = c*s + 2*c*p on that axis. Both converters use exactly this formula (heightmap2brz src/opt/tile_grid.rs `into_bricks`; obj2brz crates/obj2brz/src/simplify.rs `create_brick`).
- Consequence: plate height is 4 units (size z = 2), full brick height is 12 units (size z = 6), and vertical scales below are in world units unless stated as size counts.

## Correcting the record: which tool does what

Sean's original ask lumped the tools together. Precisely:

| Job | Tool | Status |
| --- | --- | --- |
| Flat image to bricks, current format | heightmap2brz in its `-i` / `--img` mode. The README's own words: the tool "is a heightmap2brz, img2brz, img2text, audio2brick, video2brick and midi2brick". There is no separate current-format img2brz program; img2brz is a mode of heightmap2brz. | Current |
| Image to bricks, old format | img2brs / img2brs.js by banhathome, writes .brs | Legacy, deprecated (the game dropped .brs in EA3) |
| Heightmap to terrain bricks | heightmap2brz, default mode | Current |
| 3D model (OBJ/STL/glTF/FBX) to bricks | obj2brz by Kmschr (an Alpha 5 adaptation of Suficio's textured-voxelizer, per its README) | Current |
| Blockland .bls to bricks, and the prefab-template method | bls2brz by Kmschr; the knowledgebase's PREFAB_IMPORT.md is written from its source | Current |

Sources: heightmap2brz README (Modes table and intro); obj2brz README; knowledgebase PREFAB_IMPORT.md (Sources section); prefab-reverse-engineering.md tools table.

## Pipeline 1: heightmap2brz, heightmap mode (terrain)

Repo: github.com/brickadia-community/heightmap2brz. The pipeline lives in src/map.rs (inputs), src/opt/generate.rs (driver), src/opt/tile_grid.rs (default optimizer), src/opt/greedy.rs (greedy optimizer), src/opt/terrain.rs, src/opt/rampify.rs, src/opt/wedge.rs (surface renderers), src/util.rs (options and packaging helpers), src/prefab.rs (prefab metadata), src/main.rs (CLI wiring).

### Step 1: read the heightmap into a height function

`HeightmapPNG::at(x, y)` returns one u32 per pixel (src/map.rs):

- Normal mode: the pixel's RED channel only (channel 0), 0 to 255. Green, blue, and alpha are ignored for height.
- Stacked maps: several input images are summed, red channel by red channel, so N stacked 8-bit maps give heights up to 255*N. All stacked images must have identical dimensions or the tool errors ("Mismatched heightmap sizes"). (README "Heightmaps" section shows the stacked_N.png example files.)
- `--hdmap` mode: the pixel's full RGBA, read as one big-endian u32 (`u32::from_be_bytes`), for RGB-encoded high-detail heightmaps (the README points to Kmschr's GeoTIFF2Heightmap for making them). Stacked maps still sum.

### Step 2: read the colormap into a color function

`ColormapPNG::at(x, y)` returns the pixel's RGBA exactly as stored in the image file (src/map.rs). No color conversion of any kind: a doc comment in the code states a save file stores brick colors in the same encoding as an image, an sRGB-to-linear conversion used to run here by default and only made renders darker than their colormap, and `--lrgb` is now "deprecated, ignored (colours are never converted now)" (README usage block; src/map.rs test `colormap_pixels_reach_the_bricks_exactly_as_the_image_holds_them`). Alpha is preserved because `--cull` reads it. If no `-c` colormap is given, the heightmap image itself serves as the colormap (src/main.rs comment at the screenshot step: "Without -c, colormap_file is already the heightmap"). Heightmap and colormap must be the same dimensions or generation errors out (src/opt/tile_grid.rs `TileGrid::new`; src/opt/generate.rs `gen_greedy_heightmap`).

### Step 3: fix the scale options

From src/main.rs (GenOptions construction) and src/util.rs (GenOptions, footprint):

- `-s / --size <n>`: studs per pixel, default 1. Internally `options.size` is the HALF EXTENT of one pixel's brick in units: size = n * 5 (n * 1 in micro mode, where the count is micro units). One pixel therefore covers 2 * size units = n studs across. A pixel wider than one brick can be (half extent over 500, i.e. over 1000 units across) is reported, not clamped.
- `-v / --vertical <n>`: stored directly as `options.scale`, "the height in units of one shade of grey" (src/util.rs, footprint doc). A pixel of height h tops out at z = scale * h world units. Max build height = scale * 255 for an 8-bit map.
- Brick asset for the flat-top modes, chosen in src/main.rs: default `PB_DefaultBrick`; `--tile` gives `PB_DefaultTile`; `--smooth` gives `PB_DefaultSmoothTile`; `--micro` gives `PB_DefaultMicroBrick`; `--stud` gives `PB_DefaultStudded`.
- `base_height()`: the z size-count of one minimum step: 5 for stud mode, 1 for micro, 2 otherwise (a plate). Used in the emission offsets below.

### Step 4 (default surface): build columns, then merge them with a quadtree plus line passes

This is `SurfaceMode::Blocks` with the quadtree optimizer, which the CLI always enables (`quadtree: true` in src/main.rs). Code: src/opt/generate.rs `gen_quad_heightmap`, src/opt/tile_grid.rs.

1. TileGrid starts with every pixel as its own 1x1 tile. A tile's identity is the (height, color) pair at its origin pixel; both maps stay in memory and are re-read for every decision (tile_grid.rs module doc).
2. Quad passes: at each level, aligned 2x2 blocks of equal-sized square tiles merge into one tile of double width and height, but only if all four tiles carry the identical (height, color) pixel (`similar_quad`). Levels repeat while the merged width stays under 500 units (`2^(level+1) * size < 500` in generate.rs) and stop when a pass merges nothing.
3. Line passes: repeat until nothing merges. Each tile tries to extend along X and along Y through neighboring tiles with the same (height, color) and the same cross-axis size; it merges along whichever run is longer (ties go vertical), capped so a merged tile never exceeds 500 / size pixels on an axis (`line_optimize`).
4. Emission (`into_bricks`): one surviving tile becomes one brick footprint. Its vertical extent is NOT a full column to the ground. The brick's top is at z = scale * h (its own height). Its thickness is set by the LOWEST neighbor: raw_height = h - (smallest height in the tile's outer ring) + 1 height steps, minimum 2 steps, converted to size counts as raw_height * scale / 2. So each tile is a shell segment hanging from its top down to one step below its lowest neighbor. Tall stacks split into multiple bricks of at most 250 size counts each, stacked downward, each rounded up to an even count (multiple of 5 in stud mode). Position: centered over the tile's pixels using the center formula from the primer, with z = base_height() - 5 + top - brick_height(size counts) for each stacked piece. (The -5 and base_height() terms are the code's own base offset, applied identically in both optimizers; tile_grid.rs `into_bricks`, generate.rs greedy brick loop.)
5. Culling: with `--cull` or `--stitch`, tiles whose height is 0 or whose colormap alpha is 0 emit nothing (tile_grid.rs `into_bricks`; the difference between cull and stitch only matters to the wedge and rampify renderers, see below).
6. Brick fields: color = the colormap pixel's RGB (alpha dropped at this point); material PLASTIC, or GLOW with material_intensity 0 under `--glow` (otherwise intensity 5 in the greedy path; the quadtree path writes material_intensity 0 with PLASTIC, an inconsistency visible between tile_grid.rs and generate.rs); collision player/weapon/interact (and tool in the quadtree path) all on unless `--nocollide`; owner_index None.

### Step 5 (alternative): the greedy path (`--greedy`)

Code: src/opt/generate.rs `gen_greedy_heightmap`, src/opt/greedy.rs `greedy_mesh_binary_plane`.

1. Collect every unique (height, color) pair in the image. For each pair, build a binary plane: one BitMask per image column, bit y set where that pixel has exactly this height and color. (Culled pixels, height 0 or alpha 0 under cull, join no plane.)
2. Greedy-mesh each plane independently (planes are processed in parallel). The mesher scans a plane row by row: at the first set bit it takes the run of consecutive set bits (the quad's height in pixels, capped at max_size), then grows the quad across following rows while every row contains that entire run, clearing bits as it consumes them. max_size = 1000 / brick_scale where brick_scale is 10, or 2 in micro mode, so quads cap at 100 pixels (500 in micro). This is the classic greedy meshing algorithm, implemented on u128-block bitmasks with trailing-ones/trailing-zeros scans (greedy.rs).
3. Each quad becomes bricks with footprint w x h pixels at its (height, color). Read directly from the code: the slab's total thickness is `options.scale * 2` size counts, i.e. scale world units, one vertical step, regardless of the column's height h; its top sits at z = scale * h (generate.rs, the `desired_height = (options.scale * 2)` line and the z stacking loop, which splits the slab into at-most-250-count pieces). So greedy mode, like the quadtree mode, emits a surface shell, not ground-filled columns: a slab one shade-step thick floating at each column's top height. This is what the current source does; it is worth knowing before trusting a greedy render to be solid underneath.
4. Brick fields as in step 4.6, except material_intensity is 5 for PLASTIC here.

### Step 6 (alternative surfaces): micro-wedge terrain, rampify, wedge terraces

These three replace the flat-top step entirely and pick their own bricks per cell; the optimizer flags do not apply to them (README "Smooth surfaces"; src/util.rs SurfaceMode doc).

`--terrain` (src/opt/terrain.rs, read in full at the fitting function):

1. Vertex grid: heights are sampled on a shared (w+1) x (h+1) vertex grid; each vertex height is the MEAN of the pixels touching it (README). Under --terrain, --vertical is the height of one shade in units, rounded up to an even number, because a wedge's half height must be a whole unit.
2. Foundations: the flat-topped field under the surface is greedy-merged into boxes (README).
3. Per cell, `fit_cell(corners)` examines every permitted assembly from the micro wedge family and scores it. The candidate set: the flat micro brick; the 14 ways to split the four corners into a high group and a low group (these yield the ramp for 2 adjacent high corners, the wedge corner for 1 high corner, the inner corner for 1 low corner, and a pair of triangle corners for 2 opposite high corners); and the 4 diagonal 0,1,2,1 stacks (an outer corner with a triangle corner on top). Corner order is (SW, SE, NE, NW); each shape's rotation is derived from which corner is high or low (turn_from_high_corner / turn_from_low_corner).
4. Scoring: every candidate is fitted FROM BELOW. Each level of a candidate is the MINIMUM of the corners it covers, never the mean, so the fitted surface is at or below every sampled vertex and no cell can poke through its neighbor. Error = sum over the four corners of (sampled - fitted), always >= 0. Lowest error wins; ties go to the candidate with fewer bricks, so a perfectly flat cell never gets a wedge. A clean two-level cliff fits as one exact steep ramp touching both levels.
5. Placement: a flat micro brick's center is at base - half_height (top at base); a sloped shape's center is at base + half_rise, putting its low vertices at base and high vertices at base + rise. The geometry rules were measured from the game (a GLB export compared against the same .brz read through brdb), per the module doc, which credits the terrain-experiment prefab generator's docs/MICRO_TERRAIN_GEOMETRY.md.
6. Assets used: PB_DefaultMicroBrick, PB_DefaultMicroRamp, PB_DefaultMicroWedgeCorner, PB_DefaultMicroWedgeInnerCorner, PB_DefaultMicroWedgeOuterCorner, PB_DefaultMicroWedgeTriangleCorner (terrain.rs imports). Cost per the README: roughly 0.7 to 2.5 bricks per pixel.

`--rampify` (README "Smooth surfaces"; src/main.rs flag help; src/opt/rampify.rs was NOT read line by line): runs Wrapperup's rampifier over the height columns: it fits full-size PB_DefaultRamp, PB_DefaultWedge, and ramp corner pieces onto the surface and fills the rest with plain bricks. Vertical resolution is one plate; runs of at most 4 studs; --vertical is rounded to a whole number of plates. Flat ground merges into large blocks. The internal fitting order inside rampify.rs is UNDETERMINED (not read).

`--wedge` (README; src/main.rs flag help; src/opt/wedge.rs was NOT read line by line): terraced wedge terrain. Tops stay flat, every height is a whole terrace step (--vertical = one step, rounded to whole plates), and terrace OUTLINES are cut at 45 degrees by vertical PB_DefaultSideWedge pieces: convex corners chamfered, concave corners filled, collinear staircase steps merged into single large wedges, lone corners given seeded shallow stretched cuts so long walls do not repeat one stamp. Flat tops greedy-merge into boxes whose bottoms follow the surface as a closed shell. Configurations wedges cannot build cleanly (diagonal crossings, one-cell spikes) are eroded away first. Merges never cross a colormap edge, because a brick has one color. Cost roughly 0.6 to 1.0 bricks per pixel on real maps (README). The erosion and cut-seeding internals are UNDETERMINED (wedge.rs not read).

`--cull` vs `--stitch` (README "Building one map in several passes"; src/util.rs CullMode doc): both drop height-0 and fully transparent pixels. Under --cull the dropped pixel is a HOLE: wedge and rampify treat it as the outside of the build and slope/chamfer down toward it. Under --stitch it is a MASK: the height field keeps the terrain under it, all shaping reads continuous ground, and the pass stops square at the seam, so a coarse far render and a fine near render of the same map meet flush. Only wedge and rampify shape across cells; every other mode builds identically under either flag.

## Pipeline 2: heightmap2brz, image mode (`-i` / `--img`) - the current-format img2brz

Code path: src/main.rs (mode wiring), then the same generate.rs/tile_grid.rs machinery as Pipeline 1.

1. The flag's own help text: "Make the heightmap flat and render an image" (src/main.rs). Mechanically: the heightmap input is replaced by `HeightmapFlat`, a height function that returns 1 for every pixel, sized to the colormap (src/main.rs, the `options.img` branch). The input image itself becomes the colormap. (If -c is not given, the colormap defaults to the input file anyway, so one file drives both.)
2. Generation runs the identical Blocks pipeline (quadtree by default, greedy with --greedy) over a flat height field: every pixel has height 1 and its own color. The quadtree and line passes therefore merge only same-color regions into larger flat tiles; different colors never merge, because tile identity includes color.
3. Emission differences for img mode, both in tile_grid.rs `into_bricks` and generate.rs: the z position term drops the (top - brick_height) part and uses just base_height() - 5 + 0, so every brick's center sits at the same z regardless of merging; and in micro mode the brick's z size-count is forced to `options.size` so image bricks are cubes ("if it's a microbrick image, just use the block size so it's cubes", tile_grid.rs comment). Outside micro mode the z size-count comes from the normal thickness computation with height 1 (raw_height = 1 - lowest neighbor + 1, floored at 2 steps).
4. The result: a flat mosaic one brick thick, one brick per pixel before merging, each brick colored by its pixel's exact RGB. There is no color quantization, palette reduction, or dithering anywhere in this path (map.rs and tile_grid.rs read in full; colors pass through untouched). Brick size choice is the user's: -s studs per pixel and the --tile/--smooth/--micro/--stud asset choice from Pipeline 1 step 3. `--text` is a different mode entirely (Component_TextDisplay glyph bricks) and is out of scope here except to note it exists (README Modes table).

## Pipeline 3: obj2brz (3D model to bricks)

Repo: github.com/Kmschr/obj2brz, core crate crates/obj2brz. Files: src/convert.rs (driver, loading, scaling), src/voxelize.rs (voxelization), src/octree.rs (voxel storage), src/intersect.rs and src/barycentric.rs (triangle tests and UV interpolation), src/simplify.rs (box merging and brick emission), src/rampify.rs (optional ramp fitting), src/grid_mesh.rs (experimental surface mode), src/brdb_support.rs (save writing).

### Step 1: load and normalize the model

`load_models_and_materials` (convert.rs) dispatches by extension: STL (src/stl.rs, untextured, gets a default white material), FBX (src/fbx.rs, desktop/CLI only because the parser is C-based, README), glTF/GLB (src/gltf_support.rs), LDraw (src/ldraw.rs, pinned to true scale, see step 2), otherwise OBJ via tobj with triangulate=true, single_index, lines and points ignored. Each OBJ material becomes one image: its diffuse texture file loaded as RGBA, or a synthesized 1x1 solid texture from the material's diffuse color and dissolve when there is no texture (convert.rs `create_solid_color_texture`). No materials at all means one default white texture. With `--posterize`, each texture is first flattened to a detected palette: NeuQuant to a 64-color working palette, then clusters merged in Oklab space (complete linkage, merge distance 0.1, lightness weighted 0.5) until the survivors are perceptually distinct; each cluster paints with its dominant member's actual sRGB value, not an average (convert.rs posterize section). Purpose, in the code's own words: fewer distinct colors let neighboring voxels share a color and merge into larger bricks, without the hue shift of a fixed color grid.

### Step 2: scale, with the axis convention hidden inside

`scale_models` (convert.rs) multiplies every vertex by the user's scale factor, with one twist: the Y coordinate is multiplied by an ADDITIONAL 2.5 unless the brick type is Microbricks. The comment says "Multiply y-coordinate by 2.5 to take into account plates". The mechanism: for Default/Tiles output one voxel step vertically is 4 world units (a plate, size-count 2) while horizontally it is 10 units (a stud, size-count 5), so pre-stretching Y by 2.5 (= 10/4) makes one model unit occupy the same world distance on every axis after voxelization. Microbricks are cubic (size-count brick_scale on all axes), so no stretch. After scaling, if the model's minimum Z (index 2, the OBJ depth axis, checked before the axis remap) is negative, the whole model is shifted up so nothing is below zero. LDraw models ignore the user scale: 1 LEGO stud (20 LDU) = 1 Brickadia stud, with a compensating factor of 5/brick_scale for microbricks (convert.rs `ldraw_scale`).

The headline scale rule, from the README's grid-mesh section and confirmed by the emission math below: at scale 1, one model unit = one Brickadia stud.

### Step 3: voxelize into an octree (surface only)

`voxelize` (voxelize.rs):

1. Compute the model's axis-aligned bounding box over all meshes, pad it by 1 unit on every side (floor(min) - 1, ceil(max) + 1), and grow a voxel octree (doubling its size) until it contains the padded box. The octree's leaf cells are 1x1x1 in scaled model units.
2. Recursive subdivision: each octree node tests its triangle list against its 8 child boxes using a triangle-box intersection test (src/intersect.rs); triangles are re-centered into child space and passed down. A child with no intersecting triangles stays empty.
3. At the leaf level (one voxel), for every triangle intersecting the voxel, the triangle's intersection point is computed and its UV at that point is interpolated barycentrically (src/barycentric.rs `interpolate_uv`); the material's texture is sampled at that UV (with V flipped: v = (1 - uv.y + frac(uv.y)) * (height - 1)). Each intersecting triangle contributes one color sample.
4. The voxel's single color is resolved by `resolve_surface_color`: RGB averaged weighted by sample alpha, alpha averaged plainly. A voxel whose samples are all fully transparent is CUT (no voxel); a voxel with no samples at all (possible when a triangle grazes it) becomes opaque white. A triangle with an unresolvable material falls back to the first material rather than producing black.
5. There is NO interior fill step anywhere in voxelize.rs or simplify.rs: only voxels the surface passes through become leaves. The voxel model is a hollow shell one voxel thick. (Read in full: voxelize.rs, simplify.rs.)

### Step 4: turn voxels into procedural bricks (box merging)

Three packers, chosen in convert.rs `octree_to_save_data` / `write_brz_data`. max_merge is 500 throughout (in size-count terms: the merge cap is divided by the largest per-voxel size-count).

- Squarish (default; `simplify_squarish`, simplify.rs): flatten the octree to a voxel map. Merge key is the exact RGBA color (lossless) or a single shared bucket (lossy, when --simplify is also on). Compute a boundary-distance field: every voxel with a missing or different-key 6-neighbor is depth 0, and a multi-source BFS assigns each voxel its distance from the boundary. Seeds are taken deepest-first. Each seed grows a box by repeatedly extending its currently SHORTEST side by one voxel plane, but only if the entire new face is same-key and unclaimed; growth stops when no side can extend or the box hits max_merge. The box's voxels are claimed and one brick is emitted. Lossy color = average of the box's voxels; lossless color = the seed's color. The module doc (from racegen's rect_merge, generalized to 3D) says why: corner-seeded growth on curved shells yields long single-voxel strips and visible seams; interior-seeded shortest-side growth gives blocky bricks and fewer seams.
- Greedy (`simplify_lossless` / `simplify_lossy`, the MergeAlgorithm::Greedy option): Morton-order greedy. Take any remaining leaf as a seed; grow +Z first, then +Y, then +X, each to maximum extent. Lossless requires every voxel in the growing box to have the seed's exact color; lossy accepts any leaves and averages their colors into the brick. Clear the box's voxels and repeat until the tree is empty.
- Rampify (`--rampify`, src/rampify.rs, not read line by line): fits default ramps and wedges onto the voxel surface directly from the octree instead of emitting boxes (README: "Rampify runs directly from the converter's voxel octree, rather than building an intermediate save containing one 1x1 plate per voxel"). Oversized results are split into chunks, each becoming its own frozen grid (convert.rs `write_brz_data`). The fitting internals are UNDETERMINED (rampify.rs not read).

Emission (`create_brick`, simplify.rs) is where the axes land in Brickadia space:

- Per-voxel size-counts: Microbricks = (brick_scale, brick_scale, brick_scale); Default/Tiles = (5, 5, 2). BrickSize = counts x box dimensions in voxels.
- Axis remap: the box's voxel extents (width along model X, height along model Y, depth along model Z) are passed as size (width, depth, height) and position (x, z, y). So Brickadia X = model X, Brickadia Y = model Z, Brickadia Z = model Y. That is the Y-up to Z-up conversion, done as a Y/Z swap at emission; no axis is negated in create_brick. (Whether the swap plus the loaders' conventions mirrors any given model in practice is UNDETERMINED from the files read; no negation or winding fix appears in voxelize.rs or simplify.rs.)
- Position: the primer's center formula per axis, pos = count*size + 2*count*index.
- Every emitted brick: asset PB_DefaultMicroBrick (Microbricks), PB_DefaultTile (Tiles), or PB_DefaultBrick (Default); rotation Deg0, direction ZPositive; color = the box color's RGB (alpha dropped, `rgba_to_brick_color`); material from the --material option mapped to BMC_Plastic/Glass/Glow/Metallic/Hologram/Ghost; collision player/physics per the options; no components.

### Step 5: optional experimental surface mode (`--grid-mesh`)

Skips voxelization: each source face becomes one or two thin micro-wedges on its own frozen grid, with one averaged texture/material color per face; coplanar wedges with compatible orientation and integer-local positioning share a grid, and adjacent triangles forming a convex coplanar quad are fitted against their shared diagonal (README CLI section; convert.rs routes to grid_mesh::build). Wedge thickness defaults to 0.2 studs and is rounded to the nearest 0.2 (micro-wedges quantize to 2-unit increments, convert.rs ConvertOptions doc). The save's only main-grid brick is an invisible, non-colliding anchor brick that carries the prefab bounds (brdb_support.rs `grid_mesh_world` description text). grid_mesh.rs internals beyond this are UNDETERMINED (not read).

## The shared packaging: from a brick list to a loadable file

All three tools build on the brdb crate's World API (knowledgebase SAVE_FORMATS.md Part 5; heightmap2brz src/util.rs; obj2brz src/brdb_support.rs). The shared method:

1. Create a `World`, set bundle metadata (name, authors, description), add the bricks (and any grids, entities, components, wires), then call `register_used_components()` (or `register_all_components()`), which scans what was used and registers the component type names and wire port names into the global registry. SAVE_FORMATS.md Part 5 is explicit: skipping registration produces a world whose component type names do not resolve, and PREFAB_IMPORT.md's checklist puts the call after everything is added.
2. Write: `world.write_brdb(path)` for a mutable SQLite world, or `world.write_brz(path)` / `to_brz_vec()` for the read-only archive. The crate's pipeline (SAVE_FORMATS.md Part 5): World::to_unsaved() chunks bricks into the SoA layout and builds the global registries, UnsavedFs::to_pending() produces the virtual filesystem of .json/.schema/.mps files, and the container writer serializes it. Neither converter touches chunking, schemas, or the archive framing itself.
3. World vs prefab is METADATA ONLY. A prefab is an ordinary .brz whose Meta holds Prefab.json instead of World.json and no Screenshot.jpg; World/0 is identical (SAVE_FORMATS.md, Prefabs). `World::make_prefab()` performs the switch and computes the paste pivots and grid offset (see prefab-reverse-engineering.md, Metadata).
   - heightmap2brz: builds a world, then if --prefab was passed, post-processes the finished world with its own make_prefab fix-up (src/main.rs: "A prefab bundle and a world bundle differ in their metadata only... The code thus changes the completed world and does not send this option to each generator"). Its fix-up (src/prefab.rs `make_prefab`) calls the crate's make_prefab, then REWRITES the bounds the way the game writes them: bounds centered on zero with whole-number half extents, and addedGlobalGridOffset moving the bricks into that box, with an odd span getting its extra unit at the top so the bottom stays level with the lowest bricks. The doc comment explains why: the crate's version centers on the brick positions, an odd span yields a half-unit center (their example: 58.5), and a prefab in that shape placed on flat ground makes the game delete the lowest bricks. Bounds are computed from ORIENTED brick extents (direction and rotation applied), because brdb's Brick::local_bounds ignores them and a ramp turned 90 degrees would get wrong extents.
   - obj2brz: always a prefab. `configure_world` (brdb_support.rs) calls world.make_prefab() on every output, with the comment "Newer BRDB versions require generated prefabs to carry Prefab.json". Its .brz files are meant to be dropped in the Prefabs folder and spawned from the prefab browser, even though the tool's help calls them saves.
4. Per-tool metadata habits (also the fingerprints in the reverse-engineering section below):
   - heightmap2brz (src/util.rs `bricks_to_save`, src/main.rs): World::new, add_bricks, bundle description set to "Save generated from heightmap file" plus the brick count; bundle name defaults to the output file's stem; the save's Screenshot.jpg is the COLORMAP image re-encoded (resized, Lanczos3, or Nearest when square-pixel scaling applies), and the same image becomes Thumbnail.png at 1024x1024 with the map centered on transparency. Before writing, it counts the chunks the bricks span and REFUSES to write a save over the game's 100,000-chunk load limit (src/util.rs `check_chunk_limit`, MAX_SAVE_CHUNKS). Write dispatch is by output extension: .brz via to_brz_vec, .brdb via write_brdb (src/util.rs `write_world`).
   - obj2brz (brdb_support.rs): bundle name = save name, authors = the configured owner (default owner name "obj2brz", default owner UUID d66c4ad5-59fc-4a9b-80b8-08dedc25bff9), description "Converted with obj2brz"; screenshot = the tool's bundled icon (crates/obj2brz/res/obj_icon.png) re-encoded as JPEG 85, NOT a render of the model. configure_world inserts the owner at index 1 (index 0 is Brickadia's public owner), stamps every brick and grid entity with owner_index 1 and the chosen material_intensity and collision flags, then make_prefab() and register_used_components(). BRZ writing uses zstd level 6 ("near the size of level 14, but dramatically faster on large voxel imports", write_world). With --split-by-material or multi-chunk rampify, bricks go onto frozen grid entities via world.add_brick_grid instead of the main grid.

## The other shared method: baking an existing prefab (PREFAB_IMPORT.md)

Separate from generating bricks, the knowledgebase documents how a converter REUSES a prefab built in game, which is the method bls2brz uses for its door assemblies (PREFAB_IMPORT.md, from bls2brz/src/prefabs.rs). Two ways to use a prefab: reference it (embed the .brz at Prefabs/Uploads/<HASH>.brz, named by its uppercase-hex BLAKE3, and point a prefab-spawner component at it via a bundle_path_ref property; covered by SAVE_FORMATS.md) or bake it (parse it into a template and emit its bricks into the target world). The baking method, in order (all from PREFAB_IMPORT.md):

1. Parse once at startup into a position-independent PrefabTemplate: main bricks relative to the bounding-box center, sub-grids in grid-local coordinates, wires with endpoints as brick references (not indices), joints, and a per-prefab angle_offset. Template bricks store no color, material, or owner; those come from each instance's style.
2. Parse order matters: enumerate sub-grid ENTITIES first (wires and joints reference grids by persistent index); add back Position::CHUNK_HALF (1024 units) to sub-grid brick positions, because the writer subtracted it; walk component instances and their data structs in lockstep, advancing the struct iterator only for types that have a struct; store every asset reference by (type, name), never by per-world index; resolve wire endpoints LAST, after every brick has its template index; re-center main bricks on the bounding-box center (basic B_ bricks contribute only their center, since their extents are not in the save, so a mostly-basic prefab's anchor drifts toward its procedural bricks).
3. Rotation composition about world Z: positions rotate (x, y) -> (-y, x) per quarter turn. Orientations compose by facing: facing +Z, rotation increases, direction fixed; facing -Z, rotation DEcreases (the brick is flipped); facing sideways, direction cycles X+ -> Y+ -> X- -> Y- and rotation is fixed. angle_offset (extra quarter turns from the builder's unknown in-game orientation) cannot be derived from the file; it is calibrated by stamping at angle 0 in game.
4. Instantiation order: re-register external assets into the target world and record their new indices; reserve brick and entity IDs BEFORE emitting (wires and joints reference IDs); emit main bricks with rotated positions and composed orientations; emit sub-grids through their joint transform, rotating the joint's relative offset INTO the joint frame for the entity transform but passing the UNROTATED relative transform to register_joint_link or the joint double-rotates; then wires; then joints; then register_used_components().
5. Coordinate conventions for direct brick mapping (bls2brz/src/lib.rs via PREFAB_IMPORT.md): source X and Y are swapped, 1 Blockland stud = 20 Brickadia units, per-brick offsets are rotated by the brick's angle before being added, and rotation is carried as a u8 0..=3 plus a Direction through the whole pipeline, converted to the Rotation enum only at final brick construction.

## Using them

### heightmap2brz

Get it: releases or the web build from the repo page (README: "Download from here or visit heightmap.brickadia.dev"). Build from source with Rust: `just build`, or `cargo build` for the CLI; `cargo run --bin heightmap_gui --features gui` for the GUI (README, Compiling).

Invocation shape: `heightmap <input files> [flags] -o out.brz` (README, Usage). The mode flags pick the pipeline; everything else tunes it. Core invocations, verbatim from the README:

- Terrain: `heightmap heightmap.png -c colormap.png -s 4 -v 20 --tile -o map.brz`
- Stacked heightmaps: `heightmap example_maps/stacked_1.png example_maps/stacked_2.png example_maps/stacked_3.png --tile`
- Micro-wedge terrain: `heightmap heightmap.png -c colormap.png --terrain -v 4 -o terrain.brz`
- Rampify: `heightmap heightmap.png -c colormap.png --rampify -v 8 -o rampified.brz`
- Wedge terraces: `heightmap heightmap.png -c colormap.png --wedge -v 4 -o wedged.brz`
- Two-pass stitched map: `heightmap map.png -c near.png --wedge -s 1 --stitch -o near.brz` and `heightmap map.png -c far.png --wedge -s 8 --stitch -o far.brz`
- Image mosaic: `heightmap picture.png -i -o picture.brz` (the -i pattern from the README's Modes table and text-mode example `heightmap picture.png -i --text --font orbitron -o picture.brz`)
- Any of the above plus `--prefab` writes a prefab bundle instead of a world (README).

Flag reference (README Usage block, plus src/main.rs help text where the README is silent):

| Flag | Does |
| --- | --- |
| `-o, --output <file>` | Output save, .brz or .brdb, default ./out.brz. The extension chooses the container (src/util.rs write_world). |
| `-c, --colormap <file>` | Colormap image (PNG/JPG). Must match the heightmap's dimensions. Defaults to the heightmap itself. |
| `-s, --size <n>` | Studs per pixel, default 1 (half extent n*5 units; n micro units with --micro). |
| `-v, --vertical <n>` | Vertical scale: world units per shade of grey, default 1. Under --terrain rounded up to even; under --rampify/--wedge rounded to whole plates. |
| `--tile / --smooth / --micro / --stud` | Flat-top brick asset: PB_DefaultTile / PB_DefaultSmoothTile / PB_DefaultMicroBrick / PB_DefaultStudded (default PB_DefaultBrick). |
| `--greedy` | Greedy bitmask meshing instead of the quadtree optimizer. |
| `--terrain` | Micro-wedge smooth surface (Pipeline 1 step 6). |
| `--rampify` | Wrapperup rampifier surface. |
| `--wedge` | Terraced wedge terrain. |
| `--prefab` | Write a prefab bundle, not a world. |
| `--cull` | Drop height-0 and fully transparent pixels; dropped pixels are holes. |
| `--stitch` | Drop the same pixels as a mask; terrain continues under them. Use instead of --cull, never both (src/main.rs). |
| `--snap` | Snap brick heights to the brick grid (rounds z and thickness up to multiples of 4, tile_grid.rs). |
| `--glow` | GLOW material at 0 intensity. |
| `--nocollide` | Disable brick collision. |
| `--hdmap` | Input is an RGB-encoded high-detail heightmap. |
| `--lrgb` | Deprecated, ignored; colors are never converted. |
| `-i, --img` | Image mode (Pipeline 2). |
| `--text` | TextDisplay glyph mode (out of scope here; README Text rendering section lists its font/glyph/material flags). |
| `--audio-mode`, `--anim-mode`, `--midi` | Speaker/video/MIDI modes (out of scope; README). |

Input requirements and limits:

- Heightmap and colormap: PNG or JPG (src/main.rs dispatches on extension; anything else is refused). Same dimensions required.
- Stacked heightmaps must all share dimensions.
- A save spanning more than 100,000 chunks is refused before writing, because the game will not finish loading it (src/util.rs MAX_SAVE_CHUNKS and check_chunk_limit).
- A pixel wider than 1000 units (--size over 100 studs, or over 500 micro units) is warned about: the game can refuse bricks that size (src/util.rs MAX_BRICK_HALF_EXTENT, brick_limit_text).
- One TextDisplay component holds at most 32,767 characters (README, text mode only).

Web build (heightmap.brickadia.dev): the same GUI compiled to WebAssembly with Trunk and served from the repo's index.html (README: "There is also a WebAssembly build of the GUI (audio, video and MIDI modes run in the browser); it is served with trunk from index.html"). The GUI's surface controls are the same options as the CLI: the README names the GUI's Brick Type row entries (Smooth Terrain, Rampify, Wedge Terrain) and the Keep Shape toggle (the --stitch choice) that appears once wedge or rampify is selected. The page itself is a WASM app and could not be read as text for this study, so the web UI's exact layout beyond what the README names is UNDETERMINED; the option SET is the CLI's, since both front-ends build the same GenOptions (src/main.rs and src/gui share the library; the GUI is a feature of the same crate).

### obj2brz

Get it: releases from the repo; build with `cargo build --release` (everything), `-p obj2brz-cli` for the CLI, `-p obj2brz-gui` for the desktop/browser GUI (README, Building). FBX input works on desktop/CLI only.

Invocation (crates/obj2brz-cli/src/main.rs, the HELP text is the source):

```
obj2brz model.obj -o builds -n my_save --scale 2 --simplify
obj2brz model.obj --material hologram --no-player-collision
```

| Flag | Does |
| --- | --- |
| `<input-model>` | OBJ, STL, glTF/GLB, or FBX file (required). |
| `-o, --output-dir <DIR>` | Output directory, default `.` |
| `-n, --name <NAME>` | Save name, default the input file stem. Must be a filename, not a path (convert.rs settings_error). |
| `-f, --format <FMT>` | brz or brdb, default brz. |
| `--bricktype <TYPE>` | micro (default), default, or tiles. Micro = PB_DefaultMicroBrick, default = PB_DefaultBrick, tiles = PB_DefaultTile (simplify.rs create_brick). |
| `--material <MAT>` | plastic (default), glass, glow, metallic, hologram, ghost; applied to the whole export. |
| `--material-intensity <N>` | 0-10, default 5. |
| `--no-player-collision`, `--no-physics-collision` | Turn off those collision channels on generated bricks. |
| `--scale <F>` | Overall scale multiplier, default 1.0; must be positive and finite. At scale 1, 1 model unit = 1 stud (README). |
| `--brick-scale <N>` | Microbrick size multiplier, default 1: one voxel becomes a microbrick of size-count N per side. |
| `--simplify` | Lossy merging (boxes may span colors; brick color is the box average). |
| `--merge <ALGO>` | squarish (default) or greedy: which box packer (convert.rs MergeAlgorithm). |
| `--posterize` | Flatten each texture to its detected palette before voxelizing (Step 1). |
| `--rampify` | Fit default ramps/wedges from the voxel octree. `--rampify-terrain` smooths only upward faces; `--no-corner-ramps` disables corner ramps. |
| `--grid-mesh` | Experimental per-face micro-wedge mode; `--wedge-thickness <F>` in studs, default 0.2, valid range 0.2 to 13,107 (convert.rs settings_error). |
| `--split-by-material` | One frozen grid per OBJ material; `--grid-offset <X> <Y> <Z>` spaces the grids apart (multiplied by material index, convert.rs). |
| `--owner-id <UUID>`, `--owner-name <NAME>` | Owner stamped into the bundle and onto every brick. |
| `--skip-textures` | Ignore textures, use flat material colors. Required to proceed when texture files are missing (CLI refuses otherwise). |
| `-q, --quiet` | Suppress progress output. |

Input requirements and limits:

- The model must contain triangle geometry; an OBJ with no triangles is an error (convert.rs).
- OBJ textures are resolved relative to the model file; missing textures abort unless --skip-textures (CLI main.rs).
- Box merging caps at max_merge 500 size counts per brick (convert.rs octree_to_save_data); the game-side brick size ceiling is the binding limit, same 500 half-extent as heightmap2brz.
- Grid-mesh mode can create up to two dynamic grids per source triangle in the worst case; the README advises starting with small models and checking rendering, collision, and seams in game.

## Recreating them

What the brdb crate already provides, so a recreation does NOT start from zero (SAVE_FORMATS.md Part 5; brdb docs via prefab-reverse-engineering.md): the entire file layer. World construction (bricks, grids, entities, components, wires as Rust structs), global registry building, SoA chunking, schema generation, GlobalData, owners, prefab embedding and make_prefab, and both container writers (write_brz / write_brdb) plus full readers. Both real tools are thin-to-moderate logic on top of this crate; heightmap2brz additionally vendors nothing of the format, and obj2brz tracks the crate from upstream (its README: "The BRDB writer is tracked from upstream brickadia-community/brdb"). A recreation in Rust gets all of this by depending on the crate; brs-js offers the same World API in TypeScript.

### Minimal heightmap2brz (flat-top modes)

Trivial parts:
- Image loading and the two sampling functions: height = red channel (sum for stacked, RGBA big-endian for hdmap), color = the pixel verbatim. About 40 lines in the original (src/map.rs).
- Scale bookkeeping and the emission formula (primer above).
- Packaging: World::new, add_bricks, description, write (src/util.rs bricks_to_save + write_world is under 70 lines). The screenshot/thumbnail embedding is optional garnish.

Moderate parts:
- The quadtree plus line optimizer. Conceptually simple (merge equal (height, color) neighbors, squares first, then lines), and the original is one 690-line file, but the shell-thickness rule (brick hangs from its top to one step below its lowest neighbor) and the 250-count stacking are easy to get subtly wrong.
- The greedy optimizer. The algorithm is textbook greedy meshing; the original's contribution is doing it on u128 bitmasks per (height, color) plane, which is an optimization, not a requirement. A HashSet-of-pixels version recreates the output shape at lower speed.

Hard parts:
- The sloped surfaces. --terrain's fit is a calibrated search over 19 candidate assemblies per cell with measured game geometry (the corner tables in terrain.rs came from comparing a GLB export against the same save read back through brdb). Recreating the ASSET GEOMETRY KNOWLEDGE is the work, not the search loop. --wedge's erosion and seeded cuts, and --rampify (which is Wrapperup's separate rampifier design), are each their own research project. A minimal recreation should ship Blocks mode only and treat the three sloped modes as later additions.
- The prefab bounds fix-up (src/prefab.rs): small code, but it encodes a game behavior (odd-span prefabs losing their bottom row) that was only discoverable by testing in game.

### Minimal obj2brz

Trivial parts:
- Packaging (brdb_support.rs world_from_save_data + configure_world + write_world): metadata, owner stamping, make_prefab, one write call.
- Brick emission once boxes exist: create_brick is about 100 lines including all options.

Moderate parts:
- Model loading: OBJ via an existing parser (tobj in the original), STL/glTF/FBX loaders are separate small modules. Texture handling: one image per material, solid-color fallback.
- The greedy packer: seed, grow Z then Y then X, clear, repeat. A page of code.

Hard parts:
- Voxelization done well. The original uses an octree with triangle-box intersection tests and only samples texture color at leaf level, resolving multiple samples per voxel with alpha weighting. A naive recreation (rasterize every triangle into a dense 3D grid) works for small models and falls over on memory for large ones; the octree is what makes it scale. The triangle-box test itself (src/intersect.rs) is the classic separating-axis test, well documented elsewhere, but it must be right or voxels silently appear and vanish.
- The color pipeline: barycentric UV interpolation at the triangle-voxel intersection point (not the voxel center) is what makes textures land cleanly; posterize (NeuQuant plus Oklab complete-linkage merging) is an optional quality feature that can be dropped from a minimal version at the cost of more, smaller bricks.
- The squarish packer: the boundary-distance BFS plus shortest-side growth is the quality differentiator over plain greedy; recreating greedy first and squarish second is the sane order.
- Rampify and grid-mesh are research-grade extras (grid-mesh emits per-face wedges on frozen grids and validates its own output by re-reading the .brz, brdb_support.rs validate_grid_mesh_brz). Out of scope for a minimal recreation.

### Minimal img2brz (image mode)

This is the easiest recreation of the three: it is Pipeline 1 with a constant height function. Sampling (pixel = color, verbatim), tile merging by equal color, emission at one z, packaging. The only real decision is the merge strategy, and even an unmerged one-brick-per-pixel version is correct, just heavy. The deprecated img2brs adds nothing needed: its format is dead, and the current tool's image mode supersedes it (prefab-reverse-engineering.md).

## Reverse engineering them and their outputs

Reading a generated .brz back uses the standard read path (SAVE_FORMATS.md Part 5, Reading): open with the brdb crate or brs-js, read Meta JSON for identity, then GlobalData, then per-chunk SoA. What to look at, and what it tells you:

### Fingerprints: which tool made this file

heightmap2brz:
- Bundle description is exactly "Save generated from heightmap file" followed by a line with the brick count (src/util.rs bricks_to_save). No other tool writes this.
- Screenshot.jpg is a picture OF THE SOURCE MAP (the colormap), not of a 3D build; Thumbnail.png is the same image centered on transparency at 1024x1024. A world whose preview is a flat top-down image is a heightmap2brz tell (src/main.rs, src/util.rs save_screenshot/save_thumbnail).
- Every brick is procedural with ONE asset (PB_DefaultBrick, PB_DefaultTile, PB_DefaultSmoothTile, PB_DefaultMicroBrick, or PB_DefaultStudded) in the Blocks modes; --terrain files mix exactly the six micro assets listed in Pipeline 1 step 6; --wedge files contain PB_DefaultSideWedge. Materials are uniformly PLASTIC (or uniformly GLOW at intensity 0 with --glow). owner_index is None on every brick. No components, no wires, no entities (except the audio/video/MIDI modes, which are dense with wired speaker/display bricks and are a separate study).
- Brick size counters cluster on multiples of the pixel size, and positions sit on the regular pixel grid offset by -(width*size, height*size): the build is centered on the origin (generate.rs, tile_grid.rs offset computation).

obj2brz:
- Bundle description "Converted with obj2brz" (or "Converted with obj2brz (split by material)"), author name "obj2brz" by default, and the default owner UUID d66c4ad5-59fc-4a9b-80b8-08dedc25bff9 is in the owner table (convert.rs defaults; brdb_support.rs configure_world). A custom --owner-name/--owner-id replaces these, so their ABSENCE proves nothing, but their presence is conclusive.
- Screenshot.jpg is the obj2brz icon (a bundled PNG re-encoded as JPEG), identical across all its outputs, never a render of the model (brdb_support.rs obj_preview_jpg via convert.rs).
- The file is a PREFAB (Meta/Prefab.json present) even when it looks like a world, because configure_world always calls make_prefab.
- Every brick has owner_index 1 (index 0 is the public owner), identical material and material_intensity across the whole file, rotation Deg0 / direction ZPositive on every brick, and one of PB_DefaultMicroBrick / PB_DefaultTile / PB_DefaultBrick. With --split-by-material, the bricks live on frozen grid entities instead of the main grid.
- Grid-mesh outputs are unmistakable: exactly one main-grid brick (an invisible, non-colliding micro brick anchor) and many frozen grids holding PB_DefaultMicroWedge bricks; the bundle description even reports the source face count and endpoint error statistics (brdb_support.rs grid_mesh_world).

Wirescript (for contrast): a compiled .brz full of 1x1 gate bricks (B_1x1_Gate_* assets) with wire-graph components and a dense wire chunk; neither converter above ever emits wires in the modes studied here. bls2brz outputs carry baked prefab assemblies (in-game-built door prefabs with servo components and joints, per PREFAB_IMPORT.md); detailed bls2brz fingerprints are UNDETERMINED (its source was not read for this study).

### What a generated file reveals about the tool's internals

- Merge strategy is visible in the size distribution. Quadtree output has square-ish footprints at power-of-two pixel multiples with line-extended rectangles mixed in; greedy output has maximal rectangles per (height, color) plane and the tell-tale one-step slab thickness; squarish output (obj2brz) has blocky boxes with few long strips, while its greedy mode leaves long single-voxel strips along Morton order. You can usually name the packer from a histogram of BrickSizes alone.
- The shell construction is measurable: in heightmap2brz output, a column's lowest brick bottom sits one step below its lowest neighbor's top, never at the ground, unless a neighbor is height 0. In obj2brz output the model is one voxel thick everywhere; interior voxels simply do not exist. Both facts read straight off the decoded SoA.
- Quantization leaks parameters: the greatest common divisor of brick heights recovers heightmap2brz's --vertical; the pixel pitch recovers --size; obj2brz's voxel pitch recovers the scale and brick type (5/5/2 vs brick_scale cubes), and its Y-stretch tells you the output was NOT microbricks (the 2.5 factor is baked into the voxel proportions before emission).
- Posterize leaves a signature in obj2brz output: the distinct color count per original texture region collapses to a small palette whose values are real texture colors (dominant members), not averages; lossy simplify instead produces colors that appear nowhere in the source texture (box averages). Checking brick colors against the source texture distinguishes the two paths.
- Metadata leaks workflow: heightmap2brz's bundle name is the output filename stem, so the file often carries the render's working name; obj2brz's owner fields carry whatever the user passed to --owner-name, defaulting to the tool's own identity.

## UNDETERMINED items

- src/opt/rampify.rs and src/opt/wedge.rs internals (fitting order, erosion rules, cut seeding) in heightmap2brz: described at README/CLI-help level only, not read line by line.
- obj2brz src/rampify.rs fitting internals and src/grid_mesh.rs grouping/fitting internals: described from README, CLI help, and brdb_support.rs only.
- Whether obj2brz's Y/Z swap mirrors any given source model in practice: no negation appears in the emission code read (voxelize.rs, simplify.rs), but loader-specific axis handling in stl.rs, fbx.rs, and gltf_support.rs was not read.
- The heightmap web build's exact on-screen layout: the page is a WASM application and returned no readable text; its option set is established from the shared crate and README, its layout is not.
- bls2brz output fingerprints beyond the PREFAB_IMPORT.md description.
- The exact semantics of heightmap2brz's base offset (base_height() - 5) beyond its uniform application in both emission paths: the code applies it, no comment explains the -5.

## Sources

- heightmap2brz: github.com/brickadia-community/heightmap2brz - README.md; src/map.rs; src/util.rs; src/main.rs; src/prefab.rs; src/opt/generate.rs; src/opt/tile_grid.rs; src/opt/greedy.rs; src/opt/terrain.rs (all read at master, Dec 17, 2026).
- obj2brz: github.com/Kmschr/obj2brz - README.md; crates/obj2brz/src/convert.rs; src/voxelize.rs; src/simplify.rs; src/brdb_support.rs; crates/obj2brz-cli/src/main.rs (all read at master, Dec 17, 2026).
- Knowledgebase: github.com/brickadia-community/knowledgebase - PREFAB_IMPORT.md and SAVE_FORMATS.md (read in full, Dec 17, 2026).
- Companion file: prefab-reverse-engineering.md (formats, container, SoA layouts, write/read paths).
