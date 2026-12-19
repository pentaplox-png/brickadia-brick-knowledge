# Brickadia.dev Tools Census + Community Guides Sweep

Date: Dec 18, 2026 (checked the evening of Dec 18, ET; live crawls Dec 19, 2026, 00:43-00:51 UTC). Ordered by Sean on the Dec 18, 2026 voice call, before the BRZ viewer space rework (paused for this sweep).

Scope, per Sean's three corrections on that call: (1) Brickadia-native tools and guides for the CURRENT format (.brz/.brdb) only; converters from other games and legacy .brs material are out of scope beyond one-line notes. (2) Nothing server-sided beyond one-line notes; the center of gravity is building, wiring, and logic. (3) BrickCartographer's rendering mode to be verified from its own site/docs, because Sean believed it is top-down 2D, not true 3D.

Method: every in-scope tool verified against its own site, repo, or docs by a dedicated pass; existing lab records (wirescript-site-census.md, ecosystem-audit.md, prefab-reverse-engineering.md) checked against the live sources rather than redone. Currency verdicts are explicit per item. Gaps caused by fetcher rate limits (HTTP 429, a hard stop) are named where they occurred; nothing below rests on a page that failed to load unless it says so.

Companion corrections applied the same day: prefab-reverse-engineering.md (BrickCartographer, brs.world, obj2brz, heightmap2brz entries), wirescript-site-census.md section G (Wirescript corrections), ~/workspace/brickadia-lab/NOTES-FOR-FUTURE-BUNGO.md (durable findings section).

---

## HEADLINE: the true-3D .brz viewer hunt

Sean's end goal for the paused viewer project: adopt an existing true-3D viewer if one exists; build one only if none does.

**Verdict: a true orbitable 3D .brz viewer ALREADY EXISTS. Building from scratch is not the only route.** Three candidates verified from their own sites/repos:

