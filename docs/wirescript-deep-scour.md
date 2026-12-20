# Wirescript Deep Scour - findings our documentation does not already have

Baseline: pre-EA4 CL18263. This scour predates EA4; its findings describe the pre-EA4 game and docs unless a dated addendum says otherwise.

Scoured: Dec 17, 2026. Source: wirescript.brickadia.dev (the Wirescript project's own docs site), read directly, page by page.

Purpose: everything the Wirescript docs offer that our Brickadia documentation (review.md, the Documentation space, the notebook, the public repo) does NOT already have. Every item names the exact docs page it came from. Signatures are quoted exactly where the docs give them exactly. Where the docs and Sean's in-game ground truth reads differ, the difference is flagged, never overwritten (Sean's reads win; see "Conflicts and flags" at the end).

This file is the sourced findings record. 20 settled items from it were merged into review.md on Dec 17, 2026 (see the Consolidation merge section in review.md); the rest remains findings only, not merged into the spaces, the repo, or the notebook.

## Coverage - what was actually read

Reference pages read IN FULL (browser line counts):

| Page | Lines | URL path |
| --- | --- | --- |
| Syntax | 519 | /docs/syntax.html |
| Types | 1,484 | /docs/types.html |
| Expressions | 1,305 | /docs/expressions.html |
| Statements | 3,864 | /docs/statements.html |
| Builtin Functions (Builtins) | 3,002 | /docs/builtins.html |
| Chips (Chips & Mods) | 1,186 | /docs/chips.html |
| Execution Context | 743 | /docs/execution-context.html |
| Enums | 1,003 | /docs/enums.html |
| Best Practices | 1,267 | /docs/best-practices.html |
| Constant Folding | 336 | /docs/constant-folding.html |
| Testing | 347 | /docs/testing.html |
| Game Knowledge | 769 | /docs/game-knowledge.html |
| Diagnostics | 746 | /docs/diagnostics.html |
| Upgrading | 553 | /docs/upgrading.html |
| Environment Settings | 262 | /docs/environment.html |
| CHANGELOG | 2,181 | /docs/CHANGELOG.html |
| Overview (docs index) | 69 | /docs/ |

Total: 19,636 lines across 17 pages.

Notes on coverage:

- Environment Settings is a real reference page that the docs Overview page does NOT list in its own table of contents. It only appears in the site TOC (/docs/toc.html). Easy to miss; we had never seen it before this scour.
- The Learn tree (tutorials) was enumerated in full from /docs/toc.html: 25 sections, about 135 lessons, including a Parts section of 41 ready-made circuits. The Parts index page was read in full. One lesson (Writing Libraries) was read in full; Saved Builds, Prefab Files, Imports, and World Control were read in substantial excerpt via search results. The remaining lessons teach the same material as the reference pages and were not each read line by line; lesson-level techniques are covered in the "Examples, lessons, and Parts" section below, limited to what was actually read.
- The Playground's Examples panel is rendered by JavaScript; a text fetch of wirescript.brickadia.dev shows only "Examples / Files / Prefabs / Loading Wirescript Playground..." and does not enumerate the example files. The examples named inside the docs and CHANGELOG are listed in the Examples section below. The live Examples list was enumerated in a live-browser pass on Dec 17, 2026; all 12 examples are summarized in wirescript-playground-examples.md.
- print.html (the whole book on one page, 51,392 lines) was used for cross-checks and finds, not read end to end.

---

## 1. Language syntax and semantics (Syntax, Expressions, Statements pages)

- Full operator precedence table, including the `^^` logical XOR operator and the `..` string concatenation operator. Our docs use these operators in recipes but never published the precedence table. (Expressions)
- String truthiness: a `string` coerces to `bool` wherever a bool is expected; empty string is false, everything else (including `"0"` and `"false"`) is true. It compiles to an inserted `!= ""` compare gate. Manually wired string-to-bool ports keep the gates' native content-aware truthiness, where `"0"`/`"false"` are also falsy. (CHANGELOG, 1.0.0 section)
- Everything casts to string: numbers, floats, bools, vectors, rotators, colors, entities, characters, controllers, bricks, and prefabs all coerce to `string`, and `..` accepts any of them. (CHANGELOG)
- `bool` arithmetic: `bool + bool` (and `- * / %`) promotes to `int`, matching `bool`/`int` mixes. (CHANGELOG)
- Color arithmetic: `+ - * / %` operate RGBA channel-wise on two `color` operands; a scalar broadcasts across channels. Same PrimMath gate as vectors/rotations. (CHANGELOG)
- Vector arithmetic: component-wise on two vectors, scalar broadcasts, all on the same MathAdd/Subtract/Multiply/Divide/Modulo gates. (CHANGELOG)
- Compound assignment operators: `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`. (CHANGELOG)
- Block expressions: `{ stmts; expr }` usable as an expression. (CHANGELOG)
- `on <expr>` triggers: a handler can fire on an arbitrary boolean expression, a comparison, a method/index result, a negation, a bare variable, or a builtin call returning an exec (`on ServerUptime()`, `on Change(v)`). (Statements; CHANGELOG)
- `match` is a reserved keyword but the parser has NO expression form for it as a value expression in the way early drafts described; docs dropped `match` expressions from the language description. `match` exists as a statement form (see Enums page for payload matching). (CHANGELOG, docs note)
- The `array` declaration keyword is REMOVED in 1.0.0: declare containers with `var` (`var scores: int[]`). Using `array` as a declaration keyword is now a parse error pointing at the `var` form. Our older notes that show `array foo: int[] = [...]` are pre-1.0 syntax. (CHANGELOG, Upgrading)
- The `fn` keyword is deprecated (WS015 warning) in favor of `let`-bound function values in older material, but current Chips page documents `fn` as the compiled-once function form; the CHANGELOG also records "Removed `fn` keyword references from docs" in an early section and later sections document `fn` limits (WS111-115). Treat `fn` as live but check the Chips page, not old drafts. (Chips; CHANGELOG - the two sources are in tension, flagged here, not resolved)
- `event` keyword removed; `ArrayRef` type removed (arrays are always references, use `int[]` everywhere). (CHANGELOG)
- Chained method calls may continue across lines with a leading `.` on the next line. (CHANGELOG)
- Multi-line array literals: newlines allowed after `[`, around commas, and before `]`, with optional trailing comma. (CHANGELOG)
- Reserved words that make tempting but illegal pin names: `in`, `out`, `on`, `from`, `type`, `match`, `buffer`, `emit`, `fn`, `mod`, `const`, `static`, `await`, `chip`. (Learn: Tools lesson, via print.html)

## 2. The const system and annotations (Statements, Diagnostics pages)

- `const` declarations, `const` parameters, and const generics bounds exist as a system: WS046-WS048 cover const misuse. A `const string` parameter must be text written in the code, so a value like a custom-event channel name can be built at compile time. (Statements; Diagnostics; Learn: Writing Libraries)
- Annotations our docs never listed: `@display` (pixel display rendering; see the 65,536 cap under Limits), `@seat`, `@layout("code")`, `@layout("cube")`, `@flat`, `@nofold`, `@fold`, `@label(<expr>)`, `@color`, `@material`, `@invisible`, `@closed`, and port-side pins `@left`/`@right`/`@top`/`@bottom`. (Statements; CHANGELOG)
- `@label` accepts an expression, not just a string literal. A constant folds to baked text; on a top-level `var`, a runtime value becomes a dynamic label wired live into the variable's floating text, including a variable labelling itself (`@label(x) var x`). A blank-line-separated `@label(<expr>)` at the very top of the file labels the root microchip. A runtime `@label` on a port/chip is WS040. (CHANGELOG)
- `@invisible`: hides a port's rerouter brick and label, or, at the top of the file, the whole microchip shell (hidden, non-colliding, no labels), for microchips that spawn other microchips. (CHANGELOG)
- `@layout("code")`: a row per source line, expressions left to right, widely-read values down reusable gutter lanes, own-line `//` comments rendered onto the plane. `@layout("cube")`: compact 3D packing, minimal brick mass, no visible dataflow. (CHANGELOG; Statements)
- `@flat`: inlines every chip onto one grid; no microchip bricks or nested planes; chip-wall crossings become ordinary wires. Behavior unchanged. (CHANGELOG; Chips)
- Every chip-wall crossing routes through a labeled boundary pin (its own MicrochipInput/MicrochipOutput rerouter), even crossings that are not declared parameters. Constant arguments still inline. (CHANGELOG)
- Port-side rerouter pins: `@left`/`@right`/`@top`/`@bottom` on a top-level port emits a pre-wired rerouter brick flush against that side of the microchip; ports keep declaration order per side; the annotations inside `chip {}`/`mod` bodies are WS023. (CHANGELOG)

## 3. Types (Types page)

