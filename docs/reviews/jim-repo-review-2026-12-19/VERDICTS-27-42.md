# Verdicts: Jim's completion pass, findings 27 to 42

Verified by Bungo, Dec 19, 2026, claim by claim against the staging repo at
~/workspace/brickadia-brick-knowledge/ (head 45c357f), the research master at
~/workspace/research_notes/brickadia-big-brain-docs/, and lab records.
Ground truth order applied: Sean's in-game reads and lab catalogs outrank repo text.

## Tally

- CONFIRMED: 15 (findings 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 41, 42)
- PARTLY: 1 (finding 40)
- REFUTED: 0
- Corroboration note for pass-1 finding 6: CONFIRMED

The completion pass is as accurate as the first pass. Every number Jim cited was
recomputed or recounted here and landed where he said it would. His one soft finding
(40) is soft in exactly the way he labeled it: the inconsistency is real in our file,
and the live-source half is genuinely out of scope for a desk check.

## Master-vs-repo note (read this before fixing anything)

The five completion-pass files exist in both layers. wirescript-site-census.md,
review.md, and wirescript-playground-examples.md are byte-identical between staging
and master. wirescript-deep-scour.md differs only in its banner line (the pass-1
finding 10 fix, applied to the master only). prefab-reverse-engineering.md differs
only in the wording of its Open question #2 (the pass-1 finding 26 fix, master only).
So every fault in findings 27 to 42 is present in the master too, with two partial
exceptions noted at findings 41 and 42: the exposure in 41 only bites in the public
repo, and two of the dead references in 42 resolve inside the master folder while
staying dead for repo readers. Fixes land in the master first, then sync.

## Per finding

### 27. Vehicle Engine "58 inputs" claim vs the C-table's own 56-name list - CONFIRMED

- Staging wirescript-site-census.md line 61 (B1) and review.md line 223 both claim
  "exactly 58 wire inputs... matches Sean's 58-in / 3-out read."
- The C-table entry the claim rests on (site-census line 265,
  Component_Internal_WheelEngine) itemizes 56 input names, counted here. Only 10 of
  the 56 overlap with our own catalog. The list is a different port set entirely:
  GearRatios, IdleRPM, MaxRPM, TurboBoostCurve, TractionControlSlipPercent,
  Downforce, and their kin.
- Lab catalogs/components.json, Component_Internal_WheelEngine: 58 inputs, and they
  are the other family: ArcadeAirGripResponseTime, LiftMultiplier, bTankSteering,
  DriveSpeed, SteerLimitDegree, and so on, with outputs Control_DriveAndSteer,
  Speed, bStalling.
- Sean's ground-truth read (master in-game-ground-truth-notes.md, Dec 16, 2026
  session, "58 inputs/properties" plus 3 outputs) uses the display names
  Acceleration, Wheel Top Speed, Tank Steering, Fly By Wire, Lift Strength, matching
  the components.json family, not the C-table family.
- Verdict: the "58" total is right, but the itemized list in the same document does
  not support it and does not match Sean's read. The claim as written conflates two
  different port sets. Master too (both files byte-identical to master).

### 28. Wheel Joint "20 and 24 wire inputs vs Sean's 22 read" - CONFIRMED

- Staging site-census line 205 states the catalog's Wheel Joint entries "show 20
  and 24 wire inputs vs Sean's 22 read."
- The document's own C-table disagrees with both numbers: line 247
  (Component_Internal_Joint_Wheel) itemizes 17 inputs, counted here; line 248
  (_Wheel_Suspension) itemizes 22, counted here.
- Our own catalog disagrees too: components.json gives _Wheel 20 inputs and
  _Wheel_Suspension 23 inputs, so the printed "24" matches nothing we hold.
- Sean's ground-truth read is 23, not 22: master in-game-ground-truth-notes.md
  session summary records "Wheel Joint (23 inputs incl. the Control port and Joint
  Distance as object reference)," the same count pass-1 finding 1 settled for the
  named list plus Control.
- Verdict: the sentence is wrong at every layer it cites. Master too (file
  byte-identical to master).

### 29. Deep scour Coverage total "about 18,600 lines" - CONFIRMED

- Recomputed here from the 17 Coverage rows in staging wirescript-deep-scour.md:
  519+1484+1305+3864+3002+1186+743+1003+1267+336+347+769+746+553+262+2181+69
  = 19,636.
