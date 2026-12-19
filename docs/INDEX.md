# INDEX - Brickadia research folder map

Created 2026-12-17 (consolidation). This folder is the working record behind the Brickadia Wire Logic Documentation space, the public repo (pentaplox-png/brickadia-brick-knowledge), the NotebookLM notebook "Brickadia Wire Documentation", and the planned shuffle-all-music build.

## Source priority order (applies to every file below)
1. **Sean's in-game ground truth** - in-game-ground-truth-notes.md. Highest authority; overrides everything, including this index's summaries.
2. **The verified master list** - review.md, checked against the Wirescript project's own documentation and, since 2026-12-17, the brdb serialized component catalog.
3. **Sourced findings files** - the catalog files, the deep scour, the site census, the music scour and identifier lists, the prefab research. Each claim carries its source; anything not so sourced is marked UNVERIFIED in place.
4. **Raw model drafts** - gemini.md, perplexity.md, claude.md, copilot.md. Lowest layer. Anything tracing only to them stays UNVERIFIED.

Naming rule that runs through everything: three layers, always labeled - in-game display name / Wirescript signature / brdb serialized name. A name from one layer is never evidence for another layer.

## The files

### Ground truth (layer 1)
- **in-game-ground-truth-notes.md** - Sean's direct in-game reads (Dec 16, 2026 sessions): Seat Control Splitter, Vehicle Engine (58 in / 3 out), Seat, Rigid Bearing and Slider, Aerodynamic Surface, Wheel Joint, Gyroscope, Thruster, the final port color code with the royal blue Control type, the hidden-ports rule, universal brick properties, the 27 components, exact array gate ports, Sweep/Raycast (Advanced) full port read, Get Angular Velocity confirmation. Status: CURRENT, highest authority, never edited by consolidation passes. Feeds: everything.

### Verified master (layer 2)
- **review.md** - The single verified master brick list (Wirescript-first names, ports, types, statuses), the panel review of the four model drafts, and the disagreement record. Consolidated 2026-12-17: deep scour settled items and brdb catalog cross-checks folded in; Events/Zones rows added; DeltaTime, Get Player naming, and Enum naming conflicts flagged in place. Status: CURRENT. Feeds: the Documentation space, the repo, the notebook, the shuffle build.
- **report.md** - The Dec 16 rebuild brief and master summary for the Documentation space (structure, settled items, ground truth summary, marking rule). Status: CURRENT as a brief; its settled items are also folded into review.md and catalog-review.md. Feeds: the Documentation and Sandbox rebuilds.

### The 455 catalog and its reviews (layer 3)
- **in-game-catalog-455.md** - The in-game catalog inventory: 455 bricks by category (Physics 78, Mechanics 25, Wires - Circuits 132, Wires - Data 72, Wires - Gameplay 148), names only, no ports. Gemini Neon's transcription of Sean's catalog video. Status: CURRENT; the catalog of record for names and inventory. Feeds: the Documentation space structure, catalog-review.md.
- **gemini-video-catalog.md** - Byte-identical copy of in-game-catalog-455.md (same file, two names, kept from separate passes). Status: CURRENT, duplicate. Read in-game-catalog-455.md.
- **catalog-review.md** - Formal review of the 455 catalog against the panel and our documentation: counts recounted, coverage table, and section D verdicts on the six open items (Stopwatch settled, Queue is two gates, Join Array standalone, Read Brick Grid standalone, Constant NOT a catalog brick, Get Pickup for Item name settled). Status: CURRENT. Feeds: review.md, the rebuild.
- **catalog-crosscheck.md** - The first dissection of the same catalog (Dec 16): the name-mapping tables (catalog names to Wirescript names, family entries expanded into individual gates), the Events/Zones gap analysis, Physics and Mechanics notes. Status: CURRENT; superseded in part by catalog-review.md on the six section-D items, per catalog-review.md itself. Feeds: the final documentation's name-join work.
- **catalog-chat-crossref.md** - Cross-reference of the NotebookLM "Bricks and Wires Catalog" chat source against the local files: it claims 377 total (Physics tab dropped) and reshuffles several groups. Verdict: the local 455 stands; the chat source is a conflicting draft, not the catalog of record. Status: CURRENT. Feeds: open-items.md item 15.

