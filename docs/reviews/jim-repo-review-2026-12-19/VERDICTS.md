# Verdicts: Jim's peer review of pentaplox-png/brickadia-brick-knowledge @ 45c357f

Verified by Bungo, Dec 19, 2026, claim by claim against the local staging copy at
~/workspace/brickadia-brick-knowledge/, the research master, and lab records.
Ground truth order applied: Sean's in-game verdicts and lab records outrank repo text.

## Tally

- CONFIRMED: 24 (findings 1-13, 15-19, 21-26)
- PARTLY: 2 (findings 14, 20)
- REFUTED: 0

Jim's review was accurate. His two weakest findings are framing overstatements, not errors
of fact. No finding was invented, and every line-level citation I checked (Wheel Joint
list, Engine item numbering, quiz summary, catalog tables) was exactly where he said it was.

## Master-vs-repo note (read this before fixing anything)

Every docs/ file in the repo is byte-identical to its copy in the research master
(~/workspace/research_notes/brickadia-big-brain-docs/) - verified by diff for all 13
cited docs files. So every finding against a docs/ file is a MASTER problem too: fixes
must land in the master first, then sync. The four repo-layer files (README.md,
bricks.md, engineering.md, index.html) have no master counterpart file; fixes for
findings 7, 15, 19 (and the index.html half of 1, 13, 22) land in the repo layer
directly, though several trace back to master content (finding 1's "22 inputs" summary
also lives in master report.md; finding 22's flags also live in master
in-game-ground-truth-notes.md).

Findings whose underlying problem is in the master: 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12,
13, 14, 16, 17, 18, 21, 22, 23 (in part), 24, 25, 26 - in short, all of them except the
pure repo-layer presentation issues in 7, 15, 19 and the index.html/README halves of
1, 8, 13, 22, 23.

## WRONG FACT

### 1. Wheel Joint input count: 23, not 22 - CONFIRMED
docs/in-game-ground-truth-notes.md itemizes 17 inputs in the main list (Disconnect
through Joint Distance) plus 5 more after it (Drive When Not Attached To Engine, Can
Break, Allow Engine Steer Connect, Reversed, Wheel Visible) = 22 non-Control inputs,
and the same section states the brick "has the solid royal blue Control port" on top of
that: 23 total. The file's own session summary then says "Wheel Joint (22 inputs incl.
the Control port...)", and docs/report.md says "Wheel Joint (22 inputs)" - both wrong
against the itemization. Nuance: index.html's detailed Gate Explorer entry already
separates them correctly ("22 named inputs... Plus the solid royal-blue Control port");
it is the summary lines in the notes and report.md that mislead.

### 2. Servo-snapping formula inverted in the sweep prose - CONFIRMED
docs/discord-sweep-2026-12-19.md (servo slider snapping, section 4): the prose says
"divide by n, round, times n" while the concrete form in the same passage says
"percentage, times 4, round, divide by 4, giving 0, 0.25, 0.50, 0.75, 1". For a
normalized 0-1 value the concrete form is the correct one; the prose order is backwards.

### 3. ba-mus-identifiers subset claim fails on Track 1 - CONFIRMED
docs/ba-mus-identifiers.md states "The web scour's 37 display names are a subset of
this list." The list contains identifiers only (its own header: "The autocomplete shows
identifiers only, no display names"), and Track 1 of docs/music-library-web-scour.md,
"Brickadia Medley of Themes," has no corresponding entry anywhere in the identifier
list (no Medley identifier exists in it). The subset claim fails concretely on Track 1
and is loose in kind (display names vs identifiers).

### 4. Engine note off-by-one: Item 51/52 should be 52/53 - CONFIRMED
docs/in-game-ground-truth-notes.md: the numbered Engine list has 51 = Arcade Yaw Rate,
52 = Arcade Response Time Turn, 53 = Arcade Air Grip Response Time. The double-check
note below it cites 'Item 51 "Arcade Response Time Turn"' and 'item 52 "Arcade Air Grip
Response Time"' - both one low. The RESOLVED line after it cites item 52 for Arcade
Response Time Turn, matching the list. The note's two citations are the wrong ones.

### 5. catalog-review Gameplay missing count: ~28 vs 30-31 in its own list - CONFIRMED
docs/catalog-review.md's coverage table says Wires - Gameplay missing is "~28: Events
group and Zones group." Its own "Missing entirely" list sums higher: 17 named missing
Events entries (Round Start through Send Personal Custom Event), 10 Zones, and 4
Gameplay singles (Destroy Spawned Entity, Read Brick Grid, Whole Grid Interaction,
Whole Grid Targeted Event) = 31 (30 if the Whole Grid pair is counted as one line).
The table figure does not match the file's own prose.