- The file's own total line (line 33) says "about 18,600 lines across 17 pages."
  The understatement is 1,036 lines, about 5.6 percent, past what "about" covers
  for a table whose rows are printed to the line.
- Master too (master deep-scour differs only in the banner line; the Coverage
  table and total are identical).

### 30. "Parts section of 52 ready-made circuits" vs the 41-part count - CONFIRMED

- Staging wirescript-deep-scour.md line 38 (Coverage notes) claims "a Parts
  section of 52 ready-made circuits."
- The same file's Section 15 (line 352) is headed "The Parts - 41 ready-made
  circuits," and its groups recount to 41 here: Lesson-end 10, Building 9,
  Player 11, Game Systems 7, Capstones 4.
- Site-census agrees with 41 twice: section A line 21 ("41 parts total") and
  B5 line 126 ("all 41 parts").
- Master too (same lines in the master copy).

### 31. Site-census: "398, not 427" correction vs 427 standing in five-plus places - CONFIRMED

- The correction block at staging site-census line 154 states "the verified entry
  count is 398, not 427" and explains the error (427 was a source line number).
- The superseded figure still stands unmarked at: line 52 (B1 headline, "427
  entries"), line 77 ("The full 427-entry catalog"), line 152 (section C heading,
  "The full 427-entry serialized component catalog"), line 172 (section D row,
  "all 427 entries read"), line 209 (C-table heading, "Full catalog (427
  entries)"), and the tail block (lines 272, 417, 474, 588 "Entries ...-427"
  and line 650 "End of catalog (427 entries)"). Jim said five places including
  the tail; the actual count is higher, so his finding is conservative.
- Master too (file byte-identical to master).

### 32. DeltaTime settled at the bottom of review.md, still a flagged conflict above it - CONFIRMED

- Staging review.md line 174, master table row: "DeltaTime - CONFLICT, FLAGGED,
  DO NOT RESOLVE HERE... Whether the brick is placeable in the current build is
  UNVERIFIED."
- The same file's bottom addendum, line 244: "DeltaTime SETTLED (Dec 17, 2026,
  Sean in game): the Delta Time brick is placeable, Wires - Circuits / Timing."
- The stale framing also stands in the companion files: site-census line 68 and
  line 202 still present placeability as awaiting Sean's in-game check, and
  deep-scour line 411 still calls it a "Correction candidate for review.md
  wording, parent's call."
- Master too (review.md and site-census byte-identical to master; deep-scour
  master differs only in the banner).

### 33. BrickChanged / BrickRemoved "lost their brick output" vs the Dec 18 correction - CONFIRMED

- Staging review.md line 137, master table row: "in 1.0.0 these LOST their brick
  output (on BrickChanged(brick) no longer binds)."
- Site-census section G, line 662, quotes the Dec 18, 2026 correction and marks
  the scour's claim "SUPERSEDED: BrickChanged and BrickRemoved now bind `brick`
  (the added, changed or deleted brick) and `character`."
- The review.md row was never updated to match the correction its own companion
  file carries. Master too (both files byte-identical to master).

### 34. Learn counts: 134 vs 135 pages; 10 vs 11 vs 12 lessons read in full - CONFIRMED

- Staging site-census section A: line 17 says the TOC holds "135 Learn entries";
  line 20, two rows later, says "134 Learn lesson pages."
- Section B4, line 113: "Lessons read in full this pass (10)," followed by ten
  names plus Writing Libraries from the earlier scour in the same breath.
- Section D, line 166: "11 read in full across both passes," then lists twelve
  names and adds "12 counting Tools excerpts."
- Three incompatible counts for each quantity, all inside one document, none of
  them reconciled in place. Master too (file byte-identical to master).

### 35. Execution Context URL note contradicts the scour's own Coverage table - CONFIRMED

- Staging site-census line 19 says the execution-context page's "URL is
  /docs/execution-context.html in current links; the scour read it as
  exec-context," implying the deep scour used the wrong path.
- The deep scour's Coverage table (wirescript-deep-scour.md line 21) already
  lists the page as "Execution Context | 743 | /docs/execution-context.html."
  The scour had the right URL all along; the census note corrects an error that
  does not exist in the file it describes.
- Master too (both files carry the same lines).

### 36. Stopwatch and XNOR rows carry two verdicts at once in review.md - CONFIRMED

