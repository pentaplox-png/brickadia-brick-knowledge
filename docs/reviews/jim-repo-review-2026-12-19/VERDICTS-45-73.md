# Verdicts 45-73: Jim's live bricks.md audit (Dec 19, 2026)

## Context
Jim audited the live bricks.md at repo head 75eb63a8 (684 lines). His counts reconcile with ours: 78 + 25 + 132 + 72 + 148 = 455 bricks, plus 27 attachable components.

Bungo verified the load-bearing claims against the master (research_notes/brickadia-big-brain-docs/review.md), the EA4 changelog file (ea4-changelog-cl18263.md), the lab catalogs, and the staging bricks.md itself.

Root cause: bricks.md is an EA3-era beginner guide, so most of the staleness findings share finding 43's root (the catalog framing predates EA4). All fixes are held for the next sync as one bricks.md EA4 pass. Jim drafts the wording; Bungo reviews before anything ships.

## Tally
29 findings: 18 CONFIRMED, 9 PARTLY, 0 REFUTED. No remaining UNVERIFIED items among 45-73 except Jim's own draft flags (Wheel Joint outputs, Music Reference ports) and the "(Persistent)" spelling flag on finding 51. Finding 52's one-brick framing is the nearest miss and is corrected below.

Correction note (Dec 19, 2026): the original verdicts for findings 49, 58, and 61 were written against a secondhand summary that misstated those three findings. Jim corrected the record: he never cited a "Save on Set" rule (49), Magnet or Magnetism (58), or Set Gravity / Set Team / Get Team / Message gates (61). The corrected findings and verdicts appear in those sections below and are the ones that count.

## Wrong facts

### Finding 45: Timing list omits Delta Time
The Timing list (L203-215) has 11 entries and no Delta Time.
Bungo verdict: CONFIRMED. Delta Time is settled: placeable, Wires-Circuits / Timing, one float output. Fix at sync: the list goes to 12 entries.

### Finding 46: "Wheels are looks, mostly" (L39)
Bungo verdict: CONFIRMED, the line is wrong. Wheels are entities in size and mass variants (study car specimen: Entity_Wheel_Tuner4 at Scale 1.1, HighFrictionTire). Jim's replacement wording is accepted in substance.

### Finding 47: Edge Detector wording (L198)
Bungo verdict: PARTLY. The current wording is incomplete, but the first-frame behavior and the Fire On Start toggle detail rest on Jim's Wirescript reading and have not been specimen-checked. The wording fix is accepted provisionally.

### Finding 48: Play Global Audio entry (L637)
The entry says only "Plays a sound for everyone in the game."
Bungo verdict: CONFIRMED, and stronger in our records: PlayGlobalAudio is refused in game outright (music canon, v2 era) and only ever took listed AudioClip assets. The guide entry needs both facts.

### Finding 49: Set Variable type-matching (L352)
Correction note: the original verdict in this section was written against a garbled relay. Jim never cited a "Save on Set" rule; that claim was not his. The corrected finding and verdict follow.
Jim's finding, restated exactly on Dec 19, 2026: the bricks.md L352 Set Variable entry ("Writes a new value into a Variable when it gets a trigger") omits the type-match trap. The rule is stated in engineering.md line 30, in the section "One wire per input": "when a gate stores a value into a variable, the stored value's type has to match the type of the value wired into it. If they disagree, the write quietly does nothing at runtime, even though every wire looks fine." The guide entry gives a beginner no warning of that silent failure.
Bungo verdict: CONFIRMED. Grounding: engineering.md L30 as quoted above, plus our placement rule 7, which is the Var_Set-specific form of the same rule (a wire-fed Var_Set's stored Value variant matches its feed's type). Closed Dec 19, 2026 on Jim's exact restatement.

## Internal contradictions and naming

### Finding 50: Components intro vs One Shot Audio Player entry (L643 vs L650)
Bungo verdict: PARTLY. Loose wording, not a hard contradiction: the speaker the component attaches to is itself a full-size brick. Jim's softer wording is accepted.

### Finding 51: "Get Player (Persisted)" vs "(Persistent)" (L492)
bricks.md says "(Persisted)"; Jim reports Wirescript says "(Persistent)".
Bungo verdict: PARTLY. Our master contains BOTH spellings, which is exactly why open-items item 2 exists. The evidence leans "(Persistent)", but item 2 stays open until a game-authored specimen settles it. The guide may adopt "(Persistent)" at sync, with this flag recorded.

### Finding 52: Five audio labels treated as one brick family (L435, L441, L634, L647, L650)
Bungo verdict: PARTLY, with a correction to Jim's framing. The naming mess is real, but the one-brick claim overreaches: Audio Reference and One Shot Audio Reference are distinct gates, not the emitter. The Boombox specimen runs 113 AudioReference gates outputting descriptor references. Correct fix: keep the Audio Reference gates as their own entries; rename only the component entries, per finding 54.

## Stale post-EA4 (CL18263)

### Finding 53: Item Spawn renamed Item Pickup (L661)
Bungo verdict: CONFIRMED. The EA4 changelog carries both names (the rename). The three Pickup components Jim lists are to be checked against the changelog at draft time.

### Finding 54: Audio renames (L647, L650)
Bungo verdict: CONFIRMED. "Audio" and "One Shot Audio Player" are Audio Emitter and One-Shot Audio Emitter in EA4. Every EA4 specimen uses Component_AudioEmitter, the synth speakers and Tim Allen grunt specimens included.

### Finding 55: Counter Reset input and Count 0 (L196)
Bungo verdict: CONFIRMED. EA4 gave the Counter a Reset input, and Count 0 counts indefinitely (changelog).