## INTERNAL CONTRADICTION

### 6. Shuffle bank size: 98 vs 111 - CONFIRMED
docs/music-identifiers-canonical.md: "The shuffle array set - BA_MUS_Component_* (98)...
the array for Sean's shuffle build." docs/in-game-ground-truth-notes.md records the
shipped v2.9 player drawing index 103 and states "index 103 of 111 in the player's
bank" - a 98-entry array (indices 0-97) cannot produce index 103. Sean's in-game test
is ground truth: the bank was 111. The canonical doc's "array for the shuffle build"
statement is wrong as written.

### 7. engineering.md "unexplained" OR-to-toggle fault is explained in the same file - CONFIRMED
engineering.md's "One wire per input" section: "One known fault, still unexplained: a
Logical OR feeding an exec toggle's Exec input has been refused at paste in four
consecutive builds of ours... the cause is not established yet." The same file's
"Feedback loops" section describes that exact circuit shape ("a toggle whose output
feeds a NOT and an AND that feed the OR that fires the toggle") as game-proven feedback
-cycle refusal, with two proven fixes. Lab records agree (Test 10 convicted the cycle;
Test 08 exonerated the merge). The "unexplained" line is stale against the file's own
later section.

### 8. Delta Time: catalog-review denies, README and index.html confirm - CONFIRMED
docs/catalog-review.md: "there is no XNOR gate and no DeltaTime gate in the catalog"
(and docs/catalog-crosscheck.md likewise: "DeltaTime: no gate by that name in the
catalog"). README.md: "Delta Time DOES exist: it is a real, placeable brick (Wires -
Circuits / Timing, one float output), confirmed in game on Dec 17, 2026." index.html's
Gate Explorer entry says the same. Master review.md settles it: Delta Time is placeable
(Dec 17, 2026, Sean in game); the 455 transcription missed it. catalog-review.md and
catalog-crosscheck.md are wrong/stale; bricks.md and docs/in-game-catalog-455.md omit
it entirely (acknowledged transcription gap, but unmarked in those files).

### 9. Lilyvert: OPEN and settled in the same file - CONFIRMED
docs/music-identifiers-canonical.md first records "Lilyvert... unidentifiable from
identifiers alone. OPEN - see open-items.md," then in the following section ("Lilyvert
identified (Dec 17, 2026, Sean's in-game picker screenshot)") concludes "Lilyvert = the
Basil prefix" from the 13-track picker match. The OPEN text was never marked superseded.
docs/ba-mus-identifiers.md still says "unidentifiable from identifiers alone. OPEN."
The Dec 17 picker match is the settled record; both OPEN statements are stale.

### 10. wirescript-deep-scour banner vs review.md consolidation - CONFIRMED
docs/wirescript-deep-scour.md's banner: "This file is findings only. Nothing here has
been merged into review.md, the spaces, the repo, or the notebook." docs/review.md's
header states the deep scour's settled findings "are folded in (see the Consolidation
merge section at the end)," and its body carries dozens of entries tagged "Added
2026-12-17 (deep scour...)". The banner is false as of the Dec 17 consolidation.

### 11. Discord sweep section framing: sections 1-3 are not all official - CONFIRMED
docs/discord-sweep-2026-12-19.md's "How to read this file" header: "official statements
... are in sections 1 to 3... Community claims are in section 4." Section 3 (The Luau
modding surface) contains community material inside its "Official statements and staff
answers" subsection - Fly's mod file layout (labeled "community member, posting a
working example") and BlueStaggo's hot reload gap (labeled "community, unconfirmed") -
plus an "API in use" subsection headed "Community examples unless marked otherwise" and
a "Community mods index" subsection. Mitigation: the community items are labeled inline
as community, so a careful reader is not deceived; but the header's clean 1-3/4 split
is inaccurate as written.

### 12. Dev-tools census top verdict contradicted by its own addenda - CONFIRMED
docs/brickadia-dev-tools-census.md's headline: "Verdict: a true orbitable 3D .brz
viewer ALREADY EXISTS. Building from scratch is not the only route." The same file's
later entries reverse the practical conclusion: dlorp's correction (its decoder
"REJECTS current-format saves: 9 of 10 test files failed... not adoptable as-is") and
the Dec 18 evening "Superseded" note ("Sean decided the same evening to build our own
interactive viewer/simulator... Adopt-first is closed"). The headline was never revised
or banner-marked, so the top of the file states the opposite of the file's own outcome.

### 13. Evening quiz color summary omits Control - CONFIRMED
docs/in-game-ground-truth-notes.md, "Session consolidation, 2026-12-16 evening quiz":
"Port colors, final: bool red; int turquoise; float green; color pink; vector yellow;
rotator seafoam/light green; quat cyan; object blue; string orange; brick purple;
component gray; exec white." No Control. The same file documents the Control port color
elsewhere (the Wheel Joint section's royal blue Control port; the session summary's
"the Control port color (royal blue)"), and index.html's color code includes Control
royal blue. The quiz summary is incomplete against the file's own record.

### 14. Wire-label behavior: dev quote vs specimen account - PARTLY
Holds only on the narrow cross-link point. The supposed tension is already reconciled
where it matters: docs/discord-sweep-2026-12-19.md quotes Sixmorphugus ("hide the
middle part of the wire") and immediately adds "this is the developer description of
the feature. Sean's editor ground truth differs in detail: the label renders as a tag
on the output port covering the start of the wire, and clearing the label shows the
wire again." So the sweep does not leave the dev framing standing uncorrected. What is
missing is only a cross-link from docs/ea4-new-content-from-specimen.md (the storage
account) back to that rendering note. Minor documentation gap, not a live contradiction.

## STALE

### 15. bricks.md, engineering.md, index.html present the EA3 state with no EA4 markers - CONFIRMED
Grep confirms zero mentions of EA4 or CL18263 in all three files. bricks.md still
lists "Item Spawn" (EA4 renamed the inventory gates, per docs/ea4-changelog-cl18263.md
in the same repo), and index.html presents the EA3-era 58-property Engine record with
the single "Lift Strength Multiplier" while the repo's own EA4 changelog records the
split into Horizontal and Vertical Lift Multipliers. None of the three files carries
an EA3-final banner or date scoping.

### 16. v2.9 "final"/"closed" above v3.0-in-flight text - CONFIRMED
docs/in-game-ground-truth-notes.md heads the section "Music player v2.9: CLOSED" and
says "The player line is closed; v2.9 is the final build" - with the correction that
Sean chose the one-press design and "a v3.0 build on that design is in flight" appended
in the same paragraph, never revising the headline claims. docs/report.md repeats the
pattern ("v2.9 is final... a v3.0 build on it is in flight"). The correction's presence
keeps it from being a flat contradiction, but the "final/closed" wording stands
unrevised and the "v3.0 in flight" status is itself long superseded.

### 17. report.md Addendum 1 superseded by Addendum 2, unmarked - CONFIRMED
docs/report.md's first addendum (Dec 18 evening sync) says the test-10 circuit
discrimination "is built and awaiting its test" and of Shuffle "Whether Random fires
and whether its write lands in the track index is still open." Addendum 2 in the same
file reports "Play wire convicted and fixed: test-10 isolated the feedback cycle" and
"Shuffle closed: ... Random draws once per armed NEXT, and the write lands in the
index." Addendum 1's open claims carry no superseded marker.

### 18. INDEX.md says files are not in the repo that are in the repo - CONFIRMED
docs/INDEX.md: "the repo does not yet contain INDEX.md, open-items.md,
music-identifiers-canonical.md, or the consolidated review.md." In fact docs/INDEX.md
itself and docs/music-identifiers-canonical.md are both present in the repo at this
commit (open-items.md is correctly absent). The line is a pre-sync note that was never
updated after the syncs it anticipated.

### 19. No dates in bricks.md; index.html body stops at Dec 17 - CONFIRMED
bricks.md contains no date anywhere (no 2026 or month strings in the file). index.html
contains zero occurrences of "Dec 18" or "Dec 19" (or the December spellings); the
latest date in its body is Dec 17, 2026 (the Delta Time confirmation), even though this
commit includes Dec 18-19 material in the docs/ files.

## UNCLEAR

### 20. Engine version strings in the sweep - PARTLY
Part corroborated, part not. docs/discord-sweep-2026-12-19.md lists "Unreal Engine
5.8.4 to 5.10.0, FSR 4.1.2, DLSS 8.9.1, PhysX 5.13, zstd 1.6.0." The lab's own CL18263
record (docs/ea4-changelog-cl18263.md, identical in master) corroborates UE 5.10,
PhysX 5.13, and zstd 1.6.0. It contains no mention of FSR, DLSS, or a UE 5.8.4 starting
version - those three strings rest on the sweep alone and were not re-verified against
the official post in our records. Jim's flag stands for FSR 4.1.2 / DLSS 8.9.1 / 5.8.4;
the rest of the line is supported.

### 21. in-game-catalog-455.md has no title, date, version, or provenance header - CONFIRMED
The file opens directly with a summary paragraph ("Complete catalog documentation
covering all 455 bricks...") and a category table. A grep of the whole file finds no
H1 heading, no date, no "2026," and no transcription/provenance statement - the
provenance (Sean's recording, Gemini Neon's transcription, Dec 16) exists only in
other files (catalog-crosscheck.md, INDEX.md, index.html's source note).

### 22. Unresolved transcription flags scattered, no single checklist - CONFIRMED
Flags live in place across at least two repo files with no consolidated list in the
repo: Wheel Joint "Dampening vs Damping" (ground-truth-notes, flagged three times, and
index.html's gap list), Engine "Arcade Response Time Turn" and "Disabled In World
Diagnostics" (both files), "Get Player (Persisted)" vs "(Persistent)" (index.html
source note), the Seat's two uncaptured enum names and Seat Mode values, and the Sweep
vs SweepSimple mapping (index.html). The repo's own open-items file is not in the repo
(it is named in INDEX.md as not synced), so a repo reader has no single checklist.

## MINOR

### 23. Dead and workspace-only file references - CONFIRMED
Multiple repo docs reference files that do not exist in the public repo:
gemini-video-catalog.md is cited as a present file by docs/review.md, docs/catalog
-review.md ("the catalog as pasted, verbatim"), docs/catalog-crosscheck.md, and
docs/INDEX.md, but the repo contains only in-game-catalog-455.md under that content
(the gemini-video-catalog.md name exists only in the workspace master). References to
open-items.md and SEAN-GAME-TESTS.md (lab-only) and ~/workspace paths appear across at
least nine repo files (report.md, review.md, ground-truth-notes, catalog-review,
wirescript-site-census, INDEX, music-identifiers-canonical, brickadia-dev-tools-census,
ea4-new-content-from-specimen).

### 24. Duplicate Sweep/Raycast (Advanced) sections back to back - CONFIRMED
docs/in-game-ground-truth-notes.md carries two full sections on the same read in
sequence: "Sweep/Raycast (Advanced), exact in-game ports (Sean, in game, 2026-12-16
~7:59 PM ET)" and, immediately after a one-paragraph documentation directive,
"Sweep/Raycast (Advanced) - full port read (Sean, in game, Dec 16, 2026, ~8:00 PM ET
voice call)". Same brick, same session, recorded twice.

### 25. Typo "a5 adaptation" - CONFIRMED
docs/brickadia-dev-tools-census.md, obj2brz entry: "Kmschr's converter, "a5 adaptation
of textured-voxelizer by Suficio," a Rust workspace..." The "a5" is a typo (no reading
of it makes sense in place).

### 26. Collision-flag field count discrepancy flagged unresolved - CONFIRMED
docs/prefab-reverse-engineering.md's collision row notes "(plus a Tool channel named
in SAVE_FORMATS; the SoA doc lists seven fields, SAVE_FORMATS says eight
CollisionFlags_* arrays including Tool) [?]" and its open-questions list repeats it:
"Collision flag count discrepancy: soa.md lists seven CollisionFlags_* fields...;
SAVE_FORMATS.md says eight arrays and includes Tool. One of the two is stale, or Tool
is stored elsewhere." Accurately reported by Jim: the discrepancy is real in the doc
and explicitly unresolved there.

## Coverage and method assessment

Jim's coverage claim: 26 findings across 23 files, 18 fully read, 3 partially read
(prefab-reverse-engineering.md named as one partial), 2 not fetched
(wirescript-playground-examples.md and wirescript-site-census.md).

- Consistent in substance. His findings cite, with line-accurate detail, at least 17
  distinct repo files spanning all five root files and the docs/ folder, including
  long ones (ground-truth-notes at ~500 lines, index.html, catalog-review). Every
  citation I spot-checked landed exactly. None of the 26 findings rests on the two
  not-fetched files (finding 10 concerns wirescript-deep-scour.md and review.md, not
  the site census; where the census is mentioned it is as a cited source inside other
  files). The partial-read admission for prefab-reverse-engineering.md fits finding 26
  being a flag the file raises about itself rather than a deep audit result.
- One small discrepancy: the repo at this commit contains 24 files, not 23 (5 root +
  19 docs). His count is off by one somewhere - most likely bricks.html (the HTML twin
  of bricks.md) went uncounted or unread. No finding depends on it.
- Method note ("permission errors on /tree/ and raw URLs"): it does not materially
  lower confidence in these findings. Reading through the web UI instead of raw files
  risks truncation on very long files, but the findings drawn from the longest files
  (index.html, ground-truth-notes) checked out at line level in every case I verified,
  including a full manual recount of the Wheel Joint itemization. If anything, the
  method explains the shape of his misses: his two PARTLY findings (14, 20) are
  framing judgments, not fetch artifacts, and his one counting slip (23 vs 24 files)
  is consistent with browsing a file listing rather than enumerating raw paths.
