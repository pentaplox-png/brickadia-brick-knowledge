# Fix pass 2: Jim's completion-pass findings 27 to 42, applied to the research master

Applied Dec 19, 2026 by Bungo. Authority: VERDICTS-27-42.md in this folder
(15 confirmed, 1 partly at verdict time; finding 40 upgraded to CONFIRMED the
same day, see the addendum in the verdict file and the note under finding 40
below). All edits are in the master at
~/workspace/research_notes/brickadia-big-brain-docs/. The staging repo was not
touched; repo copies pick these fixes up at the next sync. Every touched file
was grepped afterward for the old wording.

## review.md

- 27 APPLIED: the Vehicle Engine corroboration bullet now states that the 58
  names are the lab catalog family (components.json: ArcadeAirGripResponseTime,
  LiftMultiplier, bTankSteering, DriveSpeed, SteerLimitDegree, and kin),
  matching the display names in Sean's read, and notes that the census C-table's
  itemized list is a different port set that does not support the count.
- 32 APPLIED: the master-list DeltaTime row is retitled "SETTLED (Dec 17,
  2026)"; its catalog-layer text now records that Sean's in-game check settled
  placeability (Delta Time is placeable, Wires - Circuits / Timing). The
  consolidation section's conflicts list item 1 carries the same settled note.
- 33 APPLIED: the Brick Changed / Brick Removed row now carries the Dec 18,
  2026 correction: both events bind `brick` and `character` (census section G);
  the "lost their brick output in 1.0.0" claim is marked superseded in place.
- 36 APPLIED: stale item 1 (Timer name) is marked RESOLVED with "Display:
  Stopwatch (455 catalog, settled)" and the superseded UNVERIFIED recommendation
  struck in substance; disagreement item 7 carries a matching dated update. The
  XNOR row's status is now "Settled: not a gate, a build (NOT+XOR / Equal)";
  the leftover UNVERIFIED tag is gone.
- 39 APPLIED: banner added under the title: "Baseline: Dec 16 to 18, 2026
  (pre-EA4 CL18263)" with a one-line pre-EA4 caveat.
- 41 APPLIED (master scrub): the Copilot route entry no longer prints Sean's
  university email address; the sentence keeps its substance ("SUCCEEDED,
  signed in at copilot.cloud.microsoft"). The public-repo copy is Sean's
  separate decision and was not touched here.
- 42 APPLIED: the documentation-space snapshot path, the components.json
  extraction path, dissections/wasp-study.md, micro-geometry-derivation.md
  (three citations), and unique-piece-results.md are tagged "(private
  workspace, not in public repo)"; the surviving gemini-video-catalog.md
  citation in the Dec 16 addendum now points at in-game-catalog-455.md.

## wirescript-site-census.md

- 27 APPLIED: C-table entry 52 (Component_Internal_WheelEngine) now lists the
  components.json 58-input family verbatim, with a dated correction note
  recording that the previous 56-name list (GearRatios / IdleRPM / MaxRPM
  family) matched neither the lab catalog nor Sean's read. The B1 bullet keeps
  the 58 total and carries a pointer to the correction.
- 28 APPLIED: the F4 Wheel Joint sentence now reads 17 and 22 (the C-table's
  own itemizations), notes components.json gives 20 and 23, and sets both
  against Sean's 23 read (22 named inputs plus the Control port). A dated
  correction note records the old "20 and 24 vs 22" figures.
- 31 APPLIED: the six surviving count claims now read 398 (B1 headline,
  section C intro line, section C heading, section D brdb row, C-table
  heading, and "End of catalog", which now also notes the numbering runs to
  427). The chunk-boundary lines "Entries N-427 follow" are entry-number
  ranges, not count claims, and were left as they stand; the section C
  correction block already explains the numbering.
- 32 APPLIED: the settled note "[Settled Dec 17, 2026: Delta Time IS placeable
  in game under Wires - Circuits / Timing...]" is appended at both places
  DeltaTime was framed as awaiting Sean's check (B1 bullet and the conflicts
  list).
- 34 APPLIED: counts standardized. Section A now reads "135 Learn TOC entries
  (134 lesson pages plus the Learn index)" beside the existing "134 Learn
  lesson pages" row. B4 keeps its 10 named lessons and now states 11 across
  both passes; section D now reads 11 read in full across both passes with the
  same 11 names, and Tools material counted separately as excerpts (12 sources
  counting it).
