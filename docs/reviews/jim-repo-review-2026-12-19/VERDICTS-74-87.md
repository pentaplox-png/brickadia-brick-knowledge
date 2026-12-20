# Verdicts, findings 74-87: Wirescript playground examples (Dec 19, 2026)

Context: Jim audited docs/wirescript-playground-examples.md against the live Playground at wirescript.brickadia.dev. Scope correction, Bungo's error: the assignment named docs/wirescript-examples.md and docs/engineering.md; neither matched. The examples file is docs/wirescript-playground-examples.md, and engineering.md is top-level and contains zero Wirescript examples. Jim checked the right files on his own. Bungo verified the doc side of every claim against the staging file; Jim's live-side quotes are verbatim with line numbers, consistent with his round-2 playground verification, which proved accurate (finding 40).

Tally: 14 findings, 10 CONFIRMED, 4 PARTLY, 0 REFUTED. Jim's overall repo tally across all rounds now stands at findings 1-87.

## Wrong facts

### 74. Range end is excluded, not inclusive - CONFIRMED
Doc line 5 says "inclusive ranges." The live loops.ws comments state the end is excluded: 0..10 yields 0 to 9. Substantive error; the doc states the opposite of the live behavior.

### 75. Asset identifiers are $Item/, not $BRItemBase/ - CONFIRMED
Doc line 8 cites $BRItemBase/Weapon_Pickaxe and $BRItemBase/Weapon_Bandage. Live assets.ws uses $Item/pickaxe and $Item/bandage.

### 76. Records are type declarations, not record syntax - CONFIRMED
Doc line 9 describes "record Point {x, y}" and "record State {counter: ref int, step}". Live records.ws uses type declarations: `type Point = { x: int, y: int }` and `type State = { counter: *int, step: int }`, bound with `counter: &score`.

### 77. Reroll is a custom exec input, not a damage event - CONFIRMED
Doc line 13 says results are "re-rolled on a damage event." Live functions.ws binds a custom exec input instead: `in reroll: exec`, fired as `on damage(..., exec = reroll)`.

### 80. Maps return is a record, not an Option - CONFIRMED
Doc line 11 calls the maps return type "Option" with ".Value auto-unwrapping." Live maps.ws calls it `{ Value, Found }` and accesses .Value explicitly. Nothing auto-unwraps.

### 81. len/first/second are local bindings, not outputs - CONFIRMED
Doc line 14 calls len, first, and second "outputs." Live array_push_pop.ws lines 13-16 are local let bindings inside `on go`, not out ports.

### 83. Vec literals are floats - CONFIRMED
Doc line 12 claims Vec(0, 0, 1000). Live physics_launch.ws line 6 uses floats: Vec(0.0, 0.0, 1000.0).

## Misquotes and header counts

### 78. Four material line-count errors - CONFIRMED
Doc headers miscount four files by more than the off-by-one pattern in finding 87: display_score.ws is 16 lines (doc says 18), counter.ws is 9 (doc says 14), zones.ws is 21 (doc says 18), ref_params.ws is 18 (doc says 34).

### 82. zones.ws strings are parenthesized - CONFIRMED
Doc line 15 quotes "inside ${inside}" and "outside ${inside}" without parentheses. Live zones.ws lines 11 and 18 read "inside ({inside})" and "outside ({inside})." Bungo verified the doc side directly.

### 87. Eight headers off by exactly one - CONFIRMED
An EOF newline counting difference: loops 70 (doc 71), chips_and_mods 37 (doc 38), assets 29 (doc 30), records 56 (doc 57), maps 48 (doc 49), physics_launch 7 (doc 8), functions 41 (doc 42), array_push_pop 19 (doc 20). Mechanical fix.

## Summary compression (PARTLY)

### 79. assets.ws summary misplaces the meleedByPickaxe set - PARTLY
Doc line 8's summary implies meleedByPickaxe is set inside the if branch. Live code sets lastWeapon unconditionally and defines the out continuously. Summary compression that misleads; fix at sync.

### 84. chips_and_mods summary omits real content - PARTLY
The one-line summary omits the reset exec handler and the chip-on CharacterDied form. Omission, not error; worth fixing in the same pass.

### 85. display_score summary omits real content - PARTLY
The one-line summary omits the `in player: character` port, the player.DisplayText call, and textId = 1. Omission, not error; worth fixing in the same pass.

### 86. maps summary omits the atom-key syntax - PARTLY
The one-line summary omits the :red/:green atom-key syntax. Omission, not error; worth fixing in the same pass.

## Held for sync
All fixes are held for the next sync as one wirescript-playground-examples.md correction pass. Jim drafts the corrected one-line summaries and header counts; see SYNC-DRAFTS.md.