- Generic type spellings: `Array<V>` and `Ref<V>` are exact aliases of `V[]` and `*V`. Quoted from Builtins: `var nums: Array<int> = [1, 2, 3]   // same as int[]` and `mod inc(v: Ref<int>) { v = v + 1 }   // same as *int`. (Builtins)
- The `any` type: an `in`/`let`/mod-or-chip-param/output can be annotated `any`, an operator-wildcard type that resolves real overloads instead of erroring on an unknown type. A `var`/`static var`/`array`/`buffer` cannot store one (a variable gate needs one concrete wire type); an explicit `any` there is a compile error. (CHANGELOG)
- `zone` and `teleport` are reference-only types (like a var ref): passable through ports and parameters, but NOT storable in a var/array/buffer (WS025) and NOT selectable with if-then-else (WS031). Zone events' `zone` input is `zone`-typed; `Teleport`/`RelativeTeleport` `dest`/`source` are `teleport`-typed. Teleporting to a raw position uses `SetLocation`, not `Teleport`. (CHANGELOG, 1.0.0; Statements)
- Asset references are `entity`-typed values: `$Type/Name` is `entity`, so `weapon == $BRItemBase/Weapon_Pickaxe` type-checks. As a value it materializes into the matching `*Reference` gate (ItemReference, AudioReference, EntityTypeReference, etc., by asset type). (CHANGELOG)
- Scalar var type inference: `var foo = ""` is a string var, `var n = 0` an int var, `var f = 1.5` a float var; a non-literal initializer refines from its expression (`var v = Vec(1.0, 2.0, 3.0)` is `vector`). (CHANGELOG)
- String variables exist: `var`/`static var` of type `string` store in a Variable gate (the WireGraphVariant gained a `str` member); the old WS018 "strings can't be stored in vars" diagnostic is gone. Note the CHANGELOG's earliest section still lists WS018 as an error from before string vars landed; the later entry supersedes it. (CHANGELOG)
- Vars and arrays of every wire variant: `rotator` (zero), `quat` (identity), and `color` (opaque white) vars get type-matched initial values; `rotator[]`/`quat[]`/`color[]` back onto typed array variants (WireGraphRotatorArray/WireGraphQuatArray/WireGraphLinearColorArray). (CHANGELOG)
- Typed arrays: the declared element type selects the backing WireGraphArrayVariant member (`int` -> Int64, `float` -> Double, plus Bool/String/Vector/Object), so elements keep their declared type. (CHANGELOG)

## 4. Execution model (Execution Context, Statements, Game Knowledge pages)

- emit/await machinery, full form: `emit target = expr` sets an output value and fires exec in one statement, in pure and exec contexts. `await expr` suspends an exec chain and resumes when the expression fires; the armed-flag guard ensures one-shot execution (about 7 gates per await). `let name: exec` declares a local exec signal; `emit name` fires it from any handler; `await name` or `on name` listens. `let x = await val on trigger` captures a value when a trigger fires. `await a || b` has race semantics. The `_` placeholder in await resolves to the armed flag (bool), enabling `await Sleep(_, delay = 1.0)`. (CHANGELOG; Execution Context; Statements)
- Payload ferrying: `emit sig = value` stores the value in hidden per-signal vars (one per record field); `let x = await sig` / `let { a, b } = await sig` reads it back. Cost: one Var_Set per field per emit, one Var_Get per field at the await. (CHANGELOG)
- Buffer-emit loops: `buffer emit sig` (1 tick), `buffer(N)`, `buffer(0.5s)`, `buffer(myVar)`, or `buffer(delay, hold)` inserts the Buffer(Ticks|Seconds) gate a wire-graph cycle needs. Constants bake into the gate; variables wire the duration port. (CHANGELOG; Statements)
- Container reads outside handlers auto-trigger: reading an array/map/var container from pure code outside an exec handler is backed by the Load Event plus a Container Change Detector and a Change Detector, and the value can be one update late. Our docs never explained why pure container reads behave this way. (Statements)
- Tick rules (measured in game, stated as rules a program can rely on): a tick is one frame; the game runs logic once per frame, so `DeltaTime()` varies tick to tick; time-based gates (Sleep, Clock, Timer) accumulate DeltaTime and fire on whole ticks, never between them. An exec input fires when its value changes to something truthy: a bool held true fires once when it turns true; an int fires on every change to a nonzero value but not on a change to 0. (Game Knowledge, "How a Tick Runs")
- Loop ticks: loops that span ticks and per-tick loop budgets are documented game behavior, not just language behavior. (Game Knowledge, "Loop Ticks")

## 5. Chips, mods, and fns (Chips page)

- fn limits: 8 inputs and 8 outputs max (WS111-WS115 cover the fn-specific errors); outer (captured) storage consumes parameter slots. Only a `mod` can have type parameters or `...rest` variadics; a generic or variadic `fn` is WS114, because a fn compiles once to one plane with a fixed set of slots. (Chips; Diagnostics; Learn: Writing Libraries)
- Every call site is a copy, for `mod` and `chip` alike: a generic mod is rebuilt at each call for the types used there. Four calls to one small mod in the Libraries lesson produced four copies of its gates in the pasted chip. Gate-count planning must multiply by call sites. (Best Practices; Learn: Writing Libraries)
- User definitions shadow builtins: a `chip`/`mod`/`fn` named like a builtin (e.g. `chip Toggle`) takes precedence at the call site. (CHANGELOG)
- Calling a chip/mod before it is declared is a hard error (WS021); recursive chip/mod calls error (WS020); chip/mod calls check argument count (WS022). (CHANGELOG)
- Standalone chip instantiation: named chips with `-> (outputs)` compile to real child microchips, one per call site; cross-chip wires resolve automatically. Non-root chips compile open by default (opened planes stack as a wall); `@closed` collapses a chip but keeps its wall slot; `open chip` is a no-op. (CHANGELOG)
- `chip let` labels the chip with its binding name; an explicit `@label(...)` overrides. (CHANGELOG)
- Chips capture the whole enclosing scope: `let`/`in`/event-param references resolve inside chips; constants clone into the chip. Named chip bodies capture top-level state (outer vars, arrays, buffers, record bindings). (CHANGELOG)
- Inline nested prefabs: a triple-backtick block prefixed with `$` compiles an isolated inner program and embeds it as a prefab, usable directly as a SpawnPrefab argument. The inner block can `import` but shares no wires with the outer file. (CHANGELOG)
- Import forms: named (`import { a, b } from "file"`), namespace (`import * as u`), and bare (`import "file"`). A named import does NOT install the library's `on` handlers or anonymous chips; WS014 warns about this, and only the bare import installs them. A library's helpers can always call each other even when the importer names only one. Imported files' own imports resolve ahead of the importing file's declarations. (Syntax; CHANGELOG; Learn: Imports and Writing Libraries)
- Atoms: `:red` is an atom literal, a name that stands for a fixed number worked out from its name; every file and every compile derives the same number from the same name, so separately built chips agree on `:red` without sharing code. The game only ever sees the number. Caveat from the lesson: a fixed value passed to SendCustomEvent is typed into the gate instead of wired, so a receiver can read 0; put an atom in a `var` before sending it. (Learn: Writing Libraries; Syntax, Atom Literals)
- Generics bounds are named: `Scalar`, `Numeric`, `Variant`, plus explicit unions like `<K: int | string>`. The compiler checks a generic body for every type the parameter might be, not only the ones called with. (Learn: Writing Libraries, pointing at the Generics reference section)
- Prefab references: `$./file.brz` (relative) / `$/abs.brz` (absolute) embeds the archive content-addressed and sets the gate's Prefab path; `.brz` required (WS019); a `$./file.ws` reference compiles the source file on reference instead. Prefabs are separate programs: a prefab has its own variables and sees none of the spawner's. (CHANGELOG; Learn: Saved Builds, Prefab Files)
- `GetMicrochipBrick()`: the program's own microchip brick, as a `brick`. (GitHub README feature list for the project; also Chips page material)
- Compiled output is a Brickadia prefab (`type: "Prefab"` + Meta/Prefab.json with brick bounds from the microchip shell), so the .brz pastes like a native copied selection with a correct preview. Compiled output is deterministic: repeated compiles produce identical graphs. (CHANGELOG)

## 6. Enums (Enums page, Builtins page)

- Built-in `Option` and `Result` enums, tagged-union declaration with unit, positional, and named payload variants, construction, `.Discriminant`, `match`, `if let` / `let else`, and generic enums. Our docs covered game enums; the user-defined enum system itself was thin. (Enums)
- Enum conversion builtins, quoted exactly from Builtins:
  - `EnumToInt(value: enum) -> int` - "enum tag; folds a known variant, else uses the gate"
  - `IntToEnum(value: int, wrap?: bool) -> enum` - "enum type from context; const folds, runtime uses the gate"
  - These are the gate-backed twins of `.ToInt()` (= `.Discriminant`) and `Enum.FromInt(n)`. `EnumToInt` requires an enum argument. A constant tag folds; `wrap` clamps an out-of-range tag. Note: the CHANGELOG names these `EnumToInteger`/`IntegerToEnum`; the Builtins reference page names them `EnumToInt`/`IntToEnum`. Builtins is the reference; the CHANGELOG names look like an earlier or looser naming. Flagged, not resolved. (Builtins; CHANGELOG)
- Runtime type inspection: `GetValueType(value) -> Type` and the method form `value.getType() -> Type` report which kind of value a wire carries, as the built-in enum `Type`. In a `match` arm (or an `if` with `is Type.X`), the tested value is narrowed to that arm's type with no `as` needed. Member numbers, quoted from Builtins (the game's own numbers): Type.Bool 0, Type.Int 1, Type.Float 2, Type.Color 3, Type.Vector 4, Type.Rotator 5, Type.Quat 6, Type.String 7, Type.Enum 8, Type.Object 9, Type.Brick 10, Type.Component 11, Type.Exec 12. A custom property that was never set reads as Float (value 0); a game enum value on a wire reads as Int; an Object arm reads the value as an `entity`; Enum, Component, and Exec arms leave the value an `any`. (Builtins)
- Seat Mode enum: the `@seat` annotation section and diagnostic WS128 give the mode values `"Auto"`, `"Ground"`, `"GroundUnlocked"`, `"Air"`. These are docs-sourced candidate names for the Seat brick's mode enum (see Settled items). (Statements; Diagnostics)

## 7. Builtins by family - what is new or newly exact (Builtins page)

Families our docs already cover are not repeated. The items below are new, newly exact, or correct something we had.

### Raycasting (Builtins, Raycasting section) - full Sweep parameter table, quoted

`Sweep(origin, direction, distance, ...)` parameters:

| Param | Type | Required | Meaning |
| --- | --- | --- | --- |
| `origin` | `vector` | Yes | Ray start position |
| `direction` | `vector` | Yes | Ray direction |
| `distance` | `float` | Yes | Maximum ray distance |
| `radius` | `float` | No | Sphere radius (0 = line trace) |
| `relative` | `bool` | No | Interpret `origin`/`direction` in the owning grid's local frame |
| `ignore` | `entity` | No | A single entity to exclude from hits |
| `ignoreList` | `entity[]` | No | An array var of additional entities to exclude (on top of `ignore`) |
| `detectBricks` | `bool` | No | Detect brick grids, including spawned prefabs (default true) |
| `detectPlayers1` to `detectPlayers4` | `bool` | No | Detect players on collision channels 1-4 (default true) |
| `detectPhysics` | `bool` | No | Detect physics-simulating objects (default true) |
| `detectMap` | `bool` | No | Detect the static world / environment (default true) |
| `ignoreOwningGrid` | `bool` | No | Exclude the grid this gate sits on (default true) |
| `collisionChannel` | `SweepCollisionChannel` | No | `EBRSweepCollisionChannel`: 0 Physics, 1 Weapon, 2 Interaction, 3 Tool, 4-7 Player1-4, 8 NoAdditionalRestriction (the default) |

Result record fields: `HitDistance: float`, `HitEntity: entity`, `HitLocation: vector`, `HitNormal: vector`, `HitColor: color`, `HitBrick: brick`, `Hit: exec`, `Miss: exec`.

- `SweepSimple(distance: float, radius?: float, spreadConeAngle?: float, ..., collisionChannel?: SweepCollisionChannel) -> { HitDistance, HitEntity, HitLocation, HitNormal, HitColor, HitBrick, Hit, Miss }`. It sweeps from its own brick (the containing microchip's brick, or the gate's own brick if not in a microchip), in the configured `direction`; it has no origin input and takes no receiver. `distance` is positional. Its config fields include `direction` (EBrickDirection), `spreadTowardCenter`, and the same `detect*` flags. (Builtins)
- Sweep must run inside an exec handler to fire; a top-level `Sweep(..., exec = t)` does not fire. Nested `on r.Hit { ... }` / `on r.Miss { ... }` handlers inside the handler are the documented pattern. (Builtins)
- The game removed Sweep's Only Hit Player Body Parts setting, so `bodyPartsOnly` and `bOnlyHitPlayerBodyParts` on `Sweep` and `SweepSimple` are now WS041 errors. (Upgrading)

### Random (Builtins, quoted exactly)

- `Random(min, max)` | `(min: int, max: int) -> int` | "Random integer in `[min, max]`" (inclusive both ends)
- `Random(min, max)` | `(min: T, max: T) -> T`, `T` in `vector`/`rotator`/`quat`/`color` | per-component random of the same type; each component rolls independently
- `Random` is an exec function (it needs sequential execution to produce a new value each time). Outside a handler, give it an explicit trigger: `Random(0, 10, exec = someTrigger)`. (Builtins)
- Arrays have a `.shuffle()` method (Types; Builtins array methods).

### Timing and delays (Builtins; CHANGELOG)

- `Sleep(input, delay?, hold?)` | `(input: T, delay?: float, hold?: float) -> T` | Delay by seconds (BufferSeconds gate). `hold` = seconds to hold the output after the input drops to zero; -1 uses delay instead.
- `SleepTicks(input, delay?, hold?)` | `(input: T, delay?: int, hold?: int) -> T` | Delay by ticks (BufferTicks gate).
- `Timer(limit, restart?, pause?, resume?)` returns `{ Time: float, Expired: exec }`; the controls are optional exec inputs and `Expired` works with `on`/`await`. Wirescript name stays `Timer`; the in-game display name is Stopwatch per Sean's catalog (different layer, already settled in catalog-review.md). (CHANGELOG; Builtins)
- `Clock` as an event: `on Clock(interval = 2.0, enabled = running) { ... }` runs its body on each pulse; `interval` and `enabled` are wire inputs (constant or dynamic, so the clock toggles at runtime); `pulseOn`/`onTime`/`offTime` are constant-only config. (CHANGELOG; Builtins)
- `DeltaTime() -> float` EXISTS as a Wirescript builtin. There is no DeltaTime brick in the 455 catalog, but the function is real at the Wirescript layer. This corrects the wording of review.md item 10. (Builtins; also used throughout Game Knowledge)
- `ServerUptime()`, `GetUnixTime() -> int`, `NearlyEqual`, `Dampen`, `PrintToConsole` are all documented builtins. (Builtins; CHANGELOG)
- `FormatDate(unixTime: int, format: string, useUTC?: bool) -> { Output: string, Success: bool }`. (Builtins)

### Entity, character, and inventory (Builtins, quoted signatures)

- `entity.GetSpeed() -> float`
- `entity.GetVelocityAtPoint(point: vector) -> vector`
- `entity.GetEntityTeam() -> entity` / `entity.SetEntityTeam(team: entity)`
- `entity.IsFrozen() -> bool`; also `entity.SetFrozen(...)` on the setter side (CHANGELOG lists SetFrozen as an Entity addition)
- `entity.DestroySpawned()` / `entity.DestroySpawnedPrefab()`
- `entity.SetTag("...")` / `entity.GetTag() -> string`: attach an arbitrary string to any entity and read it back; zones can filter on tags. Zone enter/leave events accept a `tagFilter =` argument alongside `zone =`. (CHANGELOG; Builtins)
- `GetOwnTransform() -> { Location: vector, Rotation: rotator }` (Builtins). Distinct from our Get Own Location and Rotation entry; check whether it is the same gate under a Wirescript name before adding.
- Ammo family: `character.GetAmmo(resource: entity) -> int`, `character.GrantAmmo(resource: entity, amount: int)`, `character.SetAmmo(resource: entity, amount: int)`, `character.GetWeaponChamberAmmo(resource: entity, slot: int) -> int`, `character.IncWeaponChamberAmmo(resource: entity, slot: int, amount: int)`, `character.SetWeaponChamberAmmo(resource: entity, slot: int, amount: int)`. (Builtins)
- Inventory reads: `character.GetInventoryEntry(slot: int) -> { Item, BrickAsset, EntityType }`, `character.GetCurrentInventorySlot() -> int`. (Builtins)
- Inventory writes: `char.AddInventoryItem(item)` / `SetInventoryItem(item, slot?)`, `AddInventoryBrick(brick, size?)` / `SetInventoryBrick(...)`, `AddInventoryEntity(entityType)` / `SetInventoryEntity(...)`, and `AddInventoryItemAdv` / `SetInventoryItemAdv` with overrides (`damage`, `speed`, `scale`, `itemName`, `projectile`). Asset args are `$Type/Name` references. `char.GiveWeapon($BRItemBase/Weapon_Pistol, slot)` sets an inventory slot to an item asset. (CHANGELOG)
- `ForceRespawn(player)` (also `player.ForceRespawn()`). (CHANGELOG)
- `FindPlayer(name)`: a pure value gate looking up a player entity by name; a separate exec form exists (the CHANGELOG records FindPlayer being reclassified as an exec gate returning `character` with Exec/ExecOut ports - the two entries describe different forms at different versions; flagged, use the Builtins page form at build time). (Builtins; CHANGELOG)
- Player-reference gates target persistent player-state on the current build: DisplayText, chat/leaderboard/team setters, and the join/left/chat events resolve the current build's persistent player-state; `controller`-typed scripts keep working unchanged. `character` and `controller` wire directly, with no GetFromEntity adapter (that adapter was an admin-only gate that got blocked on paste for non-admins). (Builtins; CHANGELOG)
- ControllerOf's admin gate is named in Builtins as "Get Player (Persistent)". See Conflicts: the 455 catalog transcription reads "Get Player (Persisted)". (Builtins)

### Gamemode, teams, and messaging (Builtins; CHANGELOG)

- `PlayerWins` / `TeamWins` replace the removed imperative `EndRound` gate and builtin; `GetCurrentRound`, `SetTeam`, `GetTeamName`, `GetTeamLeaderboardValue` / `SetTeamLeaderboardValue` / `IncrementTeamLeaderboardValue`, `GetTeamByName(name)`. (CHANGELOG)
- `GetLeaderboard` returns `int` (was typed `any` in an earlier compiler version). (CHANGELOG)
- Chat/messaging: `ctrl.ShowChatMessage(msg)` (per-player whisper), `ctrl.ShowMessageBox(msg, title?)` (modal popup), global `BroadcastChatMessage(msg)` / `BroadcastStatusMessage(msg, flash?)`, `ShowStatusMessage(ctrl, message)`, `ShowHint(char, title, text)`. (CHANGELOG)
- Custom events: `SendCustomEvent("channel", ...values)` sends values on Data In ports; `SendGlobalCustomEvent` and `on GlobalCustomEvent` are the ownership-agnostic counterparts (delivery ignores the owner, reaching every matching global receiver), versus the personal/owned pair. Channel names built from a `const string` are joined at compile time. (Statements; print.html cross-check of the custom events section; Learn: Writing Libraries)
- `SpawnExplosion`: an exec gate spawning an explosion of a given projectile/explosion class, with optional instigator, offset, scale, and damage. (CHANGELOG)

### Math and conversion (Builtins; CHANGELOG)

