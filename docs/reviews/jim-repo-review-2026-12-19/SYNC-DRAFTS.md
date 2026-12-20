# Repo-layer fix drafts, held for sync (drafted by Jim, Dec 19, 2026)

## Done early, Dec 19, 2026 (Sean's direct order)
Finding 41's email scrub was pushed to the public repo ahead of the sync: docs/review.md line 10 now reads "signed in on the WGU account at copilot.cloud.microsoft." New head 75eb63a8f7c1440c74f47c6dbf20d82f9e0822ae, verified live (zero occurrences of the address in the current file). The address remains in the repo's git history at 45c357f and earlier; removing it there needs a history rewrite and force push, Sean's call, not yet made. The batch-2 fix pass scrubs the master copy of the same line.

## Open question for sync time (from Jim's privacy sweep, Dec 19, 2026)
Whether to also genericize at the next sync: the "WGU session" mentions (review.md line 201, INDEX.md line 53), the 341 bare "Sean" mentions across 18 files, and the 10 generic ~/workspace/ paths across 6 files. Sweep verified zero hits for phone numbers, street addresses, OS username paths, API keys, or other secrets anywhere in the repo.

Final wording for the findings whose faults live only in the published repo files. Apply at sync time, when Sean says "sync the knowledge." Drafts only until then; nothing here is published yet. Companion to FIX-PASS.md in this folder.

## engineering.md, finding 7
Replace the "still unexplained" OR-to-toggle paragraph under One wire per input with:
"Resolved (Test 08 and Test 10): the LogicalOR to Exec_Toggle port pair itself is valid (59/59 wires connected in a minimal chip; port pair and run geometry exonerated). The four earlier paste refusals were caused by feedback cycles in the circuit. See Feedback loops below."

## bricks.md, finding 19 (top sync/version header)
"Last synced: Dec 19, 2026 | Game version: EA3-final (pre-EA4 CL18263). Entries below reflect the pre-EA4 baseline (e.g., Item Spawn was renamed Item Pickup and Engine Lift Multiplier split into Horizontal/Vertical in EA4 CL18263). Re-verify against EA4 before treating any entry as CL18263-current."

## README.md, finding 8 (catalog count)
"Catalog count note: the original unamended EA3 video transcription contains 455 bricks. Delta Time is confirmed placeable in game (Wires - Circuits / Timing, one float output, Dec 17, 2026) and was missed by that transcription, bringing the pre-EA4 total to 456. EA4 (CL18263) adds further bricks and renames; see docs/ea4-changelog-cl18263.md."

## README.md, finding 23 (dead/workspace-only links)
Replace any reference to gemini-video-catalog.md with docs/in-game-catalog-455.md. For any filename not present in the public repo (such as open-items.md, ecosystem-audit.md, specimen-target-list.md, gemini.md, perplexity.md, claude.md, copilot.md, SEAN-GAME-TESTS.md, or ~/workspace/... paths), append "(private workspace, not in public repo)" or omit from public links.

## index.html, finding 19 (top header)
"Last synced: Dec 19, 2026 | Baseline: EA3-final (pre-EA4 CL18263). For EA4 changes, renames, and new gates, see docs/ea4-changelog-cl18263.md."

## index.html, finding 1 (L607 and L1114)
"Wheel Joint (23 inputs: 22 named inputs + Control port, incl. Joint Distance as object reference)."

## index.html, finding 8 (L207, L208, L237, L347, L794; align with L1024)
Replace bare current-tense "455" mentions with "455 (unamended EA3 transcription; 456 with Delta Time, pre-EA4 CL18263)". Keep L1024 intact: "Delta Time DOES exist (placeable brick under Wires - Circuits / Timing, one float output, confirmed in game Dec 17, 2026; missed by the 455-brick transcription)."

## index.html, finding 13 (L288 to L306, Port Color Code check)
Verify Control is explicitly present alongside the other port colors in both the table and any inline summary: "Control: solid royal blue." If already present at L288 to L306, keep verbatim and ensure no condensed summary block drops it.

