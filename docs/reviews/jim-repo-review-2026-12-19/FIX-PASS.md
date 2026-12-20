# Fix pass: Jim's 26 repo findings applied to the research master

Date: Dec 19, 2026. Approved by Sean ("take the lead"). Verdicts source:
VERDICTS.md in this folder (24 confirmed, 2 partly). All edits are in the master
at ~/workspace/research_notes/brickadia-big-brain-docs/ unless noted. The GitHub
staging repo at ~/workspace/brickadia-brick-knowledge/ was not touched; repo-layer
fixes wait for the next sync. Every touched master file was re-grepped for the old
wording after editing; the stale claims are gone in each case.

## Per finding

1. **APPLIED (master part) / HELD (repo half).** in-game-ground-truth-notes.md
   session summary and report.md now read "Wheel Joint (23 inputs...)". The
   index.html and README summary halves are repo-layer only (no master copies
   exist); held for sync.
2. **APPLIED.** discord-sweep-2026-12-19.md: servo-snapping prose corrected to
   "multiply by n, round, divide by n", matching the concrete 4-step form in the
   same passage.
3. **APPLIED.** ba-mus-identifiers.md: the subset claim replaced with the two
   exceptions: Track 1 "Brickadia Medley of Themes" has no corresponding
   identifier, and Track 26 "Allegro con Eleganza" maps to the shortened
   BA_MUS_Component_APX_Allegro.
4. **APPLIED.** in-game-ground-truth-notes.md: the Engine double-check note now
   cites Item 52 "Arcade Response Time Turn" and item 53 "Arcade Air Grip
   Response Time", matching the numbered list.
5. **APPLIED.** catalog-review.md: Gameplay missing count corrected from "~28"
   to "30-31", matching the file's own missing list.
6. **APPLIED.** music-identifiers-canonical.md: reconciliation note added to the
   shuffle array section (the v2.9 bank held 111: 98 component plus 13
   non-component, BA_MUS_New_Beginning_Winter_Holiday and the 12 BA_MUS_OST_
   tracks; arithmetic checked against the file's own group counts before
   applying). in-game-ground-truth-notes.md: matching bank note added at the
   v2.9 index-103 record.
7. **HELD FOR SYNC.** engineering.md has no master copy; the "still unexplained"
   OR-to-toggle paragraph exists only in the repo-layer file.
8. **APPLIED (master part) / HELD (repo half).** catalog-review.md and
   catalog-crosscheck.md DeltaTime lines marked superseded Dec 17, 2026 (Delta
   Time is a placeable brick; in catalog-crosscheck only Opaque remains
   Wirescript-level). The bricks.md fix (add Delta Time, total 456) is
   repo-layer only; held. The in-game-catalog-455.md omission is covered by the
   finding 21 header note.
9. **APPLIED.** music-identifiers-canonical.md: the stale OPEN Lilyvert
   paragraph replaced with the Dec 17 resolution (Lilyvert = the Basil prefix,
   12 of 13 picker tracks matched name for name, one unmatched pair flagged).
   ba-mus-identifiers.md: Lilyvert note updated the same way. Jim's "12/13"
   figure was checked against canonical's own "Lilyvert identified" section
   before applying; it is correct.
10. **APPLIED.** wirescript-deep-scour.md: banner replaced; it now states that
    20 settled items were merged into review.md on Dec 17, 2026, and the rest
    remains findings only.
11. **APPLIED.** discord-sweep-2026-12-19.md: the "How to read this file" rule
    revised (sections 1 and 2 official, section 3 mixed with community items
    labeled in place, section 4 community). Entries were not moved, per the
    instruction to revise the rule text.
12. **APPLIED.** brickadia-dev-tools-census.md: the top verdict carries Jim's
    tag "[Superseded Dec 18, 2026 by dlorp v0.1.0 rejection below: 9/10
    current-format test files failed.]". The two brs_iso addenda (the
    UNVERIFIED flag pass and the resolution addendum) collapsed into one
    settled section with a verdict table (2 TRUE, 1 FALSE); the remaining
    settled points (orthographic-only camera, elevation 0-90, world-axis WASD
    panning, coverage culling, no LICENSE, README-verified basics, lab record
    pointers) preserved in prose below the table.
13. **APPLIED (master part) / HELD (repo half).** in-game-ground-truth-notes.md:
    the Dec 16 evening quiz port-color list now ends "exec white; control:
    solid royal blue." The index.html half is held for sync.
14. **APPLIED.** discord-sweep-2026-12-19.md: Jim's cross-link sentence added
    verbatim to the wire-label entry: "See docs/ea4-new-content-from-specimen.md
    for verified BRSavedComponentChunkSoA wire-label behavior (source-keyed
    annotations only; no wireless routing)". This was the whole fix; the finding
    was PARTLY and the sweep already reconciled the quote itself.
15. **HELD (core) / APPLIED (master scoping notes).** The core fault (bricks.md,
    engineering.md, index.html presenting the EA3 state with no EA4 markers)
    sits in repo-layer files with no master copies; held for sync. Jim's
    drafted scoping notes for master files were applied: an EA4 banner at the
    top of report.md, an EA4-rename note under the header of
    in-game-ground-truth-notes.md, and a scope note in
    music-identifiers-canonical.md stating it does not yet cover EA4's Music
    Reference gate.