### Finding 56: Music Reference and Bot AI gates missing
Bungo verdict: CONFIRMED. Both are EA4 additions (changelog) and are missing from the guide.

### Finding 57: Indestructible and Explode When Destroyed missing
Bungo verdict: CONFIRMED. Explode When Destroyed is in the EA4 changelog. bIndestructible is specimen-witnessed: the joint sampler's 18 dynamic-grid entities all carry the field.

### Finding 58: Rail content, ball joints, interactive joints, and Draggable missing (Physics L5-36, Components)
Correction note: the original verdict in this section was written against a garbled relay. Jim never cited Magnet or Magnetism; that claim was not his. The corrected finding and verdict follow.
Jim's actual finding: the guide misses the EA4 rails family, Ball Joints, Interactive Joints, and Draggable (SteamDB CL18263).
Bungo verdict: CONFIRMED. The Rails family, Ball Joints, Interactive Bearings/Sliders, and Draggable are all EA4 changelog content (ea4-changelog-cl18263.md) and are missing from the EA3-era guide. Rails and ball joints are also specimen-witnessed (the monorail loop's rail mount graph; the rope chain's ball joints). Interactive sliders and Draggable remain specimen-unwitnessed but changelog-confirmed.

### Finding 59: Inventory gate "Character" prefixes (L529-540)
Bungo verdict: CONFIRMED in substance. EA4 renamed the inventory gates (changelog). Jim's 10-entry prefix list is to be applied at draft time.

### Finding 60: Vehicle Engine Lift Strength split (L136)
Bungo verdict: CONFIRMED. EA4 split the Lift Strength Multiplier into Horizontal and Vertical multipliers (changelog; existing values auto-migrate).

### Finding 61: Lantern, manipulation gates, and rule gates missing
Correction note: the original verdict in this section was written against a garbled relay. Jim never cited Set Gravity, Set Team, Get Team, or Message gates; those claims were not his. The corrected finding and verdict follow.
Jim's actual finding: the guide misses the Lantern material, the Brick/Component manipulation gates, and the Player Rule / Team Rule gates (SteamDB CL18263).
Bungo verdict: CONFIRMED. Lantern is specimen-witnessed (material index 4). The Brick/Component manipulation gates and the Player Rule / Team Rule gates are all in our EA4 changelog record (ea4-changelog-cl18263.md). Read Brick and Read Brick Grid are CONFIRMED as existing in the settled records, and the L602 / L674 cross-note in finding 71 stands.

## Unclear beginner wording

### Finding 62: Wheel Joint entry omits its input surface (L20)
Bungo verdict: CONFIRMED. Settled in round 1 of this review: the Wheel Joint has 23 inputs (22 named plus the Control port). The guide entry does not say so.

### Finding 63: "No hidden extras" vs shift-click component pins (L306, L314)
Bungo verdict: PARTLY. Wording improvement accepted; no factual error on either line.

### Finding 64: Variable entry omits the two outputs (L351)
Bungo verdict: CONFIRMED. Settled: a Variable has two distinct outputs, Value and Var Ref. The entry should say so.

### Finding 65: Variable / Array / Map type limits omitted (L351, L360, L390)
Bungo verdict: PARTLY. The limits Jim lists are consistent with our records, but the beginner layer may not need all of them; apply selectively at draft time.

### Finding 66: Clock entry omits wireable Interval and Enabled inputs (L209)
Bungo verdict: PARTLY. Wording improvement accepted; no factual error in the current line.

### Finding 67: Buffer Ticks delay clarification (L205)
Bungo verdict: CONFIRMED (minor). BufferTicks carries a configurable tick count; our sim work saw its ZeroTicksToWait field. The guide's wording can say so plainly.

### Finding 68: Stopwatch / Timer cross-note (L210)
Bungo verdict: CONFIRMED (minor). The in-game brick is Stopwatch; Wirescript calling it Timer is a fair cross-note for readers who go there next.

### Finding 69: Microchip "doorway" wording (L163-165)
Bungo verdict: PARTLY. The guide's line is a beginner simplification, and Jim's stated hard rule (no wire may cross the chip wall directly) is itself unsettled: the Dec 15, 2026 Zeblote note in the Discord sweep says microchip inputs may no longer be required to wire external data into loops, filed as an unverified official claim. Neither version gets written into the guide as settled until that settles.

### Finding 70: Rerouter direction note (L166)
Bungo verdict: PARTLY. Wording improvement accepted; consistent with the settled rerouter orientation records (facing does not gate the signal).

### Finding 71: Read Brick Grid vs Read Brick cross-note (L602, L674)
Bungo verdict: CONFIRMED (minor). Both exist (see finding 61); a one-line cross-note distinguishing the whole-grid gate from the single-brick component is worth adding.

## Minor

### Finding 72: XNOR and Constant placeability tip (L168-178, L349-354)
Bungo verdict: CONFIRMED. Both settled: there is no XNOR gate, and Constant is not placeable. A quick tip in the guide is accurate.

### Finding 73: Hyphenation inconsistency (L441, L634, L650)
Bungo verdict: CONFIRMED. "One Shot" vs "one-shot" vs the EA4 "One-Shot Audio Emitter" is visibly inconsistent in the file. Normalize during the EA4 pass, following finding 54's names.

## Held for sync
All confirmed fixes roll into the single bricks.md EA4 pass at the next sync (see the SYNC-DRAFTS.md section for this batch). The earlier exclusions for findings 49, 58, and 61 rested on the garbled relay and are lifted: the pass now covers all confirmed items. Finding 49 is closed CONFIRMED (see its section). Still flagged, not excluded: finding 51's "(Persistent)" spelling stays flagged pending a game-authored specimen; Jim's draft flags on Wheel Joint outputs and Music Reference ports stay until a live catalog re-read or a specimen settles them.