- Stopwatch: staging review.md line 68 (stale items) recommends noting the
  display name as "Stopwatch (EA3.2, UNVERIFIED against Wirescript docs),"
  while the master table at line 123 records "Display: Stopwatch (455 catalog,
  settled)" and line 206 states the catalog "settles: in-game name is Stopwatch
  not Timer (stale item 1 above is resolved)." The stale item was never struck.
- XNOR: the master table row at line 85 reads "UNVERIFIED as a gate - not a
  gate, a build (NOT+XOR / Equal). Ours labels it correctly." A row cannot be
  both unverified and settled as a build in the same cell; the UNVERIFIED tag
  is a leftover from before the build verdict.
- Master too (file byte-identical to master).

### 37. Playground Examples still marked "NOT drained" after the examples file drained them - CONFIRMED

- Staging site-census line 168 (section D): "Playground Examples panel | NOT
  drained: JS app, text fetch returns only the shell. Needs a live-browser
  pass." Line 670 repeats the gap in the closing addendum.
- Deep-scour line 39 says the live list "still needs a live-browser pass to
  enumerate," and Still open #14 (line 406) repeats it.
- But docs/wirescript-playground-examples.md, headed "Read in the live
  Playground, Dec 17, 2026," summarizes all 12 live Playground examples one by
  one. The live-browser pass happened the same day; neither file was updated.
- Master too (census and playground files byte-identical to master; deep-scour
  master differs only in the banner).

### 38. Prefab reverse engineering Open questions #5 and #6 left open after the census answered them - CONFIRMED

- Staging prefab-reverse-engineering.md Open question #5 (line 277):
  older-versions.md "was located but not read in full." Site-census section D,
  line 175, lists older-versions among the "3 read in full," and B6 (line 145)
  summarizes its rename content in detail. Superseded the same day.
- Open question #6 (line 278): no enumerated catalog of serialized component
  type names dumped. Site-census section C is exactly that dump (398 verified
  entries with names, bricks, and ports). Superseded for component type names.
- The residue Jim names is real: a standalone enumerated list of B_ / PB_ brick
  asset names, as its own catalog, was never produced; section C gives bricks
  per component, not a brick-asset census. So #6 is answered in substance with
  that one gap left, exactly as Jim framed it.
