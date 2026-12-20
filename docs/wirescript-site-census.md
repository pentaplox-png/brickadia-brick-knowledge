# Wirescript Site Census and Assimilation Pass

Baseline: Dec 17, 2026 (pre-EA4 CL18263). This census predates EA4; catalog and gate claims describe the pre-EA4 game unless a dated addendum says otherwise.

Date: Dec 17, 2026. Scope: every knowledge source reachable from wirescript.brickadia.dev, drained for brick/gate knowledge our documentation did not already have. Companion files: wirescript-deep-scour.md (the docs reference pages), review.md (verified master list), in-game-ground-truth-notes.md (Sean's in-game reads, highest authority - nothing here overrides them).

Method note: the brdb crate's catalogs (component catalog and external asset catalog) are extracted from the game's own save data (a fully placed, fully wired "zoo" save), so they sit at the serialized layer: exact component type names, host brick assets, and wire port names as the game stores them. Display names in the in-game catalog are a different layer and still come from Sean's catalog and ground truth reads.

---

## A. Link census - every distinct destination found

### On wirescript.brickadia.dev itself

| Destination | What it is |
| --- | --- |
| https://wirescript.brickadia.dev/ | The Playground (JS app: Examples / Files / Prefabs panels, Compile to .brz, SDK download button). Text fetch returns only the shell; the Examples list is not enumerable without a live browser. |
| https://wirescript.brickadia.dev/docs/ | Docs Overview / index |
| https://wirescript.brickadia.dev/docs/toc.html | Full table of contents: 18 top-level entries, 25 Learn sections, 135 Learn TOC entries (134 lesson pages plus the Learn index) |
| https://wirescript.brickadia.dev/docs/print.html | The whole book on one page (about 51,400 lines) |
| 17 reference pages under /docs/ | syntax, types, enums, expressions, statements, chips, builtins, environment, game-knowledge, execution-context (URL is /docs/execution-context.html in current links), best-practices, testing, constant-folding, diagnostics, upgrading, CHANGELOG, plus the Overview. All read in full by the deep scour. |
| 134 Learn lesson pages under /docs/learn/... | 25 sections: Basics, State, Values, Logic, Strings, Templates, Events, Abstraction, Data Shapes, Enums, Loops, Random, Input, References, Prefabs, Admin, Mastery, Space, Motion, Screen, Parts (index), Building Parts, Player Parts, Game Systems, Capstones. URL pattern /docs/learn/<section>/<slug>.html (e.g. /docs/learn/input/seat-controls.html, /docs/learn/admin/admin-gates.html, /docs/learn/parts/...). |
| 31 standalone Part pages under /docs/learn/parts/<slug>.html | One per ready-made part in the Building/Player/Game Systems/Capstones groups, plus the Parts index itself at /docs/learn/parts/index.html. 10 more parts are embedded inside lessons (First Circuit, Gates and Wires, Pure and Exec, Remembering Values, Code Door, Score Card, Dice, Random Colors, Enums, Seat Controls). 41 parts total. |

### Outbound from the site, its docs, and its own project's pages

| Destination | What it is |
| --- | --- |
| https://github.com/brickadia-community | The community GitHub org (about 30 repos). The Wirescript project's home org. |
| https://github.com/brickadia-community/wirescript | The compiler repo (fork of Meshiest/wirescript): crates/wirescript (compiler), crates/lsp, crates/wasm (playground), editors/vscode, docs source, and docs/admin-gates.json (referenced by the Admin Gates lesson; not itself fetched in this pass). |
| https://github.com/Meshiest/wirescript | The original compiler repo (created 2025-06-12); the community repo is its fork. |
| https://github.com/Meshiest/wirescript-projects | Larger Wirescript programs: Codenames, Secret Hitler, Coup, Skyjo (complete game circuits). |
| https://github.com/brickadia-community/brdb | Rust .brdb/.brz library. Holds the two catalogs drained in section B (assets/component_catalog.rs, assets/external) and the format docs in docs/format/. |
| https://docs.rs/brdb/latest/brdb/ | Rendered API docs for the brdb crate, including full source views. This is where the catalogs were read. |
| https://github.com/brickadia-community/knowledgebase | Tool-maker knowledge base: SAVE_FORMATS.md, WIRING_AND_WIRESCRIPT.md, CONSOLE_COMMANDS.md, PREFAB_IMPORT.md, TEXT_DECAL_TEXTURES.md, BRICK_MERGE_OPTIMIZATION.md, MICRO_TERRAIN_GEOMETRY.md, MICROWEDGE_TRIANGLE_PLANES.md. |
| https://github.com/Meshiest/brs-js (also npm: brs-js) | JS/TS save library; generates the same COMPONENTS / BRICK_ASSETS catalogs (the brdb catalog mirrors it). |
| https://gist.github.com/Zeblote/053d54cc820df3bccad57df676202895 | Zeblote's msgpack-schema spec draft (the .brdb/.brz encoding spec). |
| Zeblote's BRZ gist (linked from the brdb README and knowledgebase) | The .brz archive format description. |
| https://brickadia-community.github.io/communitywiki/ | Brickadia Community Wiki: guides and tutorials (e.g. Basics of Vehicles, server hosting). No gate catalog. |
| https://brickadia.dev/ | Brickadia Community hub site listing community projects. |
| https://brickadia.com | Official site: blog (dev posts, incl. the 2023 "Interactive Brickadia" wires post), gallery. No wires manual found; no manual.brickadia.com wires documentation surfaced. |
| https://store.steampowered.com (Brickadia news) | Official patch notes; the EA3.2 notes list gate additions/renames (quoted in section B). |
| Brickadia's Discord server | Linked from official posts; not readable without membership (not drained). |
| https://marketplace.visualstudio.com/items?itemName=brickadia-community.brickadia-wirescript | The "Brickadia Wirescript" VS Code extension (LSP: completions from the same catalogs). |
| https://portforward.brickadia.dev | Server port-forwarding guide (org page). |
| https://brs2brz.kmschr.com, https://bls2brz.kmschr.com | Save converters (org page). |
| BrickCartographer, brs.world, palette site, heightmap.brickadia.dev (org page links) | Save viewers / generators; no wire-gate knowledge beyond what brdb holds. |
| wirescriptstudio.com | UNRELATED third-party "WireScript Studio" (an electronics circuit DSL by a different author). Name collision only; no Brickadia content. Listed so nobody chases it. |

---

## B. New brick knowledge extracted

### B1. THE COMPLETE SERIALIZED COMPONENT/GATE CATALOG (398 entries) - the headline find

Source: https://docs.rs/brdb/latest/src/brdb/assets/component_catalog.rs.html (source of crates/brdb/src/assets/component_catalog.rs in https://github.com/brickadia-community/brdb)

What it is, in the file's own words: "Per-component catalog entry: the full component type name, its host brick asset(s), and its wire input/output port names. Extracted from a fully-placed, fully-wired 'zoo' save (mirrors brs-js's COMPONENTS)." Autogenerated by `cargo run --example extract_components -- <zoo.brdb>`.