### Wirescript site passes (layer 3)
- **wirescript-deep-scour.md** - Full read of the Wirescript docs site (17 pages, ~18,600 lines): 203 findings our documentation lacked, including the Environment Settings page, the full Sweep parameter table, string limit settlement, the Events table, and the audio section behind the shuffle build. Status: CURRENT; its 20 settled items are folded into review.md (2026-12-17), the file remains the sourced record. Feeds: review.md, shuffle-build-prep.md, open-items.md.
- **wirescript-site-census.md** - The link census and assimilation pass (~186 site pages, ~30 outbound destinations) and the headline find: section C reproduces the brdb serialized component catalog (398 verified entries; the section's numbering runs to 427 and overcounts, see the correction addendum in that file; the machine-readable extraction lives at ~/workspace/brickadia-lab/catalogs/components.json) - the only full copy in this folder. Also section B2 (music assets), B4 (lesson knowledge), section F (flags). Status: CURRENT; cross-checks folded into review.md, the catalog itself stays here as the serialized-layer reference. Feeds: review.md, prefab work, open-items.md.
- **wirescript-playground-examples.md** - All 12 Playground Examples, summarized from the live editor (Dec 17, 2026). Status: CURRENT. Feeds: technique reference for future builds.

### Music (layer 3, plus prep)
- **music-identifiers-canonical.md** - THE canonical music identifier list (2026-12-17): 114 identifiers reconciled from the two sources below, with the diff (3 MUS_ names only in brdb; zero only in the autocomplete list) and the 98 BA_MUS_Component_* marked as the shuffle array set. Status: CURRENT, canonical. Feeds: the shuffle build.
- **ba-mus-identifiers.md** - The 111 BA_MUS_ identifiers from the Playground editor autocomplete, with the enumeration method and cross-checks. Status: SUPERSEDED IN PART by music-identifiers-canonical.md; kept as the capture record. Feeds: the canonical list.
- **music-library-web-scour.md** - The web-sourced song list: 37 numbered brick-playable display names with per-track sources, 20 soundtrack names, unverified placements, and the gaps section (11 unnamed Vol. I tracks, Lilyvert). Explicitly web-sourced only, nothing game-verified. Status: CURRENT. Feeds: the shuffle build's display-name layer, open-items.md.
- **shuffle-build-prep.md** - Build prep for the shuffle-all-music function (NOT built): the design, the playground verification results (Compile to .brz works; songs are asset refs pushed into an array, WS024; Random inclusive), and what remains open. Status: CURRENT prep, with a 2026-12-17 consolidation addendum. Feeds: build day.

### Prefabs (layer 3, plus a draft)
- **prefab-reverse-engineering.md** - The .brz / .brdb / .brs format research: container structures, the GlobalData registry model, the converter tools table (current vs legacy), source-proven traps, open questions, and the "what we still cannot do" list. Status: CURRENT. Feeds: prefab-skill-draft.md, open-items.md.
- **prefab-converters-how-they-work.md** - How heightmap2brz (heightmap and image modes), obj2brz, and the shared brdb packaging actually build prefabs, step by step from source, plus usage, recreation paths, and output forensics. UNDETERMINED steps marked. Status: CURRENT. Feeds: the prefab skill work.
- **prefab-skill-draft.md** - Complete draft SKILL.md for a brickadia-prefab-reverse-engineering skill (not installed): format facts, a 10-step dissection workflow, a generation workflow, tools, cautions. Status: CURRENT draft, with a 2026-12-17 consolidation addendum. Feeds: the future skill install, on Sean's word.

### The Agent's Google Doc (layer 3, flagged)
- **agent-doc-audit.md** - Audit of the Google Doc the Gemini app Agent made from Sean's older documentation (Dec 16, 2026): stale, predates the ground truth session; lists what it lacks and what it gets wrong. Status: CURRENT as an audit; the Doc itself is not a source. Feeds: agent-doc-unique-content.md's warning label.
- **agent-doc-unique-content.md** - Content extracted from that Doc because it existed nowhere else (circuit patterns, microchip detail, compiler notes, curriculum listings), every item flagged UNVERIFIED. Status: CURRENT as flagged raw material; nothing here enters the verified record without item-by-item verification (open-items.md item 44). Feeds: nothing yet, by design.

### Raw model drafts (layer 4)
- **gemini.md** - Gemini Neon's big brain draft, Parts 1-4 (the heaviest-weighted draft, still verified like the others). Status: RAW SOURCE MATERIAL. Known errors are catalogued in review.md.
- **perplexity.md** - Perplexity's draft (Free account, basic Search). Status: RAW SOURCE MATERIAL. Its admin-gates.json error is the panel's worst single error (review.md item 10).
- **claude.md** - Claude's draft, PDF-extracted version (authoritative of the two Claude outputs; source of the brdb serialized port tables). Status: RAW SOURCE MATERIAL. The second, wiki-style Claude output is not a source at all (open-items.md item 45).
- **copilot.md** - Copilot's draft (WGU session). Status: RAW SOURCE MATERIAL; honest about limits, weakest per-brick layer (BRDB variant names used as brick names).

### This consolidation (2026-12-17)
- **INDEX.md** - This file. Status: CURRENT.
- **open-items.md** - The master open list: 45 deduplicated items (18 in-game checks, 5 music, 6 build-day, 12 source/doc reads, 4 standing verdicts), each with what would settle it and where the detail lives. Status: CURRENT. Feeds: Sean's in-game sessions, build day, future desk passes.

## Where things stand
- Verified master: review.md. Catalog of record: in-game-catalog-455.md. Serialized layer of record: wirescript-site-census.md section C. Music list of record: music-identifiers-canonical.md. Open list of record: open-items.md.
- The public repo copy of this research (docs/ folder) was synced Dec 17, 2026 BEFORE this consolidation; the repo does not yet contain INDEX.md, open-items.md, music-identifiers-canonical.md, or the consolidated review.md. A re-sync is a separate task, not part of this consolidation.

### Added Dec 18, 2026
- **brickadia-dev-tools-census.md** - The brickadia.dev tools census and brickadia-community.github.io guides sweep (Sean, Dec 18, 2026): per-tool currency verdicts for every native current-format tool, the verified BrickCartographer correction (2D top-down, not 3D), the true-3D .brz viewer hunt (danteori/brick-viewer and dlorp exist and are adoptable), Wirescript currency corrections (also filed as section G of wirescript-site-census.md), the community wiki enumeration (one vehicle guide, no wiring/logic guides), and the practice-change list. Status: CURRENT. Feeds: the BRZ viewer project, prefab work, NOTES-FOR-FUTURE-BUNGO.md.