16. **APPLIED, with one FLAGGED wording.** in-game-ground-truth-notes.md: the
    v2.9 section heading now reads "CLOSED (superseded by v3.0)" and the
    "final build" sentence carries a superseded tag pointing at the correction
    in the same entry. report.md: "v2.9 is final" tagged as superseded by the
    v3.0 line the same evening. FLAGGED: Jim's drafted parenthetical "(in
    flight)" for the ground-truth-notes marking was not applied. VERDICTS.md
    itself notes the "v3.0 in flight" status is long superseded (v3.1 was
    game-tested in full, v3.3 delivered), so writing it into the master would
    plant a fresh stale claim. The marking was applied without it.
17. **APPLIED.** report.md: Addendum 1's play-wire line and Shuffle line each
    tagged "[Resolved in Addendum 2 below]".
18. **APPLIED.** docs INDEX (master INDEX.md): the outdated bullet claiming the
    repo does not yet contain INDEX.md, open-items.md,
    music-identifiers-canonical.md, or the consolidated review.md deleted.
19. **HELD FOR SYNC.** bricks.md carries no dates and index.html's body stops
    at Dec 17; both files are repo-layer only, no master copies exist.
20. **APPLIED.** discord-sweep-2026-12-19.md: the engine-updates line replaced
    with Jim's verbatim string: "Unreal Engine [starting version UNVERIFIED;
    5.8.4 not corroborated in changelog] to 5.10.0, FSR [version UNVERIFIED;
    4.1.2 not corroborated], DLSS [version UNVERIFIED; 8.9.1 not corroborated],
    PhysX 5.13, zstd 1.6.0." The corroborated figures (UE 5.10.0, PhysX 5.13,
    zstd 1.6.0) stand; only the three uncorroborated strings are flagged.
21. **APPLIED.** in-game-catalog-455.md: Jim's header added verbatim as the
    first line. It was also added to gemini-video-catalog.md: in the master the
    two files are byte-identical copies of the same catalog (INDEX.md documents
    this), and a diff after the edit confirms they are still identical.
22. **HELD FOR SYNC.** The drafted fix is an index.html consolidation (collect
    the open transcription checks into one labeled block); index.html has no
    master copy. The flags themselves remain in place in the master
    ground-truth-notes.
23. **APPLIED in part / HELD in part.** Renames applied: gemini-video-catalog.md
    references changed to in-game-catalog-455.md in catalog-review.md (3
    places) and catalog-crosscheck.md (1 place); the two master files are
    byte-identical, so the rename loses nothing. The canonical file's
    open-items.md reference disappeared with the finding 9 fix (it sat inside
    the replaced Lilyvert paragraph). Not applied, with reason: INDEX.md's
    gemini-video-catalog.md entry and report.md. In the master,
    gemini-video-catalog.md exists as a real file and its INDEX entry describes
    it accurately, and master report.md contains no gemini-video-catalog or
    SEAN-GAME-TESTS reference; those faults exist only in the repo copies. The
    repo-layer remainder (README, SEAN-GAME-TESTS.md and ~/workspace references
    in repo files) is held for sync.
24. **APPLIED.** in-game-ground-truth-notes.md: the two back-to-back
    Sweep/Raycast (Advanced) sections merged into the single full port read.
    The fuller numbered read was kept whole, including the UNVERIFIED type
    wording on Additional Ignored Entities; nothing in the dropped first
    section was missing from it. Sean's documentation directive paragraph was
    kept, now directly above the merged section.
25. **APPLIED.** brickadia-dev-tools-census.md: "a5 adaptation" corrected to
    "an adaptation".
26. **APPLIED.** prefab-reverse-engineering.md: open question 2 now carries the
    flag in the drafted form (soa.md lists 7 CollisionFlags_* fields while
    SAVE_FORMATS.md lists 8, adding Tool) plus the drafted settle step,
    "Spot-check against a live CL18263 .brz chunk." The collision table row's
    [?] flag was already present and stays.

## Counts

- Fully APPLIED: 17 (findings 2, 3, 4, 5, 6, 9, 10, 11, 12, 14, 17, 18, 20, 21,
  24, 25, 26)
- APPLIED in the master with a repo-layer half HELD FOR SYNC: 5 (findings 1, 8,
  13, 15, 23)
- APPLIED with one FLAGGED wording deviation: 1 (finding 16, the "(in flight)"
  parenthetical)
- Fully HELD FOR SYNC: 3 (findings 7, 19, 22)
- Draft conflicts with VERDICTS.md requiring a full hold: 0 (the finding 16
  parenthetical is the only wording not applied, flagged above)

## Files touched in the master

in-game-ground-truth-notes.md, report.md, music-identifiers-canonical.md,
ba-mus-identifiers.md, catalog-review.md, catalog-crosscheck.md,
discord-sweep-2026-12-19.md, wirescript-deep-scour.md,
brickadia-dev-tools-census.md, INDEX.md, in-game-catalog-455.md,
gemini-video-catalog.md, prefab-reverse-engineering.md.
