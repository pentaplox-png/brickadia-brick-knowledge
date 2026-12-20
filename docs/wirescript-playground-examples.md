# Wirescript Playground Examples - all 12, summarized

Baseline: Dec 17, 2026 (pre-EA4 CL18263).

Read in the live Playground, Dec 17, 2026. Summaries only; the code lives in the Playground's EXAMPLES panel.

Correction, Dec 19, 2026: examples 2 and 12 were re-checked against the live Playground source (wirescript.brickadia.dev). The clamp signature in example 2 is now quoted in the live name-colon-type form, and the add_to example previously recorded under example 12 does not exist in the live source; the actual Ref Params example is swap, recorded in entry 12 below.

1. Loops (71 lines) - for loops over ranges, arrays, and maps; inclusive ranges, .rev(), .step(), break and continue, @sliced long-running loops; results via BroadcastChatMessage.
2. Chips And Mods (38 lines) - health and armor state grouped in a chip {}; a mod clamp(val: *int, lo: int, hi: int) that clamps a variable between low and high through a reference; on CharacterDied, health -25 and armor -10, clamped 0-100; hp and ap exposed as outputs.
3. Display Score (18 lines) - minimal scoring circuit: reset sets score 0, a point input adds 10; exec inputs and character.DisplayText showing "Score: ${score}" at (0, -200), size 40, 10 seconds.
4. Assets (30 lines) - $AssetType/AssetName references; asset as stored value vs argument. On CharacterDamaged, if the weapon is $BRItemBase/Weapon_Pickaxe, plays $BrickOneShotAudioDescriptor/OBA_Beep_1 at volume 1.0, adds $BRItemBase/Weapon_Bandage to inventory, sets out meleedByPickaxe.
5. Records (57 lines) - records, tuples, destructuring: record Point {x, y}, record State {counter: ref int, step}, record literals, spread (...origin), let {x, y} = offset, a mod that destructures its parameter; tuple pair = (42, true) with pair.0; results via DisplayText.
6. Counter (14 lines) - simplest state example: var count: int = 0, an exec input go, on go { count += 1 }, out total = count. Persistent variable state driven by an exec event.
7. Maps (49 lines) - Map<string, int> and Map<int, string>, empty Map<string, int>, Map<character, int>; set, get, has, remove, length, .Value auto-unwrapping of Option results, keys(names) into an array, DisplayText lookup display.
8. Physics Launch (8 lines) - trigger-driven: in trigger: exec, in target: entity; on trigger { target.AddVelocity(Vec(0, 0, 1000)) } launches the target straight up.
9. Functions (42 lines) - fn functions compile once instead of being inlined per call site. fn damage(base, bonus=0, cap=100) returns min(base+bonus, cap); divmod returns a named tuple (q, r); bump takes a *int reference; results bound with -> and re-rolled on a damage event.
10. Array Push Pop (20 lines) - items.clear(), push(10/20/30), indexed assignment items[1] = 99, len/first/second outputs, reported via BroadcastChatMessage. Note: despite the name, the code contains no pop call.
11. Zones (18 lines) - zone occupancy: in room: zone, var inside: int = 0; ZoneEntered(zone=room) -> (player) increments and displays "inside ${inside}"; ZoneLeft decrements and displays "outside ${inside}".
12. Ref Params (34 lines) - reference parameters: mod swap(x: *int, y: *int) swaps two int variables through references (let tmp = x; x = y; y = tmp), with var a: int = 5 and var b: int = 10. (Corrected Dec 19, 2026 against the live Playground source, ref_params line 6: the add_to example previously recorded here does not exist in the live Ref Params example, nor in Chips And Mods or Functions.)