1. **danteori/brick-viewer** - https://github.com/danteori/brick-viewer (MIT, created Oct 9, 2026, 243 commits, no tagged releases). Browser viewer AND editor for .brz; full build also opens .brdb worlds with revision history. Its own words: "the viewer starts in Explore, where clicks never touch bricks: left-drag or right-drag orbits, middle-drag or WASD pans (Shift is faster), scroll zooms toward the cursor." WebGL2, instanced, all 24 brick orientations applied in the shader. Closest match to the request as specified. Caveats: young and unreleased (run it yourself with npm; no live hosted URL could be verified), and its README admits "Brick shapes are approximated from public specs and screenshots."
2. **dlorp** - https://dlorp.kmschr.com/ (by Kmschr, the BrickCartographer/obj2brz author; NOT listed on brickadia.dev; no public source repo found). Downloadable single-file builds (Windows .exe 4.8 MB, Linux 1.5 MB), v0.1.0. Opens .brdb and .brz. "An orthographic Vulkan renderer for Brickadia saves... fly the camera around it, or press tab and look at it in first person." Orbit/tilt/zoom on the orbit camera; Tab drops into a perspective flycam. Handles a 9.5M-brick city in about two seconds per its site. Agent-relevant: takes screenshots with `--screenshot`, renders windowless with `--headless`, scriptable over stdin with `--control`. For Bungo self-review of builds this is arguably the best fit despite the orthographic main camera. Its own TODO list: lights/materials/shadows not done yet.
   - **Correction (Dec 18, 2026, evening, after the sweep):** dlorp v0.1.0 was run on our VM the same evening (headless, software Vulkan via lavapipe). It renders and its scripted `--control` camera works, but its decoder REJECTS current-format saves: 9 of 10 test files failed with the same msgpack decode error, including game-authored CL17210 files (Sean's car, the Catfox house, the Boombox) and brz-tool builds; the only pass was a trivial 1-brick file in an older save dialect. Verdict: not adoptable as-is; blocked on an upstream decoder fix. Full record: ~/workspace/brickadia-lab/brz-viewer-dev/dlorp-verification/VERDICT.md (rig preserved there; retesting a future release is a minutes-long job).
3. **Kmschr/brs_iso** - https://github.com/Kmschr/brs_iso (Bevy engine, created Jan 2024, no releases). Real 3D meshes, file dialog accepts brs/brdb/brz, and a view cube with click-to-snap camera views, but presents itself as "isometric-style" and its own goals list still includes "better camera movement." Third place: real 3D, orthographic-only camera. **(Entry corrected Dec 18, 2026, night, after the source study Sean approved: the file-dialog and viewcube claims are verified TRUE at source level; the earlier wording "azimuth rotation" must not be read as stepped rotation - Q/E and right-drag rotation are continuous, with no steps or detents anywhere in the camera code. The camera is in fact free in azimuth and in elevation 0-90; its real limitation is orthographic-only projection plus WASD panning in world axes rather than view axes. See the resolution addendum at the end of this census.)**

Checked and excluded: **brs.world** is genuinely 3D (three.js, PerspectiveCamera, pointer-lock free look, idle auto-orbit) but reads **.brs only** - no .brz/.brdb path in its code; the format EA3 removed. **brickadia-vr** does not load save files at all: it documents exporting a model from inside the game (`Bricks.ExportModel`) to glTF and importing it into an Unreal VR template. **BrickCartographer** is 2D (next section). The format libraries render nothing.

### BrickCartographer: Sean's belief VERIFIED, it is top-down 2D

- Identity: Kmschr/BrickCartographer ("Brickadia Save Mapping Tool using Web Assembly", GPL-3.0, created Apr 2020), community fork at brickadia-community/BrickCartographer. Listed on brickadia.dev as "View BRS, BRDB and BRZ maps." No live deployed site URL could be found in brickadia.dev's text, either README, or search results; not guessed.
- Its own copy: "a fan-made tool for mapping savefiles... It uses WebAssembly and WebGPU to allow for high performance rendering of large builds from a web browser." Its CLI "Renders a save to a PNG without a browser" (`brick-cartographer City.brz -o map.png --scale 1.0`, `--heightmap` = "color by height", `--rotation 30`).
- The code settles it: the render shader's vertex input is `position: vec2<f32>` under a `mat3x3` 2D transform, with output depth hard-coded to 0.0. The fork's render entry point is `render(size_x, size_y, pan_x, pan_y, scale, rotation)` - pan, zoom, in-plane rotation only. Z is used only as data: draw order (sort by top surface), occlusion culling (a brick hidden if its footprint is fully covered from above), and the heightmap mode, which colors the flat shapes grayscale by Z. Height becomes brightness, never elevation.
- Classification: pure 2D top-down map. Not 2.5D (no isometric projection), not orbitable 3D. **Sean is right.** The prefab-reverse-engineering.md entry has been corrected (it said "a viewer that parses all three formats" - true but materially incomplete, since "viewer" invites a 3D reading).

---

## PHASE 1 - brickadia.dev, tool by tool

The live site (fetched Dec 19, 2026, 00:43 UTC) lists: omegga, BrickCartographer, heightmap2brz, mc2brs, BrickadiaAutoPainter, palette, rbxl-brs, textured-voxelizer, brs.world, img2brs, brs2brz, wirescript, bls2brz, the Community Wiki, brickadia-vr, portforward, and under "BRDB and BRZ": brdb and brs-js; plus a "BRS only" library section. In-scope entries get full treatment below; out-of-scope entries get their one line in the closing table.

### brdb (Rust crate) - CURRENT, lab copy identical to live

- What: the reference read/write library for .brdb (SQLite, mutable, revisioned) and .brz (binary archive snapshot), plus the msgpack-schema payload layer. Two entry points: the high-level `World` builder and the `Brdb`/`Brz` container readers behind `BrFsReader`/`BrReader`. `world.write_brdb(path)` / `world.write_brz(path)`; pipeline `World::to_unsaved()` -> `UnsavedFs::to_pending()` -> container writer.
- Live status: docs.rs latest = **1.0.5**; GitHub HEAD **`05848e0`** (93 commits, no GitHub releases or tags, versioning is crates.io-only); repo last updated Nov 8, 2026.
- Currency verdict: **the lab's held copy (crate 1.0.5, HEAD 05848e0) is byte-identical to live. The project has not moved past our baseline; nothing in our record is outdated.** The "78 tests passing" figure is lab-only (no public page exposes a test count), consistent with the identical HEAD.
- Practice points reconfirmed from the crate docs: bricks carrying components require `world.register_used_components()` (or `register_all_components()`) before writing; .brdb picks each chunk's schema by revision timestamp while .brz uses one embedded schema; the crate itself warns it does not contain every in-game asset name.
- Gap: the exact crates.io publish date of 1.0.5 and the exact date of commit 05848e0 could not be verified from primary pages (lib.rs is stale for this crate); the docs/format/ file inventory was not re-listed this run (fetcher 429), which does not matter because the whole repo is at the cloned commit.

### brs-js (JS/TS library) - CURRENT

- What: "Read and write Brickadia save files (.brz, .brdb, .brs)" (MIT). Two writers targeting either current format: the `World` builder (`w.toBrz()` / `db.save(desc, w)`), which mirrors the Rust crate's `wrapper::World`, and `writeBrzLegacy`. Generated `COMPONENTS`/`BRICK_ASSETS` catalogs come from the brdb export. `makePrefab()` computes Meta/Prefab.json pivots/bounds; pair the `prefab` write option with `reader.prefabJson()` when round-tripping clipboard prefabs.
- Live status: npm **4.0.5**, published early-to-mid November 2026 (inspect.software's Nov 17, 2026 report already listed 4.0.5; Snyk consistent). Meshiest/brs-js HEAD `4aa56ee` (119 commits); the brickadia-community fork is at the identical HEAD and adds nothing.
- Currency verdict: **our record ("v4.0.5 published about Nov 2026") is verified correct and still current.**
- Practice points from its README: wires connect component ports by name and may cross grids/chunks (the writer emits remote wire rows automatically); .brdb access needs `better-sqlite3` (Node only); brick order round-trips per chunk, not global save order; `collision.tool` always reads true (not stored); palette indices resolve to [r,g,b] at write time; 64-bit fields outside JS safe-integer range decode as `{$bigint}` wrappers and round-trip losslessly. Its own README warns BRS is unsupported by the game since EA3.

### brickadia-community/knowledgebase - CURRENT, unchanged since Dec 17

- Live status: HEAD **`fc5da9a`**, 9 commits total, unchanged across the Dec 17 boundary (the same HEAD appears in crawls bracketing Dec 17). All seven tracked files present, plus CONSOLE_COMMANDS.md and README.md.
- Currency verdict: **no changes to any file since Dec 17, 2026; nothing in our record is outdated.** Caveat: GitHub file views as fetched do not expose per-file commit dates, and the tails of four long files were not re-read (fetcher 429 at the end of the pass); the verdict rests on HEAD equality.
- Practice-sharp points reconfirmed at HEAD (already our reference, restated because they bite): brick colors are stored in **sRGB since game build CL13911** - the old gamma-expansion conversion is now incorrect. Wires are stored in the **target's** chunk; registration order is add bricks -> add wires -> `register_used_components()` (registering early fails with UnknownPort). Prefab import: undo the sub-grid chunk shift (+ Position::CHUNK_HALF) or sub-grid bricks land 1024 units off; store asset references by name, not per-world index; resolve wire endpoints last. Brick merging: procedural half-extent cap 500 units/axis; quantise colors before greedy plane meshing. Micro-terrain: classify wall/fault cells from fitted altitudes, fit from below, verify by BRDB read-back. Triangle planes: a prefab of only triangle grids needs one invisible, collision-off main-grid anchor brick. Text decals: brick coordinates carry all placement (component Offset is sub-unit nudges only); negative coordinates are unreliable in brdb chunk encoding; default material Unlit for faithful colors.

### heightmap2brz - CURRENT at 0.21.1; brickadia.dev's listing badly understates it

- What: one Rust tool acting as heightmap2brz, img2brz, img2text, audio2brick, video2brick, and midi2brick, with a native GUI and a WebAssembly build. Modes: heightmap+colormap terrain (default); image to bricks (`-i`); image to TextDisplay glyph bricks (`--text`, one TextDisplay now holds up to 32,767 chars); audio to wired speaker clusters (bank = pitch-per-speaker ~79 speakers, voice = pitch-switching spectral peaks; default `--driver refs` loop-gate driver vs `--driver wires`); video to animated displays (brick or text mode, refs driver with keyframes+deltas; past ~20,000 gate-runs/tick frames drop in game); MIDI to event-based speaker worlds (shared-function playheads, ~4 gates/speaker vs ~16 wired).
- Terrain surfaces: `--terrain` micro-wedge terrain (shared vertex grid, best-fit wedge family per cell, fitted from below, ~0.7-2.5 bricks/pixel); `--rampify` full-size ramps/wedges (one plate of vertical resolution); `--wedge` terraced wedge terrain (cheapest, ~0.6-1.0 bricks/pixel). `--stitch` treats culled pixels as a mask for multi-pass maps; `--cull` treats them as holes; never both.
- Formats: in - PNG/JPG heightmaps (stackable, `--hdmap` RGB-encoded), colormaps, audio, video/GIF/WebP/APNG/frame sequences, subtitles, MIDI. Out - .brz or .brdb; `--prefab` writes a spawnable prefab bundle instead of a world.
- Live status: **latest release 0.21.1 "Prefab Thumbnails," Nov 13, 2026, also master HEAD** (28 releases). 0.21.0 (Oct 26, 2026) moved saves to the **brdb 1.0 format, loadable only on the updated game**; 0.21.1 embeds the source image as the prefab thumbnail.
- Currency verdict: **the lab's Dec 17 baseline (0.21.1, the 227-brick heightmap prefab run) is still the newest release; no upgrade action.** OUTDATED, flagged: brickadia.dev's own listing ("Builds saves from heightmaps and colormaps. Also works as img2brz and img2text") omits the audio, video, and MIDI modes, the terrain surfaces, `--prefab`, and .brdb output. The README's `--lrgb` flag is a deliberate fossil (deprecated, ignored; "colours are never converted now" since 0.16.0) - older guides citing sRGB/linear conversion flags are obsolete. Pre-0.21.0 output descriptions are format-stale. Minor: the CHANGELOG skips 0.17.x entirely and the 0.16.2 tag message reads "bump to 1.16.2"; do not cite a 0.17 release.
- Gap: the live web build at heightmap.brickadia.dev returns no extractable text (WebAssembly GUI), so its displayed version could not be verified.

### obj2brz - CURRENT at v1.2.0; our OBJ-only framing is outdated

- What: Kmschr's converter, "a5 adaptation of textured-voxelizer by Suficio," a Rust workspace (core lib, CLI, GUI that also compiles to WASM; web build at obj2brz.kmschr.com). The community knowledgebase names it the reference implementation for "3D model to bricks, via voxelization and box merging."
- Formats: in - **OBJ, STL, glTF/GLB, and FBX** (FBX desktop/CLI only, C-based ufbx parser; web build takes OBJ/STL/glTF). Out - **BRZ** (compact prefab) or **BRDB** (editable world), with prefab metadata and configured owner.
- Three conversion paths: (1) Voxel (default): voxelize with sampled texture/material color, box-merge; v1.2.0 made the **Squarish** merge the default (Greedy now the option) for fewer long seams on curved models, with perceptual texture posterization. (2) `--rampify`: ramps/wedges straight from the voxel octree, convex+concave corner ramps, terrain mode, chunked processing for oversized models. (3) `--grid-mesh` (experimental, new in v1.2.0): each source face becomes one or two thin procedural micro-wedges with one averaged color per face; it warns past 2,000 generated grids.
- Scale rule VERIFIED in the current README's own words: "**Scale 1 maps one model unit to one Brickadia stud**," with `--scale` as the multiplier. (The sentence sits in the grid-mesh paragraph; the GUI treats model scale as a shared setting. Noted as a wording-scope nuance, not a contradiction.)
- Live status: **v1.2.0, tagged Jul 26, 2026** (v1.1.0 Jul 15, 2026); repo active through mid-2026, quiet since, not archived.
- Currency verdict / OUTDATED, flagged: the repo's own tagline ("Voxelizes OBJ files...") and any of our notes calling it OBJ-only are stale - since v1.1.0 it is "no longer just OBJ." Oldest release notes referencing .brs output and the pre-1.0 prefab path describe BRS-era behavior. Pre-v1.2.0 merging guidance (greedy-only, rampify without corners) is superseded.
- Stated limitations worth planning around: STL arrives single-color white (no colors/UVs/materials in the format); the web build drops external textures (single-color output); glTF keeps texture+UVs only for primitives with an embedded base-color texture; brick counts explode at fine scales (a recorded example: 500k bricks at x1 vs 150k with microbricks at 2x); no hard brick-count or file-size cap is stated anywhere in the README.

### Wirescript - repo frozen since Oct 2026; two Dec 17 record claims now STALE

Full detail in wirescript-site-census.md section G (added with this sweep). Summary:

- The docs CHANGELOG page carries no dates and no version headings; its length today (2,181 lines) is identical to the Dec 17 scour's record, so the page most likely has not changed since Dec 17 - but its top (post-2.0.2) section contains substantive items the Dec 17 record missed, and two items that contradict it.
- **STALE claim 1:** the Dec 17 record (from the 1.0.0-era changelog section) says a `var`/`static var` cannot store an `any` (explicit `any` = compile error). Live text: a `var` of type `any` holds any kind of value, stored as a one-element `any[]` array read/written at index 0; `Map<K, any>` likewise. Limits remain (no `any` in buffer/record/tuple/enum payload - WS025; no ref on an `any` var - WS008).
- **STALE claim 2:** the Dec 17 record says BrickChanged/BrickRemoved lost their brick output in 1.0.0. Live text: they now bind `brick` AND `character`: `on BrickChanged(zone = z) -> (brick, character) { ... }`.
- **Sharpening with practice teeth:** `on Loaded() { ... }` runs once when the chip is placed or loaded; use it in place of `on ReadBrickGrid()`, **which the game no longer runs at load**. Any practice relying on ReadBrickGrid firing at load is stale.
- Likely Dec 17 misses (present live, absent from our record, undatable): targeted `entity.SendCustomEvent(...)` (reaches only the `isObject = true` receivers in that copy/grid); double delivery of a custom event in one tick runs both deliveries in full; `character.GetScale()`/`SetScale(scale)`; `arr.join(separator?)` / `JoinArray(a, sep?)`; `entity.SetVisibleTo(visibleTo?)`; `continue` in `for` bodies; `match` on int/float/bool/string with literal arms, ranges, string patterns and `${}` holes (WS123); WS119 (`@sliced` on nested loops warns); a Sweep defaults correction (the `detect*` flags and `ignoreOwningGrid` default ON); VS Code extension version 0.1.8 (from the docs changelog, not the Marketplace listing).
- Repo: **zero commits since Oct 17, 2026**; 0 releases, 0 tags; main still at CHANGELOG top version **2.0.2** - the lab baseline "GitHub main behind at 2.0.2" is still current. The docs site remains ahead of the public repo, consistent with the Dec 17 picture (the published toolchain is built from a source the repo does not reflect).
- EA4/Luau: the CHANGELOG contains **no mention of terrain at all**, and its simulator gate-coverage list has no terrain entries. A full-docs Luau search could not be completed (fetcher 429). Precise statement: no Wirescript-docs mention of terrain/Luau interaction was found in what could be checked; as far as the Wirescript docs are concerned, EA4's Luau terrain scripting is a separate system with no documented bridge.
- Unverified gaps (fetcher 429 hard stop, not source failures): the published SDK compiler version (baseline 2.6.1 - nothing contradicts it, but it could not be re-observed), the Playground's current panels/examples/SDK download (text fetch returns only the app shell in any case; enumerating it needs a live-browser pass), the Marketplace listing's own version/date, and the crate-level Cargo.toml version string.

### palette - DORMANT since 2021; format spec useful, contains NO default palette

- What: browser-only palette editor at palette.brickadia.dev (repo brickadia-community/palette, ISC, created Jan 2021). Build palettes as named groups (columns) of colors, eyedrop from pasted/dropped images, export. Site rule: "Brickadia will not load any palettes larger than 16x16" (max 16 groups x 16 colors).
- Formats: imports Brickadia preset `.bp`, Blockland colorSet.txt, JASC-PAL `.pal`, Paint.net palettes, GIMP `.gpl`, and its own preview PNGs. Main export is `.bp` only. A hidden secondary export (Shift+click the parrot preview) generates a preview save via brs-js in **BRS version 4** - dead format, EA3 removed BRS support, so that feature's output is outdated for the current game.
- The mapping that matters (from app.js, code-level): `.bp` is JSON `{formatVersion: '1', presetVersion: '1', type: 'ColorPalette', data: {description, groups: [{name, colors: [{r,g,b,a}]}]}}`; groups are palette columns, colors within a group are rows, and that (group, row) position is the palette index a brick/painter selection refers to. **The UI works in sRGB hex but `save()` converts every color sRGB -> linear RGB (standard sRGB EOTF) before writing the .bp, and forces a: 255; import converts back.** A .bp byte value is NOT the sRGB value on screen; never copy numbers across without the conversion. (Cross-check with the knowledgebase point above: saves store colors in sRGB since CL13911 while .bp files store linear - the two layers genuinely differ, and confusing them corrupts colors.)
- Live status: site still up (HTTP 200), but **last push Feb 9, 2021** - dormant, pre-EA code. The repo has no README content beyond the license; all usage docs live on the site.
- Practice verdict: **do NOT adopt it as a reference for the default palette's exact values - it contains none** (with no saved local data it starts with `groups: []`, empty; there is no bundled stock palette in the repo). DO adopt its format spec (JSON shape, 16x16 limit, group/row ordering, the conversion functions) as the primary-source reference for how palette files encode brick colors.

### BrickadiaAutoPainter - DORMANT since 2021; in-game screen automation, no files

- What: C#/WinForms robot (repo brickadia-community/BrickadiaAutoPainter; latest release v0.0.8, Mar 14, 2021; last push Apr 1, 2021; Windows only). It is **input automation in the live game**, not a file generator and not a server bot: it takes the Brickadia window handle and sends keyboard/mouse-wheel/cursor/click events.
- How: inputs are a `.bp` palette, an image, a brick width x height, and four screen corners captured by hovering. It resizes the image, maps each pixel to the closest palette color (sRGB or Oklab distance; .bp colors converted linear -> sRGB first), maps pixels to screen points through a perspective transform, then paints group by group (E cycles palette groups, wheel scrolls within a group, click paints) onto **bricks already placed** inside the captured on-screen quad. It produces **no .brs/.brz/.brdb file**, places no bricks, and needs the target surface visible and perspective-aligned on screen.
- Practice verdict: building-adjacent only. It independently confirms the .bp group/row -> painter E+wheel selection model and the linear->sRGB palette handling. Not useful for file-based prefab work.

### Out-of-scope one-liners (verified live, per Sean's scope corrections)

| Tool | One line |
| --- | --- |
| omegga | Live at omegga.brickadia.dev; "The number-one choice for server management, plugins and automation." Server tooling - out of scope beyond this line. |
| portforward | Live at portforward.brickadia.dev; troubleshooting port forwarding for Brickadia servers (core fact: forward UDP 7777). Server topic - one line. |
| brs2brz | Site live (brs2brz.kmschr.com); converts BRS saves to BRZ without opening the game. Legacy converter - out of scope beyond this line. |
| bls2brz | Site live (bls2brz.kmschr.com); converts Blockland saves (BLS) to BRZ. (brickadia.dev lists it as "bls2brz," not "bls2br.") Legacy converter - one line. |
| img2brs | Site live (banhathome.com/img2brs); legacy BRS image-to-save converter; org repo exists, not archived, last pushed Jun 2020. The current-format equivalent is heightmap2brz's image mode. |
| mc2brs | Org repo exists, not archived, last pushed Jul 5, 2026; converts Minecraft worlds to BRS saves. Out of scope per Sean's Dec 18 clarification. |
| rbxl-brs | Org repo exists, labelled "Archived" on brickadia.dev; converts Roblox saves (RBXLX) to BRS. Out of scope. |
| textured-voxelizer | Exists in the org (spelled "texturized-voxelizer" on the org page); voxelizes OBJ models into BRS saves. Superseded for the current format by obj2brz. |
| BRS-only libraries | brs-java (Java), brickadia-rs (Rust), brs-py (Python), brs-cpp (C++), brs-cr (Crystal) - all listed/linked under "BRS only" on brickadia.dev and the org page; spot-checks confirmed brickadia-rs, brs-py, brs-cr exist and are not archived (API rate limit prevented individual re-verification of brs-java and brs-cpp this run). Legacy only. |
| brickadia-vr | Not a save viewer: documents exporting a model from inside the game (`Bricks.ExportModel`) to glTF for an Unreal Engine VR template. See the hunt section. |

Also noted on the live site and relevant to EA4: brickadia.dev's own banner states "Brickadia EA3 removed support for the BRS format. To load BRS saves, switch Brickadia to its `archive-ea2` branch on Steam, or upgrade them to BRZ with brs2brz" - the site's framing is current on the format question even where individual tool listings (heightmap2brz) are understated.

---

## PHASE 2 - brickadia-community.github.io

### The surface, enumerated

The org root https://brickadia-community.github.io/ could not be reached (fetch failed, no HTTP status), and the org has no `brickadia-community.github.io` repo among its 18 public repos, so no org landing site appears to exist. Four live sites:

| Site | URL | What it is |
| --- | --- | --- |
| Community Wiki | https://brickadia-community.github.io/communitywiki/ | MkDocs-Material wiki, 10 content pages total |
| Palette Editor | https://brickadia-community.github.io/palette/ | The same palette tool as Phase 1 (also served at palette.brickadia.dev) |
| Port Forwarding Guide | https://brickadia-community.github.io/portforward/ | One-page server-hosting troubleshooting guide |
| Omegga docs | https://brickadia-community.github.io/omegga/ | Mirror of the Omegga book at omegga.brickadia.dev; server/admin only, one line per Sean's weighting |

Confirmed 404 (do not exist) on this domain: /knowledgebase/, /brickadia-vr/, /mods/, /brdb/.

### The Community Wiki: 10 pages, exactly ONE building guide, ZERO wiring/logic guides

Plainly: the deep building/wiring/logic material this phase expected to find here does not exist on this domain. The wiki's pages are: Home; FAQ (server/admin); Dedicated Servers (server/admin); **Basics of Vehicles** (the only gameplay/building guide); Windows, Linux, and Omegga Linux server setup guides; About; Contributing; Privacy Policy. The nav and the source repo's full docs tree (brickadia-community/communitywiki, commit aeb9aaf) were both checked - there are no unlisted pages.

**Basics of Vehicles - deep read.** Teaches a minimal drivable car from six brick types (5x10f Plate; Bearing, Wheel Joint, Off-Road A wheels; Seat; Wheel Engine): place the plate floating (hold Alt for midair build), Selector Wand (G) -> click plate -> U to make it a physics object, Manipulator-drag it up and right-click to freeze it while building, Bearings on the two REAR corners, Wheel Joints on the FRONT with arrows pointing DOWN, wheels on all four, Wheel Engine at the rear with arrow pointing toward the FRONT, Seat at the front, unfreeze so the body drops, wire with the Connector tool. **Currency verdict: CURRENT for Early Access, no stale claims found.** Its wiring matches the official EA vehicle tutorial (Brickadia's Aug 1, 2025 tutorial video: Seat <- Engine "Player Input", Engine "Control - Drive & Steer" -> wheel joints). It is a bare-minimum tutorial: no tuning values beyond a closing note, nothing on aircraft, suspension, or logic.

**Other pages' verdicts:** the FAQ's world handling is current-format (worlds are .brdb, loaded with `BR.World.Load "worldname"`; no .brs references anywhere in the wiki). The Palette Editor here is the 2021 tool from Phase 1 - LEGACY, its preset export unverified against the current game. The Port Forwarding Guide is mixed: the load-bearing fact (forward UDP 7777) is current, but it carries pre-EA packaging (the "brickadia-win64-shipping" inbound-rule name, Hamachi warnings). The wiki's own About page disclaims accuracy ("makes no guarantee of validity or accuracy") and licenses content CC BY-NC-SA 4.0.

### Outdated information on this domain, explicit

1. **The org's own project list is built around the dead .brs format.** github.com/brickadia-community lists as current tools mc2brs ("converts Minecraft savefiles to BRS files"), img2brs, "texturized-voxelizer... into BRS files," rbxl-brs (archived), and a whole "BRS Only Libraries" section - while the same page carries the correction: "Brickadia EA3 removed support for the BRS format. Use the `archive-ea2` branch or the brs2brz tool to upgrade BRS files to BRZ." (The org page's rbxl-brs description even reverses direction vs the repo's own description; either way it is .brs-era and dead for EA3.)
2. **Palette Editor (2021)** presents its downloadable preset as a working Brickadia palette import with no EA-era qualification; repo untouched since Feb 2021. Stale-by-age; do not trust its output without an in-game import test.
3. **Port Forwarding Guide legacy markers** (quoted in the verdict above): dated packaging around a still-current port fact.
4. **Explicitly cleared:** the vehicle guide and the wiki FAQ contain no pre-EA3 format references, no renamed gates, no removed features. No "Timer vs Stopwatch" style issue exists anywhere on this domain, because the domain has no logic content at all.

### Phase 2 bottom line

This domain is a near-dead end for the engineering knowledge base: one good, current, minimal vehicle tutorial, one legacy palette tool, and server/hosting material. Wiring, logic gates, microchips, and text/decal knowledge live elsewhere (the Wirescript docs surface, the knowledgebase, and the brdb catalogs - all Phase 1 / earlier passes).

---

## What changes our engineering practice

1. **The viewer project has an adopt-first answer.** danteori/brick-viewer (browser, orbit/pan/zoom, .brz + .brdb, also an editor) and dlorp (finished binary, headless `--screenshot`/`--control`, ideal for automated self-review) both exist and are verified. BrickCartographer cannot do the job (2D top-down only). Sean's build-only-if-none-exists condition is not met; evaluate adopting one of these before building.
   - **Superseded (Dec 18, 2026, evening):** Sean decided the same evening to build our own interactive viewer/simulator tool for full creative freedom, informed by a reverse-engineering sweep of these tools; dlorp also failed verification (see the correction at its entry above). Adopt-first is closed; brick-viewer and dlorp remain references, not the plan.
2. **Wirescript load behavior changed:** `on Loaded()` is the load trigger; `ReadBrickGrid()` no longer runs at load. Any chip design or test relying on ReadBrickGrid firing at placement/load must be re-based on Loaded.
3. **Wirescript `any` is storable now** (var/static var/Map values, one-element `any[]` backing) - designs that avoided `any` storage on the old compile-error claim can be revisited. And BrickChanged/BrickRemoved bind `brick` and `character` again.
4. **New Wirescript surface worth using:** targeted `entity.SendCustomEvent`, `character.GetScale/SetScale`, `entity.SetVisibleTo`, `arr.join`/`JoinArray`, string-pattern `match` (WS123), `continue`. (From the live docs changelog top section; the Dec 17 record missed them, and they cannot be dated - treat as current docs state, not as news.)
5. **Vehicle guide cross-check (wiki, current):** the community's minimal car agrees with our proven template on the two-wire contract (Seat <- Engine Player Input; Engine Control-Drive & Steer -> front Wheel Joints) and adds three placement rules worth keeping next to our own: Wheel Joint arrows point DOWN, Wheel Engine at the rear with arrow toward the FRONT, and rear Bearings vs front Wheel Joints (steering) rather than four identical joints. Plus the freeze-in-air chassis workflow (physics-ify, Manipulator-freeze while building, unfreeze to drop) and the hidden-port workaround (temporarily detach front wheels to expose the joints' blue points). Track width/stance is a Wheel Joint setting via the Applicator, not a placement offset.
6. **Color discipline, two layers, both now primary-sourced:** save files store brick colors in sRGB (since CL13911; no gamma expansion), while .bp palette files store LINEAR RGB (the palette editor converts sRGB->linear on save). Keep the layers separate in any color tooling. The .bp JSON shape, 16x16 cap, and group=column/row ordering are the palette format reference; the palette tool itself holds no default palette values and its .brs preview export is dead-format.
7. **Generators stay as baselined, with sharper defaults:** heightmap2brz remains 0.21.1 (no upgrade), but note its output is brdb 1.0-format since 0.21.0 (updated game only); default terrain work to `--terrain` or `--wedge`, `--stitch` for multi-pass maps, `--prefab` for repeatable spawns. obj2brz is multi-format at v1.2.0 (no OBJ pre-conversion for STL/glTF; STL arrives white; desktop build for textures); default merging is Squarish, not Greedy; `--grid-mesh` only on small models with the 2,000-grid warning watched. Scale planning: 1 model unit = 1 stud at `--scale 1`, verified.
8. **No library action:** brdb 1.0.5 @ 05848e0 and brs-js 4.0.5 are still the live state of the art; the knowledgebase has not moved since Dec 17. Our held copies are current.

## Corrections flagged for review.md / open-items.md

Checked both files for viewer/cartographer items: **neither file mentions BrickCartographer or a 3D viewer, so no correction is owed in either.** The Wirescript stale claims (items 2-3 under Wirescript above) live in wirescript-deep-scour.md's record of the docs; they are corrected by the dated addendum at wirescript-site-census.md section G rather than by editing review.md, whose settled items they do not appear to touch. If a future open item is opened for the viewer project, this census's hunt section is its evidence base.

## Gaps, plainly

- Fetcher rate limits (429) cut: the Wirescript Playground and VS Code Marketplace pages, the brdb docs/README file view, the tails of four knowledgebase files, part of the GitHub API one-line checks (brs-java/brs-cpp archived status not individually re-verified), and a full-docs Luau search. Each is named at its item above.
- BrickCartographer has no findable live site URL; its verification rests on both repos' READMEs and source, which is stronger evidence than a landing page would be.
- The github.io root itself failed to load; "no org landing site" rests on that failure plus the absence of an org-site repo among the 18 verified public repos.
- danteori/brick-viewer's live hosted URL (its README says `npm run site` produces what GitHub Pages serves) could not be verified; dlorp has no public source repo, so its verification rests on its own site copy and downloads page.

---

## Addendum (Dec 18, 2026, night, reverse-engineering pass)

The brs_iso claims in the viewer hunt above (file dialog accepts brs/brdb/brz, azimuth-step rotation, viewcube camera presets) are **UNVERIFIED and should not be repeated as fact**. A dedicated study read the repo's README in full: none of those claims appear in it, and the local source clone was halted by an execution-risk check before any source file was read, so nothing at source level settles them. Verified from the README only: Bevy engine, isometric-style viewer, author's goals include "better camera movement" and "better mesh optimization (coverage + planar reduction)", controls include WASD/Q/E camera, arrow-key sunlight rotation, H = center of build volume, F2 screenshot, `/` console. The repo has **no LICENSE file** (study-only). Completing the source study needs Sean's explicit approval for the clone. Full record: ~/workspace/brickadia-lab/brz-viewer-dev/reverse-engineering/brs-iso-study.md and DOSSIER.md in the same folder.

---

## Resolution addendum (Dec 18, 2026, night, post-approval source study)

Sean approved the clone and plain-text source read on the Dec 18, 2026 voice call (~8:07 PM ET). The clone completed at HEAD `17fce2df8f6116b9be4db975a13a0eae969dfed0` (the same commit the addendum above was written against) and the full source was read; nothing was built or run. The three claims the addendum above flagged UNVERIFIED are now settled:

- **"file dialog accepts brs/brdb/brz": TRUE.** `src/main.rs` `ask_save_path` uses an rfd filter `["brs", "brdb", "brz"]`, and `load_save_data` dispatches all three formats by extension (.brs via the brickadia crate, .brdb/.brz via the brdb crate through a lossy adapter into legacy SaveData).
- **"viewcube camera presets": TRUE in substance.** `src/viewcube.rs` is a complete CAD-style view cube (chamfered cube, labelled faces, hover highlight) whose 26 clickable regions snap the camera via an explicit region-to-angles table. It appears nowhere in the README, which is why the README-only pass could not find it. There is no bottom view.
- **"azimuth rotation steps": FALSE.** `src/cam.rs` rotates the azimuth (`horizontal_angle`) continuously: Q/E at 20 deg/s while held (Shift multiplies speed by 10), right-drag at 0.1 deg/px. No step, snap, detent, or the word "azimuth" exists in the source. The claim appears to garble two real things: continuous azimuth rotation, and the view cube's discrete snap views.

Also settled by the same study: the camera is orthographic-only with free azimuth and elevation clamped 0-90 (less constrained than this census's "constrained camera" phrasing implied; the real camera weakness is world-axis WASD panning); mesh optimization in code is coverage culling without planar merging (the README goal's "better" is literal); and there is no LICENSE file anywhere in the tree (whole-tree verified, study-only confirmed). The hunt entry for brs_iso above has been corrected in place. Full record: ~/workspace/brickadia-lab/brz-viewer-dev/reverse-engineering/brs-iso-study.md (sections 9-10 carry the claim-by-claim verdict table) and DOSSIER.md section 4 in the same folder.
