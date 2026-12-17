---
name: brickadia-prefab-reverse-engineering
description: Dissect, decode, map, and verify Brickadia prefab and world save files (.brz and .brdb, legacy .brs), and generate new ones with the community libraries. Use when Sean hands over a .brz/.brdb/.brs file to inspect or explain, asks how a prefab is put together, wants a build converted or generated as a save file, or when any work needs the serialized (brdb) naming layer behind our wire documentation.
---

# Brickadia Prefab Reverse Engineering

Full research behind this skill: `~/workspace/research_notes/brickadia-big-brain-docs/prefab-reverse-engineering.md`. Read it before deep work. This skill is the working summary.

## When to use

- Sean provides a .brz, .brdb, or .brs file and wants to know what is inside it: bricks, components, wires, entities, metadata.
- Sean wants a prefab explained brick by brick, or compared against our documentation's catalog/Wirescript/serialized layers.
- Sean wants a save generated or converted (image, heightmap, model, or code to .brz; .brs upgraded to .brz).
- Any task that touches serialized brick or component names (B_/PB_ assets, BrickComponentType_*, port names like RER_Input).

## Format priority

.brz is the current distribution/prefab format. .brdb is the current live world format. .brs is DEPRECATED: the game dropped it in EA3. Treat .brs as legacy input only; convert with brs2brz, never generate new .brs for current use.

## The mental model

.brz and .brdb are the same virtual filesystem in two containers:

- .brdb = SQLite database, versioned, mutable, with revision history and soft deletes.
- .brz = custom binary archive, read-only snapshot of the same tree.

The tree:

```
Meta/     Bundle.json, World.json (world) or Prefab.json (prefab), Thumbnail.png, Screenshot.jpg
World/0/  GlobalData.{schema,mps}, Owners.{schema,mps},
          Bricks/Grids/{grid_id}/ ChunkIndex.mps, Chunks/, Components/, Wires/  ({x}_{y}_{z}.mps)
          Entities/...
Prefabs/Uploads/<HASH>.brz   embedded prefabs, only when prefab spawners exist
```

Grid 1 is the main grid. Higher grids are dynamic grids owned by entities (vehicles, microchip interiors). A prefab is just a .brz whose Meta has Prefab.json instead of World.json.

Everything inside is MessagePack payloads (.mps) decoded by sibling schema files (.schema). Values are written back to back with no field names or separators; the schema in the file is the only authority for decoding that file. Chunk data is columnar (Structure of Arrays): one parallel array per brick field, joined by index.

GlobalData is the registry. Chunk data stores only indices into it: brick asset names, material names, component type names, component data struct names, component wire port names, and external asset references as (type, name) pairs. Nothing meaningful decodes without GlobalData first.

## Facts the skill must teach

### Container (.brz)

- Header: "BRZ" magic, u8 version (only 0 valid), u8 index compression (0 none, 1 zstd), i32 LE index sizes, 32-byte BLAKE3 hash of the decompressed index. 42 bytes after the magic.
- Index is parallel arrays: folders, files, blobs, each with names, parent IDs (-1 = root), and per-blob compression/size/hash.
- Blob offsets are NOT stored; compute them by accumulating sizes in order. One wrong size desyncs the rest of the file.
- Original container spec: Zeblote's BRZ gist, https://gist.github.com/Zeblote/0fc682b9df1a3e82942b613ab70d8a04

### Container (.brdb)

- SQLite with four tables: blobs, revisions, folders, files. Blobs are content-addressed (BLAKE3 of the UNCOMPRESSED content), zstd only when strictly smaller, write-once, deduplicated by the writer.
- No format version byte. Changes track game build numbers (example: CL13911 switched stored colors to sRGB).
- Deletion is a soft delete timestamp; rows are never removed. Never byte-compare .brdb files.

### Bricks