## index.html, finding 22 (unified open transcription checks block)
"Open in-game verification checks: Dampening (Wheel Joint) vs. Damping (Gyroscope correction) exact in-game spelling. Thruster force unit: verify spoken 'KGCM/S squared' as kg*cm/s^2 (not kg/cm^2). Sweep/Raycast (Advanced): Additional Ignored Entities shows a gray/Component-colored port on an entity list (UNVERIFIED type). Seat: 2 missing enum names and Flying Ground Controls segmentation. Rerouter orientation: rot=3 in Clipboard_2026-12-18_14-29-32.brz vs. rot=0 in gauntlet-2.brz and Sean's return 20261218-192805."

## index.html, finding 23
Update any reference to gemini-video-catalog.md to docs/in-game-catalog-455.md, and label any private-workspace-only filenames/paths as "(private workspace, not in public repo)".

## bricks.md, findings 43 and 44 (from Jim's bricks.html pass; verdicts in VERDICTS-43-44.md)
Held for the next sync. Both faults were found in the deleted historical bricks.html and confirmed live in bricks.md:
- Finding 43: bricks.md line 684 claims "Every brick in the in-game catalog is listed here: 455 bricks, plus the 27 attachable components" with no EA4 or CL18263 mention anywhere in the file. Give the catalog framing the EA4 treatment: the 455 is the EA3 catalog, with EA4 (CL18263) additions noted (aligns with the finding 19 header draft above).
- Finding 44: bricks.md line 3 refers to "the main documentation page (index.html)" as plain text. Make it a real link to index.html.

## Anchor verification (Jim, Dec 19, 2026, against head 75eb63a8)
Confirmed, no drift: finding 7 (engineering.md L24/L28/L71; L28 still lacks the cross-reference the draft adds); finding 19 (neither bricks.md nor index.html has any sync/version header; the draft headers are pure additions); finding 13 (index.html L288 to L306 is the Port Color Code block and Control / royal blue is ALREADY present in all three spots: L300, L321, L880; at sync, keep verbatim, no edit needed); finding 23 (README.md and index.html already clean of all 10 checked internal filenames and workspace paths; no edit needed).
Drifted, adjust at sync: finding 1 (index.html L607 and L1114 already say "22 named inputs plus the Control port" in substance; no 22-vs-23 error exists there, so the draft replacement is a no-op or light harmonization, do not force it); finding 8 (index.html has six MORE bare "455" mentions than the draft listed: L222, L348, L823, L873, L890, L1119; README "455" hits at L9, L10, L15, L20, L23, with L23 already noting the Delta Time gap; apply the qualifier to the full set); finding 22 (the checks are scattered individual lines in index.html, not one block: L1104, L1111, L1114, L1116, also L609/L880/L1110, L1117; and the rerouter rot=3/rot=0 item has ZERO hits in index.html, engineering.md, bricks.md, and README.md, so that part of the draft does not apply to the repo layer at all).

## bricks.md EA4 pass, Jim's draft wording (Dec 19, 2026, Bungo-reviewed)
Draft wording for the bricks.md EA4 pass, beginner voice, Jim's UNVERIFIED flags kept as he wrote them. Apply at sync time alongside the verdicts in VERDICTS-45-73.md.