- Master too (the prefab file's master copy differs only in Open question #2's
  wording; #5 and #6 are identical; site-census byte-identical).

### 39. All five completion-pass files predate EA4 with no CL18263 notes - CONFIRMED

- Grep of the staging copies: wirescript-site-census.md, wirescript-deep-scour.md,
  wirescript-playground-examples.md, prefab-reverse-engineering.md, and
  review.md each contain zero mentions of EA4 and zero of CL18263. Their own
  date lines run Dec 16 to 18, 2026.
- Concrete instance Jim cited checks out: the C-table (site-census line 222)
  still lists BrickComponentType_ItemSpawn with no rename note, while our own
  master ea4-changelog-cl18263.md line 61 records "Item Spawn renamed Item
  Pickup" in CL18263.
- review.md still treats the 455 catalog as the current catalog layer throughout
  (for example the DeltaTime row's "no DeltaTime gate in the 455
  (catalog-review.md)" framing), with no EA4 banner or dating caveat.
- Master too (all five files; the two that differ from staging differ only in
  unrelated single lines).

### 40. Playground examples #2 and #12 use C-style parameter syntax - PARTLY

- The inconsistency inside our file is real. Staging
  wirescript-playground-examples.md example #2 writes "mod clamp(*int value,
  *int min, *int max)" and example #12 writes "mod add_to(ref *int total, int
  amount)," both type-before-name. The same file's other entries use the
  name-first style: example #5 has "record State {counter: ref int, step}"
  (name, colon, type) and example #9 describes "bump takes a *int reference"
  without a C-style signature. #12 even mixes both conventions in one line
  ("ref *int total" beside "int amount").
- What a desk check cannot settle is whether these two lines misquote the
  Playground source or faithfully transcribe source code that itself mixes
  styles. That half needs the live Playground check Jim asked for, or a
  pseudocode label on the two entries.
- Verdict PARTLY: confirmed as an internal inconsistency in our document;
  unverified as a transcription error. Master too (file byte-identical to
  master).

### 41. Sean's university email printed in review.md - CONFIRMED

- The string "signed in as [Sean's WGU email address] at
  copilot.cloud.microsoft" is present verbatim at staging review.md line 10
  (Routes and skips, the Copilot entry). The address itself is redacted here
  per Sean's Dec 20, 2026 scrub instruction; the finding is unchanged.
- The identical line is present at master review.md line 10. The master copy is
  the source; the exposure itself only bites in the public repo, since the
  master folder is internal.
- Severity as Jim filed it: minor as a documentation defect, but it is the one
  finding in this pass with a privacy consequence, and it should be scrubbed
  from the master before the next sync rather than only in the repo copy.

### 42. Dead and workspace-only references beyond pass-1 finding 23 - CONFIRMED

Every reference Jim named is present in the staging files and resolves only
inside this workspace, or nowhere in the repo:

- review.md line 17: "~/workspace/brickadia-repo/documentation-space/index.html"
  (absolute workspace path to a frozen space snapshot; no such path in the repo).
- review.md lines 189 to 191: "micro-geometry-derivation.md" and
  "unique-piece-results.md" cited bare; both live only in the lab at
  catalog-experiments/, absent from the repo.
- review.md line 206: "gemini-video-catalog.md"; present in the master folder,
  absent from the repo (pass-1 finding 23 already caught its rename fallout;
  this is the surviving citation).
- review.md line 240: "~/workspace/brickadia-lab/catalogs/components.json"
  (absolute workspace path).
- review.md line 246: "dissections/wasp-study.md"; lives only in the lab.
- site-census line 154: the same absolute components.json path inside the 398
  correction block.
- prefab-reverse-engineering.md line 296: "shuffle-build-prep.md"; present in
  the master folder, absent from the repo.
- Master note: this is the one finding whose harm is repo-layer only for two of
  its items. gemini-video-catalog.md and shuffle-build-prep.md resolve fine for
  a master reader; they are dead only for public repo readers. The lab paths
  (wasp-study, micro-geometry-derivation, unique-piece-results, components.json,
  documentation-space) are workspace-only in both layers.

## Corroboration note: pass-1 finding 6 (shuffle bank 98 vs 111)

Jim's note states that site-census B2 gives 98 BA_MUS_COMPONENT_ plus 13
non-component BA_MUS_ equals 111, plus 3 MUS_ equals 114, reconciling the
canonical doc's 98-component array against the 111-entry bank Sean's v2.9 build
drew index 103 from. Verified against staging site-census:

- Line 79, B2 heading: "THE COMPLETE BA_MUS_ MUSIC ASSET LIST (98 component
  tracks + 13 + 3)."
- Line 85: "BA_MUS_COMPONENT_ (98)."
- Line 96: "BA_MUS_ non-component (13)," listing NEW_BEGINNING_WINTER_HOLIDAY
  plus the 12 OST_ entries, counted here at 13.
- Line 98: "MUS_ (3, a separate small family)."

98 + 13 = 111 and 111 + 3 = 114, exactly as Jim stated. The corroboration is
real: B2's own arithmetic supplies the 111 figure that finding 6 found missing
from music-identifiers-canonical.md. CONFIRMED. The B2 text is identical in the
master copy.

## Addendum, Dec 19, 2026: finding 40 upgraded from PARTLY to CONFIRMED

Jim checked the live Wirescript Playground source (wirescript.brickadia.dev,
Dec 19, 2026), which settles the half this file left open. The finding is
CONFIRMED, and worse than scoped:

- Chips And Mods (chips_and_mods, line 17) reads: mod clamp(val: *int, lo: int,
  hi: int), clamping a variable between low and high, preceded by the doc
  comment "Clamp a variable between high and low". The live source uses
  name-colon-type syntax throughout. Our document's type-before-name rendering
  (clamp(*int value, *int min, *int max)) misquotes it.
- Ref Params (ref_params, line 6): the only mod in the live example is swap:
  mod swap(x: *int, y: *int), with var a: int = 5 and var b: int = 10. The
  add_to example our document recorded under Ref Params does not exist in the
  live source at all, in Ref Params, Chips And Mods, or Functions. That part of
  our summary was fabricated, not merely misquoted.

Updated tally: CONFIRMED 16 (findings 27 to 42 all confirmed), PARTLY 0,
REFUTED 0. The master playground file was corrected in the batch-2 fix pass:
the clamp signature now carries the live form, and the add_to entry is replaced
by the actual swap example with the correction noted in place.