This is the closest thing in existence to a complete official gate list with ports: every wire component in the game, with its serialized name, host brick asset(s), and full wire input/output port name lists. Caveats: (1) it lists WIRE ports only, not settings-menu data fields (e.g. the Seat's full property list in Sean's ground truth read is mostly data fields; only the wire ports appear here). (2) Sub-pins of composite ports appear as dotted names (e.g. "Vector.X"). (3) It is the serialized layer; display names differ (e.g. serialized "bStalling" is the Engine's "Stalling" output).

Cross-checks against Sean's ground truth that PASS:
- Vehicle Engine (Component_Internal_WheelEngine): exactly 58 wire inputs, outputs Control_DriveAndSteer, Speed, bStalling - matches Sean's 58-in / 3-out read. Serialized input names resolve his two flagged reads: "ArcadeResponseTime" (his "Arcade Response Time Turn" read - the serialized name has no "Turn") and "bDisableInWorldControlDiagnostics" (his "Disabled In World Diagnostics"). (The C-table entry for this component originally printed a different 56-name port set; corrected Dec 19, 2026 to the lab catalog family.)
- Seat Control Splitter (Component_Internal_InputSplitter, brick B_1x1_Gate_SeatControlSplitter): input Character; outputs InputForward, InputMouseWheel, InputPitch, InputRight, InputRoll, InputUp, InputYaw, bPressedC, bPressedE, bPressedLeftMouse, bPressedQ, bPressedRightMouse - matches Sean's 12 outputs.
- Rigid Bearing outputs: CurrentAngle, bStopped, bWelded (Sean read Welded / At Target / Current Angle; bStopped is the serialized name behind "At Target"). Rigid Slider mirrors with CurrentPosition.
- Sweep (BrickComponentType_Exec_Sweep, bricks B_1x1_Gate_Exec_Sweep and _V2): inputs include AdditionalIgnoredEntities, CollisionChannel, Direction(.X/.Y/.Z), Distance, Exec, IgnoreEntity, Origin(.X/.Y/.Z), Radius, bDetectBricks, bDetectMap, bDetectPhysics, bDetectPlayers1-4, bIgnoreOwningGrid, bRelative; outputs ExecOut, Hit, HitBrick, HitColor, HitDistance, HitEntity, HitLocation, HitNormal, Miss - matches Sean's full in-game read of Sweep/Raycast (Advanced), including the Additional Ignored Entities port whose type he could not settle (it sits alongside IgnoreEntity, an entity port).
- Aerodynamic Surface, Wheel Joint (both variants), Gyroscope, Thruster: outputs list is EMPTY in the catalog. Sean never read outputs for these four; the catalog says at the serialized layer they have no wire outputs at all.

Finds that CHANGE or CHALLENGE our settled items (flagged, not merged):
- A DeltaTime gate EXISTS at the serialized layer: BrickComponentType_Expr_DeltaTime, brick B_1x1_Gate_Expr_DeltaTime, no inputs, output "DeltaTime". Our settled item says "no DeltaTime gate" because the 455 in-game catalog has none and Sean has a reminder to check in game. The zoo catalog proves the gate exists in the game's data; whether it is placeable from the current catalog is exactly what Sean's in-game check will settle. [Settled Dec 17, 2026: Delta Time IS placeable in game under Wires - Circuits / Timing. Sean's in-game check confirmed it the same day; the 455 catalog transcription missed the gate.]
- Enum conversion serialized names are EnumToInteger / IntegerToEnum (BrickComponentType_Expr_EnumToInteger, _IntegerToEnum; IntegerToEnum has inputs Input, bWrap). This settles the scour's docs-vs-CHANGELOG naming flag in favor of the CHANGELOG at the serialized layer; the Builtins page's EnumToInt/IntToEnum are the Wirescript call names.
- The Stopwatch component (BrickComponentType_Stopwatch, B_1x1_Gate_Stopwatch): inputs Limit, Pause, Restart, Resume; outputs Expired, Time. (brdb's older-versions doc adds: pre-rewrite it was WireGraphPseudo_Timer, renamed Stopwatch - the serialized-layer history behind Timer vs Stopwatch.)
- PlayAudioAt is its own component type: BrickComponentType_WireGraph_PlayAudioAt, brick B_1x1_Gate_Exec_Entity_PlayAudioAt, inputs AudioDescriptor, Entity, Exec, InnerRadius, MaxDistance, PitchMultiplier, VolumeMultiplier, bSpatialization.
- Queue gates confirmed with full ports: QueueTicks / QueueSeconds (PB_Gate_QueueTicks / PB_Gate_QueueSeconds): DataIn1-8, ExecIn, TicksToWait/SecondsToWait in; DataOut1-8, ExecOut out.
- Function machinery confirmed: FunctionCall (PB_Gate_FunctionCall): Definition, Exec, Input0-7 in; Completed, IterationsExecuted, Output0-7, bAborted out. CallableEntry_Function / _CountFor / _ForEachArray / _ForEachMap are the entry components; the microchip-side loop components (Component_Internal_Microchip_CountFor etc.) expose Completed, IterationsExecuted, bAborted, bRunning.
- Get Player naming: the catalog's component is BrickComponentType_Exec_PlayerState_GetFromEntity (inputs Entity, Exec; outputs ExecOut, PlayerState), and the Persistent Players lesson calls the gate "Get Player (Persistent)" with Entity in / Player State out, admin. The reverse is BrickComponentType_Exec_Character_GetFromController ("Get Player (Temporary)" per the lesson, not admin). The 455 catalog transcription's "Get Player (Persisted)" remains unconfirmed against both.
- BotSpawn (Component_BotSpawn) full wire input list is in the catalog, including the game's own misspellings "Agression" and "Jumpyness" (serialized names, sic).

The full 398-entry catalog is reproduced in section C below.

### B2. THE COMPLETE BA_MUS_ MUSIC ASSET LIST (98 component tracks + 13 + 3)

Source: https://docs.rs/brdb/latest/brdb/assets/external/index.html (brdb::assets::external - the game's external asset catalog, by asset type: BrickAudioDescriptor, BrickOneShotAudioDescriptor, BrickFontDescriptor, BrickWheelEngineAudioDescriptor, BRItemBase, BRPickupBase, BRWeaponProjectile, and more).

This closes the shuffle-build gap: the full identifier list the editor autocompletes from. In Wirescript these are written $BrickAudioDescriptor/BA_MUS_... (the docs.rs constant names are the SCREAMING_SNAKE form of the asset names). Display-name mapping is by suffix (e.g. BA_MUS_Component_Basil_CoffeeShop = "Coffee Shop" in the picker; Sean's video list will confirm display names).

BA_MUS_COMPONENT_ (98), grouped by artist tag as stored:
- APX (42): ALLEGRO, APOGEE, ARCADIA, ARENA, CANOPY_OF_LIGHT, CARRIER, CLOCKWORK, CRYPT, ELEGANT, ENCHANTMENT, EXPLORERS, FROG, FUSION, LA_ROSA, LUX, MAINFRAME, MAJESTIC, MELLOW, MICRO, MISSION, MOMENT, MOOD, MUSICBOX, NOIR, OASIS, OPEN_RANGE, PULSE, REFRACTION, SANCTUARY, SERENITY, SET_SAIL, SHADOW, SPIES, STANCED, STROLL, TESTAROSSA, TETSUZANKO, THE_ENTERTAINER, TO_THE_END, TRANQUIL, WINGS, WONDER
- BASIL (13): BRAIN_CHATTER, COFFEE_SHOP, DRIVE_AT_DUSK, HER_WAY, JOURNEY_THROUGH_TIME, MARCHING_THROUGH_THE_CLOUDS, MR_ALBERTSON, NIGHTS, OCEAN_SIDE, PUZZLED, QUANTUM, SPACED, SUNSET_COFFEE
- JOHNNY_LEDGER (3): CRYSTAL_TOWER, LANDING_PAGE, UNCOUTH_MEETING
- OST (12): 90S, AESTHETICS, DRIFTING_IN_SPACE, FAMILIAR, FROZEN_MOO, HARD_BASS, IMPOSTER, PENSIVE, SOUNDS_GOOD, SPUNKY, STRATEGIZE, VIBE
- SPZI (10): AT_THE_FAIR, CORAL, CRYPT, DEEP_SEA_CREATURE, ICY_HALLS, SECRET_CHAMBER, SERENE, THE_ACADEMY, THE_LAB, VINE_ALLEY
- RETRO (7): BOSS, MENU, STAGE_1, STAGE_2, STAGE_3, STAGE_4, STAGE_5
- THUNDERPUNCH (3): A, B, DRONE
- VIWRAP (3): SHOP, SWAMP, TENSION
- Singles (5): CUSTARD, EL_DUO, FOUNTAINTAIL, MORNING_DREAM, SOLUTION_NOT_FORTHCOMING

BA_MUS_ non-component (13): NEW_BEGINNING_WINTER_HOLIDAY, OST_HOME, OST_INCANDESCENT, OST_LAST_HURRAH, OST_MIST, OST_NEW_BEGINNING, OST_PARALLELS, OST_PERPETUAL_THOUGHT, OST_PHOSPHORESCENCE, OST_RADIANCE, OST_REFLECTIONS, OST_SALUTATIONS, OST_SHIMMER

MUS_ (3, a separate small family): MUS_APX_APOGEE, MUS_APX_CANOPY_OF_LIGHT, MUS_APX_MICRO (menu/OST versions of three APX tracks, distinct assets from the BA_MUS_COMPONENT_APX_ ones).

Also in the same catalog, relevant to audio builds: the full BrickOneShotAudioDescriptor list (OBA_ doorbells/UI/etc. and OSA_ weapon sounds; the Doorbell part uses $BrickOneShotAudioDescriptor/OBA_DoorBell_1 - note the asset name's own casing, OBA_DoorBell_1, vs the constant OBA_DOOR_BELL_1), 7 wheel engine audio descriptors (WHEEL_ENGINE_AUDIO_BOMBER, CESSNA, DRONE, FAMILY01, MUSCLE_01, RALLY_CAR01, SEMI_01 - the Engine's AudioDescriptor input takes these), the full ambience BA_ list (alarms, BA_AMB_ environments, creaks, kitchen, fauna, synths, water), all BRItemBase weapon/item assets (BP_ITEM_PICKUP_* / WEAPON_*), all projectile assets (PROJECTILE_*), and the font assets (the 25 typefaces from Game Knowledge appear here as constants too).

### B3. brdb gate helpers and procedural gates

Source: https://github.com/brickadia-community/knowledgebase/blob/main/WIRING_AND_WIRESCRIPT.md and https://docs.rs/brdb/latest/brdb/assets/gate_variants/index.html

- brdb's assets::components::LogicGate enum (the built-in expression gates as save data): Boolean: BoolAnd, BoolOr, BoolXor, BoolNand, BoolNor, BoolNot, EdgeDetector. Bitwise: BitAnd, BitOr, BitXor, BitNand, BitNor, BitNot, BitShiftLeft, BitShiftRight. Math: Add, Sub, Mul, Div, Mod, ModFloored, Ceil, Floor, Blend. Compare: Eq, Neq, Lt, Leq, Gt, Geq. Other: Const. Port accessors: input_of / input_a_of / input_b_of / input_blend_of / output_of / rising_edge_of / falling_edge_of (EdgeDetector), num_inputs(), wire_port_names(). NOTE: this LogicGate helper set is a SUBSET of the full catalog in B1 (it is the hand-modeled helper layer, not the whole gate list).
- Rerouter serialized names: component "Component_Internal_Rerouter", ports "RER_Input" / "RER_Output", brick asset B_REROUTE (helper) / B_1x1_Reroute_Node (catalog).
- Procedural gates: PB_Gate_* brick assets are procedural bricks placed at a fixed list of allowed sizes (the game rejects other sizes); brdb::assets::gate_variants::PROCEDURAL_GATES lists every one with its sizes, and procedural_gate_for_component maps component to its procedural brick. (The static's contents are not expanded on docs.rs; the per-gate sizes remain in the source file only.)
- Wires on disk: a wire is (brick, component_type, port_name) at both ends, stored in the TARGET chunk's wire SoA (World/0/Bricks/Grids/{grid}/Wires/{x}_{y}_{z}.mps); component types and port names are indices into global component_type_names / component_wire_port_names registries. (WIRING_AND_WIRESCRIPT.md)

### B4. Knowledge from the Learn lessons read in full this pass

Lessons read in full this pass (10): Seat Controls, Remote Control, Admin Gates, Game Enums, Shuffling, World Control, Object References, Chat Commands, Lists, Over Time (plus Writing Libraries in the earlier scour, 11 across both passes in total). URLs follow the pattern in section A; each item names its lesson.

- Admin gate roster (Admin Gates lesson, https://wirescript.brickadia.dev/docs/learn/admin/admin-gates.html): the full Wirescript-call to admin-gate mapping is tabulated there (Chat Command Event; the four character events; the four controller events; Broadcast Chat/Status Message; Fill Array From Players / From Team Members; Find Player by Name; Get Player (Persistent); Set Environment Property; team setters; Force Respawn / Set Can Respawn; damage and ammo setters; leaderboards, PlayerWins, TeamWins, GetCurrentRound; the four dialog gates; Play Global Audio; Spawn Explosion / At; Print to Console; Send Global Custom Event). Explicitly NOT admin: Clock, zone events, ShowChatMessage/ShowStatusMessage to one player, GetDisplayName, GetUserId, HasRole, environment READS, personal custom events, fillFromZonePlayers, GetInputs, GetAim. Behavior: a non-admin paste drops only the admin gates; an exec chain stops at the first missing gate, so admin steps belong last in a handler. The canonical class-name list is docs/admin-gates.json in the compiler repo.
- Get Player (Persistent) ports (Persistent Players lesson, via search excerpt): Entity input, Player State output; admin. CharacterOf goes through "Get Player (Temporary)", not admin. (https://wirescript.brickadia.dev/docs/learn/admin/persistent-players.html)
- Easing enums (Game Enums lesson): EasingFunction members in game order: Linear, Sine, Quad, Cubic, Quart, Quint, Expo, Circ, Back, Elastic, Bounce (discriminants 0-10; Bounce = 10). EasingDirection: In (0), Out (1), InOut (2). The Tween gate takes Function and Direction as WIRE inputs (runtime-selectable); the Easing gate and the Blend/Remap curve settings are constant-only config (WS028). BrickProperty enum names brick settings (Visible, Color, Material, collision flags, ...); BrickMaterial includes Glow and Plastic. GetMicrochipBrick().SetBrickProperty(BrickProperty.Color, c) recolors the chip's own brick; known bug noted in the lesson: GetMicrochipBrick does not yet name the right brick inside a spawned prefab.
- Tween/Dampen behavior (Over Time lesson): Tween outputs Value and Arrived (exec pulse on arrival); a retarget mid-move restarts the full Duration from the current value. Dampen(target, smoothTime) follows any Blend-able type. On a Rigid Slider driven by a Tween, set the slider's own Smooth Time low and Top Speed high so it does not double-smooth.
- InputReader / GetInputs (Seat Controls and Remote Control lessons): InputReader is not a gate; it compiles to a Seat Control Splitter component fed by a character wire, and works for ANY character source (a Switch's Character output holds the last flipper indefinitely, unlike a Seat's Sitting Character which empties on standing). GetInputs is the exec-step twin: one-shot read inside a handler only (WS007 outside). A bool wired into an exec input fires the chain when it turns on (how PressedQ drives a Get Variable chain).
- Chat Command Event (Chat Commands lesson): command name and help text are gate SETTINGS; outputs are Exec Out, Player State, Arguments. Arguments arrive as raw text; Split returns { Left, Right, Found } in lesson usage (the catalog/Builtins record bFound as the serialized port name on string gates).
- Array read semantics (Lists lesson): an out-of-bounds array read returns the gate's PREVIOUS read value, not 0, plus .OutOfBounds - a wrong index can look like real data. Pure-context array reads are backed by Load Event + Container Change Detector + Change Detector + Unions and can be one update late. Display-name gate names used by the lessons: Push To Array, Get Array Length, Get Array Element, Shuffle Array, For Each Array.
- Zone fill pattern (King of the Hill part): polling fillFromZonePlayers on a Clock is the reliable occupancy method; ZoneEntered/ZoneLeft event counting can miss events over a long game and drift. A Clock's first pulse comes one interval after it is enabled.
- Teleport (Teleporter Pad part): character.Teleport(target) takes a `teleport`-typed pin wired from a Teleport Destination component's "This Destination" output (catalog: BrickComponentType_Internal_TeleportDestination, brick B_DestinationPoint, output ThisDestination). GetUnixTime() is whole seconds and survives server restarts.
- One Shot Audio wiring pattern (Countdown Sign, Doorbell, King of the Hill parts; also the scour's Parts note): the docs' own pattern for sound is a chip exec output wired to a placed One Shot Audio brick's Play input (catalog: Component_OneShotAudioEmitter, brick B_1x1_SoundEmitter, inputs include Play, Stop, AudioDescriptor, RepeatCount/RepeatTime/RepeatVariance, bEnableRepeat). The Audio component (Component_AudioEmitter, bricks B_1x1F_Speaker / B_2x2F_Speaker) takes AudioDescriptor plus FocusAzimuth, InnerRadius, MaxDistance, NonFocusAzimuth, NonFocusVolumeAttenuation, PitchMultiplier, VolumeMultiplier, bEnabled, bSpatialization - and no Play input (it is a continuous emitter, enabled-gated).

### B5. Parts index - all 41 parts with their component bricks

Source: https://wirescript.brickadia.dev/docs/learn/parts/index.html (read in full). Part pages read in full this pass: Toggle Light, Countdown Sign, Doorbell, Drawbridge, Moving Platform, Teleporter Pad, King of the Hill (7 of 31 standalone pages; the other 24 pages' component lists are captured here from the index, their code/checklists were not individually opened).

Lesson-embedded parts (10): Light switch (Switch, Point Light); Two-way hall light (2 Switches, Point Light); Toggle door (Button, Brick Property Changer); Press-count sign (Button, Text Decal); Code door (4 Switches, Brick Property Changer); Score card (Buttons, Switch, Text Decal); Dice sign (Button, Text Decal); Flickering firelight (Switch, Point Light); Traffic light (Switch, Point Light); Seat dimmer (Seat, Point Light, Text Decal).

Building Parts (9): Toggle Light (Button, Point Light); Combination Lock (Buttons, Brick Property Changer, Point Light); Countdown Sign (Button, Text Decal, One Shot Audio, Point Light); Color-Cycling Light (Switch, Point Light); Doorbell (Button, One Shot Audio); Zone Chime (Attached Zone); Drawbridge (Servo, Button, Point Light - "Servo" is the component name of the Bearing (Servo) brick); Proximity Door (Attached Zone, Brick Property Changer); Clock Sign (Text Decal).

Player Parts (11): Pressure Pad Door (Touch, Brick Property Changer); Welcome Zone (Attached Zone, Text Decal); Teleporter Pad (Attached Zone, Teleport Destination); Shooting Gallery (Target, Text Decal, Button); Healing Zone (Attached Zone; needs admin to load); Launch Pad (Attached Zone); Item Dispenser (Button, Text Decal); Paint Gun (Switch, Button, Point Light); Hold to Use (Button, Brick Property Changer); Moving Platform (Rigid Slider, Touch, Button); Keycard Door (Button, Attached Zone, Brick Property Changer).

Game Systems (7): Checkpoints (Attached Zone); Race Timer (Attached Zone, Text Decal); Scoreboard HUD (Attached Zone, Target, Button); Round Manager (Button, Text Decal, Point Light); King of the Hill (Attached Zone, Button, Text Decal, One Shot Audio); Shop (Button, Target); Voting (Button, Text Decal).

Capstones (4): Obstacle Course (Attached Zone, Text Decal, Button); Whack-a-Light (Point Light, Button, Text Decal); Card Table (Attached Zone, Button, Text Decal); Team Match (Attached Zone, Button, Text Decal, Point Light).

Part mechanics worth noting: Drawbridge's chip never measures the bridge (warning light time is a set constant; presses during a move are ignored via a moving flag + await Sleep). Moving Platform re-checks `if rider` after the departure wait before moving. Doorbell rings on Press Count rises via on Change(holding), because Held misses a second press while anyone is still holding.

### B6. Format/spec knowledge that resolves name questions

- brdb format docs index: https://github.com/brickadia-community/brdb/blob/main/docs/README.md - 16 documents: BRDB file tree, revisions, blobs; BRZ file tree, BRDB vs BRZ, prefab bundles; msgpack-schema overview, structure of arrays, flat arrays, shared schemas, entity & component files, schema selection by revision, older format versions; determinism; migrating older versions.
- Older versions (https://github.com/brickadia-community/brdb/blob/main/docs/format/msgpack-schema/older-versions.md): the wire/component rewrite renamed component types and gate bricks; full rename lists are data in crates/brdb/migrations.json in the brdb repo. Examples: BrickComponentType_WireGraph_Expr_LogicalAND -> BrickComponentType_Expr_LogicalAND; WireGraphPseudo_Timer -> Stopwatch. Gates that became procedural use PB_Gate_* bricks. EA3 wire unions: WireGraphVariant alternatives f64, i64, bool, weak_object, WireGraphExec, Vector, Rotator, Quat, str, LinearColor, WireGraphEnumWrapper.
- Shared schemas (https://github.com/brickadia-community/brdb/blob/main/docs/format/msgpack-schema/shared-schemas.md): a world's GlobalData registries (entity types, brick assets basic/procedural, materials, component types, component wire port names, external asset references as (type, name) pairs) are the on-disk source of the catalogs in B1/B2. External asset fields store an integer index; -1 is null; weak_object always loads null in current saves.
- Zeblote's msgpack-schema spec draft (https://gist.github.com/Zeblote/053d54cc820df3bccad57df676202895): the original spec the brdb docs extend (schema collections: enums, variants, structs, types; simple types incl. object/class = external asset reference, weak_object = non-persistent reference). Zeblote is a Brickadia developer; this is the authoritative format reference the community docs cite.
- Official EA3.2 patch notes (https://store.steampowered.com/news/app/2199420/view/695400360681930840): added For Loop / For Each Array / For Each Map entry gates, Function Definition/Input/Output/Call, Add/Get/Remove Component, Get/Set Component Property, Get/Set Brick Property, Get/Set Environment Property, the four dialog gates (Show Message Box, Show Yes/No Box, Show OK/Cancel Box, Show Text Input Box), Set Entity Visible; renamed the Timer gate to Stopwatch; reorganized the gate catalog. All of these appear in the B1 catalog, cross-confirming it against the current game build line.

---

## C. The full 398-entry serialized component catalog

> CORRECTION, Dec 17, 2026: the verified entry count is 398, not 427. A full transcription of the docs.rs source (~/workspace/brickadia-lab/catalogs/components.json, private workspace, not in public repo) shows the catalog array holds 398 entries; 427 was the source line number of the array's closing bracket, and this section's numbering, which runs to 427, overcounts by 29 (the tail block contains many near-duplicate and alternate-name getter families). The 398 figure is independently corroborated by the 398 component types in the Wirescript compiler's GlobalData, measured in the lab dissections. Treat the numbering in this section as approximate in the tail block; use the lab extraction for exact lookups.

Source for every entry: https://docs.rs/brdb/latest/src/brdb/assets/component_catalog.rs.html
Format: SerializedName | host brick asset(s) | inputs -> outputs. The full table follows immediately below as section C-table.

---

## D. Per-source drained status

| Source | Status |
| --- | --- |
| Wirescript docs reference pages (17) | Fully drained (deep scour, wirescript-deep-scour.md). |
| Wirescript Learn lessons (135 entries) | Partially drained: 11 read in full across both passes (Seat Controls, Remote Control, Admin Gates, Game Enums, Shuffling, World Control, Object References, Chat Commands, Lists, Over Time, plus Writing Libraries from the earlier scour); Tools material was excerpted rather than read in full, 12 sources counting it. The remaining lessons teach the same material as the reference pages and were not each read line by line; brick-specific lessons were prioritized. |
| Parts index + part pages | Index fully drained (all 41 parts with components). 7 of 31 standalone part pages read in full; the rest are captured at index level (components + builds-on lessons), code not individually read. |
| Playground Examples panel | Drained Dec 17, 2026: the live Playground was read in the browser and all 12 examples are summarized in wirescript-playground-examples.md. (At census time the panel was not yet drained: JS app, text fetch returns only the shell. Example files named in docs/CHANGELOG were also captured by the scour.) |
| brickadia-community/wirescript repo | Characterized (README, structure). docs/admin-gates.json referenced but the file itself not fetched; the Admin Gates lesson table covers the same mapping in prose. Compiler source (crates/wirescript) not read; its gate knowledge is published as the Builtins page, already drained. |
| Meshiest/wirescript (original) | Characterized; the community fork supersedes it for docs purposes. |
| Meshiest/wirescript-projects | Characterized via knowledgebase (4 complete circuits: Codenames, Secret Hitler, Coup, Skyjo). Source .ws files not read line by line; they are worked examples, not gate references. |
| brickadia-community/brdb - component_catalog | FULLY DRAINED: all 398 entries read (section C). |
| brickadia-community/brdb - external assets | Drained for all music (B2 complete), audio, fonts, items, projectiles at the constant-name level. The per-asset docs.rs pages (one per constant, 800+) were not opened; the module index lists every name, which is the knowledge that matters. |
| brickadia-community/brdb - other asset modules | Enumerated, not read entry by entry: bricks (every brick asset constant), brick_sizes, materials, entities, components (typed wrappers), gate_variants (procedural gate sizes - static contents not expanded on docs.rs). The component catalog covers host brick assets for every wire component, which was the brick-level need. |
| brickadia-community/brdb - format docs (16) | 3 read in full (README index, older-versions, shared-schemas); the rest are container/encoding detail with no gate-level content (file tree, revisions, blobs, flat arrays, SoA, determinism, migrations). |
| brickadia-community/knowledgebase | WIRING_AND_WIRESCRIPT.md read in full (1091 lines). SAVE_FORMATS.md characterized, not read in full (format-level, overlaps brdb docs). CONSOLE_COMMANDS.md, PREFAB_IMPORT.md, TEXT_DECAL_TEXTURES.md and the geometry docs not read: server/geometry topics, no gate knowledge expected beyond TextDisplay fields already in the B1 catalog (Component_TextDisplay entry). |
| brs-js (Meshiest) | Characterized: it is the JS mirror of the same catalogs (brdb's catalog says it mirrors brs-js's COMPONENTS). Not separately drained; draining both would duplicate. |
| Zeblote gists (msgpack-schema; BRZ) | msgpack-schema gist read (first 670 of 806 lines; the rest is tag-compatibility encoding rules, no brick content). BRZ gist not opened; the brdb BRZ docs summarize it. |
| Brickadia Community Wiki | Homepage checked: guides/tutorials only (vehicles, hosting), no gate or brick catalog. Not drained page by page; low expected brick-level yield. |
| brickadia.com blog / Steam news | Blog is pre-release (2023) for wires; Steam EA3.2 patch notes read and cross-checked (B6). Full patch-note history not swept. |
| Brickadia Discord | Not drained: closed community, no public web read access. |
| VS Code Marketplace extension page | Characterized: same LSP/catalogs as the docs; no additional knowledge. |

---

## E. Knowledge sources NOT reachable from the Wirescript site (boundary of this pass)

Known from our other research; none of these are linked from wirescript.brickadia.dev:

- Sean's in-game catalog video and ground truth reads (our highest authority; the 455-brick catalog and port reads live in in-game-catalog-455.md and in-game-ground-truth-notes.md).
- The in-game asset picker / playground editor autocomplete itself (the live source the BA_MUS_ list in B2 was extracted from indirectly, via brdb's catalog data).
- The Brickadia wiki at brickadia.wiki / the official Brickadia Wiki (community-run, separate from the Community Wiki above) - not linked from the Wirescript site.
- Brickadia's official Discord (linked from brickadia.com and Steam, not from the Wirescript site) - dev answers and pins.
- YouTube and community video tutorials on wires/vehicles.
- The game's own files (a zoo save or the game install yields the catalogs directly via brdb's extract_components example; that is how B1 was made).
- Our model-draft files (gemini.md, perplexity.md, claude.md, copilot.md) and the Gemini/NotebookLM material from earlier passes.

---

## F. Conflicts and flags for the parent (not merged anywhere)

1. DeltaTime: serialized gate exists (B1) vs our settled "no DeltaTime gate" (455 catalog). Sean's in-game check (reminder set for Dec 17 evening) is the decider for placeability. [Settled Dec 17, 2026: Delta Time IS placeable in game under Wires - Circuits / Timing.]
2. Get Player (Persisted) vs (Persistent): lessons and Builtins say (Persistent); the 455 catalog transcription says (Persisted). Serialized component: Exec_PlayerState_GetFromEntity. Only Sean's video/in-game settles the display name.
3. AerodynamicSurface appears twice in the catalog: BrickComponentType_AerodynamicSurface (with an extra AerodynamicDirection input) and BrickComponentType_Internal_AerodynamicSurfaceBase / _Vertical (without it). The Directional Aerodynamic Surface component in Sean's component list likely maps to one of these; unflagged in our docs until now.
4. The catalog lists wire ports only. Several of Sean's ground-truth "inputs" for property-style bricks (Seat, Engine, Wheel Joint) are data fields set in the properties panel, not wire ports; both lists are real, they are different layers, and merges must keep them labeled as such. Example: the catalog's Wheel Joint entries (Component_Internal_Joint_Wheel and _Wheel_Suspension) itemize 17 and 22 wire inputs in the C-table below (the lab extraction, components.json, gives 20 and 23 for the same two entries) vs Sean's 23 read for the in-game Wheel Joint (22 named inputs plus the Control port) - the suspension variant's list (with SuspensionLength, SuspensionOffset, bWheelVisible) matches his read most closely. (Corrected Dec 19, 2026: this sentence previously printed "20 and 24" against a "22 read"; none of those three figures matched any layer.)
5. EnumToInteger/IntegerToEnum (serialized + CHANGELOG) vs EnumToInt/IntToEnum (Builtins page call names): resolved as layer difference, Wirescript call name vs serialized gate name.


### C-table. Full catalog (398 entries)

Source for all entries: https://docs.rs/brdb/latest/src/brdb/assets/component_catalog.rs.html
Format: `Name | bricks: ... | in: ... | out: ...` ("-" = none listed).

1. BrickComponentType_AerodynamicSurface | bricks: B_1x1_Round, B_1x1F, B_1x1F_Round, B_1x2, B_1x2F, B_1x3, B_1x3F, B_1x4, B_1x4F, B_2x2, B_2x2F, B_2x2_Round, B_2x3, B_2x3F, B_2x4, B_2x4F, B_3x3, B_3x3F, B_4x4, B_4x4F | in: AerodynamicDirection, Control, bDiscoverable, bEnabled | out: -
2. BrickComponentType_AttachedZone | bricks: B_AttachedZone | in: bDetectEntities, bDetectPlayers, bDetectProjectiles, bEnabled, bWater | out: OccupantCount, bOccupied
3. BrickComponentType_BotSpawn | bricks: B_BotSpawnPoint | in: - | out: -
4. BrickComponentType_Button | bricks: B_1x1_Button_Industrial, B_1x1_Button_Round | in: - | out: bIsPressed, bIsToggled
5. BrickComponentType_Checkpoint | bricks: B_1x1F, B_1x1F_Checkpoint, B_2x2F, B_3x3F, B_4x4F, B_6x6F | in: - | out: -
6. BrickComponentType_Damage | bricks: B_1x1, B_1x1_Damage | in: bEnabled | out: -
7. BrickComponentType_GoalPoint | bricks: B_1x1F, B_1x1F_GoalPoint, B_2x2F, B_3x3F, B_4x4F, B_6x6F | in: - | out: -
8. BrickComponentType_Interact | bricks: B_1x1_Interact, B_1x1_Interact_Invisible, B_1x1_Interact_Round | in: InteractionText | out: Character, Exec, bHeld
9. BrickComponentType_ItemSpawn | bricks: B_1x1F, B_1x1F_ItemSpawn, B_2x2F, B_3x3F, B_4x4F, B_6x6F | in: - | out: -
10. BrickComponentType_PrefabSpawn | bricks: B_1x1F, B_1x1F_PrefabSpawn, B_2x2F, B_3x3F, B_4x4F, B_6x6F | in: Exec | out: ExecOut
11. BrickComponentType_ProjectileSpawner | bricks: B_1x1, B_1x1_Projectile_Spawner, B_1x1_SentryGun, B_1x2, B_2x2 | in: Exec | out: ExecOut
12. BrickComponentType_ProjectileSpawner_Cannon | bricks: B_Cannon, B_Cannon_Futuristic | in: - | out: -
13. BrickComponentType_SpawnPoint | bricks: B_SpawnPoint | in: - | out: -
14. BrickComponentType_Switch | bricks: B_1x1_Switch | in: bEnabled | out: Character, Exec, bIsOn
15. BrickComponentType_Target | bricks: B_1x1F_Target, B_1x1_Target, B_1x1_Target_Front, B_1x2F_Target, B_1x2_Target, B_2x2F_Target, B_2x2_Target | in: - | out: CharacterThatJustHit, Damage, Exec, WeaponNameThatJustHit, WeaponThatJustHit
16. BrickComponentType_Touch | bricks: B_1x1F, B_1x1F_Touch, B_2x2F, B_3x3F, B_4x4F, B_6x6F | in: - | out: Character, Exec
17. Component_AudioEmitter | bricks: B_1x1F_Speaker, B_2x2F_Speaker | in: AudioDescriptor, FocusAzimuth, InnerRadius, MaxDistance, NonFocusAzimuth, NonFocusVolumeAttenuation, PitchMultiplier, VolumeMultiplier, bEnabled, bSpatialization | out: -
18. Component_BrickPropertyChanger | bricks: B_1x1_Gate, B_1x1_Gate_BrickPropertyChanger | in: BrickProperty, Value | out: -
19. Component_Internal_AttachedZone | bricks: B_1x1_Gate, B_1x1_Gate_AttachedZone | in: ZoneEndDistance, ZoneStartDistance, ZoneWindForce, bDetectEntities, bDetectPlayers, bDetectProjectiles, bEnabled, bIsBuildingZone, bIsLooseZone, bIsShareZone, bWater | out: OccupantCount, ZoneRef, bOccupied
20. Component_Internal_AudioEmitter | bricks: B_1x1_Gate, B_1x1_Gate_AudioEmitter | in: AudioDescriptor, FocusAzimuth, InnerRadius, MaxDistance, NonFocusAzimuth, NonFocusVolumeAttenuation, PitchMultiplier, VolumeMultiplier, bEnabled, bSpatialization | out: -
21. Component_Internal_Cable | bricks: B_1x1_Gate, B_1x1_Gate_Cable | in: - | out: -
22. Component_Internal_ChatCommand | bricks: B_1x1_Gate_Exec_Event_ChatCommand | in: - | out: Arguments, ExecOut, PlayerState
23. Component_Internal_CollisionChannel | bricks: B_1x1_Gate, B_1x1_Gate_CollisionChannel | in: - | out: Channel
24. Component_Internal_Gyroscope | bricks: B_1x1_Gate, B_1x1_Gate_Gyroscope, B_1x2_Gate, B_2x2_Gate | in: Control, Damping, MaxForce, Strength, TargetAxis, TargetAxis.X, TargetAxis.Y, TargetAxis.Z, bDiscoverable, bEnabled | out: -
25. Component_Internal_InputSplitter | bricks: B_1x1_Gate_SeatControlSplitter | in: Character | out: InputForward, InputMouseWheel, InputPitch, InputRight, InputRoll, InputUp, InputYaw, bPressedC, bPressedE, bPressedLeftMouse, bPressedQ, bPressedRightMouse
26. Component_Internal_Joint | bricks: B_1x1_Gate, B_1x1_Gate_Joint | in: Connect, Disconnect, bDiscoverable | out: bWelded
27. Component_Internal_Joint_Bearing | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Bearing | in: Connect, Disconnect, TopSpeed, bDiscoverable | out: CurrentAngle, bWelded
28. Component_Internal_Joint_Bearing_Rigid | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Bearing_Rigid | in: Connect, Disconnect, Mode, SmoothTime, TargetAngle, TopSpeed, bAnglesArePercentages, bDiscoverable | out: CurrentAngle, bStopped, bWelded
29. Component_Internal_Joint_Bearing_Servo | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Bearing_Servo | in: Connect, Disconnect, ServoSpeed, TargetAngle, bDiscoverable | out: CurrentAngle, bStopped, bWelded
30. Component_Internal_Joint_Motor | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Motor | in: Connect, Disconnect, MotorSpeed, bDiscoverable | out: CurrentAngle, bWelded
31. Component_Internal_Joint_Slider | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Slider | in: Connect, Disconnect, TopSpeed, bDiscoverable | out: CurrentPosition, bWelded
32. Component_Internal_Joint_Slider_Motor | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Slider_Motor | in: Connect, Disconnect, MotorSpeed, bDiscoverable | out: CurrentPosition, bWelded
33. Component_Internal_Joint_Slider_Rigid | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Slider_Rigid | in: Connect, Disconnect, Mode, SmoothTime, TargetPosition, TopSpeed, bDiscoverable, bPositionsArePercentages | out: CurrentPosition, bStopped, bWelded
34. Component_Internal_Joint_Wheel | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Wheel | in: Connect, Disconnect, DriveDampening, DriveSpeed, DriveTorque, JointDistance, Steer, SteerEnable, SteerLimitAngle, SteerTorque, SuspensionEnabled, bAllowEngineSteerConnect, bCanBreak, bDiscoverable, bDriveEnabled, bDriveWhenNotAttachedToEngine, bReversed | out: -
35. Component_Internal_Joint_Wheel_Suspension | bricks: B_1x1_Gate, B_1x1_Gate_Joint_Wheel_Suspension | in: Connect, Disconnect, DriveDamping, DriveSpeed, DriveTorque, JointDistance, Steer, SteerEnable, SteerLimitAngle, SteerTorque, SuspensionDamping, SuspensionLength, SuspensionOffset, SuspensionStiffness, bAllowEngineSteerConnect, bCanBreak, bDiscoverable, bDriveEnabled, bDriveWhenNotAttachedToEngine, bReversed, bSuspensionEnabled, bWheelVisible | out: -
36. Component_Internal_Microchip | bricks: B_Microchip, B_Microchip_1x1 | in: - | out: -
37. Component_Internal_Microchip_CallableEntry_CountFor | bricks: B_1x1_Gate_CallableEntry_CountFor | in: - | out: Exec, Index
38. Component_Internal_Microchip_CallableEntry_ForEachArray | bricks: B_1x1_Gate_CallableEntry_ForEachArray | in: - | out: Element, Exec, Index
39. Component_Internal_Microchip_CallableEntry_ForEachMap | bricks: B_1x1_Gate_CallableEntry_ForEachMap | in: - | out: ElementKey, ElementValue, Exec, Index
40. Component_Internal_Microchip_CallableEntry_Function | bricks: B_1x1_Gate_CallableEntry_Function | in: - | out: Exec, Output0, Output1, Output2, Output3, Output4, Output5, Output6, Output7
41. Component_Internal_Microchip_CountFor | bricks: B_1x1_Gate_CountFor | in: Count, Definition, Exec, Start | out: Completed, IterationsExecuted, bAborted, bRunning
42. Component_Internal_Microchip_ForEachArray | bricks: B_1x1_Gate_ForEachArray | in: Array, Definition, Exec | out: Completed, IterationsExecuted, bAborted, bRunning
43. Component_Internal_Microchip_ForEachMap | bricks: B_1x1_Gate_ForEachMap | in: Definition, Exec, Map | out: Completed, IterationsExecuted, bAborted, bRunning
44. Component_Internal_MicrochipInput | bricks: B_MicrochipInput | in: Input | out: Output
45. Component_Internal_MicrochipOutput | bricks: B_MicrochipOutput | in: Input | out: Output
46. Component_Internal_ReadBrickGrid | bricks: B_1x1_Gate, B_1x1_Gate_ReadBrickGrid | in: - | out: BrickGrid
47. Component_Internal_Rerouter | bricks: B_1x1_Reroute_Node | in: RER_Input | out: RER_Output
48. Component_Internal_Seat | bricks: B_1x1_Gate, B_1x1_Gate_Seat | in: AirStrafeControl, SeatMode, bDiscoverable, bFlyingGroundControls, bVehicle | out: SittingCharacter, bIsOccupied
49. Component_Internal_Socket | bricks: B_1x1_Gate, B_1x1_Gate_Socket | in: - | out: -
50. Component_Internal_TeleportDestination | bricks: B_DestinationPoint | in: - | out: ThisDestination
51. Component_Internal_Thruster | bricks: B_1x1_Gate, B_1x1_Gate_Thruster | in: Force, ForceApplication, Pitch, SpawnLight, Throttle, Yaw, bDiscoverable, bEnabled | out: -
52. Component_Internal_WheelEngine | bricks: B_1x1_Gate_WheelEngineSlim, B_Vehicle_Engine | in: ArcadeAeroAuthorityFadeEndSpeed, ArcadeAeroAuthorityFadeStartSpeed, ArcadeAirGripResponseTime, ArcadeMaxLateralAccelerationGs, ArcadePitchRate, ArcadeResponseTime, ArcadeRollRate, ArcadeYawRate, AudioDescriptor, CenterOfSteering, Character, CustomMass, CustomMassVerticalOffset, DriveAcceleratingPowerMultiplier, DriveBrakingPowerMultiplier, DriveDampingMultiplier, DriveInterpSpeed, DriveSpeed, FlightHandling, FlightTopSpeed, GlideTrimStrength, GlideTrimTargetSpeedMultiplier, HorizontalSteeringRollMix, HorizontalSteeringYawMix, KeyboardSteeringRollMix, KeyboardSteeringYawMix, LiftMultiplier, ManualControlMode, ManualInput_Drive, ManualInput_Pitch, ManualInput_Roll, ManualInput_Steer, MassDistribution, PhysicalPitchDampingResponseTime, PhysicalRollDampingResponseTime, PhysicalYawDampingResponseTime, SteerInterpSpeed, SteerLimitDegree, SteerLimitSpeedFalloff, SteerPowerMultiplier, TankSteerSpeedMultiplier, ThrustMultiplier, WaterDriveForce, WaterSteeringForce, WheelFrictionMultiplier, bAutoRight, bAutodiscoverAerodynamicSurfaces, bAutodiscoverGyroscopes, bAutodiscoverThrusters, bAutodiscoverWheels, bDisableInWorldControlDiagnostics, bEnableAerodynamicRateDamping, bEnableAirBraking, bEnableGlideTrim, bEnableManualControl, bEnabled, bManualInput_Brake, bTankSteering | out: Control_DriveAndSteer, Speed, bStalling (58 inputs. Corrected Dec 19, 2026: this entry previously printed a different 56-name port set, the GearRatios / IdleRPM / MaxRPM family, which matches neither the lab catalog nor Sean's in-game read. The list above is the lab catalog family, components.json, and matches Sean's 58-in / 3-out read.)
53. Component_OneShotAudioEmitter | bricks: B_1x1_SoundEmitter | in: AudioDescriptor, InnerRadius, MaxDistance, PitchMultiplier, Play, RepeatCount, RepeatTime, RepeatVariance, Stop, VolumeMultiplier, bEnableRepeat, bSpatialization | out: -
54. Component_PointLight | bricks: B_1x1F, B_1x1F_PointLight, B_1x1F_Round, B_1x1_PointLight, B_2x2F, B_3x3F, B_4x4F | in: Color, Color.A, Color.B, Color.G, Color.R, Radius, bEnabled | out: -
55. Component_SpotLight | bricks: B_1x1F, B_1x1_Spotlight, B_2x2F, B_3x3F, B_4x4F | in: Brightness, Color, Color.A, Color.B, Color.G, Color.R, InnerAngle, OuterAngle, bEnabled | out: -
56. Component_TextDisplay | bricks: B_Text_Decal | in: FontColor, FontColor.A, FontColor.B, FontColor.G, FontColor.R, FontSize, HorizontalAlignment, LetterSpacing, LineHeight, Material, OutlineColor, OutlineColor.A, OutlineColor.B, OutlineColor.G, OutlineColor.R, OutlineSize, Rotation, ShadowColor, ShadowColor.A, ShadowColor.B, ShadowColor.G, ShadowColor.R, ShadowOffsetX, ShadowOffsetY, Skew, Text, VerticalAlignment, WrapWidth, bBillboard, bBold, bCenteredX, bCenteredY, bCharacterWrap, bFlipX, bFlipY, bHasShadow, bItalic, bMonospace, bOutline, bStrike, bUnderline, bUseWrapWidth, bUseWrapWidthWhenCentered, bWordWrap | out: -
57. Component_WeightBrick | bricks: B_1x1_Gate, B_1x1_Weight | in: AdditionalWeight | out: -

Entries 58-427 follow the same format in the next chunk.
58. BrickComponentType_Clock | bricks: B_1x1_Gate_Clock | in: IntervalSeconds, bEnabled | out: Pulse
59. BrickComponentType_Dampen | bricks: B_1x1_Gate_Expr_Dampen | in: SmoothTime, Target | out: Value
60. BrickComponentType_Expr_Add | bricks: B_1x1_Gate_Expr_Add | in: A, B | out: Output
61. BrickComponentType_Expr_AddComponent | bricks: B_1x1_Gate_Expr_AddComponent | in: Component, TargetBrick | out: -
62. BrickComponentType_Expr_AppendArray | bricks: B_1x1_Gate_Expr_AppendArray | in: Destination, Source | out: Output
63. BrickComponentType_Expr_Bitwise | bricks: B_1x1_Gate_Expr_Bitwise | in: A, B, Operation | out: Output
64. BrickComponentType_Expr_BoolAnd | bricks: B_1x1_Gate_Expr_BoolAnd | in: A, B | out: Output
65. BrickComponentType_Expr_BoolNand | bricks: B_1x1_Gate_Expr_BoolNand | in: A, B | out: Output
66. BrickComponentType_Expr_BoolNor | bricks: B_1x1_Gate_Expr_BoolNor | in: A, B | out: Output
67. BrickComponentType_Expr_BoolNot | bricks: B_1x1_Gate_Expr_BoolNot | in: Input | out: Output
68. BrickComponentType_Expr_BoolOr | bricks: B_1x1_Gate_Expr_BoolOr | in: A, B | out: Output
69. BrickComponentType_Expr_BoolXor | bricks: B_1x1_Gate_Expr_BoolXor | in: A, B | out: Output
70. BrickComponentType_Expr_BreakRotator | bricks: B_1x1_Gate_Expr_BreakRotator | in: Input | out: Pitch, Roll, Yaw
71. BrickComponentType_Expr_BreakVector | bricks: B_1x1_Gate_Expr_BreakVector | in: Input | out: X, Y, Z
72. BrickComponentType_Expr_Ceil | bricks: B_1x1_Gate_Expr_Ceil | in: Input | out: Output
73. BrickComponentType_Expr_Character_GetIsFlying | bricks: B_1x1_Gate_Expr_Character_GetIsFlying | in: Character | out: Output
74. BrickComponentType_Expr_Character_GetTeam | bricks: B_1x1_Gate_Expr_Character_GetTeam | in: Character | out: Team
75. BrickComponentType_Expr_Compare | bricks: B_1x1_Gate_Expr_Compare | in: A, B, Operation | out: Output
76. BrickComponentType_Expr_ComposeColor | bricks: B_1x1_Gate_Expr_ComposeColor | in: A, B, G, R | out: Output
77. BrickComponentType_Expr_ContainerHasValue | bricks: B_1x1_Gate_Expr_ContainerHasValue | in: Container, Key | out: Output
78. BrickComponentType_Expr_CrossProduct | bricks: B_1x1_Gate_Expr_CrossProduct | in: A, B | out: Output
79. BrickComponentType_Expr_DeltaTime | bricks: B_1x1_Gate_Expr_DeltaTime | in: - | out: DeltaTime
80. BrickComponentType_Expr_Distance | bricks: B_1x1_Gate_Expr_Distance | in: A, B | out: Output
81. BrickComponentType_Expr_Div | bricks: B_1x1_Gate_Expr_Div | in: A, B | out: Output
82. BrickComponentType_Expr_DotProduct | bricks: B_1x1_Gate_Expr_DotProduct | in: A, B | out: Output
83. BrickComponentType_Expr_Easing | bricks: B_1x1_Gate_Expr_Easing | in: Alpha | out: Value
84. BrickComponentType_Expr_EntityIsValid | bricks: B_1x1_Gate_Expr_EntityIsValid | in: Entity | out: Output
85. BrickComponentType_Expr_EnumToInteger | bricks: B_1x1_Gate_Expr_EnumToInteger | in: Input | out: Output
86. BrickComponentType_Expr_Equals | bricks: B_1x1_Gate_Expr_Equals | in: A, B | out: Output
87. BrickComponentType_Expr_Floor | bricks: B_1x1_Gate_Expr_Floor | in: Input | out: Output
88. BrickComponentType_Expr_FormatText | bricks: B_1x1_Gate_Expr_FormatText | in: Format | out: Output
89. BrickComponentType_Expr_GetAngularVelocityOfEntity | bricks: B_1x1_Gate_Expr_GetAngularVelocityOfEntity | in: Entity | out: Output
90. BrickComponentType_Expr_GetArrayElement | bricks: B_1x1_Gate_Expr_GetArrayElement | in: Array, Index | out: Output, bOutOfBounds
91. BrickComponentType_Expr_GetArrayLength | bricks: B_1x1_Gate_Expr_GetArrayLength | in: Array | out: Output
92. BrickComponentType_Expr_GetCharacterOfEntity | bricks: B_1x1_Gate_Expr_GetCharacterOfEntity | in: Entity | out: Character
93. BrickComponentType_Expr_GetCharacterState | bricks: B_1x1_Gate_Expr_GetCharacterState | in: Character | out: CharacterState
94. BrickComponentType_Expr_GetComponent | bricks: B_1x1_Gate_Expr_GetComponent | in: ComponentName, TargetBrick | out: Component
95. BrickComponentType_Expr_GetComponentProperty | bricks: B_1x1_Gate_Expr_GetComponentProperty | in: Component, PropertyName | out: Value
96. BrickComponentType_Expr_GetContainerCount | bricks: B_1x1_Gate_Expr_GetContainerCount | in: Container | out: Output
97. BrickComponentType_Expr_GetContainerElement | bricks: B_1x1_Gate_Expr_GetContainerElement | in: Container, Key | out: Output, bFound
98. BrickComponentType_Expr_GetEntityVelocity | bricks: B_1x1_Gate_Expr_GetEntityVelocity | in: Entity | out: Output
99. BrickComponentType_Expr_GetLocationOfEntity | bricks: B_1x1_Gate_Expr_GetLocationOfEntity | in: Entity | out: Output
100. BrickComponentType_Expr_GetMicrochipBrick | bricks: B_1x1_Gate_Expr_GetMicrochipBrick | in: - | out: Brick
101. BrickComponentType_Expr_GetPlayerState | bricks: B_1x1_Gate_Expr_GetPlayerState | in: Player | out: PlayerState
102. BrickComponentType_Expr_GetRotationOfEntity | bricks: B_1x1_Gate_Expr_GetRotationOfEntity | in: Entity | out: Output
103. BrickComponentType_Expr_GetValueType | bricks: B_1x1_Gate_Expr_GetValueType | in: Value | out: Output
104. BrickComponentType_Expr_GreaterThan | bricks: B_1x1_Gate_Expr_GreaterThan | in: A, B | out: Output
105. BrickComponentType_Expr_GreaterThanOrEqualTo | bricks: B_1x1_Gate_Expr_GreaterThanOrEqualTo | in: A, B | out: Output
106. BrickComponentType_Expr_IntegerToEnum | bricks: B_1x1_Gate_Expr_IntegerToEnum | in: Input, bWrap | out: Output
107. BrickComponentType_Expr_LessThan | bricks: B_1x1_Gate_Expr_LessThan | in: A, B | out: Output
108. BrickComponentType_Expr_LessThanOrEqualTo | bricks: B_1x1_Gate_Expr_LessThanOrEqualTo | in: A, B | out: Output
109. BrickComponentType_Expr_MakeRotator | bricks: B_1x1_Gate_Expr_MakeRotator | in: Pitch, Roll, Yaw | out: Output
110. BrickComponentType_Expr_MakeVector | bricks: B_1x1_Gate_Expr_MakeVector | in: X, Y, Z | out: Output
111. BrickComponentType_Expr_MapValue | bricks: B_1x1_Gate_Expr_MapValue | in: Input, InputRangeMax, InputRangeMin, OutputRangeMax, OutputRangeMin, bClampOutput | out: Output
112. BrickComponentType_Expr_Mod | bricks: B_1x1_Gate_Expr_Mod | in: A, B | out: Output
113. BrickComponentType_Expr_Mul | bricks: B_1x1_Gate_Expr_Mul | in: A, B | out: Output
114. BrickComponentType_Expr_Normalize | bricks: B_1x1_Gate_Expr_Normalize | in: Input | out: Output
115. BrickComponentType_Expr_NotEquals | bricks: B_1x1_Gate_Expr_NotEquals | in: A, B | out: Output
116. BrickComponentType_Expr_PlayerState_GetCharacter | bricks: B_1x1_Gate_Expr_PlayerState_GetCharacter | in: PlayerState | out: Character
117. BrickComponentType_Expr_PlayerState_GetTeam | bricks: B_1x1_Gate_Expr_PlayerState_GetTeam | in: PlayerState | out: Team
118. BrickComponentType_Expr_Quaternion_Make | bricks: B_1x1_Gate_Expr_Quaternion_Make | in: W, X, Y, Z | out: Output
119. BrickComponentType_Expr_Quaternion_RotateVector | bricks: B_1x1_Gate_Expr_Quaternion_RotateVector | in: Quaternion, Quaternion.W, Quaternion.X, Quaternion.Y, Quaternion.Z, Vector, Vector.X, Vector.Y, Vector.Z | out: Output
120. BrickComponentType_Expr_Quaternion_RotationTo | bricks: B_1x1_Gate_Expr_Quaternion_RotationTo | in: From, From.X, From.Y, From.Z, To, To.X, To.Y, To.Z | out: Output
121. BrickComponentType_Expr_Quaternion_Slerp | bricks: B_1x1_Gate_Expr_Quaternion_Slerp | in: A, A.W, A.X, A.Y, A.Z, Alpha, B, B.W, B.X, B.Y, B.Z | out: Output
122. BrickComponentType_Expr_Quaternion_ToDirection | bricks: B_1x1_Gate_Expr_Quaternion_ToDirection | in: Input | out: Output
123. BrickComponentType_Expr_Quaternion_ToRotator | bricks: B_1x1_Gate_Expr_Quaternion_ToRotator | in: Input | out: Output
124. BrickComponentType_Expr_RemoveComponent | bricks: B_1x1_Gate_Expr_RemoveComponent | in: Component, TargetBrick | out: -
125. BrickComponentType_Expr_Rotator_ToQuaternion | bricks: B_1x1_Gate_Expr_Rotator_ToQuaternion | in: Input | out: Output
126. BrickComponentType_Expr_ScaleVector | bricks: B_1x1_Gate_Expr_ScaleVector | in: Scale, Vector | out: Output
127. BrickComponentType_Expr_Select | bricks: B_1x1_Gate_Expr_Select | in: A, B, Index | out: Output
128. BrickComponentType_Expr_SliceArray | bricks: B_1x1_Gate_Expr_SliceArray | in: Array, Count, Start | out: Output
129. BrickComponentType_Expr_StringConcat | bricks: B_1x1_Gate_Expr_StringConcat | in: A, B | out: Output
130. BrickComponentType_Expr_StringContains | bricks: B_1x1_Gate_Expr_StringContains | in: SearchIn, SearchString | out: Output
131. BrickComponentType_Expr_StringEndsWith | bricks: B_1x1_Gate_Expr_StringEndsWith | in: SearchIn, SearchString | out: Output
132. BrickComponentType_Expr_StringLength | bricks: B_1x1_Gate_Expr_StringLength | in: Input | out: Output
133. BrickComponentType_Expr_StringStartsWith | bricks: B_1x1_Gate_Expr_StringStartsWith | in: SearchIn, SearchString | out: Output
134. BrickComponentType_Expr_StringToLower | bricks: B_1x1_Gate_Expr_StringToLower | in: Input | out: Output
135. BrickComponentType_Expr_StringToUpper | bricks: B_1x1_Gate_Expr_StringToUpper | in: Input | out: Output
136. BrickComponentType_Expr_Sub | bricks: B_1x1_Gate_Expr_Sub | in: A, B | out: Output
137. BrickComponentType_Expr_Substring | bricks: B_1x1_Gate_Expr_Substring | in: Input, Length, StartIndex | out: Output
138. BrickComponentType_Expr_ToString | bricks: B_1x1_Gate_Expr_ToString | in: Value | out: Output
139. BrickComponentType_Expr_VectorLength | bricks: B_1x1_Gate_Expr_VectorLength | in: Input | out: Output
140. BrickComponentType_Exec_AddVelocityToEntity | bricks: B_1x1_Gate_Exec_Entity_AddVelocityToEntity | in: Entity, Exec, Velocity, Velocity.X, Velocity.Y, Velocity.Z | out: ExecOut
141. BrickComponentType_Exec_ArrayVar_Assign | bricks: B_1x1_Gate_Exec_ArrayVar_Assign | in: Exec, Value | out: ExecOut
142. BrickComponentType_Exec_ArrayVar_Clear | bricks: B_1x1_Gate_Exec_ArrayVar_Clear | in: Exec | out: ExecOut
143. BrickComponentType_Exec_ArrayVar_Get | bricks: B_1x1_Gate_Exec_ArrayVar_Get | in: - | out: Output
144. BrickComponentType_Exec_ArrayVar_InsertElement | bricks: B_1x1_Gate_Exec_ArrayVar_InsertElement | in: Exec, Index, Value | out: ExecOut, bOutOfBounds
145. BrickComponentType_Exec_ArrayVar_PushElement | bricks: B_1x1_Gate_Exec_ArrayVar_PushElement | in: Exec, Value | out: ExecOut
146. BrickComponentType_Exec_ArrayVar_RemoveElement | bricks: B_1x1_Gate_Exec_ArrayVar_RemoveElement | in: Exec, Index | out: ExecOut, bOutOfBounds
147. BrickComponentType_Exec_ArrayVar_SetElement | bricks: B_1x1_Gate_Exec_ArrayVar_SetElement | in: Exec, Index, Value | out: ExecOut, bOutOfBounds
148. BrickComponentType_Exec_ArrayVar_Shuffle | bricks: B_1x1_Gate_Exec_ArrayVar_Shuffle | in: Exec | out: ExecOut
149. BrickComponentType_Exec_ArrayVar_Slice | bricks: B_1x1_Gate_Exec_ArrayVar_Slice | in: Count, Exec, Start | out: ExecOut, bOutOfBounds
150. BrickComponentType_Exec_ArrayVar_Sort | bricks: B_1x1_Gate_Exec_ArrayVar_Sort | in: Exec | out: ExecOut
151. BrickComponentType_Exec_BroadcastChatMessage | bricks: B_1x1_Gate_Exec_BroadcastChatMessage | in: Exec, Message | out: ExecOut
152. BrickComponentType_Exec_BroadcastStatusMessage | bricks: B_1x1_Gate_Exec_BroadcastStatusMessage | in: Exec, Message | out: ExecOut
153. BrickComponentType_Exec_Character_AddDamageTypeResistance | bricks: B_1x1_Gate_Exec_Character_AddDamageTypeResistance | in: Character, DamageType, Exec, Multiplier | out: ExecOut
154. BrickComponentType_Exec_Character_AddHealth | bricks: B_1x1_Gate_Exec_Character_AddHealth | in: Character, Exec, Health | out: ExecOut
155. BrickComponentType_Exec_Character_AddItem | bricks: B_1x1_Gate_Exec_Character_AddItem | in: Character, Exec, Item | out: ExecOut
156. BrickComponentType_Exec_Character_ApplyImpulse | bricks: B_1x1_Gate_Exec_Character_ApplyImpulse | in: Character, Exec, Impulse, Impulse.X, Impulse.Y, Impulse.Z | out: ExecOut
157. BrickComponentType_Exec_Character_ClearAllDamageTypeResistances | bricks: B_1x1_Gate_Exec_Character_ClearAllDamageTypeResistances | in: Character, Exec | out: ExecOut
158. BrickComponentType_Exec_Character_ClearInventory | bricks: B_1x1_Gate_Exec_Character_ClearInventory | in: Character, Exec | out: ExecOut
159. BrickComponentType_Exec_Character_Damage | bricks: B_1x1_Gate_Exec_Character_Damage | in: Character, Damage, DamageType, Exec | out: ExecOut
160. BrickComponentType_Exec_Character_FillAmmo | bricks: B_1x1_Gate_Exec_Character_FillAmmo | in: Character, Exec | out: ExecOut
161. BrickComponentType_Exec_Character_ForceRespawn | bricks: B_1x1_Gate_Exec_Character_ForceRespawn | in: Character, Exec | out: ExecOut
162. BrickComponentType_Exec_Character_GetAim | bricks: B_1x1_Gate_Exec_Character_GetAim | in: Character, Exec | out: Direction, Direction.X, Direction.Y, Direction.Z, ExecOut, Location, Location.X, Location.Y, Location.Z
163. BrickComponentType_Exec_Character_GetDisplayName | bricks: B_1x1_Gate_Exec_Character_GetDisplayName | in: Character, Exec | out: DisplayName, ExecOut
164. BrickComponentType_Exec_Character_GetEquippedItem | bricks: B_1x1_Gate_Exec_Character_GetEquippedItem | in: Character, Exec | out: ExecOut, Item
165. BrickComponentType_Exec_Character_GetHealth | bricks: B_1x1_Gate_Exec_Character_GetHealth | in: Character, Exec | out: ExecOut, Health
166. BrickComponentType_Exec_Character_GetMaxHealth | bricks: B_1x1_Gate_Exec_Character_GetMaxHealth | in: Character, Exec | out: ExecOut, MaxHealth
167. BrickComponentType_Exec_Character_GetUserId | bricks: B_1x1_Gate_Exec_Character_GetUserId | in: Character, Exec | out: ExecOut, UserId
168. BrickComponentType_Exec_Character_HasRole | bricks: B_1x1_Gate_Exec_Character_HasRole | in: Character, Exec, Role | out: ExecOut, bHasRole
169. BrickComponentType_Exec_Character_SetCanRespawn | bricks: B_1x1_Gate_Exec_Character_SetCanRespawn | in: Character, Exec, bCanRespawn | out: ExecOut
170. BrickComponentType_Exec_Character_SetGravity | bricks: B_1x1_Gate_Exec_Character_SetGravity | in: Character, Exec, Scale | out: ExecOut
171. BrickComponentType_Exec_Character_SetHealth | bricks: B_1x1_Gate_Exec_Character_SetHealth | in: Character, Exec, Health | out: ExecOut
172. BrickComponentType_Exec_Character_SetMaxHealth | bricks: B_1x1_Gate_Exec_Character_SetMaxHealth | in: Character, Exec, MaxHealth | out: ExecOut
173. BrickComponentType_Exec_Character_SetTeam | bricks: B_1x1_Gate_Exec_Character_SetTeam | in: Character, Exec, Team | out: ExecOut
174. BrickComponentType_Exec_Character_Teleport | bricks: B_1x1_Gate_Exec_Character_Teleport | in: Character, Exec, TeleportDestination | out: ExecOut
175. BrickComponentType_Exec_Entity_IsValid | bricks: B_1x1_Gate_Exec_Entity_IsValid | in: Entity, Exec | out: ExecOut, bIsValid
176. BrickComponentType_Exec_Entity_SetGravity | bricks: B_1x1_Gate_Exec_Entity_SetGravity | in: Entity, Exec, Scale | out: ExecOut
177. BrickComponentType_Exec_Entity_SetLocation | bricks: B_1x1_Gate_Exec_Entity_SetLocation | in: Entity, Exec, Location, Location.X, Location.Y, Location.Z | out: ExecOut
178. BrickComponentType_Exec_Entity_SetRotation | bricks: B_1x1_Gate_Exec_Entity_SetRotation | in: Entity, Exec, Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw | out: ExecOut
179. BrickComponentType_Exec_Entity_SetVelocity | bricks: B_1x1_Gate_Exec_Entity_SetVelocity | in: Entity, Exec, Velocity, Velocity.X, Velocity.Y, Velocity.Z | out: ExecOut
180. BrickComponentType_Exec_Entity_SetVisible | bricks: B_1x1_Gate_Exec_Entity_SetVisible | in: Entity, Exec, bVisible | out: ExecOut
181. BrickComponentType_Exec_FindPlayerByName | bricks: B_1x1_Gate_Exec_FindPlayerByName | in: Exec, Name | out: ExecOut, PlayerState, bFound
182. BrickComponentType_Exec_Gamemode_EndRound | bricks: B_1x1_Gate_Exec_Gamemode_EndRound | in: Exec, WinningTeam | out: ExecOut
183. BrickComponentType_Exec_Gamemode_GetCurrentRound | bricks: B_1x1_Gate_Exec_Gamemode_GetCurrentRound | in: Exec | out: CurrentRound, ExecOut
184. BrickComponentType_Exec_Gamemode_GetIsRoundInProgress | bricks: B_1x1_Gate_Exec_Gamemode_GetIsRoundInProgress | in: Exec | out: ExecOut, bIsRoundInProgress
185. BrickComponentType_Exec_Gamemode_Leaderboard_AddScore | bricks: B_1x1_Gate_Exec_Gamemode_Leaderboard_AddScore | in: Exec, LeaderboardName, PlayerState, Score | out: ExecOut
186. BrickComponentType_Exec_Gamemode_Leaderboard_ClearAllScores | bricks: B_1x1_Gate_Exec_Gamemode_Leaderboard_ClearAllScores | in: Exec, LeaderboardName | out: ExecOut
187. BrickComponentType_Exec_Gamemode_Leaderboard_RemoveScore | bricks: B_1x1_Gate_Exec_Gamemode_Leaderboard_RemoveScore | in: Exec, LeaderboardName, PlayerState | out: ExecOut
188. BrickComponentType_Exec_Gamemode_Leaderboard_SetScore | bricks: B_1x1_Gate_Exec_Gamemode_Leaderboard_SetScore | in: Exec, LeaderboardName, PlayerState, Score | out: ExecOut
189. BrickComponentType_Exec_Gamemode_PlayerWins | bricks: B_1x1_Gate_Exec_Gamemode_PlayerWins | in: Exec, WinningPlayerState | out: ExecOut
190. BrickComponentType_Exec_Gamemode_TeamWins | bricks: B_1x1_Gate_Exec_Gamemode_TeamWins | in: Exec, WinningTeam | out: ExecOut
191. BrickComponentType_Exec_GetInputs | bricks: B_1x1_Gate_Exec_GetInputs | in: Character, Exec | out: ExecOut, InputForward, InputMouseWheel, InputPitch, InputRight, InputRoll, InputUp, InputYaw, bPressedC, bPressedE, bPressedLeftMouse, bPressedQ, bPressedRightMouse
192. BrickComponentType_Exec_GetProperties | bricks: B_1x1_Gate_Exec_GetProperties | in: Brick, Exec | out: ExecOut
193. BrickComponentType_Exec_GetProperty | bricks: B_1x1_Gate_Exec_GetProperty | in: Brick, Exec, PropertyName | out: ExecOut, Value
194. BrickComponentType_Exec_MapVar_Assign | bricks: B_1x1_Gate_Exec_MapVar_Assign | in: Exec, Value | out: ExecOut
195. BrickComponentType_Exec_MapVar_Clear | bricks: B_1x1_Gate_Exec_MapVar_Clear | in: Exec | out: ExecOut
196. BrickComponentType_Exec_MapVar_Get | bricks: B_1x1_Gate_Exec_MapVar_Get | in: - | out: Output
197. BrickComponentType_Exec_MapVar_RemoveElement | bricks: B_1x1_Gate_Exec_MapVar_RemoveElement | in: Exec, Key | out: ExecOut, bFound
198. BrickComponentType_Exec_MapVar_SetElement | bricks: B_1x1_Gate_Exec_MapVar_SetElement | in: Exec, Key, Value | out: ExecOut
199. BrickComponentType_Exec_PlayClientAudio | bricks: B_1x1_Gate_Exec_PlayClientAudio | in: AudioDescriptor, Exec, PitchMultiplier, PlayerState, VolumeMultiplier | out: ExecOut
200. BrickComponentType_Exec_PlayGlobalAudio | bricks: B_1x1_Gate_Exec_PlayGlobalAudio | in: AudioDescriptor, Exec, PitchMultiplier, VolumeMultiplier | out: ExecOut

Entries 201-427 follow in the next chunk.
201. BrickComponentType_Exec_PlayerState_DisplayText | bricks: B_1x1_Gate_Exec_PlayerState_DisplayText | in: Anchor, Angle, Easing, EasingFunction, Exec, FontColor, FontColor.A, FontColor.B, FontColor.G, FontColor.R, FontSize, Justification, LetterSpacing, Lifetime, LineHeight, OutlineColor, OutlineColor.A, OutlineColor.B, OutlineColor.G, OutlineColor.R, OutlineWidth, Pivot, Pivot.X, Pivot.Y, PlayerState, Position, Position.X, Position.Y, Scale, Scale.X, Scale.Y, ShadowColor, ShadowColor.A, ShadowColor.B, ShadowColor.G, ShadowColor.R, ShadowOffset, ShadowOffset.X, ShadowOffset.Y, Skew, Text, TextId, Transition, WrapWidth, ZOrder, bMiteredOutline | out: ExecOut, TextIdOut
202. BrickComponentType_Exec_PlayerState_GetAim | bricks: B_1x1_Gate_Exec_PlayerState_GetAim | in: Exec, PlayerState | out: Direction, Direction.X, Direction.Y, Direction.Z, ExecOut, Location, Location.X, Location.Y, Location.Z
203. BrickComponentType_Exec_PlayerState_GetDisplayName | bricks: B_1x1_Gate_Exec_PlayerState_GetDisplayName | in: Exec, PlayerState | out: DisplayName, ExecOut
204. BrickComponentType_Exec_PlayerState_GetScore | bricks: B_1x1_Gate_Exec_PlayerState_GetScore | in: Exec, LeaderboardName, PlayerState | out: ExecOut, Score, bHasScore
205. BrickComponentType_Exec_PlayerState_GetTeam | bricks: B_1x1_Gate_Exec_PlayerState_GetTeam | in: Exec, PlayerState | out: ExecOut, Team
206. BrickComponentType_Exec_PlayerState_GetUserId | bricks: B_1x1_Gate_Exec_PlayerState_GetUserId | in: Exec, PlayerState | out: ExecOut, UserId
207. BrickComponentType_Exec_PlayerState_HasRole | bricks: B_1x1_Gate_Exec_PlayerState_HasRole | in: Exec, PlayerState, Role | out: ExecOut, bHasRole
208. BrickComponentType_Exec_PlayerState_SendChatMessage | bricks: B_1x1_Gate_Exec_PlayerState_SendChatMessage | in: Exec, Message, PlayerState | out: ExecOut
209. BrickComponentType_Exec_PlayerState_SendStatusMessage | bricks: B_1x1_Gate_Exec_PlayerState_SendStatusMessage | in: Exec, Message, PlayerState | out: ExecOut
210. BrickComponentType_Exec_PlayerState_SetTeam | bricks: B_1x1_Gate_Exec_PlayerState_SetTeam | in: Exec, PlayerState, Team | out: ExecOut
211. BrickComponentType_Exec_PlayerState_ShowMessageBox | bricks: B_1x1_Gate_Exec_PlayerState_ShowMessageBox | in: Exec, Message, PlayerState, Title | out: ExecOut
212. BrickComponentType_Exec_PlayerState_ShowOKCancelBox | bricks: B_1x1_Gate_Exec_PlayerState_ShowOKCancelBox | in: Exec, Message, PlayerState, Title | out: Canceled, ExecOut, OK
213. BrickComponentType_Exec_PlayerState_ShowTextInputBox | bricks: B_1x1_Gate_Exec_PlayerState_ShowTextInputBox | in: DefaultValue, Exec, Message, PlayerState, Title | out: Canceled, ExecOut, OK, Text
214. BrickComponentType_Exec_PlayerState_ShowYesNoBox | bricks: B_1x1_Gate_Exec_PlayerState_ShowYesNoBox | in: Exec, Message, PlayerState, Title | out: ExecOut, No, Yes
215. BrickComponentType_Exec_PrintToConsole | bricks: B_1x1_Gate_Exec_PrintToConsole | in: Exec, Message | out: ExecOut
216. BrickComponentType_Exec_SendCustomEvent | bricks: B_1x1_Gate_Exec_SendCustomEvent | in: DataIn1, DataIn2, DataIn3, DataIn4, DataIn5, DataIn6, DataIn7, DataIn8, Exec | out: ExecOut
217. BrickComponentType_Exec_SendGlobalCustomEvent | bricks: B_1x1_Gate_Exec_SendGlobalCustomEvent | in: DataIn1, DataIn2, DataIn3, DataIn4, DataIn5, DataIn6, DataIn7, DataIn8, Exec | out: ExecOut
218. BrickComponentType_Exec_SetBrickProperty | bricks: B_1x1_Gate_Exec_SetBrickProperty | in: Brick, BrickProperty, Exec, Value | out: ExecOut
219. BrickComponentType_Exec_SetComponentProperty | bricks: B_1x1_Gate_Exec_SetComponentProperty | in: Component, Exec, PropertyName, Value | out: ExecOut
220. BrickComponentType_Exec_SetGravityOfEntity | bricks: B_1x1_Gate_Exec_SetGravityOfEntity | in: Entity, Exec, Scale | out: ExecOut
221. BrickComponentType_Exec_SetLocationOfEntity | bricks: B_1x1_Gate_Exec_SetLocationOfEntity | in: Entity, Exec, Location, Location.X, Location.Y, Location.Z | out: ExecOut
222. BrickComponentType_Exec_SetRotationOfEntity | bricks: B_1x1_Gate_Exec_SetRotationOfEntity | in: Entity, Exec, Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw | out: ExecOut
223. BrickComponentType_Exec_SetVelocityOfEntity | bricks: B_1x1_Gate_Exec_SetVelocityOfEntity | in: Entity, Exec, Velocity, Velocity.X, Velocity.Y, Velocity.Z | out: ExecOut
224. BrickComponentType_Exec_SpawnExplosion | bricks: B_1x1_Gate_Exec_SpawnExplosion | in: Exec, Location, Location.X, Location.Y, Location.Z, Scale | out: ExecOut
225. BrickComponentType_Exec_SpawnExplosionAt | bricks: B_1x1_Gate_Exec_SpawnExplosionAt | in: Entity, Exec, Scale | out: ExecOut
226. BrickComponentType_Exec_Sweep | bricks: B_1x1_Gate_Exec_Sweep, B_1x1_Gate_Exec_Sweep_V2 | in: AdditionalIgnoredEntities, CollisionChannel, Direction, Direction.X, Direction.Y, Direction.Z, Distance, Exec, IgnoreEntity, Origin, Origin.X, Origin.Y, Origin.Z, Radius, bDetectBricks, bDetectMap, bDetectPhysics, bDetectPlayers1, bDetectPlayers2, bDetectPlayers3, bDetectPlayers4, bIgnoreOwningGrid, bRelative | out: ExecOut, Hit, HitBrick, HitColor, HitDistance, HitEntity, HitLocation, HitNormal, Miss
227. BrickComponentType_Exec_SweepSimple | bricks: B_1x1_Gate_Exec_SweepSimple | in: CollisionChannel, Distance, Exec, Radius, SpreadConeAngle | out: ExecOut, Hit, HitBrick, HitColor, HitDistance, HitEntity, HitLocation, HitNormal, Miss
228. BrickComponentType_Exec_Team_GetMembers | bricks: B_1x1_Gate_Exec_Team_GetMembers | in: Array, Exec, Team | out: ExecOut
229. BrickComponentType_Exec_Team_SetColor | bricks: B_1x1_Gate_Exec_Team_SetColor | in: Color, Color.A, Color.B, Color.G, Color.R, Exec, Team | out: ExecOut
230. BrickComponentType_Exec_Team_SetName | bricks: B_1x1_Gate_Exec_Team_SetName | in: Exec, Name, Team | out: ExecOut
231. BrickComponentType_Exec_Team_SetScore | bricks: B_1x1_Gate_Exec_Team_SetScore | in: Exec, LeaderboardName, Score, Team | out: ExecOut
232. BrickComponentType_FloatToString | bricks: B_1x1_Gate_FloatToString | in: Input | out: Output
233. BrickComponentType_GateExec | bricks: B_1x1_Gate | in: Exec | out: ExecOut
234. BrickComponentType_GateInput | bricks: B_1x1_Gate | in: - | out: Output
235. BrickComponentType_GateOutput | bricks: B_1x1_Gate | in: Input | out: -
236. BrickComponentType_GetUnixTime | bricks: B_1x1_Gate_Expr_GetUnixTime | in: - | out: Output
237. BrickComponentType_IntegerToString | bricks: B_1x1_Gate_IntegerToString | in: Input | out: Output
238. BrickComponentType_Internal_AerodynamicSurfaceBase | bricks: B_1x1_Gate, B_1x1_Gate_Aerodynamic_Surface | in: Control, bDiscoverable, bEnabled | out: -
239. BrickComponentType_Internal_AerodynamicSurfaceVertical | bricks: B_1x1_Gate, B_1x1_Gate_Aerodynamic_Surface_Vertical | in: Control, bDiscoverable, bEnabled | out: -
240. BrickComponentType_Internal_BotSpawn | bricks: B_1x1_Gate_BotSpawnPoint | in: Agression, CharacterToPossess, DamageTypeResistances, FollowDistance, Jumpyness, LookAtTarget, MaxHealth, MinRespawnTime, MoveSpeedScale, MovementType, Name, PerceptionDistance, PerceptionFieldOfView, RespawnTime, SpawnEffect, StartingHealth, Team, Weapon, bCanRespawn, bClearInventoryOnRespawn, bDamageable, bDieWhenParentGridDeleted, bFillAmmoOnRespawn, bRespawnEnabled, bRespawnWhenFarAway, bSpawnAsSpectator, bStartEnabled | out: DistanceToTarget, FocusCharacter, SpawnedCharacter
241. BrickComponentType_Internal_ReadBrick | bricks: B_1x1_Gate_ReadBrick | in: - | out: Brick
242. BrickComponentType_Random | bricks: B_1x1_Gate_Expr_Random | in: Exec, Max, Min | out: ExecOut, Output
243. BrickComponentType_Stopwatch | bricks: B_1x1_Gate_Stopwatch | in: Limit, Pause, Restart, Resume | out: Expired, Time
244. BrickComponentType_StringSplit | bricks: B_1x1_Gate_Expr_StringSplit | in: Delimiter, Input | out: Left, Output, Right, bFound
245. BrickComponentType_Tween | bricks: B_1x1_Gate_Expr_Tween | in: Direction, Duration, Function, Target | out: Arrived, Value
246. BrickComponentType_WireGraph_EdgeDetector | bricks: B_1x1_Gate_Expr_EdgeDetector | in: Input | out: FallingEdge, RisingEdge
247. BrickComponentType_WireGraph_Union | bricks: B_1x1_Gate_Union, B_1x1_Gate_Union_A-G (A,B,C,D,E,F,G) | in: Input | out: Output
248. BrickComponentType_ZoneEvent_BrickChanged | bricks: B_1x1_Gate_Exec_Event_BrickChanged | in: Zone | out: Brick, Character, Exec
249. BrickComponentType_ZoneEvent_BrickRemoved | bricks: B_1x1_Gate_Exec_Event_BrickRemoved | in: Zone | out: Brick, Character, Exec
250. BrickComponentType_ZoneEvent_CharacterEntered | bricks: B_1x1_Gate_Exec_Event_CharacterEntered | in: TagFilter, Zone, bCollisionEnabled_Player, bCollisionEnabled_Player1, bCollisionEnabled_Player2, bCollisionEnabled_Player3 | out: Character, Exec
251. BrickComponentType_ZoneEvent_CharacterLeft | bricks: B_1x1_Gate_Exec_Event_CharacterLeft | in: TagFilter, Zone, bCollisionEnabled_Player, bCollisionEnabled_Player1, bCollisionEnabled_Player2, bCollisionEnabled_Player3 | out: Character, Exec
252. BrickComponentType_ZoneEvent_EntityEntered | bricks: B_1x1_Gate_Exec_Event_EntityEntered | in: TagFilter, Zone | out: Entity, Exec
253. BrickComponentType_ZoneEvent_EntityLeft | bricks: B_1x1_Gate_Exec_Event_EntityLeft | in: TagFilter, Zone | out: Entity, Exec
254. BrickComponentType_ZoneEvent_ProjectileEntered | bricks: B_1x1_Gate_Exec_Event_ProjectileEntered | in: Zone | out: Character, Exec, Projectile, Weapon, WeaponName
255. BrickComponentType_ZoneEvent_ProjectileLeft | bricks: B_1x1_Gate_Exec_Event_ProjectileLeft | in: Zone | out: Character, Exec, Projectile, Weapon, WeaponName

Entries 256-427 follow in the next chunk.
256. BrickComponentType_Exec_Character_GetFromController | bricks: B_1x1_Gate_Exec_Character_GetFromController | in: Exec, PlayerState | out: Character, ExecOut
257. BrickComponentType_Exec_PlayerState_GetFromEntity | bricks: B_1x1_Gate_Exec_PlayerState_GetFromEntity | in: Entity, Exec | out: ExecOut, PlayerState
258. BrickComponentType_Exec_Event_CharacterDamaged | bricks: B_1x1_Gate_Exec_Event_CharacterDamaged | in: - | out: Character, Damage, DamageType, Exec, InstigatorCharacter
259. BrickComponentType_Exec_Event_CharacterDied | bricks: B_1x1_Gate_Exec_Event_CharacterDied | in: - | out: Character, DamageType, Exec, InstigatorCharacter
260. BrickComponentType_Exec_Event_CharacterFiredWeapon | bricks: B_1x1_Gate_Exec_Event_CharacterFiredWeapon | in: - | out: Character, Exec, Weapon, WeaponName
261. BrickComponentType_Exec_Event_CharacterSpawned | bricks: B_1x1_Gate_Exec_Event_CharacterSpawned | in: - | out: Character, Exec
262. BrickComponentType_Exec_Event_ControllerJoined | bricks: B_1x1_Gate_Exec_Event_ControllerJoined | in: - | out: Exec, PlayerState, UserId, UserName
263. BrickComponentType_Exec_Event_ControllerJoinedTeam | bricks: B_1x1_Gate_Exec_Event_ControllerJoinedTeam | in: - | out: Exec, PlayerState, Team
264. BrickComponentType_Exec_Event_ControllerLeft | bricks: B_1x1_Gate_Exec_Event_ControllerLeft | in: - | out: Exec, PlayerState, UserId, UserName
265. BrickComponentType_Exec_Event_ControllerLeftTeam | bricks: B_1x1_Gate_Exec_Event_ControllerLeftTeam | in: - | out: Exec, PlayerState, Team
266. BrickComponentType_Exec_Event_Loaded | bricks: B_1x1_Gate_Exec_Event_Loaded | in: - | out: ExecOut
267. BrickComponentType_Exec_Event_RoundEnd | bricks: B_1x1_Gate_Exec_Event_RoundEnd | in: - | out: ExecOut, RoundNumber
268. BrickComponentType_Exec_Event_RoundStart | bricks: B_1x1_Gate_Exec_Event_RoundStart | in: - | out: ExecOut, RoundNumber
269. BrickComponentType_Exec_Event_WholeGridInteracted | bricks: B_1x1_Gate_Exec_Event_WholeGridInteracted | in: - | out: Character, Exec, bHeld
270. BrickComponentType_Exec_Event_WholeGridTargeted | bricks: B_1x1_Gate_Exec_Event_WholeGridTargeted | in: - | out: CharacterThatJustHit, Damage, Exec, Targeted, WeaponNameThatJustHit, WeaponThatJustHit
271. BrickComponentType_Exec_Event_Custom | bricks: B_1x1_Gate_Exec_Event_Custom | in: - | out: DataOut1, DataOut2, DataOut3, DataOut4, DataOut5, DataOut6, DataOut7, DataOut8, ExecOut
272. BrickComponentType_Exec_Event_CustomGlobal | bricks: B_1x1_Gate_Exec_Event_CustomGlobal | in: - | out: DataOut1, DataOut2, DataOut3, DataOut4, DataOut5, DataOut6, DataOut7, DataOut8, ExecOut
273. BrickComponentType_Exec_Event_ChatCommand | bricks: B_1x1_Gate_Exec_Event_ChatCommand | in: - | out: Arguments, ExecOut, PlayerState
274. BrickComponentType_Exec_FillArrayFromPlayers | bricks: B_1x1_Gate_Exec_FillArrayFromPlayers | in: Array, Exec | out: ExecOut
275. BrickComponentType_Exec_FillArrayFromTeamMembers | bricks: B_1x1_Gate_Exec_FillArrayFromTeamMembers | in: Array, Exec, Team | out: ExecOut
276. BrickComponentType_Exec_FillArrayFromZoneCharacters | bricks: B_1x1_Gate_Exec_FillArrayFromZoneCharacters | in: Array, Exec, Zone | out: ExecOut
277. BrickComponentType_Exec_FillArrayFromZoneEntities | bricks: B_1x1_Gate_Exec_FillArrayFromZoneEntities | in: Array, Exec, Zone | out: ExecOut
278. BrickComponentType_Exec_FillArrayFromZonePlayers | bricks: B_1x1_Gate_Exec_FillArrayFromZonePlayers | in: Array, Exec, Zone | out: ExecOut
279. PB_Gate_ConstantValue | bricks: PB_Gate_ConstantValue | in: - | out: Output
280. PB_Gate_Cycle | bricks: PB_Gate_Cycle | in: Count, Exec, ExecDown | out: ExecOut, ExecOutDown, Output
281. PB_Gate_FunctionCall | bricks: PB_Gate_FunctionCall | in: Definition, Exec, Input0, Input1, Input2, Input3, Input4, Input5, Input6, Input7 | out: Completed, IterationsExecuted, Output0, Output1, Output2, Output3, Output4, Output5, Output6, Output7, bAborted
282. PB_Gate_QueueSeconds | bricks: PB_Gate_QueueSeconds | in: DataIn1, DataIn2, DataIn3, DataIn4, DataIn5, DataIn6, DataIn7, DataIn8, ExecIn, SecondsToWait | out: DataOut1, DataOut2, DataOut3, DataOut4, DataOut5, DataOut6, DataOut7, DataOut8, ExecOut
283. PB_Gate_QueueTicks | bricks: PB_Gate_QueueTicks | in: DataIn1, DataIn2, DataIn3, DataIn4, DataIn5, DataIn6, DataIn7, DataIn8, ExecIn, TicksToWait | out: DataOut1, DataOut2, DataOut3, DataOut4, DataOut5, DataOut6, DataOut7, DataOut8, ExecOut
284. BrickComponentType_Expr_Abs | bricks: B_1x1_Gate_Expr_Abs | in: Input | out: Output
285. BrickComponentType_Expr_Acos | bricks: B_1x1_Gate_Expr_Acos | in: Input | out: Output
286. BrickComponentType_Expr_Asin | bricks: B_1x1_Gate_Expr_Asin | in: Input | out: Output
287. BrickComponentType_Expr_Atan | bricks: B_1x1_Gate_Expr_Atan | in: Input | out: Output
288. BrickComponentType_Expr_Atan2 | bricks: B_1x1_Gate_Expr_Atan2 | in: X, Y | out: Output
289. BrickComponentType_Expr_BitwiseAnd | bricks: B_1x1_Gate_Expr_BitwiseAnd | in: A, B | out: Output
290. BrickComponentType_Expr_BitwiseNand | bricks: B_1x1_Gate_Expr_BitwiseNand | in: A, B | out: Output
291. BrickComponentType_Expr_BitwiseNor | bricks: B_1x1_Gate_Expr_BitwiseNor | in: A, B | out: Output
292. BrickComponentType_Expr_BitwiseNot | bricks: B_1x1_Gate_Expr_BitwiseNot | in: Input | out: Output
293. BrickComponentType_Expr_BitwiseOr | bricks: B_1x1_Gate_Expr_BitwiseOr | in: A, B | out: Output
294. BrickComponentType_Expr_BitwiseShiftLeft | bricks: B_1x1_Gate_Expr_BitwiseShiftLeft | in: A, B | out: Output
295. BrickComponentType_Expr_BitwiseShiftRight | bricks: B_1x1_Gate_Expr_BitwiseShiftRight | in: A, B | out: Output
296. BrickComponentType_Expr_BitwiseXor | bricks: B_1x1_Gate_Expr_BitwiseXor | in: A, B | out: Output
297. BrickComponentType_Expr_Clamp | bricks: B_1x1_Gate_Expr_Clamp | in: Input, Max, Min | out: Output
298. BrickComponentType_Expr_Cos | bricks: B_1x1_Gate_Expr_Cos | in: Input | out: Output
299. BrickComponentType_Expr_Cosh | bricks: B_1x1_Gate_Expr_Cosh | in: Input | out: Output
300. BrickComponentType_Expr_DegreesToRadians | bricks: B_1x1_Gate_Expr_DegreesToRadians | in: Input | out: Output
301. BrickComponentType_Expr_Exp | bricks: B_1x1_Gate_Expr_Exp | in: Input | out: Output
302. BrickComponentType_Expr_Exp10 | bricks: B_1x1_Gate_Expr_Exp10 | in: Input | out: Output
303. BrickComponentType_Expr_Exp2 | bricks: B_1x1_Gate_Expr_Exp2 | in: Input | out: Output
304. BrickComponentType_Expr_ExpMinus1 | bricks: B_1x1_Gate_Expr_ExpMinus1 | in: Input | out: Output
305. BrickComponentType_Expr_FloatToInt | bricks: B_1x1_Gate_Expr_FloatToInt | in: Input | out: Output
306. BrickComponentType_Expr_IntToFloat | bricks: B_1x1_Gate_Expr_IntToFloat | in: Input | out: Output
307. BrickComponentType_Expr_InverseLerp | bricks: B_1x1_Gate_Expr_InverseLerp | in: A, B, Value | out: Output
308. BrickComponentType_Expr_Lerp | bricks: B_1x1_Gate_Expr_Lerp | in: A, Alpha, B | out: Output
309. BrickComponentType_Expr_Ln | bricks: B_1x1_Gate_Expr_Ln | in: Input | out: Output
310. BrickComponentType_Expr_Log | bricks: B_1x1_Gate_Expr_Log | in: Base, Input | out: Output
311. BrickComponentType_Expr_Log10 | bricks: B_1x1_Gate_Expr_Log10 | in: Input | out: Output
312. BrickComponentType_Expr_Log2 | bricks: B_1x1_Gate_Expr_Log2 | in: Input | out: Output
313. BrickComponentType_Expr_Max | bricks: B_1x1_Gate_Expr_Max | in: A, B | out: Output
314. BrickComponentType_Expr_Min | bricks: B_1x1_Gate_Expr_Min | in: A, B | out: Output
315. BrickComponentType_Expr_ModFloored | bricks: B_1x1_Gate_Expr_ModFloored | in: A, B | out: Output
316. BrickComponentType_Expr_Negate | bricks: B_1x1_Gate_Expr_Negate | in: Input | out: Output
317. BrickComponentType_Expr_Pow | bricks: B_1x1_Gate_Expr_Pow | in: Base, Exponent | out: Output
318. BrickComponentType_Expr_RadiansToDegrees | bricks: B_1x1_Gate_Expr_RadiansToDegrees | in: Input | out: Output
319. BrickComponentType_Expr_Round | bricks: B_1x1_Gate_Expr_Round | in: Input | out: Output
320. BrickComponentType_Expr_Sign | bricks: B_1x1_Gate_Expr_Sign | in: Input | out: Output
321. BrickComponentType_Expr_Sin | bricks: B_1x1_Gate_Expr_Sin | in: Input | out: Output
322. BrickComponentType_Expr_Sinh | bricks: B_1x1_Gate_Expr_Sinh | in: Input | out: Output
323. BrickComponentType_Expr_Smoothstep | bricks: B_1x1_Gate_Expr_Smoothstep | in: Edge0, Edge1, X | out: Output
324. BrickComponentType_Expr_Sqrt | bricks: B_1x1_Gate_Expr_Sqrt | in: Input | out: Output
325. BrickComponentType_Expr_Tan | bricks: B_1x1_Gate_Expr_Tan | in: Input | out: Output
326. BrickComponentType_Expr_Tanh | bricks: B_1x1_Gate_Expr_Tanh | in: Input | out: Output
327. BrickComponentType_Expr_Trunc | bricks: B_1x1_Gate_Expr_Trunc | in: Input | out: Output
328. BrickComponentType_Exec_Var_Assign | bricks: B_1x1_Gate_Exec_Var_Assign | in: Exec, Value | out: ExecOut
329. BrickComponentType_Exec_Var_Get | bricks: B_1x1_Gate_Exec_Var_Get | in: - | out: Output
330. BrickComponentType_Expr_ArraySort | bricks: B_1x1_Gate_Expr_ArraySort | in: Array, bDescending | out: Output
331. BrickComponentType_Expr_SortMultiple | bricks: B_1x1_Gate_Expr_SortMultiple | in: Array1, Array2, Array3, Array4, Array5, Array6, Array7, bDescending | out: Output1, Output2, Output3, Output4, Output5, Output6, Output7
332. BrickComponentType_Expr_BrickGrid_GetBrickCount | bricks: B_1x1_Gate_Expr_BrickGrid_GetBrickCount | in: BrickGrid | out: Output
333. BrickComponentType_Expr_GetBrickProperty | bricks: B_1x1_Gate_Expr_GetBrickProperty | in: Brick, PropertyName | out: Value
334. BrickComponentType_Expr_GetCharacterHealth | bricks: B_1x1_Gate_Expr_GetCharacterHealth | in: Character | out: Output
335. BrickComponentType_Expr_GetCharacterMaxHealth | bricks: B_1x1_Gate_Expr_GetCharacterMaxHealth | in: Character | out: Output
336. BrickComponentType_Expr_BrickGrid_GetBrickByIndex | bricks: B_1x1_Gate_Expr_BrickGrid_GetBrickByIndex | in: BrickGrid, Index | out: Brick, bFound
337. BrickComponentType_Expr_Brick_GetBrickGrid | bricks: B_1x1_Gate_Expr_Brick_GetBrickGrid | in: Brick | out: BrickGrid
338. BrickComponentType_Expr_BrickGrid_GetLocation | bricks: B_1x1_Gate_Expr_BrickGrid_GetLocation | in: BrickGrid | out: Location, Location.X, Location.Y, Location.Z
339. BrickComponentType_Expr_BrickGrid_GetRotation | bricks: B_1x1_Gate_Expr_BrickGrid_GetRotation | in: BrickGrid | out: Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw
340. BrickComponentType_Expr_GetTeamColor | bricks: B_1x1_Gate_Expr_GetTeamColor | in: Team | out: Color, Color.A, Color.B, Color.G, Color.R
341. BrickComponentType_Expr_GetTeamName | bricks: B_1x1_Gate_Expr_GetTeamName | in: Team | out: Name
342. BrickComponentType_Expr_GetTeamScore | bricks: B_1x1_Gate_Expr_GetTeamScore | in: LeaderboardName, Team | out: Score, bHasScore
343. BrickComponentType_Expr_Entity_GetBrickGrid | bricks: B_1x1_Gate_Expr_Entity_GetBrickGrid | in: Entity | out: BrickGrid
344. BrickComponentType_Expr_ItemToPickup | bricks: B_1x1_Gate_Expr_ItemToPickup | in: Item | out: Pickup
345. BrickComponentType_Expr_GetLocationOfBrick | bricks: B_1x1_Gate_Expr_GetLocationOfBrick | in: Brick | out: Location, Location.X, Location.Y, Location.Z
346. BrickComponentType_Expr_GetRotationOfBrick | bricks: B_1x1_Gate_Expr_GetRotationOfBrick | in: Brick | out: Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw
347. BrickComponentType_Expr_BreakColor | bricks: B_1x1_Gate_Expr_BreakColor | in: Input | out: A, B, G, R
348. BrickComponentType_Expr_BreakQuaternion | bricks: B_1x1_Gate_Expr_BreakQuaternion | in: Input | out: W, X, Y, Z
349. BrickComponentType_Expr_GetPickupOwner | bricks: B_1x1_Gate_Expr_GetPickupOwner | in: Pickup | out: Character
350. BrickComponentType_Expr_GetPickupRespawnTime | bricks: B_1x1_Gate_Expr_GetPickupRespawnTime | in: Pickup | out: Output
351. BrickComponentType_Expr_GetCharacterGravity | bricks: B_1x1_Gate_Expr_GetCharacterGravity | in: Character | out: Output
352. BrickComponentType_Expr_GetEntityGravity | bricks: B_1x1_Gate_Expr_GetEntityGravity | in: Entity | out: Output
353. BrickComponentType_Expr_StringReplace | bricks: B_1x1_Gate_Expr_StringReplace | in: Input, Replace, Search | out: Output
354. BrickComponentType_Expr_StringTrim | bricks: B_1x1_Gate_Expr_StringTrim | in: Input | out: Output
355. BrickComponentType_Expr_GetUnixTimePrecise | bricks: B_1x1_Gate_Expr_GetUnixTimePrecise | in: - | out: Output
356. BrickComponentType_Expr_Character_IsCrouching | bricks: B_1x1_Gate_Expr_Character_IsCrouching | in: Character | out: Output
357. BrickComponentType_Expr_Character_IsSprinting | bricks: B_1x1_Gate_Expr_Character_IsSprinting | in: Character | out: Output
358. BrickComponentType_Expr_Character_IsWalking | bricks: B_1x1_Gate_Expr_Character_IsWalking | in: Character | out: Output
359. BrickComponentType_Expr_Entity_GetOwner | bricks: B_1x1_Gate_Expr_Entity_GetOwner | in: Entity | out: OwnerGrid
360. BrickComponentType_Expr_ColorToHex | bricks: B_1x1_Gate_Expr_ColorToHex | in: Input | out: Output
361. BrickComponentType_Expr_ColorToSRGB | bricks: B_1x1_Gate_Expr_ColorToSRGB | in: Input | out: Output
362. BrickComponentType_Expr_ColorFromHex | bricks: B_1x1_Gate_Expr_ColorFromHex | in: Input | out: Output
363. BrickComponentType_Expr_ColorFromSRGB | bricks: B_1x1_Gate_Expr_ColorFromSRGB | in: Input | out: Output
364. BrickComponentType_Expr_StringToFloat | bricks: B_1x1_Gate_Expr_StringToFloat | in: Input | out: Output, bSuccess
365. BrickComponentType_Expr_StringToInt | bricks: B_1x1_Gate_Expr_StringToInt | in: Input | out: Output, bSuccess
366. BrickComponentType_Expr_GetCurrentTimeOfDay | bricks: B_1x1_Gate_Expr_GetCurrentTimeOfDay | in: - | out: TimeOfDay
367. BrickComponentType_Expr_GetCurrentTimeSeconds | bricks: B_1x1_Gate_Expr_GetCurrentTimeSeconds | in: - | out: Output

Entries 368-427 follow in the next chunk.
368. BrickComponentType_Expr_GetWaterHeight | bricks: B_1x1_Gate_Expr_GetWaterHeight | in: - | out: WaterHeight
369. BrickComponentType_Expr_Character_GetIsMoving | bricks: B_1x1_Gate_Expr_Character_GetIsMoving | in: Character | out: Output
370. BrickComponentType_Expr_Character_GetEquippedItem | bricks: B_1x1_Gate_Expr_Character_GetEquippedItem | in: Character | out: Item
371. BrickComponentType_Expr_Entity_GetLocationPrecise | bricks: B_1x1_Gate_Expr_Entity_GetLocationPrecise | in: Entity | out: Output
372. BrickComponentType_Expr_Entity_GetAngularVelocityPrecise | bricks: B_1x1_Gate_Expr_Entity_GetAngularVelocityPrecise | in: Entity | out: Output
373. BrickComponentType_Expr_Entity_GetVelocityPrecise | bricks: B_1x1_Gate_Expr_Entity_GetVelocityPrecise | in: Entity | out: Output
374. BrickComponentType_Expr_GetGravityOfEntity | bricks: B_1x1_Gate_Expr_GetGravityOfEntity | in: Entity | out: Output
375. BrickComponentType_Expr_Entity_GetLocationOfEntityPrecise | bricks: B_1x1_Gate_Expr_Entity_GetLocationOfEntityPrecise | in: Entity | out: Location, Location.X, Location.Y, Location.Z
376. BrickComponentType_Expr_Entity_GetRotationOfEntityPrecise | bricks: B_1x1_Gate_Expr_Entity_GetRotationOfEntityPrecise | in: Entity | out: Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw
377. BrickComponentType_Expr_Entity_GetAngularVelocityOfEntityPrecise | bricks: B_1x1_Gate_Expr_Entity_GetAngularVelocityOfEntityPrecise | in: Entity | out: AngularVelocity, AngularVelocity.X, AngularVelocity.Y, AngularVelocity.Z
378. BrickComponentType_Expr_Entity_GetVelocityOfEntityPrecise | bricks: B_1x1_Gate_Expr_Entity_GetVelocityOfEntityPrecise | in: Entity | out: Velocity, Velocity.X, Velocity.Y, Velocity.Z
379. BrickComponentType_Expr_Entity_GetLocationOfBrickPrecise | bricks: B_1x1_Gate_Expr_Entity_GetLocationOfBrickPrecise | in: Brick | out: Location, Location.X, Location.Y, Location.Z
380. BrickComponentType_Expr_Entity_GetRotationOfBrickPrecise | bricks: B_1x1_Gate_Expr_Entity_GetRotationOfBrickPrecise | in: Brick | out: Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw
381. BrickComponentType_Expr_Entity_GetRotationOfEntity | bricks: B_1x1_Gate_Expr_Entity_GetRotationOfEntity | in: Entity | out: Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw
382. BrickComponentType_Expr_Entity_GetLocationOfEntity | bricks: B_1x1_Gate_Expr_Entity_GetLocationOfEntity | in: Entity | out: Location, Location.X, Location.Y, Location.Z
383. BrickComponentType_Expr_Entity_GetVelocityOfEntity | bricks: B_1x1_Gate_Expr_Entity_GetVelocityOfEntity | in: Entity | out: Velocity, Velocity.X, Velocity.Y, Velocity.Z
384. BrickComponentType_Expr_Entity_GetAngularVelocityOfEntity | bricks: B_1x1_Gate_Expr_Entity_GetAngularVelocityOfEntity | in: Entity | out: AngularVelocity, AngularVelocity.X, AngularVelocity.Y, AngularVelocity.Z
385. BrickComponentType_Expr_Entity_GetLocationOfBrick | bricks: B_1x1_Gate_Expr_Entity_GetLocationOfBrick | in: Brick | out: Location, Location.X, Location.Y, Location.Z
386. BrickComponentType_Expr_Entity_GetRotationOfBrick | bricks: B_1x1_Gate_Expr_Entity_GetRotationOfBrick | in: Brick | out: Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw
387. BrickComponentType_Expr_GetBrickLocation | bricks: B_1x1_Gate_Expr_GetBrickLocation | in: Brick | out: Location, Location.X, Location.Y, Location.Z
388. BrickComponentType_Expr_GetBrickRotation | bricks: B_1x1_Gate_Expr_GetBrickRotation | in: Brick | out: Rotation, Rotation.Pitch, Rotation.Roll, Rotation.Yaw
389. BrickComponentType_Expr_Entity_GetAim | bricks: B_1x1_Gate_Expr_Entity_GetAim | in: Entity | out: Direction, Direction.X, Direction.Y, Direction.Z, Location, Location.X, Location.Y, Location.Z
390. BrickComponentType_Expr_Character_GetAimDirection | bricks: B_1x1_Gate_Expr_Character_GetAimDirection | in: Character | out: Direction, Direction.X, Direction.Y, Direction.Z
391. BrickComponentType_Expr_Character_GetAimLocation | bricks: B_1x1_Gate_Expr_Character_GetAimLocation | in: Character | out: Location, Location.X, Location.Y, Location.Z
392. BrickComponentType_Expr_PlayerState_GetAimDirection | bricks: B_1x1_Gate_Expr_PlayerState_GetAimDirection | in: PlayerState | out: Direction, Direction.X, Direction.Y, Direction.Z
393. BrickComponentType_Expr_PlayerState_GetAimLocation | bricks: B_1x1_Gate_Expr_PlayerState_GetAimLocation | in: PlayerState | out: Location, Location.X, Location.Y, Location.Z
394. BrickComponentType_Expr_Entity_GetAimDirection | bricks: B_1x1_Gate_Expr_Entity_GetAimDirection | in: Entity | out: Direction, Direction.X, Direction.Y, Direction.Z
395. BrickComponentType_Expr_Entity_GetAimLocation | bricks: B_1x1_Gate_Expr_Entity_GetAimLocation | in: Entity | out: Location, Location.X, Location.Y, Location.Z
396. BrickComponentType_Expr_Character_IsInVehicle | bricks: B_1x1_Gate_Expr_Character_IsInVehicle | in: Character | out: Output
397. BrickComponentType_Expr_Character_GetVehicle | bricks: B_1x1_Gate_Expr_Character_GetVehicle | in: Character | out: BrickGrid
398. BrickComponentType_Expr_Character_GetVehicleSeat | bricks: B_1x1_Gate_Expr_Character_GetVehicleSeat | in: Character | out: Brick
399. BrickComponentType_Expr_Entity_IsVehicle | bricks: B_1x1_Gate_Expr_Entity_IsVehicle | in: Entity | out: Output
400. BrickComponentType_Expr_GetEntityOwner | bricks: B_1x1_Gate_Expr_GetEntityOwner | in: Entity | out: OwnerGrid
401. BrickComponentType_Expr_BrickGrid_IsVehicle | bricks: B_1x1_Gate_Expr_BrickGrid_IsVehicle | in: BrickGrid | out: Output
402. BrickComponentType_Expr_BrickGrid_GetMass | bricks: B_1x1_Gate_Expr_BrickGrid_GetMass | in: BrickGrid | out: Output
403. BrickComponentType_Expr_BrickGrid_GetCenterOfMass | bricks: B_1x1_Gate_Expr_BrickGrid_GetCenterOfMass | in: BrickGrid | out: Location, Location.X, Location.Y, Location.Z
404. BrickComponentType_Expr_Brick_GetMass | bricks: B_1x1_Gate_Expr_Brick_GetMass | in: Brick | out: Output
405. BrickComponentType_Expr_Brick_GetCenterOfMass | bricks: B_1x1_Gate_Expr_Brick_GetCenterOfMass | in: Brick | out: Location, Location.X, Location.Y, Location.Z
406. BrickComponentType_Expr_GetEntityMass | bricks: B_1x1_Gate_Expr_GetEntityMass | in: Entity | out: Output
407. BrickComponentType_Expr_GetEntityCenterOfMass | bricks: B_1x1_Gate_Expr_GetEntityCenterOfMass | in: Entity | out: Location, Location.X, Location.Y, Location.Z
408. BrickComponentType_Expr_GetBrickGridMass | bricks: B_1x1_Gate_Expr_GetBrickGridMass | in: BrickGrid | out: Output
409. BrickComponentType_Expr_GetBrickGridCenterOfMass | bricks: B_1x1_Gate_Expr_GetBrickGridCenterOfMass | in: BrickGrid | out: Location, Location.X, Location.Y, Location.Z
410. BrickComponentType_Expr_GetBrickMass | bricks: B_1x1_Gate_Expr_GetBrickMass | in: Brick | out: Output
411. BrickComponentType_Expr_GetBrickCenterOfMass | bricks: B_1x1_Gate_Expr_GetBrickCenterOfMass | in: Brick | out: Location, Location.X, Location.Y, Location.Z
412. BrickComponentType_Expr_GetCharacterAim | bricks: B_1x1_Gate_Expr_GetCharacterAim | in: Character | out: Direction, Direction.X, Direction.Y, Direction.Z, Location, Location.X, Location.Y, Location.Z
413. BrickComponentType_Expr_GetPlayerStateAim | bricks: B_1x1_Gate_Expr_GetPlayerStateAim | in: PlayerState | out: Direction, Direction.X, Direction.Y, Direction.Z, Location, Location.X, Location.Y, Location.Z
414. BrickComponentType_Expr_GetEntityAim | bricks: B_1x1_Gate_Expr_GetEntityAim | in: Entity | out: Direction, Direction.X, Direction.Y, Direction.Z, Location, Location.X, Location.Y, Location.Z
415. BrickComponentType_Expr_Character_GetAim | bricks: B_1x1_Gate_Expr_Character_GetAim | in: Character | out: Direction, Direction.X, Direction.Y, Direction.Z, Location, Location.X, Location.Y, Location.Z
416. BrickComponentType_Expr_PlayerState_GetAim | bricks: B_1x1_Gate_Expr_PlayerState_GetAim | in: PlayerState | out: Direction, Direction.X, Direction.Y, Direction.Z, Location, Location.X, Location.Y, Location.Z
417. BrickComponentType_Expr_Entity_GetAimFull | bricks: B_1x1_Gate_Expr_Entity_GetAimFull | in: Entity | out: Direction, Direction.X, Direction.Y, Direction.Z, Location, Location.X, Location.Y, Location.Z
418. BrickComponentType_Expr_GetAimDirection | bricks: B_1x1_Gate_Expr_GetAimDirection | in: Entity | out: Direction, Direction.X, Direction.Y, Direction.Z
419. BrickComponentType_Expr_GetAimLocation | bricks: B_1x1_Gate_Expr_GetAimLocation | in: Entity | out: Location, Location.X, Location.Y, Location.Z
420. BrickComponentType_Expr_Character_GetHealthFraction | bricks: B_1x1_Gate_Expr_Character_GetHealthFraction | in: Character | out: Output
421. BrickComponentType_Expr_GetPickupTimeSinceRespawn | bricks: B_1x1_Gate_Expr_GetPickupTimeSinceRespawn | in: Pickup | out: Output
422. BrickComponentType_Expr_BrickGrid_GetVelocity | bricks: B_1x1_Gate_Expr_BrickGrid_GetVelocity | in: BrickGrid | out: Velocity, Velocity.X, Velocity.Y, Velocity.Z
423. BrickComponentType_Expr_BrickGrid_GetAngularVelocity | bricks: B_1x1_Gate_Expr_BrickGrid_GetAngularVelocity | in: BrickGrid | out: AngularVelocity, AngularVelocity.X, AngularVelocity.Y, AngularVelocity.Z
424. BrickComponentType_Expr_GetGridVelocity | bricks: B_1x1_Gate_Expr_GetGridVelocity | in: BrickGrid | out: Velocity, Velocity.X, Velocity.Y, Velocity.Z
425. BrickComponentType_Expr_GetGridAngularVelocity | bricks: B_1x1_Gate_Expr_GetGridAngularVelocity | in: BrickGrid | out: AngularVelocity, AngularVelocity.X, AngularVelocity.Y, AngularVelocity.Z
426. BrickComponentType_Expr_BrickGrid_GetBrickGrid | bricks: B_1x1_Gate_Expr_BrickGrid_GetBrickGrid | in: BrickGrid | out: BrickGrid
427. BrickComponentType_Expr_GetBrickGrid | bricks: B_1x1_Gate_Expr_GetBrickGrid | in: Entity | out: BrickGrid

End of catalog (398 entries; the numbering above runs to 427, see the correction at the head of section C). Note: the last block (roughly entries 332-427) contains many near-duplicate getter families (aim, mass/center of mass, precise vs non-precise location/rotation/velocity, brick-grid getters) with several synonymous component names pointing at the same brick assets; they are reproduced as listed in the source. Some entries in this block may be alternate/legacy names for the same gate; treat display-name mapping for this block as unconfirmed until checked in game.


---

## G. Corrections and currency addendum, Dec 18, 2026

Added by the brickadia.dev tools sweep (full record: brickadia-dev-tools-census.md). The live docs CHANGELOG page was re-read in full. It carries no dates and no version headings, and its length (2,181 lines) is identical to the Dec 17 scour's record, so the page most likely has not changed since Dec 17, 2026; the items below are therefore best read as Dec 17 misses plus two genuine supersessions, not as dated news. Nothing in this section deletes the earlier record; it corrects it.

**Two Dec 17 record claims are STALE (contradicted by the live changelog top section):**

1. wirescript-deep-scour.md records (from the 1.0.0-era changelog section) that a `var`/`static var` cannot store an `any` and that an explicit `any` is a compile error. SUPERSEDED: "A `var` of type `any` (top-level, `static` or in a handler) holds a value of any kind... stored as a one-element `any[]` array and read and written at index 0"; `any[]` and `Map<K, any>` also hold values of every kind. Remaining limits: `any` in a `buffer`, record/tuple field, or enum payload is WS025; an `any` var has no ref (WS008).
2. wirescript-deep-scour.md records that BrickChanged / BrickRemoved lost their brick output in 1.0.0. SUPERSEDED: "BrickChanged and BrickRemoved now bind `brick` (the added, changed or deleted brick) and `character` (the player who did it): `on BrickChanged(zone = z) -> (brick, character) { ... }`."

**One sharpening with practice teeth:** "`on Loaded() { ... }` runs once when the chip is placed, or loaded with a world or prefab... use it in place of `on ReadBrickGrid()`, which the game no longer runs at load." Any lab practice relying on ReadBrickGrid firing at load is stale.

**Items present in the live changelog top section, absent from the Dec 17 record (undatable; page length unchanged, so probably missed rather than new):** targeted custom events (`entity.SendCustomEvent(...)` reaches only the `isObject = true` receivers in that spawned copy or grid; an untargeted send reaches only the others; `ReadBrickGrid()` gives the build its gate sits in); a custom event delivered twice to one receiver on the same tick runs both deliveries in full, and a send gate fired several times in one tick sends every time; `character.GetScale()` / `character.SetScale(scale)`; `arr.join(separator?)`, also callable as `JoinArray(a, sep?)`; `entity.SetVisibleTo(visibleTo?)`; `continue` in a `for` body (WS078 outside a loop, WS081 for statements after it); `match` on int/float/bool/string with literal arms, ranges (`1..10`), string patterns (`"say " .. rest`, `"give ${item} to ${who}"`, WS123), arm alternatives (`N | S => ...`) and guards; WS119 (`@sliced` on a loop nested inside another loop's body warns; only the outermost loop can be sliced); Sweep defaults correction ("its `detect*` flags default on, as does `ignoreOwningGrid`" - the scour's own Sweep table already lists detectBricks default true); VS Code extension 0.1.8 (stated in the docs changelog; the Marketplace listing itself was not fetched).

**Repo currency, verified Dec 18, 2026:** brickadia-community/wirescript has zero commits since Oct 17, 2026; 0 releases, 0 tags; main commit a029a3e; the repo CHANGELOG.md top version is still 2.0.2, so the baseline "GitHub main behind at 2.0.2" remains current. The docs site's changelog top section has no counterpart in the repo - the published toolchain is built from a source the public repo does not reflect, same as the Dec 17 picture.

**Unverified gaps (fetcher 429 hard stop, not source failures):** the published SDK compiler version (baseline 2.6.1; nothing contradicts it, but it could not be re-observed), the Playground's current panels/examples/SDK download (text fetch returns only the app shell; the examples themselves were enumerated on Dec 17, 2026 in wirescript-playground-examples.md, but their current state could not be re-observed in this sweep), the VS Code Marketplace listing's own version/date, the crate-level Cargo.toml version, and a full-docs Luau search. The CHANGELOG itself contains no mention of terrain.