- Wheel Joint (L20): 23 inputs: 22 named settings/triggers plus the royal-blue Control port, which takes Drive and Steer from a Vehicle Engine. Output inventory: UNVERIFIED (Jim's flag).
- Wheels (L39): wheels are physics entities, never bricks. Mount a wheel onto a Wheel Joint on a physics grid; a brick-built tire next to a joint will not drive.
- Vehicle Engine (L136): EA4 split the single Lift Strength Multiplier into separate Horizontal and Vertical Lift Multipliers.
- Counter (L196): EA4 added a Reset input. Count = 0 counts indefinitely without wrapping.
- Delta Time (new Timing entry; the Timing list goes from 11 to 12): outputs the seconds the latest frame took. Placeable, one float output.
- Variable (L351): a Variable has two outputs: Value (the stored value itself) and Var Ref (a reference other gates use to read or change it).
- Set Variable (L352, finding 49): add the warning line: the value wired in must match the Variable's stored type, or the write quietly does nothing.
- Get Player (L492): renamed "Get Player (Persistent)". Spelling flagged UNVERIFIED pending in-game verification; pre-EA4 notes also showed "(Persisted)". SETTLED Dec 19, 2026: Sean's in-game EA4 catalog screenshot reads "Get Player (Persistent)" (open-items.md item 2), so the correction stands as written and the UNVERIFIED flag is retired.
- Inventory (L529-540): drop the redundant "Character" prefix from all 10 gates. Add/Set Inventory Brick and Entity now work with item stacks.
- Audio pair (L647, L650; the Reference gates stay separate entries per the finding 52 correction): Audio Emitter (formerly Audio), for looping, music, and ambient sound; One-Shot Audio Emitter (formerly One Shot Audio Player), for one-off effects. EA4 added start/end trim and fade controls to both.
- Item Pickup (L661): formerly Item Spawn. EA4 added Brick Pickup, Entity Pickup, and Prefab Pickup.
- EA4 additions block: Rail Mounts, Powered Rail Mounts, curved Rails, Rail Followers (Standard, Motor, Servo, Rigid; full and micro), Ball Joints (same variants), Interactive Bearings/Sliders (plus Rigid), Draggable; Music Reference (ports UNVERIFIED, Jim's flag), Bot AI Reference, Set Bot AI, Get Drop Contents; the Explode When Destroyed component and the Indestructible option; the Lantern material, also available on Text Display.

Bungo review note: the drafts match the verified records. Jim's UNVERIFIED flags (Wheel Joint outputs, Music Reference ports, the "(Persistent)" spelling) are honest and stay until a live catalog re-read or a specimen settles them. (Update Dec 19, 2026: the "(Persistent)" spelling was settled that evening by Sean's in-game catalog screenshot, open-items.md item 2; the Wheel Joint and Music Reference flags stand.)

## bricks.md EA4 pass (findings 45-73; verdicts in VERDICTS-45-73.md)
Held for the next sync as one bricks.md EA4 pass. Jim to draft the wording for the confirmed and accepted-partly fixes; Bungo reviews before anything ships. The earlier exclusions for finding 49, the Magnet half of finding 58, and the gates half of finding 61 rested on a garbled relay of Jim's findings and are removed: Jim never made those claims, and the pass now covers all confirmed items. Jim's draft wording for the pass is filed in the section directly above.

## Engineering-layer candidates from the coverage gaps (Jim's drafts, Dec 19, 2026, Bungo-reviewed)
Draft material from Jim's master-vs-repo coverage gap pass. Held for the next sync as engineering.md material, not beginner-guide material.

1. EndRound removed: there is no imperative EndRound gate or builtin. End a round with PlayerWins or TeamWins. Port-level migration notes for legacy worlds: UNVERIFIED (Jim's flag).
2. Sweep bodyPartsOnly removed: both bodyPartsOnly and the serialized bOnlyHitPlayerBodyParts were removed (WS041). Do not emit or reference them in new builds or Wirescript.
3. Sweep collisionChannel: an enum from 0 through 8 mapping to EBRSweepCollisionChannel; default 8 = NoAdditionalRestriction. Display labels for values 0-7: UNVERIFIED (Jim's flag; do not hardcode guessed names).
4. ControllerLeft userId: userId (string) stays stable and readable after controller teardown on disconnect; use it, not the dying controller reference, as the cleanup and session key. Persistence of session maps across server restarts: UNVERIFIED (Jim's flag). Bungo note: matches the master's Controller Joined/Left row.
5. Audio asset classes: $BrickAudioDescriptor covers continuous and looping emitters (Audio Emitter; holds BA_MUS_* music and the six BA_Synth_* sources; BA_Synth_* verified in game Dec 19, 2026 to run continuously while enabled). $BrickOneShotAudioDescriptor covers one-shots (One-Shot Audio Emitter, PlayAudioAt, PlayClientAudio). PlayGlobalAudio must not be used in prefabs (refused on paste, our settled record). Music bank note: 111 BA_MUS_ identifiers total; state explicitly whether a build targets the 98 component subset or all 111. Whether the EA4 Music Reference gate outputs $BrickAudioDescriptor directly: UNVERIFIED (Jim's flag). Root pitch in Hz and the PitchMultiplier curve for BA_Synth_*: UNVERIFIED.

Bungo review note: the drafts are consistent with the master, the catalogs, and the Dec 19, 2026 specimens. Jim's UNVERIFIED flags are correct and stay.

## wirescript-playground-examples.md correction pass (findings 74-87)
Held for sync; Jim to draft the corrected one-line summaries and header counts. Verdicts in VERDICTS-74-87.md (10 CONFIRMED, 4 PARTLY, 0 REFUTED).

## wirescript-playground-examples.md corrected entries (Jim's draft, Dec 19, 2026, Bungo-reviewed)

Jim delivered a full replacement draft for all 12 entries of docs/wirescript-playground-examples.md, headed "Wirescript Playground Examples (Live Verification)", sourced to wirescript.brickadia.dev (sdk/examples/*.ws), verified Dec 19, 2026. Line counts exclude the trailing EOF newline.

1. Loops (loops.ws, 70): exclusive-end ranges, for i in 0..10 yields 0 to 9; remaining loop forms UNVERIFIED (his flag).
2. Chips And Mods (chips_and_mods.ws, 37): chip {} with inline mod clamp(val: *int, lo: int, hi: int); in reset: exec / chip on reset (health = 100, armor = 50); chip on CharacterDied() -> (character); hp/ap wiring UNVERIFIED.
3. Display Score (display_score.ws, 16): in player: character; player.DisplayText("Score: ${score}", positionX = 0.0, positionY = -200.0, fontSize = 40, lifetime = 10.0, textId = 1); exact exec input names UNVERIFIED.
4. Assets (assets.ws, 29): on CharacterDamaged, lastWeapon = weapon unconditionally; if weapon == $Item/pickaxe then victim.AddInventoryItem($Item/bandage); continuous out meleedByPickaxe = lastWeapon == $Item/pickaxe; the audio call inside the branch UNVERIFIED.
5. Records (records.ws, 56): type Point = { x: int, y: int }; type State = { counter: *int, step: int } bound with counter: &score; rest of body UNVERIFIED.
6. Counter (counter.ws, 9): basic counter; exact port/variable names UNVERIFIED.
7. Maps (maps.ws, 48): lookups return { Value, Found }; the file's comment mentions auto-unwrapping to Value while the live code accesses .Value explicitly (k.Value, a.Value, par.Value, red.Value, kills.get(player).Value); Map<int, string> with :name atom keys (:red => "ff0000", :green => "00ff00").
8. Physics Launch (physics_launch.ws, 7): target.AddVelocity(Vec(0.0, 0.0, 1000.0)) float literals; trigger declarations UNVERIFIED.
9. Functions (functions.ws, 41): damage, divmod, bump; in reroll: exec triggers on damage(10, bonus = 5, exec = reroll) -> (d); BroadcastChatMessage("rerolled ${d}"); divmod/bump bodies UNVERIFIED.
10. Array Push Pop (array_push_pop.ws, 19): local let bindings inside on go (let len = items.length(), let first = items[0], let second = items[1]), not out ports; exact push/pop calls UNVERIFIED.
11. Zones (zones.ws, 21): player.DisplayText("inside (${inside})", ...) and ("outside (${inside})", ...) with parentheses; exact event names UNVERIFIED.
12. Ref Params (ref_params.ws, 18): var a: int = 5, var b: int = 10; inline mod swap(x: *int, y: *int) with let tmp = x; out va: int = a, out vb: int = b; no add_to, no ref keyword.

Bungo review note: counts match findings 78 and 87 exactly; content matches the verified findings 74-86; his UNVERIFIED flags stay. Held for the sync correction pass.
