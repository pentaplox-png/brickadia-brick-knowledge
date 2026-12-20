# Brickadia Prefab / Save Reverse Engineering - Research

Baseline: pre-EA4 CL18263. This research predates EA4; format and schema claims describe the pre-EA4 state unless a dated note says otherwise.

Researched Dec 17, 2026. Purpose: prep for a Muse skill on dissecting and building Brickadia prefab/save files (.brz, .brdb, legacy .brs).

Priority note (Sean's direction): .brz is the current format, .brs is deprecated (the game dropped .brs support in EA3). Everything below weights .brz/.brdb first. .brs material is legacy background. Every tool in the table is labelled CURRENT FORMAT or LEGACY.

Marking: **[V]** = verified from the cited source. **[I]** = inference drawn from sourced facts, not stated by any source. **[?]** = open question, listed again at the end.

## Best sources, one per format

| Format | Best source | Why |
| --- | --- | --- |
| .brz | Zeblote's BRZ gist (original spec, by a Brickadia developer) for the container; the `brdb` crate docs for everything inside it | The gist is the primary spec for the archive framing. The crate is the working reference implementation. |
| .brdb | `brdb` crate, `docs/format/` in brickadia-community/brdb, summarized by knowledgebase SAVE_FORMATS.md | Called "the authoritative format documentation" by the community knowledgebase. |
| .brs (legacy) | brickadia-rs (Rust crate `brickadia`, by voximity) plus its DeepWiki format page | Reads save versions up to 13, writes version 10. The official `brs` library only handles saves up to version 4. |
| All three, one document | brickadia-community/knowledgebase, SAVE_FORMATS.md | Written from the brdb crate docs and brickadia-rs source. The single best starting point. |
| All three, one library (JS) | brs-js (npm, v4.0.5) | Reads and writes .brz, .brdb, and .brs from JavaScript/TypeScript. Mirrors the Rust crate's World API. |

Key URLs:
- Knowledgebase: https://github.com/brickadia-community/knowledgebase (SAVE_FORMATS.md, PREFAB_IMPORT.md, WIRING_AND_WIRESCRIPT.md)
- brdb crate: https://github.com/brickadia-community/brdb (format docs under docs/format/, API docs at https://docs.rs/brdb/latest/brdb/)
- brs-js: https://npm.io/package/brs-js
- Zeblote's BRZ gist: https://gist.github.com/Zeblote/0fc682b9df1a3e82942b613ab70d8a04
- brickadia-rs: https://crates.io/crates/brickadia and https://deepwiki.com/brickadia-community/brickadia-rs/3-brs-file-format
- Community hub listing every tool: https://brickadia.dev/ and https://github.com/brickadia-community

## Tools table

### Current format (.brz / .brdb)

| Tool | Author | URL | Reads | Writes | What it reveals | Maintained |
| --- | --- | --- | --- | --- | --- | --- |
| brdb (Rust crate) | brickadia-community | https://github.com/brickadia-community/brdb | .brdb, .brz | .brdb, .brz | The whole current format: container, virtual filesystem, msgpack-schema payloads, SoA chunk layouts, wire encoding, prefab embedding rules. Docs in docs/format/ are the authoritative reference. CC0 licensed. | Yes. Created Jul 2025, repo updated Nov 2026. [V] |
| brs-js (JS/TS library) | brickadia-community (Meshiest lineage) | https://npm.io/package/brs-js | .brz, .brdb, .brs (all versions) | .brz, .brdb, .brs | A second full implementation of all three formats. Its generated BRICK_ASSETS and COMPONENTS catalogs are a machine-readable list of serialized brick and component names. World builder API mirrors the Rust crate. | Yes. v4.0.5 published about Nov 2026. [V] |
| heightmap2brz | Meshiest, now brickadia-community | https://github.com/brickadia-community/heightmap2brz , web build at heightmap.brickadia.dev | Heightmap/image PNG/JPG, colormaps, audio, video, MIDI | .brz or .brdb, world or prefab bundle (--prefab) | How terrain becomes bricks: stud size per pixel, vertical scale in units, micro-wedge terrain geometry, greedy box merging, TextDisplay glyph bricks, wired speaker clusters. Proves a generated save needs full component and wire emission, not just bricks. | Yes. 28 releases, active. Currency verified Dec 18, 2026: 0.21.1 (Nov 13, 2026) is still the latest release and master HEAD; since 0.21.0 its saves use the brdb 1.0 format (updated game only). [V] |
| obj2brz | Kmschr | https://github.com/Kmschr/obj2brz | OBJ, STL, glTF/GLB, FBX | .brz, .brdb | Voxelization plus box merging (Squarish merge is the v1.2.0 default, Greedy optional; procedural micro-wedges only via the experimental --grid-mesh path); scale rule "1 model unit = 1 Brickadia stud" (verified in the current README, Dec 18, 2026). Built on the brdb crate. Alpha 5 adaptation of Suficio's textured-voxelizer. Current version v1.2.0 (Jul 26, 2026); multi-format since v1.1.0, not OBJ-only. | Yes, recent README (crawled from a current repo page). [V] |
| bls2brz | Kmschr | Site https://bls2brz.kmschr.com , repo cited as bls2brz in brickadia-community knowledgebase sources | Blockland .bls | .brz | The prefab template system: parse a .brz once, stamp rotated instances. Source of the rotation composition rules and coordinate conventions in PREFAB_IMPORT.md. | Site live; repo is a knowledgebase reference implementation. [V] |
| brs2brz | Kmschr | https://brs2brz.kmschr.com | .brs (legacy) | .brz | Bridge tool: converts old saves to the current format without opening the game. Confirms .brs is a read-only legacy input now. | Site live, linked from brickadia.dev and the GitHub org. [V] |
| BrickCartographer | brickadia-community | Linked from https://brickadia.dev/ | .brs, .brdb, .brz | nothing (viewer) | A 2D TOP-DOWN MAP renderer for all three formats (corrected Dec 18, 2026, verified from both repos' source: XY footprints only, Z used for draw order, occlusion culling, and a height-as-grayscale mode; NOT a 3D viewer - see brickadia-dev-tools-census.md). Useful as an independent check that a file decodes. | Listed as current on brickadia.dev. [V] |
| Wirescript | brickadia-community | https://wirescript.brickadia.dev (covered in wirescript-deep-scour.md) | .ws source | .brz | Compiles code to gate bricks plus wires; its compiler output is a worked example of valid wire-graph emission via brdb. | Yes. [V] |
| Omegga | brickadia-community | https://github.com/brickadia-community (org listing) | Brickadia saves (server wrapper) | saves via the game server | Peripheral: server management and plugins. Not a format reference; listed for completeness. | Yes, updated Nov 2026. [V] |

### Legacy format (.brs only) - background only

| Tool | Author | URL | Notes |
| --- | --- | --- | --- |
| img2brs / img2brs.js | banhathome | Site https://banhathome.com/img2brs/ , repo https://github.com/banhathome/img2brs | Image to .brs website (Next.js rewrite, repo created Jul 2025). Targets the deprecated format. Sean's read is correct: treat as deprecated. The current-format equivalent is heightmap2brz's image mode (img2brz). [V] |
| brickadia-rs (crate `brickadia`) | voximity | https://crates.io/crates/brickadia , https://docs.rs/crate/brickadia/latest | .brs reader/writer, reads versions up to 13, writes version 10. The reference for the .brs bit-packed layout. [V] |
| brs (official library) | Brickadia team | via crates.io brickadia page | Officially supported .brs library, but only reads/writes saves up to version 4 per the brickadia-rs crate page. [V] |
| brs-java, brs-py, brs-cpp, brs-cr | brickadia-community | https://github.com/brickadia-community | .brs reader/writers in Java, Python, C++, Crystal. Legacy only. [V] |
| mc2brs | brickadia-community | https://github.com/brickadia-community | Minecraft worlds to .brs. Legacy output. [V] |
| rbxl-brs | brickadia-community | https://github.com/brickadia-community | Roblox RBXLX to .brs. Marked Archived on brickadia.dev. [V] |
| textured-voxelizer / obj2brs | Suficio | Linked from https://brickadia.dev/ | OBJ voxelizer writing .brs. Superseded by obj2brz for the current format. [V] |
| brs.world | community | Linked from https://brickadia.dev/ | Save preview website from the .brs era. Its preview is genuinely 3D (three.js, perspective camera, free look) but it reads .brs ONLY - no .brz/.brdb path (verified Dec 18, 2026; see brickadia-dev-tools-census.md). [V] |

Checked and excluded: **bricky** (maxencefaldor.github.io/bricky) is a Python LEGO model builder (LEGO part IDs, millimetre units). Name collision only; it does not touch Brickadia formats. [V]

## Format 1: .brz (current, distribution and prefabs)

Source: Zeblote's BRZ gist and knowledgebase SAVE_FORMATS.md Part 3.

**[V] Container.** A .brz is a custom binary archive holding the same virtual filesystem as a .brdb, frozen read-only:

```
"BRZ"                     3 bytes magic
version                   u8    (only 0 is valid)
index_compression         u8    (0 = none, 1 = zstd)
index_size_uncompressed   i32 LE
index_size_compressed     i32 LE
index_hash                [u8; 32]  BLAKE3 of the DECOMPRESSED index
<index data>
<blob data>
```

Header is 42 bytes after the magic; all integers little-endian.

**[V] Index.** Parallel arrays written in full, one after another: folder counts and parent IDs (-1 = root), folder name lengths (u16) and UTF-8 names, then the same for files plus file content IDs (-1 = empty file), then per-blob compression method (u8), uncompressed size (i32), compressed size (i32), and 32-byte BLAKE3 hash of the decompressed blob.

**[V] Blob offsets are not stored.** Each blob's byte range is computed by accumulating the stored sizes in order (compressed size when compressed, uncompressed size when not). One wrong size desyncs everything after it. This is the single most fragile point in the format.

**[V] Conversion.** .brdb to .brz loses nothing except revision history and soft-deleted entries. Both convert through an in-memory tree (BrPendingFs in the Rust crate).

## Format 2: .brdb (current, live world)

Source: knowledgebase SAVE_FORMATS.md Part 2 and brdb docs/format/.

**[V] Container.** A SQLite database holding a versioned virtual filesystem in four tables: `blobs` (content-addressed file content), `revisions` (write history: revision_id, description, created_at), `folders` and `files` (the directory tree; files point at blobs via content_id). Folders and files are soft-deleted (deleted_at timestamp), never removed. Current state is `WHERE deleted_at IS NULL`; state at time t uses created_at/deleted_at windows. Every valid .brdb has at least one revision, described "Initial Revision".

**[V] Blobs.** Content is zstd-compressed (compression 1) only when strictly smaller, else stored raw (0). The 32-byte hash is BLAKE3 of the UNCOMPRESSED content. Readers re-hash on every read and reject mismatches. Blobs are write-once and deduplicated by (size_uncompressed, hash), and deduplication is the writer's job, not a database constraint.

**[V] No format version byte.** .brdb evolves through the schema files stored beside the data; changes are tracked by game build number (for example CL13911, the build that switched stored brick colors to sRGB), not by a format version.

**[V] The virtual filesystem** (identical inside .brz):

```
Meta/
  Bundle.json
  World.json        (worlds)   or   Prefab.json   (prefabs)
  Screenshot.jpg    (optional, worlds only)
  Thumbnail.png     (optional)
World/0/
  GlobalData.{schema,mps}
  Owners.{schema,mps}
  Bricks/Grids/
    ChunkIndexShared.schema, ChunksShared.schema, WiresShared.schema, ComponentsShared.schema
    {grid_id}/
      ChunkIndex.mps
      Chunks/{x}_{y}_{z}.mps
      Components/{x}_{y}_{z}.mps
      Wires/{x}_{y}_{z}.mps
  Entities/
    ChunkIndex.{schema,mps}, Chunks/{x}_{y}_{z}.mps
Prefabs/Uploads/<HASH>.brz    (only when prefab spawners exist)
```

Grid 1 is always the main brick grid; higher grid IDs are dynamic grids owned by entities (vehicles, microchip interiors, jointed sub-assemblies). Root folder order Meta, World, Prefabs matters because it defines archive IDs in .brz. Chunk coordinates {x}_{y}_{z} are three i16 values; one chunk is 2048 world units across.

## The payload layer: msgpack-schema (.mps + .schema)

Source: SAVE_FORMATS.md Part 4 and brdb docs/format/msgpack-schema/overview.md and soa.md.

**[V] Every real data file is a .mps payload decoded by a sibling .schema.** The schema is a MessagePack structure holding an intern pool plus enums, variants, structs, and (in current "Latest" format) a `types` table for dynamic containers. EA3-era schemas use a 2 or 3 element array container ([enums, structs] or [enums, variants, structs]); current schemas use a map container and always write the 3-part form. Values are written back to back with no separators, no field names, no struct headers; order and types come entirely from the schema. Structs must appear after the structs they use.

**[V] Property kinds.** Type(T) = one typed value; Array(T) = msgpack array; FlatArray(T) = a msgpack bin blob of raw little-endian bytes with NO stored count (recover the count by dividing by the element size); Map(K,V) = msgpack map.

**[V] Primitives** are bool, u8 to u64, i8 to i64, f32, f64, str. **Asset references (`class`, `object`, `weak_object`) are an i64 index into the world's external asset reference table, never a string.** Negative means null. This is the fact that makes raw hex editing of component data useless without the global registry.

**[V] Variants** are tagged unions: a uint tag, then the payload of that member. The wire value variant (WireValue in current builds; WireGraphVariant in the knowledgebase's naming) is: Bool, i64, f64, LinearColor {R,G,B,A f32}, Vector {X,Y,Z f64}, Rotator {Pitch,Yaw,Roll f64}, Quat {X,Y,Z,W f64}, str, dynamic_enum, weak_object, BRSavedBrickRef, BRSavedComponentRef, WireGraphExec (no payload). Selectors are only meaningful against the schema that wrote them; a reader matches alternatives by type, not position. Arrays and maps of wire values are now dynamic_array / dynamic_map fields (for example BrickComponentData_ArrayVar.Value), not variants.

**[V] Deviations from Zeblote's draft spec that the game actually writes** (from the brdb docs): dynamic_enum (an enum value tagged with its types-table index), brick_handle and component_handle (inline BRSavedBrickRef / BRSavedComponentRef structs used as dynamic container elements), Bool/Str aliases, and several EA3 encodings that break the spec's rules. The draft spec alone is not enough to read current saves.

### Global data: the registry everything points into

Source: SAVE_FORMATS.md, "Global data".

**[V]** `World/0/GlobalData.{schema,mps}` is the world's registry. Chunk data refers to it by index only. Fields: entity_type_names, entity_data_class_names, basic_brick_asset_names, procedural_brick_asset_names, material_asset_names, component_type_names, component_data_struct_names (positional, parallel to component_type_names), component_wire_port_names, external_asset_references (a set of (type, name) pairs). external_asset_types is not serialized; it is rebuilt on load.

**[V] The procedural offset trap.** Procedural brick asset IDs on disk are offset by the count of basic brick assets: on-disk ID minus basic_brick_asset_names.len() indexes procedural_brick_asset_names. Inserting, removing, or reordering basic_brick_asset_names invalidates every procedural brick reference in every chunk. Append only.

### Brick chunk layout (Structure of Arrays)

Source: brdb docs/format/msgpack-schema/soa.md and SAVE_FORMATS.md, "Structure of Arrays".

**[V]** Chunk data is columnar: one array per field, all the same length. BRSavedBrickChunkSoA fields:

| Field | Type | Notes |
| --- | --- | --- |
| ProceduralBrickStartingIndex | u32 | Asset indices at or above this are procedural |
| BrickSizeCounters | array of {AssetIndex u32, NumSizes u32} | Run-length groups by asset AND size |
| BrickSizes | flat array of {X,Y,Z u16} | Per-group dimensions |
| BrickTypeIndices | flat u32 | Per-brick index into the global asset lists |
| OwnerIndices / OriginalOwnerIndices | flat u32 | Per-brick owner table indices |
| RelativePositions | flat array of {X,Y,Z i16} | Position relative to the chunk origin |
| Orientations | flat u8 | One orientation byte per brick (packing: see Translation model) |
| CollisionFlags_Player, _Player1..3, _Weapon, _Interaction, _Physics | bitflags | Seven per-channel collision bit vectors (plus a Tool channel named in SAVE_FORMATS; the SoA doc lists seven fields, SAVE_FORMATS says eight CollisionFlags_* arrays including Tool) **[?]** |
| VisibilityFlags | bitflags | One bit per brick |
| MaterialIndices | flat u8 | Index into the global material list |
| ColorsAndAlphas | flat array of {R,G,B,A u8} | A is material intensity, NOT opacity |
| bColorsAreLinear | bool | Current saves store sRGB (false); older saves stored linear |

**[V] Type counter pattern.** Same-type elements are stored consecutively and summarized as (type_index, count) run-length counters. Brick size counters group by asset and size together, so one asset in two sizes makes two counters.

**[V] Bitflags.** N booleans pack into ceil(N/8) bytes; test bit i with `flags[i/8] & (1 << (i & 7))`.

**[V] Color.** Since game build CL13911, stored brick colors are sRGB: write the bytes you want to see, no gamma conversion. SavedBrickColor.A is material intensity. The field is a u8 and brdb's own format notes describe 0 to 255, but the game rejects a save whose intensity exceeds 10 ("invalid material alpha, max is 10"). Opaque bricks conventionally use 5, because glow brightness rides on this field and 0 makes dead glow bricks. (All from SAVE_FORMATS.md, "Colour space" and "Traps".)

### Component chunk layout

Source: soa.md and SAVE_FORMATS.md, "Extra data after the SoA".

**[V]** BRSavedComponentChunkSoA holds ComponentTypeCounters ({TypeIndex, NumInstances}), ComponentBrickIndices (which brick each component instance sits on), and joint fields: JointBrickIndices, JointEntityReferences, JointInitialRelativeOffsets (Vector3f), JointInitialRelativeRotations (Quat4f). It also holds MicrochipBrickIndices and MicrochipBrickGridReferences, linking a microchip host brick to the inner grid entity it contains.

**[V] Two-phase serialization.** After the SoA block, one data struct per component instance is appended back to back, no separators or lengths. The struct type comes from global_data.component_data_struct_names[type_index]. If that name is the literal string "None", the component is marker-only and contributes ZERO bytes; a reader that advances anyway desyncs every component after it. Data structs are named BrickComponentData_* for most components and BCSComponentVertex_* for most wire-graph gates (example: BrickComponentType_Expr_LogicalAND maps to struct BCSComponentVertex_Expr_BoolBool_Bool; BrickComponentType_ArrayVar maps to BrickComponentData_ArrayVar). Several component types can share one struct.

**[V]** Entities work the same way: BRSavedEntityChunkSoA with TypeCounters, PersistentIndices, OwnerIndices, Locations (Vector3f), Rotations (Quat4f), physics locked/sleeping bitflags, LinearVelocities, AngularVelocities, and ColorsAndAlphas (always exactly 8 colors per entity), followed by appended per-entity data structs. Current builds dropped the EA3 weld fields (WeldParentFlags, WeldParentIndices).

### Wire chunk layout

Source: knowledgebase WIRING_AND_WIRESCRIPT.md Part 1 and soa.md.

**[V]** A wire connects an output port on one brick's component to an input port on another's. There is no wire entity. Wires live in `World/0/Bricks/Grids/{grid}/Wires/{x}_{y}_{z}.mps` as BRSavedWireChunkSoA: four parallel arrays (LocalWireSources, LocalWireTargets, RemoteWireSources, RemoteWireTargets) plus PendingPropagationFlags. Sources[i] connects to targets[i].

**[V]** Endpoint encoding: LocalWirePortSource and WirePortTarget are {BrickIndexInChunk u32, ComponentTypeIndex u16, PortIndex u16}. RemoteWirePortSource adds GridPersistentIndex u32 and ChunkIndex {X,Y,Z i16}. ComponentTypeIndex indexes global component_type_names; PortIndex indexes global component_wire_port_names, so the serialized port layer is exactly the name layer our documentation already tracks (for example RER_Input / RER_Output on Component_Internal_Rerouter).

**[V] Wires are stored in the TARGET's chunk.** A chunk's num_wires counts wires terminating there. Local vs remote is decided by whether source and target share grid and chunk; targets are always local to the storing chunk, which is why WirePortTarget has no grid or chunk field. Reading a wire chunk that does not exist is an error, not an empty result; check the chunk index counts first.

### Metadata

**[V]** Meta/Bundle.json carries bundle fields (brs-js writers accept bundle overrides including description; the prefab form serializes authors as [{iD, name}] objects and always includes color with float components 0 to 1). Meta/World.json marks a world; Meta/Prefab.json marks a prefab and, per brs-js, carries the paste pivots and grid offset so a prefab pastes like a native copied selection (the World builder's makePrefab() computes it from brick bounds). Meta/Thumbnail.png and Meta/Screenshot.jpg are the preview images. Owners.{schema,mps} holds the owner table that brick OwnerIndices point into. Sources: SAVE_FORMATS.md file tree and Prefabs section; brs-js README at https://npm.io/package/brs-js.

## Format 3: .brs (legacy, deprecated)

Source: SAVE_FORMATS.md Part 1 and the brickadia-rs DeepWiki page.

**[V] Status.** The game removed .brs support in EA3. Load old saves only via the Steam `archive-ea2` branch, or convert with brs2brz. Do not generate new .brs files for current use.

**[V] Layout.** Custom bit-packed format: 3-byte "BRS" magic, u16 LE version, i32 game_version (v8+), then zlib sections (header1, header2, bricks, and components in v8+), with a raw preview section in v8+. A zlib section is i32 uncompressed size, i32 compressed size, then bytes; compressed size 0 means stored raw. Brick data is a bitstream, not byte-aligned: table-indexed fields are read as fixed-width unsigned ints sized to the table's length, so bricks cannot be parsed before both headers are decoded. Each brick's fields are byte-aligned per brick per the DeepWiki summary of brickadia-rs.

**[V] Version history** (from brickadia-rs src/read.rs via SAVE_FORMATS.md): v1 baseline (map, author, description, brick count, color palette, bricks); v2 material name array (before that, materials were the hardcoded set BMC_Hologram, BMC_Plastic, BMC_Glow, BMC_Metallic, BMC_Glass); v3 brick owner table and per-brick owner_index; v4 save_time in header 1; v8 game_version field, host user, owner entries become (uuid, name, brick_count), preview section, components section; v9 physical material array, per-brick physical_index and 11-bit material_intensity, unique colors become 3-byte RGB; v10 per-channel collision (4 bits: player, weapon, interaction, tool); v13 owner display name. brickadia-rs reads up to 13 and writes 10.

**[V] Brick record, bitstream order:** asset_name_index (uint over the header 2 brick asset table); size flag bit (0 = no procedural size, 1 = three packed uints follow); position (3 packed signed ints); orientation (24-bit uint: direction = (o >> 2) % 6, rotation = o & 3); collision (4 bits in v10+, else 1 bit broadcast); visibility (1 bit); material_index; physical_index (v9+); material_intensity (11 bits, v9+, default 5); color (1 bit flag: inline color or palette index); owner_index (v3+).

**[V] Components in .brs** are a flat table, not per-brick: component name, version i32, an array of brick indices, an array of (property_name, property_type) pairs, then the property values for each brick in order. Property types are Unreal type names (Class, String, Boolean, Float, Color, Byte, Rotator per DeepWiki). This stringly-typed table is the ancestor of the typed brdb component structs. Known legacy component names include BCD_SpotLight, BCD_PointLight, BCD_ItemSpawn, BCD_Interact, BCD_AudioEmitter.

**[V]** brs-js's legacy Save Object also exposes a top-level wires array (source/target by component name, brick index, port name), but no source read for this research documents a wire section in the .brs binary itself, and SAVE_FORMATS.md scopes .brs as "bricks only" against brdb/brz's "whole world". Treat .brs wire storage as undocumented. **[?]**

## The translation model: build to data and back

### Coordinates and units

- **[V]** Positions and distances use Unreal units. A 1x1 brick is 10 units wide, so 1 stud = 10 units and 500 units = 50 studs. (Wirescript docs, Distance and Direction: https://wirescript.brickadia.dev/docs/learn/space/distance-and-direction.html)
- **[V]** Brick positions are integer triples and name the brick's CENTER. Library examples space 1x1 bricks 10 units apart in X/Y and place a ground-level 1x1 brick at z = 6. (brs-js and brickadia-rs examples)
- **[V]** Procedural brick size is a {X, Y, Z} u16 triple. A 1x1 brick is size (5, 5, 6) and a 1x1F plate is (5, 5, 2). **[I]** Reading those numbers against the 10-unit stud: X/Y size counts run at half the world-unit width (5 counts = 10 units, which is what allows half-stud offsets), while Z counts match world units directly (6 = full brick height, 2 = plate height). No source states this mapping in words; it is the only reading consistent with all three sourced numbers.
- **[V]** Chunks are 2048 units across, addressed by an i16 triple. Brick positions inside a chunk are i16 offsets relative to the chunk origin. Sub-grid (non-main grid) bricks are stored shifted by CHUNK_HALF (1024 units) and a reader must add it back to recover grid-local coordinates. (SAVE_FORMATS.md; PREFAB_IMPORT.md)
- **[V]** Z is up: dynamic grid entities are placed with a Vector3f location where Z is height (brs-js example: a frozen grid "floating at Z 40"). Entities and joints use full float transforms (Vector3f + Quat4f); only bricks use the discrete orientation pair.
- **[V]** Converter axis mappings are source-format specific, not Brickadia rules. Example: bls2brz swaps source X and Y and scales 1 Blockland stud = 20 Brickadia units; obj2brz maps 1 model unit = 1 stud. (PREFAB_IMPORT.md; obj2brz README)

### Orientation

- **[V]** A brick's orientation is a (Direction, Rotation) pair. Direction is the facing axis, an enum with six values in this order: 0 X Positive, 1 X Negative, 2 Y Positive, 3 Y Negative, 4 Z Positive, 5 Z Negative (the game's EBrickDirection, confirmed in the official Devlog #6 at https://brickadia.com/blog/devlog-6/ and in brs-js's save object spec). Rotation is 0 to 3, quarter turns (0, 90, 180, 270 degrees) about the facing axis.
- **[V]** In .brs the pair packs into a 24-bit uint: direction = (o >> 2) % 6, rotation = o & 3, i.e. the low bits hold direction * 4 + rotation. In .brdb/.brz the pair is one u8 per brick in the Orientations flat array. **[I]** The byte almost certainly carries the same direction * 4 + rotation packing (max value 23 fits, and the brdb wrapper exposes exactly Direction and Rotation fields), but no document read for this research states the byte's bit layout in words; verify against crates/brdb source before hand-decoding. **[?]**
- **[V]** Stored brick size is PRE-rotation. Rotating an assembly about world Z transforms positions with (x, y) -> (-y, x) per quarter turn, and transforms orientations by facing case: facing +Z, rotation increases and direction is fixed; facing -Z, rotation DEcreases (the brick is flipped); facing sideways, direction cycles X+ -> Y+ -> X- -> Y- and rotation is fixed. Getting any case wrong produces a prefab that looks right at angle 0 and wrong everywhere else. (PREFAB_IMPORT.md, from bls2brz source)
- **[V]** A prefab built in game carries an unknown builder orientation; converters fold in a per-prefab angle_offset constant of extra quarter turns. It cannot be derived from the file; it is calibrated by stamping at angle 0 in game and comparing.

### The three naming layers

Our documentation already tracks display names (in-game catalog), Wirescript names, and brdb serialized names as separate layers. The save layer pins the serialized layer down:

- **[V] Brick assets.** Serialized names are Unreal-style asset names. Two families: `B_` = basic bricks, whose dimensions live in the game's asset data and are NOT in the save (the legacy save object requires size [0,0,0] for B_ assets); `PB_` = procedural bricks, which carry their size triple in the save (size must NOT be [0,0,0]). Examples: PB_DefaultBrick (the default 1x1), PB_DefaultRamp, PB_DefaultSideWedge, B_2x2F_Round, B_1x1_Gate_Exec_PrefabSpawner. (brs-js README; SAVE_FORMATS.md; heightmap2brz README)
- **[V] Components.** Type names look like BrickComponentType_WireGraph_Exec_PrefabSpawner or Component_TextDisplay; data structs are BrickComponentData_* and BCSComponentVertex_*; the rerouter's serialized component is Component_Internal_Rerouter with ports RER_Input / RER_Output. Our review.md already holds these as the serialized layer (for example the Const gate, which exists at this layer with a Value variant output, default number 0.0, and has no placeable catalog brick).
- **[V] Gate helpers.** The brdb crate's assets::components::LogicGate enumerates serialized gate variants: BoolAnd, BoolOr, BoolXor, BoolNand, BoolNor, BoolNot, EdgeDetector; BitAnd/Or/Xor/Nand/Nor/Not, BitShiftLeft/Right; Add, Sub, Mul, Div, Mod, ModFloored, Ceil, Floor, Blend; Eq, Neq, Lt, Leq, Gt, Geq; Const. These are the brdb variant names our review.md flagged when model drafts misused them as brick names. (WIRING_AND_WIRESCRIPT.md)
- **[V]** Nothing in the save layer contains display names. Mapping serialized to display (for example B_1x1_Gate_Exec_PrefabSpawner to the catalog's Prefab Spawn gate) still requires the in-game catalog or ground truth reads, exactly as our documentation already treats it.

### How a build becomes a file (write path)

**[V]** Using the brdb crate's World API (brs-js mirrors it): create a World, set meta (bundle description etc.), push bricks (asset, position, color, plus rotation/direction, collision, visibility, material, material intensity, components), add wire connections by (brick id, component type, port name), add entities and sub-grids, register the used components, then write_brdb or write_brz. The pipeline chunks bricks into SoA form, builds the global registries, produces the virtual filesystem, and serializes the container. Registration order matters: add bricks with components, then wires, then call register_used_components(); registering first misses wire ports and the write fails with UnknownPort. (SAVE_FORMATS.md Part 5; WIRING_AND_WIRESCRIPT.md)

**[V] Minimal valid file.** The crate proves the floor: a World with default meta and a single default brick at (0, 0, 6) writes a valid .brdb and .brz. Structurally a valid .brz needs the 42-byte header and index, a Meta folder with Bundle.json and World.json (or Prefab.json), GlobalData schema and payload, and grid 1 chunk data, even if nearly empty. The middle of that sentence is **[I]**: the sources show the file tree and the one-brick example, but no source lists a formal minimum file set.

**[V] Prefabs.** A prefab is an ordinary .brz whose Meta holds Prefab.json instead of World.json and no Screenshot.jpg; World/0 is identical to a world's. When a brick carries a prefab-spawner component, the spawned prefab is embedded byte-identically at Prefabs/Uploads/<HASH>.brz, where <HASH> is the uppercase-hex BLAKE3 of the complete embedded file. The component points at it through a bundle_path_ref property (a plain root-relative string). Embedded prefabs can nest. (SAVE_FORMATS.md, Prefabs)

### How a file becomes a build again (read path)

**[V]** Open the container (Brdb::open / Brz::open, or brs-js WorldReader), read Meta JSON for identity, read GlobalData to build the name registries, then per grid: read the chunk index (it carries per-chunk counts of bricks, components, wires; check them before assuming a chunk is brick-only), decode each chunk's brick SoA and join the parallel arrays by position, decode components and attach their appended structs to bricks by index, decode wires and resolve endpoints through the registries, decode entities and their structs. Schema selection in .brdb is by revision: a chunk is decoded with the schema version live at the chunk's own created_at; .brz carries one schema per category. Payloads are deterministic: two conformant writers produce byte-identical .mps/.schema/.json content, and an uncompressed .brz is fully byte-comparable, but a compressed .brz is not (zstd output varies) and a .brdb never is (timestamps, SQLite layout). Compare semantically. (SAVE_FORMATS.md)

### Baking a prefab into another world

Source: PREFAB_IMPORT.md (from bls2brz source). **[V]** Parse once into a position-independent template, stamp many times:

1. Enumerate sub-grid entities FIRST; wires and joints reference grids by persistent index.
2. Add CHUNK_HALF back to sub-grid brick positions.
3. Walk component instances and their data structs in lockstep, advancing the struct iterator only for types that have a struct.
4. Store every asset reference by (type, name), never by index; indices are per-world. Resolve on read, re-register on write. Skipping this is the most common cause of a prefab that loads with silently wrong sounds or effects.
5. Resolve wire endpoints last, after every brick has its template index; endpoints on disk are (grid, chunk, brick index in chunk), meaningless outside the source archive.
6. Re-center main-grid bricks on the bounding-box center. Basic B_ bricks contribute only their center to the box, because their extents are not in the save; a mostly-basic prefab's anchor drifts toward its procedural bricks.
7. At instantiation: re-register external assets into the target world and record new indices, reserve brick and entity IDs before emitting (wires and joints reference IDs), emit main bricks with rotated positions and composed orientations, emit sub-grids through their joint transform (rotate the joint's relative offset INTO the joint frame for the entity transform, but pass the UNROTATED relative transform to register_joint_link, or the joint double-rotates), then wires, then joints, then register_used_components().

## Things tool source code proves that documents do not state

Per the knowledgebase, several sharp edges "were only discovered by loading a save and watching what the game did":

- **[V]** An embedded prefab stored under any filename other than its BLAKE3 hash crashes the game on load. The hash name is required, not conventional. (SAVE_FORMATS.md)
- **[V]** Material intensity above 10 is rejected by the game despite the u8 field and brdb's own notes saying 0 to 255. (SAVE_FORMATS.md)
- **[V]** Sub-grid bricks are stored shifted by half a chunk (1024 units); miss the correction and re-emitted sub-grids land 1024 units off. (PREFAB_IMPORT.md, from bls2brz source)
- **[V]** A prefab's angle_offset cannot be derived from its bytes; it is calibrated in game. (PREFAB_IMPORT.md)
- **[V]** Basic brick extents are not recoverable from a save at all; they live in game asset data. Any tool that needs a basic brick's size must carry its own asset table (brickadia-rs's util module does exactly this for .brs). (PREFAB_IMPORT.md; brickadia-rs docs)
- **[V]** brs-js reading normalization: in the legacy path, collision.tool always reads true because the current format does not store it. (brs-js README)
- **[V]** heightmap2brz's colormap gamma behavior changed across versions: SAVE_FORMATS.md (written earlier) says it still gamma-expands unless --lrgb is passed; the current README says --lrgb is "deprecated, ignored (colours are never converted now)". Both are cited so the discrepancy is visible; the current README describes the current tool. (SAVE_FORMATS.md; heightmap2brz README)
- **[V]** Registering components before adding wires fails with UnknownPort, because wire port names are collected from registered components; the working order is bricks, then wires, then register. (WIRING_AND_WIRESCRIPT.md)

## Open questions

1. **[?]** Exact bit layout of the brdb orientation u8. The BRS packing (direction * 4 + rotation in the low bits of a 24-bit field) is documented; the byte's layout is not stated in the brdb docs read here. Check crates/brdb source (orientation handling in the wrapper) before hand-decoding.
2. **[?]** Collision flag count discrepancy: soa.md lists 7 CollisionFlags_* fields (Player, Player1, Player2, Player3, Weapon, Interaction, Physics) while SAVE_FORMATS.md lists 8 (adding Tool). One of the two is stale, or Tool is stored elsewhere. Spot-check against a live CL18263 .brz chunk.
3. **[?]** Whether the .brs binary stores wires at all. brs-js's legacy object has a wires array; the documented .brs sections do not include one.
4. **[?]** The full field list of Meta/World.json and Meta/Prefab.json. Prefab.json is known to carry paste pivots and grid offset (brs-js), and Bundle.json carries description and authors; a complete Meta schema was not read.
5. **Resolved Dec 17, 2026:** EA3 vs Latest schema differences in detail (brdb docs/format/msgpack-schema/older-versions.md). The file was located but not read in full during this research; the site census read it in full the same day (wirescript-site-census.md sections B6 and D) and summarized its rename content there. EA3 saves predate the wire and component rewrite; names and some encodings differ.
6. **[?]** Partially resolved Dec 17, 2026: the enumerated catalog of serialized component type names was dumped the same day (wirescript-site-census.md section C, 398 verified entries, with the machine-readable lab extraction in components.json). Still open: a standalone enumerated catalog of serialized brick asset names (B_ / PB_) as its own list; section C gives bricks per component, not a brick-asset census. Machine-readable versions exist in brs-js's generated BRICK_ASSETS / COMPONENTS catalogs and the brdb crate's assets module.
7. **[?]** The migrations system (brdb docs mention migrations.json for upgrading older saves); located, not read.
8. **[?]** Minigame.bp and Environment.bp appear in the file tree as "reserved, not serialized" per SAVE_FORMATS.md; where minigame and environment data actually live in current saves was not pinned down.

## What we still cannot do

- Hand-write a valid .brz/.brdb from scratch without the brdb crate or brs-js doing the schema work. The msgpack-schema layer (interning, types table, schema selection, SoA chunking) is too interlocked to improvise safely; the realistic workflow is driving a library.
- Know a basic (B_) brick's physical dimensions from its save file. The data is not there.
- Recover a prefab's intended facing (angle_offset) or a basic-brick-accurate bounding box from the file alone.
- Byte-compare two .brdb files, or two compressed .brz files, to prove equivalence. Compare decoded content semantically instead.
- Map serialized names to in-game display names from save data alone. That mapping still needs the in-game catalog (in-game-catalog-455.md) and Sean's ground truth reads.
- Read a save whose schema generation we have not accounted for (EA3 vs Latest) with one fixed decoder; the schema files in the save itself are the authority.
- Verify any of this against the game itself from this desk. Every loadability claim above traces to community tools and docs, not to a Brickadia build we ran.

## Connection to our existing documentation

- review.md's serialized layer (Const gate from brdb logic source, Rerouter RER_Input / RER_Output from Component_Internal_Rerouter, BRDB variant names like BoolAnd and ModFloored that model drafts misused as brick names) is now backed by primary sources: WIRING_AND_WIRESCRIPT.md's LogicGate table and soa.md's struct naming. The three-layer rule stands: display name (catalog), Wirescript name, serialized name (this file's layer).
- report.md's settled item "Constant exists only at the brdb save-file layer, not as a placeable catalog brick" is confirmed by the LogicGate helper list, which includes Const as a gate variant the crate can emit.
- The music work (shuffle-build-prep.md, private workspace, not in public repo) touches this layer too: external asset references are (type, name) pairs in GlobalData, which is how a save points at game assets such as audio descriptors instead of embedding them.