- 35 APPLIED: the false parenthetical "; the scour read it as exec-context" is
  dropped from the section A reference-pages row.
- 37 APPLIED: the section D row for the Playground Examples panel now records
  it as drained Dec 17, 2026 (all 12 examples in
  wirescript-playground-examples.md), with the original not-drained state kept
  as a parenthetical. The closing addendum's gap list now says the examples
  were enumerated Dec 17 and only their current state could not be
  re-observed.
- 39 APPLIED: banner added under the title: "Baseline: Dec 17, 2026 (pre-EA4
  CL18263)" with a one-line pre-EA4 caveat.
- 42 APPLIED: the components.json path inside the section C correction block
  is tagged "(private workspace, not in public repo)".

## wirescript-deep-scour.md

- 29 APPLIED: the Coverage total now reads "19,636 lines across 17 pages".
- 30 APPLIED: the Coverage notes now read "a Parts section of 41 ready-made
  circuits".
- 32 APPLIED: the settled Delta Time note is appended to the Conflicts and
  flags bullet that called the review.md wording a "Correction candidate...
  parent's call".
- 37 APPLIED: Still open item 14 is marked RESOLVED Dec 17, 2026 and
  cross-links wirescript-playground-examples.md; the item keeps its number so
  existing references to the list stay valid. The Coverage notes sentence
  "still needs a live-browser pass to enumerate" now records the Dec 17, 2026
  enumeration and the same cross-link.
- 39 APPLIED: banner added under the title: "Baseline: pre-EA4 CL18263" with a
  one-line pre-EA4 caveat.

## prefab-reverse-engineering.md

- 38 APPLIED: Open question #5 is marked Resolved Dec 17, 2026
  (older-versions.md read in full in the site census, sections B6 and D). Open
  question #6 is updated: the component type name catalog was dumped the same
  day (census section C, 398 entries); only the standalone B_ / PB_ brick
  asset name catalog remains open.
- 39 APPLIED: banner added under the title: "Baseline: pre-EA4 CL18263" with a
  one-line pre-EA4 caveat.
- 42 APPLIED: the shuffle-build-prep.md citation is tagged "(private
  workspace, not in public repo)".

## wirescript-playground-examples.md

- 39 APPLIED: banner added under the title: "Baseline: Dec 17, 2026 (pre-EA4
  CL18263)".
- 40 APPLIED, upgraded PARTLY to CONFIRMED (live source): Jim's live check of
  wirescript.brickadia.dev (Dec 19, 2026) settled the open half of this
  finding, and the fix goes beyond the pseudocode label originally drafted.
  Entry 2's clamp signature now carries the live form, mod clamp(val: *int,
  lo: int, hi: int) (chips_and_mods, line 17). Entry 12's recorded add_to
  example does not exist in the live source; it is replaced by the actual Ref
  Params example, mod swap(x: *int, y: *int) with var a: int = 5 and var b:
  int = 10 (ref_params, line 6), with the correction noted in place and in a
  correction note under the file header. The verdict file carries a dated
  addendum recording the upgrade and the evidence.

## Flags and deviations

- No draft conflicted with the verdict file in a way that required holding a
  fix. Two judgment calls, both recorded above: finding 31's chunk-boundary
  entry-number ranges were left intact (they are numbering, not counts), and
  finding 37's deep-scour item was marked resolved in place rather than
  deleted, to keep the Still open numbering stable.
- Finding 41's scrub is master-only by decision; the identical line in the
  public repo awaits Sean's separate call and the next sync.

## Postscript (Bungo, Dec 19, 2026)
The closing note above about the public repo is stale: Sean ordered the scrub and it was pushed the same day. docs/review.md in pentaplox-png/brickadia-brick-knowledge now reads "signed in on the WGU account at copilot.cloud.microsoft" (head 75eb63a8f7c1440c74f47c6dbf20d82f9e0822ae, verified live, zero occurrences of the address in the current file). The address remains in the repo's git history; a history rewrite is Sean's separate call. Detail in SYNC-DRAFTS.md in this folder.