- Position: integer Unreal units, the brick's CENTER. 1 stud = 10 units; a 1x1 brick is 10 units wide. Examples space 1x1 bricks 10 units apart in X/Y; a ground 1x1 sits at z = 6.
- Chunks are 2048 units across, addressed by i16 triples; brick positions are i16 offsets from the chunk origin. Sub-grid bricks are stored shifted by CHUNK_HALF (1024); add it back for grid-local coordinates.
- Size: procedural bricks carry a {X, Y, Z} u16 triple. 1x1 = (5, 5, 6), 1x1F plate = (5, 5, 2). Stored size is PRE-rotation.
- Orientation: a (Direction, Rotation) pair. Direction 0 to 5 = X+, X-, Y+, Y-, Z+, Z- (the game's EBrickDirection). Rotation 0 to 3 = quarter turns about the facing axis. In .brs it packs into a 24-bit field as direction * 4 + rotation in the low bits; in brdb it is one u8 per brick (bit layout not documented in words; verify in the brdb crate source before hand-decoding).
- Color: RGB bytes are sRGB since CL13911; write what you want to see, no gamma conversion. The A byte is MATERIAL INTENSITY, not opacity. Valid range that loads is 0 to 10 despite the u8 field; opaque convention is 5 (0 kills glow).
- Collision is per-channel bitflags (Player channels, Weapon, Interaction, Physics, and per SAVE_FORMATS also Tool). Visibility is a bitflag. Material is an index into the global material list.
- Asset families: B_ = basic brick, size lives in game asset data and is NOT in the save. PB_ = procedural brick, size stored in the save. This is the hardest limit in the format: a save alone cannot tell you a basic brick's dimensions.

### Components

- Stored per chunk as type counters plus the brick index each instance sits on, then one typed data struct per instance appended after the SoA block, no separators.
- The struct type name comes from GlobalData's component_data_struct_names. The literal name "None" means marker-only: zero bytes follow. Advancing past it anyway desyncs every later component.
- Struct names: BrickComponentData_* for most components, BCSComponentVertex_* for most wire gates. Component type names: BrickComponentType_* or Component_* (example: Component_Internal_Rerouter, ports RER_Input / RER_Output).
- Joints ride in the component chunk: joint brick indices, entity references, relative offsets (Vector3f) and rotations (Quat4f). Microchips link host brick to inner grid entity there too.

### Wires

- A wire is a pair of parallel-array entries in the TARGET brick's chunk: source port and target port, each {brick index in chunk, component type index, port index}. Remote sources add grid persistent index and chunk index.
- Component type and port indices resolve through GlobalData's component_type_names and component_wire_port_names. Port names at this layer are the serialized names from our documentation (bInputA, RER_Input, and so on).
- Check the chunk index's num_wires before reading; a missing wire chunk is an error, not an empty list.

### Entities

- Per chunk: type counters, persistent indices, owner indices, locations (Vector3f), rotations (Quat4f), physics locked/sleeping bitflags, velocities, exactly 8 colors per entity, then appended per-entity data structs, same two-phase pattern as components.

### Prefabs inside saves

- A prefab-spawner component embeds its prefab byte-identically at Prefabs/Uploads/<HASH>.brz, where <HASH> is the uppercase-hex BLAKE3 of the embedded file's bytes. Any other filename crashes the game on load. The component references it with a bundle_path_ref string property. Prefabs can nest.

### Metadata

- Meta/Bundle.json: bundle fields, description, authors (prefab form: [{iD, name}] plus color as 0 to 1 floats).
- Meta/Prefab.json: marks a prefab and carries paste pivots and grid offset. Round-trip it verbatim when converting a clipboard prefab.
- Owners table: Owners.{schema,mps}; bricks and entities point into it by index.

### Legacy .brs in one paragraph

Bit-packed custom format: "BRS" magic, u16 version, zlib sections for two headers, bricks, and (v8+) components, plus a preview image (v8+). Brick fields are table-indexed fixed-width bit fields, so headers must decode before bricks. Versions run 1 to 13; brickadia-rs reads all, writes 10. Components are one flat stringly-typed table with Unreal type names. Full detail in the research file; reach for it only when a legacy file shows up.

## Workflow: dissecting a prefab or world file

1. **Identify.** Check magic bytes: "BRZ" = archive, SQLite header = .brdb, "BRS" = legacy. Note file size and where Sean got the file.
2. **Open with a library, never by hand.** Rust: the brdb crate (Brdb::open / Brz::open, then into_reader). JS: brs-js WorldReader. Use brs-js for quick scripts; use the Rust crate when brdb's docs describe behavior brs-js might lag on. For .brs: brickadia-rs or brs-js.
3. **Read Meta first.** Bundle.json and World.json/Prefab.json give identity, description, authors. Report those before brick data.
4. **Load GlobalData.** Dump the registries: basic and procedural brick asset names, materials, component types and struct names, wire port names, external assets. Every later number resolves through these.
5. **Walk grids and chunks.** Read each grid's chunk index; note per-chunk brick/component/wire counts. Decode brick SoA chunks and join the parallel arrays by index. Convert chunk-relative positions to world positions (chunk origin + relative offset; add CHUNK_HALF back for sub-grid bricks). Resolve each brick's asset name, size (procedural only), orientation pair, color, material, collision and visibility flags, owner.
6. **Attach components.** Walk component chunks with the two-iterator rule: advance the appended-struct iterator only for types whose struct name is not "None". Attach each instance to its brick by index and decode its fields through the schema.
7. **Resolve wires.** Read wire chunks, pair sources[i] with targets[i], resolve component type and port names through GlobalData, and express each wire as output port -> input port between named bricks.
8. **Read entities.** Locations, rotations, physics flags, and their data structs; note which entities own which dynamic grids, and microchip links.
9. **Map to our layers.** For each brick and gate found, give all three names where known: in-game display name (from in-game-catalog-455.md and ground truth notes), Wirescript name (review.md), serialized name (the file's layer). Say plainly when a mapping is not established. Never present a serialized name as a display name.
10. **Verify.** Cross-check counts against the chunk index (bricks, components, wires). If the file was modified or generated, round-trip it: read it back with a second implementation (brdb crate vs brs-js) or open it in BrickCartographer, and compare decoded content semantically, never byte-wise for .brdb or compressed .brz. The final test of any generated file is loading it in Sean's game; say so instead of claiming loadability from a clean parse alone.

## Workflow: generating a save

- Drive a library's World API (brdb crate or brs-js World): set meta, add bricks with components, add wire connections by (brick id, component type, port name), add entities/sub-grids, then call register_used_components() LAST (registering before wires fails with UnknownPort), then write .brz (distribution/prefab) or .brdb (editable world).
- For conversions, prefer the existing tools over new code: heightmap2brz (heightmaps, images, audio, video, MIDI; --prefab for prefab bundles), obj2brz (OBJ/STL/glTF/FBX), bls2brz (Blockland), brs2brz (.brs upgrade). See the tools table in the research file.
- For stamping an existing prefab into a generated world, follow the template method in the knowledgebase PREFAB_IMPORT.md: parse once, store asset refs by name, resolve wires last, re-center on the bounding box, calibrate angle_offset in game.

## Tools and where they live

| Tool | Where | Use |
| --- | --- | --- |
| brdb crate (Rust) | https://github.com/brickadia-community/brdb , docs in repo docs/format/, API at docs.rs/brdb | Authoritative reader/writer for .brdb/.brz; the format reference |
| brs-js (JS/TS) | https://npm.io/package/brs-js (`npm install brs-js`) | Same job from JavaScript; generated BRICK_ASSETS and COMPONENTS name catalogs |
| Knowledgebase | https://github.com/brickadia-community/knowledgebase | SAVE_FORMATS.md, PREFAB_IMPORT.md, WIRING_AND_WIRESCRIPT.md: the engineering notes distilled from the tools |
| Zeblote's gists | BRZ gist https://gist.github.com/Zeblote/0fc682b9df1a3e82942b613ab70d8a04 ; msgpack-schema gist linked from the brdb repo README | Original specs. Necessary but not sufficient: the game writes extensions the draft spec does not describe |
| heightmap2brz | https://github.com/brickadia-community/heightmap2brz , web build heightmap.brickadia.dev | Terrain/image/audio/video/MIDI to .brz/.brdb |
| obj2brz | https://github.com/Kmschr/obj2brz | 3D models to .brz/.brdb |
| bls2brz | https://bls2brz.kmschr.com | Blockland .bls to .brz; its source is the prefab-template reference |
| brs2brz | https://brs2brz.kmschr.com | Legacy .brs to .brz upgrade |
| BrickCartographer | linked from https://brickadia.dev/ | Independent viewer for .brs/.brdb/.brz; good verification stop |
| brickadia-rs (Rust) | https://crates.io/crates/brickadia | Legacy .brs only |
| Community hub | https://brickadia.dev/ and https://github.com/brickadia-community | Full tool and library listing |

## Cautions

- Back up any save before a tool writes to it. The brdb crate's own README warns it can generate invalid files and modify worlds in ways that are not easily recoverable.
- Never hand-edit .mps payloads or .brz blob tables without the schema and GlobalData in hand; indices are per-world and asset references are integer indices, not strings.
- Never insert into basic_brick_asset_names; append only. Reordering it invalidates every procedural brick reference in the world.
- Material intensity above 10 makes the game reject the save. Colors are sRGB since CL13911; do not gamma-convert on write, and treat older tools' conversion code as legacy.
- An embedded prefab under the wrong filename crashes the game on load; the BLAKE3 hash name is mandatory.
- A clean parse is not proof the game will load a file. Mark loadability UNVERIFIED until Sean loads it in game, the same standard as the rest of our Brickadia documentation.
- Keep the naming layers separate in everything you report: display, Wirescript, serialized. A serialized name is never evidence of a display name.
- EA3-era saves use the older schema generation (array-form schemas, no types table, some different encodings and renamed names). If a file predates the wire/component rewrite, read brdb's older-versions doc before decoding.