- `Remap(value, inMin, inMax, outMin, outMax, function?, direction?) -> float`: rescale a value between ranges; follows a straight line by default; `function`/`direction` bend it along an easing curve with the same values Easing takes, and are settings-menu fields, so each must be a constant (WS028 otherwise).
- `LogicalShiftRight(a: int, b: int) -> int` - logical (unsigned) `>>`.
- `ItemToPickup(item: entity) -> entity` - "pickup asset for an item". This is the Wirescript name behind the catalog's Get Pickup for Item gate.
- `color.ConvertColor(fromSpace?: ColorSpace, toSpace?: ColorSpace) -> color`.
- `"A".ToCharCode() -> { Codepoint: int, Success: bool }`; `FromCharCode(codepoint: int) -> { Character: string, Success: bool }`.
- `ParseInt(s) -> int` and `ParseNumber(s) -> float` (also `s.ParseInt()` / `s.ParseNumber()`), now with a `.Success` flag; they auto-unwrap to the parsed value in arithmetic and comparisons (`ParseInt(s) == 5`), and `.Success` is false when the string was not a valid number.
- `Blend` is the math blend gate, an alias for `lerp` accepting any math variant (float/int/vector/rotator/quat/color), as do `lerp`, `Easing`, and `Tween`. The colour-space gate is `ColorBlend`. (CHANGELOG)
- `Cycle(count)` / `Toggle()`: stateful exec value gates (advance a counter / flip a bool each exec pulse). Note the layer split our docs already settled: the in-game brick is Counter, not Cycle; Cycle is the Wirescript-side name here. (CHANGELOG)
- `Edge(bool) -> { Rising, Falling: bool }`, `EdgeExec(float) -> { Rising, Falling: exec }`, `Changed(any) -> bool`, `Change(any) -> any`: the split edge/change detector family. Multi-output builtins expose friendly field names (`Edge(b).Rising`, `Branch(c, e).A`). (CHANGELOG)
- `Union(a, b)` merges two exec signals into one (fires when either fires); `Branch(cond, exec)` routes an exec to `.A` or `.B` on a condition. Both are callable exec-flow gates. (CHANGELOG)
- `Swap(cond, a, b)` returns `{ Output, OutputB }` in 1.0.0 (was `{ a, b }`); a bare result still auto-unwraps to the first value. `Select(cond, a, b)` as before. (CHANGELOG)
- Quaternion set: `Quat(x, y, z, w)`, `q.SplitQuat() -> { X, Y, Z, W }`, `a.QuatDot(b)`, `dir.ToRotation()`, `q.ToDirection()`, `v.Rotate(q)`, `q.Invert()`, `from.RotationTo(to)`, `a.AngleTo(b)`, `a.Slerp(b, alpha)`, `axis.RotationByAngle(angle)`, `q.ToAxisAngle()`, and for the euler rotator `Rotation(p, y, r)` / `r.ToEuler()`. `RotToDir` is REMOVED; use `q.ToDirection()` (takes a `quat`). (CHANGELOG)
- Color constructors: `ColorSRGB(r, g, b, a)` and `ColorHex("#rrggbb")`; receivers `c.ToSRGB()` / `c.ToHex()` / `a.Blend(b, alpha)`. `Color()` returns `color`. Gate brick colours emit as the intended sRGB values (an earlier double-darkening bug is fixed). (CHANGELOG)
- `GetAim` replaces `AimOrigin`/`AimDirection`: one gate returning `char.GetAim().Origin` / `.Direction`; reading both fields shares a single gate. (CHANGELOG)
- `ReadBrickGrid()` - a new builtin (CHANGELOG, one line, no signature given there). The Wirescript-side existence of Read Brick Grid is confirmed; ports stay with the catalog entry.
- `Opaque(x)`: passes a value through a rerouter and hides it from constant folding. (CHANGELOG; Constant Folding)
- Bitwise extras: `BitNand(a, b)`, `BitNor(a, b)`, `BitCount`. NAND/NOR fusion: `!(a && b)` compiles to a single NAND gate, `!(a || b)` to NOR, `~(a & b)` to BitwiseNAND, `~(a | b)` to BitwiseNOR. (CHANGELOG)
- Math extras named in the CHANGELOG: `tan`, `log(x, base)`, `fmod(a, b)`, `sign`, `round`, `exp`, `ln`, the hyperbolics, `Deg2Rad`/`Rad2Deg`, `ScaleVec` (wires to real ports `Input`/`Scalar`).

### Strings (Types; Builtins; CHANGELOG)

- String method set (all receiver on `string`): `s.Length()`, `s.Contains(search)`, `s.StartsWith(prefix)`, `s.EndsWith(suffix)`, `s.Find(search)`, `s.Substring(start, len)`, `s.Replace(search, repl)`, `s.Split(delim) -> { Left, Right }`, `s.ToLower()`, `s.ToUpper()`, `s.Trim()`. Native string equality: `==` / `!=` on strings lower directly to CompareEqual / CompareNotEqual gates (the old contains+length workaround is gone). (CHANGELOG)
- Gate display names refreshed in the current build: the format gate's display name is now "Format String" (supporting the catalog name over our older "Format Text" usage), plus "String Contains" and "Get String Length" as display names. Display layer only. (CHANGELOG)
- `FormatText` has only 7 substitution inputs; templates with more `${...}` values split across chained gates automatically. (CHANGELOG)
- Fmt format options documented on the Builtins page: grouping, decimals, On/Off forms, plural and ordinal word forms. (Builtins; Learn Templates lessons cover the same system)
- String limit: the CHANGELOG states the game cuts strings at 32,768 bytes, and the simulator follows the measured game behavior. This is the Wirescript project's own statement of the game's limit. See Settled items for what this does to review.md item 13. (CHANGELOG)
- Fold limit, NOT a game limit: constant folding refuses string results over 8,192 chars. Compiler-side only. (Constant Folding)

### Arrays and maps (Types; Builtins; CHANGELOG)

- Array literal initializers: a constant initializer `[$Asset/...]` of asset/reference values silently drops the elements (WS024) - assets and prefab refs cannot bake into a constant array/var initializer; build with `.push(...)` inside an exec handler. Value-type arrays CAN use baked constant literal initializers: `var scores: int[] = [10, 20, 30]` loads pre-populated; a non-literal top-level element is a clear error. Constant constructors are legal elements (`Vec(...)` etc. bake). An initializer may name a top-level `let` constant and compute with it. (Types; Diagnostics WS024; CHANGELOG)
- `arr.get(index)` - a checked read giving `{ Value, OutOfBounds }`; used bare it is the element. Completion offers those fields on `arr[i].` too. (CHANGELOG)
- Full array method set (one source of truth, the `catalog::arrays` table): `push`, `pop` (returns `.Value` and `.IsEmpty`), `length`, `remove`, `clear`, `shuffle`, `insert`, `find` (returns `{ Index, Found, Value }`, auto-unwraps to Index), `sort(desc?)`, `reverse`, `sum`, `min`, `max`, `average`, `swap`, `fill`, `resize`, `append`, `copyFrom`, `slice` (`insert`/`swap`/`slice` expose `.OutOfBounds`), `fillFromPlayers`, `fillFromTeam`, `fillFromZoneEntities`, `fillFromZonePlayers`. Every ArrayVar gate is reachable. (CHANGELOG; Types; Builtins)
- `arr.fillFromZoneEntities(zone, tagFilter?)` / `arr.fillFromZonePlayers(zone, tagFilter?)` populate an array from a zone. Callable gate twins exist: `FillArrayFromPlayers(arr)`, `FillArrayFromTeamMembers(arr, team)`, `GetPlayersInZone(arr, zone)`, `GetEntitiesInZone(arr, zone)`. (Builtins; CHANGELOG)
- `arr.sortMultiple(other, ...)` sorts a value array plus up to seven parallel arrays together. This is the Wirescript form of the Multiple Array Sort gate our review.md had as ports-UNVERIFIED. (CHANGELOG)
- Runtime array assignment + spread: in an exec handler, `foo = [a, 1, ...other, 5]` rebuilds an array var (clear, push each item, append each spread). Handler-local array vars re-init correctly via clear + push. (CHANGELOG)
- `in X: T[]` array inputs are first-class: an array-typed `in` port supports array methods and passes to a mod/chip `T[]` parameter. Array params are always pass-by-reference, no `*` needed. (CHANGELOG)
- Callable gate builtins generally: every variable/array/map wire gate is callable as a function named after the in-game gate. (CHANGELOG)
- Maps: a map is a keyed variable collection (the MapVar gate family), declared as a `var` of generic type `Map<K, V>`. Keys must be `int`, `string`, an object reference (entity/character/controller), or a `brick`; any other key type is WS039. Values may be any wire-storable scalar. A map starts empty unless given a constant literal initializer (`= {}` is the explicit empty form). Methods: `set` (insert/overwrite), `get` -> `{ Value, Found }` (auto-unwraps to Value), `has`, `remove` -> bool (was present), `length`, `keys(array)` fills an array with the keys, plus `values`/`copyFrom` (see record caveat). A map VALUE can be a record (`var m: Map<int, Point>`): stored as one parallel map per field, and set/get/has/length/remove/clear/keys fan out; `values`/`copyFrom` are WS050 on record-valued maps. A record can never be a map KEY. (Builtins; Statements)
- Custom properties: 256 properties per holder max, key max 64 chars. `GetCustomProperty` / `SetCustomProperty` family. (Builtins)

## 8. Events (Statements page, Built-in Events table; Upgrading page)

Our catalog review found the Events (18) and Zones (10) groups had almost no gate entries in our documentation. The Statements page's Built-in Events table gives exact output parameters for the whole set at the Wirescript layer:

- `Loaded`, `RoundStart`, `RoundEnd`
- `CharacterSpawned`, `CharacterDied` (the died event also exposes the killer's weapon and name), `CharacterDamaged(character, damage, attacker, attackerWeapon, attackerWeaponName)` - attacker is `character`-typed; the weapon binding stays `entity`
- `ControllerJoined` / `ControllerLeft` - expose the player's user name, and the player's id: `on ControllerLeft(controller, userId)` (`string`), stable when the controller is torn down on disconnect
- `ControllerJoinedTeam` / `ControllerLeftTeam`
- Zone events: `ZoneEntered` / `ZoneLeft` (character), `EntityZoneEntered` / `EntityZoneLeft` (`entity`), `ProjectileZoneEntered` / `ProjectileZoneLeft` (`character`, `projectile`, `weapon`, `weaponName` - the projectile events' character is the shooter). All take a wired `zone =` input and an optional `tagFilter =`
- `CharacterFiredWeapon(character, direction, start, weapon, weaponName)`
- `BrickChanged` / `BrickRemoved` - in 1.0.0 these LOST their brick output: `on BrickChanged(brick) { ... }` no longer binds; write `on BrickChanged { ... }`. They do bind their Zone input like the zone events.
- `ChatCommand`: `on ChatCommand("greet", "Greets the player", player, args)` - string literals fill CommandName then HelpText in order (or named `Description = "..."`), and bare identifiers bind the event outputs (controller, arguments).
- From Upgrading: `WholeGridInteracted(character, held)` and `WholeGridTargeted(character, damage, weapon, weaponName)` event outputs.
- `GetDamage` gives `{ Damage, DamageLimit }`: auto-unwraps to `Damage` where a float is expected; `.DamageLimit` reads the death threshold. (CHANGELOG)

## 9. Audio and music (Builtins, Audio section; CHANGELOG)

This is the section that matters for the shuffle build. What the docs actually say:

- Songs (looping music tracks) are referenced as `$BrickAudioDescriptor/BA_MUS_...` object references. The Types page's own example is `$BrickAudioDescriptor/BA_MUS_Component_Basil_CoffeeShop`. A `BrickAudioDescriptor` is the music/component audio asset class.
- One-shot sounds are a DIFFERENT asset class: `$BrickOneShotAudioDescriptor/...`. Every Play* audio gate in the docs takes the one-shot class:
  - `entity.PlayAudioAt($BrickOneShotAudioDescriptor/..., volume?, pitch?, innerRadius?, maxDistance?, spatialized?)` - plays a one-shot at an entity (characters work)
  - `PlayGlobalAudio(audio, volume?, pitch?)` - plays a one-shot for everyone
  - `player.PlayClientAudio(audio, volume?, pitch?)` - a non-spatial one-shot for a single player (also `PlayClientAudio(player, audio, ...)`)
  - In each case "the descriptor is an inlined `$BrickOneShotAudioDescriptor/...` asset reference, like the other Play* audio gates." (CHANGELOG; Builtins)
- The docs do NOT document any gate whose job is "play this BrickAudioDescriptor music track" by name, and they do NOT publish the list of `BA_MUS_` identifiers. The identifier list lives in the game's asset catalog; the playground/VS Code editor autocompletes `$Type/` names from the brdb catalog. So the display-name to BA_MUS_ mapping remains an editor/in-game job, exactly as shuffle-build-prep.md already concluded.
- Whether a `BA_MUS_` (BrickAudioDescriptor) value fed into PlayGlobalAudio actually plays as music in game is NOT stated anywhere in the docs. The compiler accepted it in the parent thread's live compile test, but the docs describe PlayGlobalAudio's audio argument as a one-shot descriptor. Flagged as the top in-game test for build day; not settled by this scour.
- Ambience is an environment setting, not a wire-music control: `Environment.Ambience.AmbienceVolume` (float) and `Environment.Ambience.ReverbEffect` exist; `SelectedAmbienceType` is an asset reference (class) that a property gate cannot carry yet, so the world's ambience track cannot be selected from Wirescript today. (Environment Settings)
- The Countdown Sign and Doorbell Parts use a One Shot Audio component wired to a chip pin; King of the Hill uses One Shot Audio too. That is the docs' own pattern for sound in ready-made circuits: a chip drives a placed One Shot Audio brick, rather than a code-side music call. (Parts index)

## 10. Assets and references (Types; Builtins; Game Knowledge)

- Asset reference syntax: `$AssetType/AssetName` (e.g. `$BRItemBase/Weapon_Pistol`) references an external asset embedded by name, encoded as an external-asset-table index on emit. Completion: `$` offers asset types, `$Type/` offers that type's names (from the brdb catalog). (CHANGELOG)
- Generic asset-field emission: gates with a `class`/`object` data field (AudioDescriptor, Item, EntityType, BrickAsset, ProjectileOverride) register inlined `$` asset references in the world's external-asset table automatically. The CHANGELOG marks this "Binary encoding needs in-game verification" - the project's own caveat, worth keeping attached to inventory/asset gates. (CHANGELOG)
- Deliberately NOT exposed as builtins: the `*Reference` gates ($Type/Name covers them), `Convert`/`ColorConvert` (implicit coercions cover them), and `AddInventoryEntry` (opaque nested struct; GiveWeapon covers it). If our docs ever wonder why there is no Wirescript call for those gates, this is the answer. (CHANGELOG)
- Reference values in wire values, measured in game (Game Knowledge, "References in wire values"):
  - A component ref is stored in an ordinary var; a gate reading its VarRef from that var reads, writes, and increments the target; copying the ref var-to-var keeps it.
  - Handle containers are kind-strict: a `component_handle` array or map value keeps a component ref, a `brick_handle` array keeps a brick ref, each only its own kind.
  - A number container (an i64/f64 array, or an f64 map value) turns a pushed ref into the plain number 1. The compiler's storage rules exist to prevent this: a ref only ever picks a handle container.
  - A non-ref value used where the game expects a ref halts the exec chain silently, with nothing logged.
  - `1 == <ref>` compares true in the native gate, which is why the language rejects a ref/brick compared with a non-ref (WS084).
  - A Select gate routes a ref through unchanged; refs travel as custom-event data, both without special-casing.
  - Arrays of arrays work: a component_handle array holding array refs, with an element read back out able to drive Push, Get, and GetLength on the inner array.
  - A brick ref baked into a var's data survives paste and resolves under both addressing forms (relative and absolute forms of the same brick compare equal; refs to two different bricks compare unequal).
  - No gate consumes or produces a brick: GetLocation on one returns the origin, and nothing outputs one. A brick ref comes only from the editor or from save data.
  - FormatText prints a var ref as `Var`, an array ref as `Array Var`, and a brick as `Brick`.
- InputReader: `InputReader` is the Seat Control Splitter component (`Component_Internal_InputSplitter`); `GetInputs` is its exec twin. Expanded fields: reads look axes and key/button states (`Up`, `Pitch`/`Yaw`/`Roll`, `MouseWheel`, `PressedC`/`E`/`Q`/`LeftMouse`/`RightMouse`) alongside `Forward`/`Right`. 1.0.0 removed `InputReader().Jump`; the movement record dropped Jump. (Builtins; CHANGELOG)

## 11. Environment Settings (whole page - new to us)

Syntax: `Environment.<environment>.<property>` reads, `Environment.<environment>.<property> = value` writes. Both are EXEC ONLY (Get/Set Environment Property gates); a read outside a handler is WS007. Names match the environment dialog labels without spaces. The game converts and clamps a written value as the dialog would, and leaves a dialog-locked setting alone. Enum-backed properties read as `int` and accept an `int` or an enum member on write. A nonexistent environment or property is WS110. A program binding of its own named `Environment` hides the builtin. The property list is generated from the game build the compiler was built against, so it changes with the game.

Environments and properties (type = reads and writes as):

- Ambience: `SelectedAmbienceType` - NOT AVAILABLE (asset reference (class), a property gate cannot carry it yet); `AmbienceVolume` float; `ReverbEffect` int or a ReverbEffect member.
- Ground (stored as GroundPlate): `Variance` float, `VarianceBrickSize` float, `GroundColor` color, `GroundAccentColor` color, `IsVisible` bool, `bUseStudTexture` bool.
- Sky: `TimeOfDay` float, `AnimateTimeOfDay` bool, `DayLength` float, `NightLength` float, `SunAngle` float, `SunScale` float, `SunHorizonScaleMultiplier` float, `SunlightColor` color, `SkyIntensity` float, `SkyColor` color, `MoonPhase` float, `MoonScale` float, `MoonlightIntensity` float, `MoonlightColor` color, `StarsIntensity` float, `StarsColor` color, `AuroraIntensity` float, `CloudCoverage` float, `Rain` float, `Snow` float, `Dust` float, `Thunder` float, `Wind` float, `WindDirection` float, `bCloseLightning` bool, `RainVolume` float, `CloseThunderVolume` float, `DistantThunderVolume` float, `WindVolume` float, `ClearFogDensity` float, `CloudyFogDensity` float, `ClearFogHeightFalloff` float, `CloudyFogHeightFalloff` float, `FogColor` color.
- Lighting (stored as Studio): `Scenarios` - NOT AVAILABLE (an array, a property gate cannot carry it). That is the only Lighting property listed.
- Universe: `UniverseRotation` rotator, `UniverseLightColor` color, `UniverseLightIntensity` float, `UniverseAmbientColor` color, `UniverseAmbientIntensity` float, `UniverseGravityScale` float, `bUniverseFloorEnabled` bool, `NebulaTexture` NOT AVAILABLE (asset reference (object)), `NebulaColor` color, `NebulaRedBlueSwap` float, `NebulaSaturation` float, `NebulaPower` float, `NebulaBrightness` float, `NearStarsTexture` NOT AVAILABLE (asset reference (object)), `NearStarsPower` float, `NearStarsBrightness` float, `FarStarsTexture` NOT AVAILABLE (asset reference (object)), `FarStarsPower` float, `FarStarsBrightness` float.
- Water: `WaterHeight` float, `WaterAbsorption` vector, `WaterScattering` vector, `WaterFogIntensity` float, `WaterFogAmbientColor` color, `WaterFogAmbientScale` float, `WaterFogScatteringColor` color, `WaterFogScatteringScale` float.
- ReverbEffect members: `Default` (0), `SmallRoom` (1), `LongHallway` (2), `ExteriorEcho` (3).

Lesson tie-in (Learn: World Control): writing a setting needs admin to load (Set Environment Property is an admin gate); reading is not admin. Two circuits writing the same setting overwrite each other, last write wins. A Clock nudging settings a little each quarter second over 20 steps brings a storm in over five seconds - the docs' own weather-ramp pattern.

## 12. Game Knowledge page - game behavior our docs lacked

- Rich text markup (applies to DisplayText, BroadcastChatMessage, ShowStatusMessage, chat, and @label text): `<b>`, `<i>`, `<br>` (not a container, no close), `<color="RRGGBB">` (# optional, #RGB shorthand works), `<size="N">`, `<font="Name">`, `<icon>Name</>`, `<inputAction>Name</>`, `<inputAxis>Name</>`. `</>` closes the most recently opened tag. `<color>` does not have to be closed; an open tag applies until the next `<color>` replaces it, including across `<br>`. Cost note: a tag is 16 characters against 1 for a block character, so tagging every cell of a 60x40 grid costs about 40,000 characters while tagging only changes costs a few thousand - run-length encoding by color is what makes a full screen fit in one DisplayText. Color carries forward within one string only; a chunk that begins mid-run needs its own opening tag. Prefer single-quoted strings for markup.
- The 25 typefaces the game ships: Aaaiight, BadComic, BlackOpsOne, Bungee, CherryBombOne, Cinzel, EagleLake, GlacialIndifference, GlacialIndifferencePlus, Gotfridus, IosevkaTerm, IosevkaTermSlab, Kurland, MonaspaceArgon, MonaspaceKrypton, MonaspaceNeon, MonaspaceRadon, MonaspaceXenon, MostWasted, NotoSans, NotoSerif, Orbitron, PirataOne, Roboto, RobotoMono. Anything else falls back. IosevkaTerm, IosevkaTermSlab, and the five Monaspace faces are monospaced.
- Text Decal metrics (measured in game): a Text Decal draws one em of its font a fixed number of grid units tall per unit of LineHeight (10 grid units = one stud): 1.28 for Iosevka Term, 1.24 for Monaspace Argon. WidthScale stretches glyph and advance alike; a character is advance x scale x LineHeight x WidthScale wide. The full block character U+2588 is a solid pixel when drawn square: Iosevka Term advance 0.500, bottom -0.285, top 0.965, height 1.250, square at WidthScale 2.50; Monaspace (all five) advance 0.620, bottom -0.305, top 0.950, height 1.255, square at 2.02; Bungee advance 1.000, square at 1.08. Black Ops One, Cherry Bomb One, Cinzel, Eagle Lake, Noto Sans, Noto Serif, Orbitron, Pirata One, Roboto, and Roboto Mono have NO full block character. Monaspace rows drawn exactly one pixel tall leave hairlines, so @display draws them 1% taller. A negative Offset.Y moves text down in grid units; at 0 the top of a block sits above the top of its brick face by about 0.217 em (Iosevka Term) / 0.178 em (Monaspace), and @display compensates by that much.
- Input action and axis names: the page lists every name accepted by `<inputAction>` and `<inputAxis>` (axes marked *): menu (OpenEscapeMenu, SelfDestruct, FreeMouse, PlayerList, OpenEnvironmentDialog, OpenAvatarCustomization, OpenOptions, HideHUD, ToggleSmoothCamera, ToggleFreezeCamera, HoldToZoomCamera, Teleport, TakeScreenshot, TakeScreenshotNoUI), movement (Turn*, LookUp*, TurnRate*, LookUpRate*, MoveForward*, MoveLeft*, Jump, Sprint, ToggleFlying, ToggleGhostFlying, MoveUp*, SwitchCameraMode, EmoteMenu, ToggleFlashlight, Duck, HoldToWalk, Reload, Inspect, Fire, AltFire, AltFire2, AltFire3), chat (OpenChatBox, ChatHistoryPageUp/Down, ChatHistoryLineUp/Down, ChatHistoryStart, ChatHistoryEnd), tools (OpenToolPieMenu, UseBrickTool, UseHammer, Paint, UseResizeTool, UseSelectionTool, UseApplicator, UseManipulator, Paint_PaintMaterial, Paint_FillPaint, Paint_PickColor, Hammer_CheckOwner, Selector_* set, Applicator_SwitchMode, PasteSelectionWithOwnership, Resizer_ExtendToMax/ShrinkToMin/FindSize, ToolAlt, Connector_BulkConnect/SwitchMode/ReselectLastPort, ManipulatorLaunch, Manipulator_SoftPick, Manipulator_Detach, Manipulator_HoldToRotate, Manipulator_DoNotAttach), building (ToggleBuilding, BrickRotate, OrbitMode, UndoAction, RedoAction, CopySelection, PasteSelection, CutSelection, DeleteSelection, FineSelection, LockBrickAlignmentPlane, BrickChangePlacementMode, BrickChangeAlignmentMode, BrickSuperAlignmentMode, BrickAlignToWorld, DetachedMode, Placer_PastePhysics, DeleteBrick, Builder_PickBrick, Builder_PickColor, Builder_PickBrickIntoQuickbar), detached (ToggleDetachedMode, BrickMoveAway*, BrickMoveLeft*, BrickMoveUp*, BrickDetachedTurn*, BrickMoveUpPlate*, BrickPlant, BrickDetachedReorient, BrickDetachedRotate), quickbar (Quickbar_Slot0 through Quickbar_Slot9), editor (Rename, Find), vehicle (LeaveSeat, Vehicle_ZoomIn, Vehicle_ZoomOut).
- DisplayText placement rules: `anchorX`/`anchorY` are fractions of the screen (0 = left/top, 0.5 = center, 1 = right/bottom) and are the only pair taking 0..1 values; `positionX`/`positionY` are offsets from the anchor in slate units (roughly pixels at 1080p), NOT fractions - realistic offsets are tens or hundreds. Defaults table: Scale (1,1); FontColor opaque white; Anchor (0.5, 0.5); Position (0,0); Pivot (-1, 0.5); FontSize 16; OutlineSize 2 (text has an outline unless you pass 0); Lifetime 5.0 seconds, and 0 means INFINITE, not "vanish now"; TextId 0 (0 uses the brick's persistent handle; a non-zero id is shared by every gate using it, which is how several gates update one piece of text). Lifetime interacts with redraw rate: text redrawn every tick needs a short lifetime; text redrawn only on change needs 0 or it blanks itself between updates. The 2D layout ports are Vector2D composites fed one axis at a time as floats named ...X/...Y; passing a `vector` as position or anchor is WS041. DisplayText returns a `textId` (int) to update or clear the same on-screen text later, and has an `easing` param ("Linear"/"EaseIn"/"EaseOut"/"EaseInOut") for `transition`, a property-only enum like `justify`. (Game Knowledge; Builtins; CHANGELOG)

## 13. Testing, diagnostics, folding, best practices

- Testing framework: `testing.*` statements, the `@test` annotation, the headless simulator (`wirescript sim` runs a .ws, .wsir, or .brz and prints its chat; `--interactive` steps by hand; `--show-displays` draws displays), `.script` files, and the playground's Run test lens above each `@test` plus Run all tests with PASS/FAIL in the simulator panel. The simulator covers the logic, math, string, vector, color, timing, storage and container gates, the team, leaderboard, character, entity, player-state, zone, audio and explosion gates, SpawnPrefab, InputReader, and GetInputs. Play runs a program live in the playground and in VS Code (Wirescript: Play), drawing its displays and seating you at its seats, with W A S D, Space, E, Q, C, and the mouse as your keys. In-game self-tests use the `on Loaded()` trigger and a `check` mod over reference counters, staying silent unless something fails. (Testing; CHANGELOG)
- Diagnostics index: the Diagnostics page lists every WSxxx code grouped by category (context, names, types, calls, generics, config). Codes this scour surfaced that our docs had never named: WS007 (exec-context violation, including environment reads), WS014 (named import drops handlers), WS019 (prefab ref must end in .brz or .ws), WS020 (recursive chip/mod call), WS021 (call before declaration), WS022 (argument count), WS023 (port-side annotations inside chip/mod bodies), WS024 (asset/ref value in a constant initializer), WS025 (ref-only type stored), WS028 (non-constant in a settings-menu field), WS031 (ref-only type in if-then-else), WS039 (illegal map key type), WS040 (runtime @label on a port/chip), WS041 (unknown call argument; also removed gate settings), WS046-WS048 (const system), WS050 (values/copyFrom on record-valued maps), WS084 (ref compared with non-ref), WS087-WS089 (evaluation-order guarantees), WS110 (nonexistent environment/property), WS111-WS115 (fn limits), WS127 (@display pixel cap), WS128 (seat mode values), WSP001 (silently-dropped var initializer warning; also the parse-error prefix in lesson examples). (Diagnostics; CHANGELOG)
- Constant folding law: certified constant folding evaluates pure gates with constant inputs at compile time against an in-game-certified semantics table; constant-selector Selects short-circuit and constant-condition branches truncate their dead side, including across chip boundaries. The pass is opt-in while it stabilizes: module-level `@fold` (or `--fold`) enables it; `--no-fold` (or module-level `@nofold`) disables it and always wins. `Opaque(...)` and `@nofold` exempt code. String concatenation, string methods, and `${...}` interpolation fold too, byte-exact against the game's own text rendering. Render law: folded floats print with 3 decimals; folding refuses string results over 8,192 chars. (Constant Folding; CHANGELOG)
- Best Practices patterns (the page is a pattern catalog our recipes never imported): the call-site multiplier (every mod/chip call site is a full copy, so gate count scales with call sites, not definitions), single-dispatch event queues (one handler dispatching to many listeners instead of many handlers), deferred flags (set a flag in the handler, act on it in a cheaper place), and bitmask state (pack state into int bits instead of many bool vars). (Best Practices)
- Gate-semantics verification: `probes/gate_semantics.ws` prints every probed gate interaction to the console on paste; a generated verifier re-asserts every recorded case in game. The project's own method for certifying gate behavior. (CHANGELOG)
- Toolchain facts: the playground now builds the same save as the CLI; `wirescript fmt` formats .ws files following .editorconfig; the SDK is downloadable from the playground toolbar (Node.js 18+, `node check.mjs door.ws`, `node compile.mjs door.ws` writes door.brz); the VS Code extension is "Brickadia Wirescript" on the Marketplace; the docs editor (Editor tab at the bottom right of every docs page) holds one piece of text and does not save work. (CHANGELOG; Learn: Tools)

## 14. Limits - what the docs do and do not state

- Strings: the game cuts strings at 32,768 bytes (CHANGELOG, stated as measured game behavior the simulator follows).
- `@display`: 65,536 pixel cap (WS127). This is the ONLY 65,536 in the docs. (Statements; Diagnostics)
- Arrays: NO element-count limit is stated anywhere in the docs. The 65,536 "array limit" in the model drafts does not appear in the Wirescript docs; the only candidate source is the @display pixel cap, a different thing. Docs-silent; do not import the array limit as fact.
- Custom properties: 256 per holder; key max 64 chars. (Builtins)
- fn: 8 inputs, 8 outputs max. (Chips; Diagnostics)
- FormatText: 7 substitution inputs per gate (longer templates chain automatically). (CHANGELOG)
- Folding: string results over 8,192 chars refuse to fold (compiler limit, not a game limit). (Constant Folding)
- sortMultiple: one value array plus up to seven parallel arrays. (CHANGELOG)

## 15. Examples, lessons, and Parts - techniques our recipes do not cover

### Named example programs (from the docs and CHANGELOG)

The Playground's live Examples list could not be enumerated by text fetch (JavaScript app; see Coverage). These are the example programs the docs themselves name:

- `async_signals.ws` - demonstrates emit-value, await, local exec signals, and Sleep. The async signal pattern (fire a named local signal from any handler, await it elsewhere, ferry a payload on it) is a technique our recipes do not cover. (CHANGELOG)
- `records.ws` - records, destructuring, spread, and tuples in one program. (CHANGELOG)
- `fuzz_programs` - a seeded grammar fuzzer that hunts silent miscompiles (programs with no error diagnostics whose output has _Unsupported gates, duplicate/fan-in wires, or dangling endpoints). Tooling, not a circuit technique. (CHANGELOG)
- `count_allocs` - reports per-stage allocation counts/bytes. Tooling. (CHANGELOG)
- `probes/gate_semantics.ws` and the generated `probes/verify_semantics.ws` - print and re-assert every probed gate interaction in game. The certification method behind the folding table. (CHANGELOG)
- In-game test suite (`projects/tests/src/`): `test_await_emit.ws`, `test_variables.ws`, `test_operators.ws`, `test_control_flow.ws`, `test_chips_mods.ws`, `test_strings.ws` - self-checking .ws programs that assert against known outputs. Pattern: ship a test chip alongside a build. (CHANGELOG; Testing)
- `sanitize.ws` - the lessons' starter library, quoted in full on the Tools lesson: `escape(text)` is a mod that replaces `<` with `&lt;` (a mod, so each use is a single gate); `sanitize(raw, maxLen = 24)` is a fn that trims, caps length, then escapes (capping first keeps the cut from landing inside an `&lt;`). Technique: never display player-supplied text raw; trim, cap, escape, in that order. (Learn: Tools; Learn: Safe Text)

### Lesson techniques worth importing (only lessons actually read or excerpted)

- Writing Libraries (read in full): generic mods with bounded type parameters (`mod getOr<K: int | string, V>(m: Map<K, V>, key: K, fallback: V) -> V`), atoms as map keys for readable team/state IDs, variadic `...rest` forwarding into SendCustomEvent, const-string channel names built at compile time, doc comments (`///`) that surface in editor hover and at the top of a chip's plane in game. Also the warning pattern: handlers do not belong in libraries, because a named import silently drops them (WS014). (Learn: Writing Libraries)
- Saved Builds / Prefab Files (read in excerpt): a spawner chip referencing `$./crate.brz` packs a copy of the prefab into the save at compile time, so the spawner works in any world with or without the file; `$./box.ws` compiles the source on reference; relative paths resolve against the .ws file's own folder, and subfolders work (`$./parts/box.ws`). A prefab is a separate program with its own variables. (Learn: Saved Builds; Learn: Prefab Files)
- Talking to a Copy / One Chip per Player / Lifecycle and Storage (titles and Parts cross-references only - NOT read in full): the Prefabs lesson track covers spawned-copy communication, per-player chip stamping, and prefab lifecycle/storage. Flagged as the next lesson reads if prefab work comes up; no technique is claimed from them here.
- World Control (read in excerpt): environment writes from a Clock-driven ramp (20 steps over five seconds for a storm), `on !night` negated handlers, and the admin split (writes need admin to load, reads do not). (Learn: World Control)
- Shuffling / Card Table (cross-referenced, not read in full): the Card Table part builds on the Shuffling lesson, which is the docs' own shuffle recipe (shuffle a list, then deal by index). Directly relevant prior art for Sean's music shuffle: the docs' pattern is shuffle-then-index, while shuffle-build-prep.md currently plans random-index-without-shuffle. Both are documented approaches; the docs' own card example shuffles the array itself with `.shuffle()`. (Parts index; Learn: Shuffling, Card Table)
- Weighted Loot (cross-referenced): the Random lesson track ends with picking one entry from a weighted table with `Random`; the Paint Gun part builds on it. Our recipes have no weighted-pick pattern. (Parts index; Learn: Weighted Loot)
- Loops Across Ticks (title only): the Loops track's final lesson covers spreading loop work across ticks, matching the Game Knowledge loop-tick rules. Not read in full. (Learn TOC; Game Knowledge)

### The Parts - 41 ready-made circuits (Parts index, read in full)

Each part is one chip: paste in game, wire to the listed components, settings are the consts at the top of its code. Our documentation has recipes, but none of these named, ready-to-paste circuits. Grouped as the index groups them:

- Lesson-end parts: Light switch (Switch, Point Light); Two-way hall light (2 Switches, Point Light); Toggle door (Button, Brick Property Changer); Press-count sign (Button, Text Decal); Code door (4 Switches, Brick Property Changer); Score card (Buttons, Switch, Text Decal); Dice sign (Button, Text Decal); Flickering firelight (Switch, Point Light); Traffic light (Switch, Point Light); Seat dimmer (Seat, Point Light, Text Decal).
- Building Parts: Toggle Light (Button, Point Light); Combination Lock (Buttons, Brick Property Changer, Point Light); Countdown Sign (Button, Text Decal, One Shot Audio, Point Light); Color-Cycling Light (Switch, Point Light); Doorbell (Button, One Shot Audio); Zone Chime (Attached Zone); Drawbridge (Servo, Button, Point Light); Proximity Door (Attached Zone, Brick Property Changer); Clock Sign (Text Decal).
- Player Parts: Pressure Pad Door (Touch, Brick Property Changer); Welcome Zone (Attached Zone, Text Decal); Teleporter Pad (Attached Zone, Teleport Destination); Shooting Gallery (Target, Text Decal, Button); Healing Zone (Attached Zone; needs admin to load); Launch Pad (Attached Zone); Item Dispenser (Button, Text Decal); Paint Gun (Switch, Button, Point Light); Hold to Use (Button, Brick Property Changer); Moving Platform (Rigid Slider, Touch, Button); Keycard Door (Button, Attached Zone, Brick Property Changer).
- Game Systems: Checkpoints (Attached Zone); Race Timer (Attached Zone, Text Decal); Scoreboard HUD (Attached Zone, Target, Button); Round Manager (Button, Text Decal, Point Light); King of the Hill (Attached Zone, Button, Text Decal, One Shot Audio); Shop (Button, Target); Voting (Button, Text Decal).
- Capstones: Obstacle Course (Attached Zone, Text Decal, Button); Whack-a-Light (Point Light, Button, Text Decal); Card Table (Attached Zone, Button, Text Decal); Team Match (Attached Zone, Button, Text Decal, Point Light).

Also noted: a separate community repo, Meshiest/wirescript-projects, holds larger programs (a complete Skyjo card game circuit: main.ws controller with a central input queue and phase machine, player.ws per-seat terminal stamped once per seat, deck.ws with a 150-card deck with reshuffle). It is a project repo linked from the Wirescript GitHub README, not part of the docs site; listed here only as a pointer for big-build patterns (central input queue, per-seat stamping, packed-cell encoding of state+value in one int). (GitHub search result, wirescript-projects README)

---

## Open items this scour settles

Each item: the question as our documentation held it, the answer, and the docs page behind it. "Settles" means at the Wirescript layer; in-game display-layer facts still belong to Sean's reads.

1. Shuffle build, array elements: songs are `$BrickAudioDescriptor/BA_MUS_...` object references (entity-typed), NOT name strings. Example quoted from the docs: `$BrickAudioDescriptor/BA_MUS_Component_Basil_CoffeeShop`. (Types) - Already folded into shuffle-build-prep.md by the parent thread's playground verification; the docs side agrees.
2. Shuffle build, populating the array: a constant initializer of asset/reference values silently drops elements (WS024); build the array with `.push()` inside an exec handler. Value-type arrays can use baked constant literal initializers. (Types; Diagnostics) - Agrees with shuffle-build-prep.md.
3. Shuffle build, random: `Random(min, max)` with `(min: int, max: int) -> int`, random integer in `[min, max]` inclusive; an exec function, also callable as `Random(0, n, exec = trigger)` outside a handler. Arrays also have `.shuffle()`. (Builtins)
4. String limit (review.md item 13, string half): SETTLED at the project level. The CHANGELOG states the game cuts strings at 32,768 bytes and the simulator follows that measured game behavior. The model drafts' "32 KB" claim now has a primary-source home. (CHANGELOG)
5. DeltaTime (review.md item 10 wording): `DeltaTime() -> float` EXISTS as a Wirescript builtin, used throughout the Game Knowledge page. There is no DeltaTime brick in the catalog, but the function is real; our item's wording should not imply the concept is absent at the Wirescript layer. (Builtins; Game Knowledge)
6. Seat mode enum candidate names: `"Auto"`, `"Ground"`, `"GroundUnlocked"`, `"Air"` - the docs' complete list for the @seat mode / WS128. These are the docs-sourced candidates for the two Seat enum names Sean's in-game read did not capture. Whether the in-game Seat brick exposes exactly these four, no more, is still an in-game check. (Statements; Diagnostics)
7. Sweep, full parameter set: the complete Builtins table is quoted in section 7 above, including `relative` = origin/direction in the owning grid's local frame (settles Sean's UNVERIFIED gloss on the Advanced brick's Relative port at the Wirescript layer), `collisionChannel` = EBRSweepCollisionChannel 0-8 with 8 NoAdditionalRestriction as the default, all `detect*` flags and `ignoreOwningGrid` defaulting to TRUE, and the result record including `HitColor`. (Builtins)
8. Additional Ignored Entities type: at the Wirescript layer it is `ignoreList: entity[]`, "an array var of additional entities to exclude (on top of `ignore`)". Sean read the in-game port as grey (type unread); the Wirescript type is entity[]. Layer note: the in-game port's own type label still rests on Sean's read. (Builtins)
9. SweepSimple: sweeps from its own brick, takes no origin input and no receiver, `distance` is positional, and its `detect*` flags are gate config. This sharpens, but does not by itself settle, which in-game brick is which (see Still open). (Builtins)
10. Sweep body-parts setting: REMOVED by the game; `bodyPartsOnly` / `bOnlyHitPlayerBodyParts` on Sweep and SweepSimple are now WS041. If our docs mention the setting anywhere as live, it is stale. (Upgrading)
11. Events and Zones groups (catalog-review.md's biggest gap): the Statements Built-in Events table gives exact output parameters for the full event set, including all three zone-event families with their `zone =` and `tagFilter =` arguments, and Upgrading adds WholeGridInteracted and WholeGridTargeted outputs. The Wirescript-layer entries for the 18 Events and the zone events can now be written. (Statements; Upgrading)
12. Multiple Array Sort: `arr.sortMultiple(other, ...)` sorts a value array plus up to seven parallel arrays together. The Wirescript form of the gate review.md held as ports-UNVERIFIED. (CHANGELOG)
13. Read Brick Grid: `ReadBrickGrid()` is a named builtin (CHANGELOG). Ports remain with the catalog entry; existence at the Wirescript layer is settled.
14. Item Asset to Pickup Asset: the Wirescript name is `ItemToPickup(item: entity) -> entity`, "pickup asset for an item". The catalog name is Get Pickup for Item (settled in catalog-review.md); both names now have a home. (Builtins)
15. Clock inputs: only `interval` and `enabled` are wire inputs; `pulseOn`/`onTime`/`offTime` are constant-only config. (CHANGELOG; Builtins)
16. Format gate display name: "Format String" is the current display name (CHANGELOG), supporting the catalog name over our older "Format Text" wording at the display layer. Wirescript-side, templates over 7 substitution values chain FormatText gates automatically. (CHANGELOG)
17. Custom property limits: 256 properties per holder, key max 64 chars. (Builtins)
18. fn limits: 8 inputs / 8 outputs max, outer storage consumes slots (WS111-WS115). (Chips; Diagnostics)
19. Queue gates: the Wirescript docs expose NO Queue builtin. Best Practices teaches a single-dispatch event queue as a pattern built from ordinary gates. The catalog settled that Queue (Ticks) and Queue (Seconds) exist as in-game bricks; on current docs evidence they are not Wirescript-callable by name. Flagged as a layer gap, not an error. (Best Practices; Builtins - by absence across a full read)
20. Function Entry: no gate by that name appears anywhere in the Builtins or Chips pages across a full read; `fn` compiles to a function plane run by a Function Call gate. The catalog settled the brick exists in game. Wirescript docs do not expose a separate Function Entry gate. Layer gap, flagged. (Chips; Builtins - by absence)

## Still open after this scour (in-game-only facts the docs cannot settle)

1. Outputs for Aerodynamic Surface, Wheel Joint, Gyroscope, Thruster - component properties, not Wirescript gates. The docs do not list them. Needs Sean's in-game reads.
2. Vehicle Engine input types, and the two flagged names (Arcade Response Time Turn; Disabled In World Diagnostics). Docs-silent.
3. Seat enum in-game completeness: docs give four mode names (Auto, Ground, GroundUnlocked, Air); whether the in-game Seat brick's list matches exactly, and the Flying / Ground Controls segmentation, remain in-game reads.
4. Plain Sweep/Raycast brick ports: not read in game. The Builtins Sweep table is the model, but the plain brick's own port set is unverified until read.
5. Sweep vs SweepSimple mapping to the two in-game sweep bricks: the docs define both functions precisely, but never say which in-game brick (Sweep/Raycast vs Sweep/Raycast (Advanced)) corresponds to which function. In-game check.
6. Get Angular Velocity units (deg vs rad/sec): the docs give no units. In-game check.
7. Wheel Joint "Dampening" vs "Damping" spelling: a component property label; docs-silent. In-game check.
8. Get Player spelling: Builtins says the admin gate is "Get Player (Persistent)"; the 455 catalog transcription says "Get Player (Persisted)". Only Sean's video or an in-game read settles which label the current build shows. Do not change either source.
9. The full `BA_MUS_` identifier list and the display-name to identifier mapping for the 37+ music tracks: not published in the docs. Editor autocomplete (playground/VS Code, from the brdb catalog) or Sean's in-game picker video only.
10. Whether a `BA_MUS_` music track actually plays in game when fed to PlayGlobalAudio: the docs describe PlayGlobalAudio's audio as a `$BrickOneShotAudioDescriptor` one-shot. Compiler acceptance is proven (parent thread's live compile test); in-game playback is not. First test on build day.
11. Array element-count limit in game: the docs state none (see Limits). If a limit exists, it is in-game-only knowledge; the drafts' 65,536 figure has no docs source.
12. Per-brick hidden-port inventories beyond Slerp / Rotate Vector: in-game reads only.
13. The 11 unnamed Bandcamp Vol. I track names and Lilyvert's track names: not a docs question at all; unchanged from music-library-web-scour.md.
14. RESOLVED Dec 17, 2026: the Playground's live Examples list was enumerated in a live-browser pass; all 12 examples are summarized in wirescript-playground-examples.md. (Originally: not enumerable by text fetch.)
15. Date Time gate and Entity Teleport Point (catalog-review.md possible misreads): the docs surface time only through `GetUnixTime()` / `FormatDate(...)` and teleport only through the teleport reference type and the Teleport Destination component; no gates by those catalog names appear in the docs. Still possible catalog misreads; only the video settles them.

## Conflicts and flags (docs vs our sources, and inside the docs)

- DeltaTime: review.md item 10's framing vs Builtins. Builtins documents `DeltaTime() -> float`; the catalog has no such brick. Both are true at their layers. Correction candidate for review.md wording, parent's call. [Settled Dec 17, 2026: Delta Time IS placeable in game under Wires - Circuits / Timing. Sean's in-game check settled placeability, and review.md's row is updated.]
- Get Player (Persistent) [Builtins] vs Get Player (Persisted) [455 catalog transcription]. Unresolved; see Still open 8.
- Enum conversion names: Builtins says `EnumToInt` / `IntToEnum`; the CHANGELOG says `EnumToInteger` / `IntegerToEnum`. Same functions, two namings inside one docs site. Builtins is the reference page; flagged so nobody "corrects" one source with the other.
- FindPlayer: the Builtins material and a CHANGELOG entry describe it differently (pure value gate returning a player entity by name vs an exec gate returning `character` with Exec/ExecOut ports). Likely a version change recorded in the CHANGELOG; use the Builtins form at build time and expect the exec form in current builds. Flagged, not resolved.
- `fn`: the CHANGELOG contains both a "Removed `fn` keyword references from docs" line (early) and later entries plus the current Chips page documenting fn limits and behavior. The live reference (Chips) treats fn as real. Flagged.
- WS018 (string vars): an early CHANGELOG section lists `var s: string` erroring with WS018; a later entry records string variables landing and WS018 going away. The later state is current: string vars exist. Flagged so the old diagnostic is not quoted as current.
- SweepSimple detect flags: Builtins lists them as gate CONFIG for SweepSimple; Sean's in-game read of the Advanced brick showed detect flags as wire inputs. Different gates/layers (SweepSimple config vs the Advanced brick's ports, which match the full Sweep table). Do not merge; no contradiction once the layers are kept apart.
- Timer vs Stopwatch: Wirescript builtin name is Timer (Builtins; CHANGELOG); in-game display name is Stopwatch (Sean's catalog, settled in catalog-review.md). Layer split, already our position; the scour confirms the Wirescript side.
- Cycle vs Counter: CHANGELOG documents `Cycle(count)` as a Wirescript-side stateful gate name; the in-game brick is Counter per Sean's catalog. Layer split, same handling as Timer.
- Generic asset-field emission and GiveWeapon binary encoding carry the project's own "needs in-game verification" caveat in the CHANGELOG. Keep that caveat attached if those gates are ever documented from this file.

## Method note

Every item above traces to a page read in full during this scour (see Coverage), except: the Skyjo pointer (GitHub search result), the World Control and Prefab lesson excerpts (search-result excerpts of those lesson pages, marked as excerpts where used), and absence claims (items 19-20 in Settled), which rest on full reads of the Builtins and Chips pages. Nothing was taken from the four model drafts. Sean's ground truth notes were treated as higher authority throughout; where the docs and his reads differ, both are reported and his read stands.


---

## CORRECTION POINTER, Dec 18, 2026

Two claims recorded in this file from the docs CHANGELOG's older sections are superseded by the live changelog's top section, re-read Dec 18, 2026: (1) a `var` CAN store an `any` now (one-element `any[]` backing; this file's "compile error" record is stale); (2) BrickChanged / BrickRemoved bind `brick` and `character` again (this file's "lost their brick output" record is stale). Also: `on Loaded()` is the load trigger and `ReadBrickGrid()` no longer runs at load. Full dated correction with quotes: wirescript-site-census.md, section G. This file's original text is left as the Dec 17 record; read section G alongside it.
