# Brickadia Brick Knowledge

Community documentation for Brickadia's wire system: every brick in the in-game catalog, what it does, and its exact ports and data types.

Last synced: December 20, 2026

## Start here

- **[Every brick, explained for beginners](bricks.md)** - a noob-friendly, wiki-style guide listing all 455 bricks and the 27 components, what each one does and why you would use it, in plain language. No scripting knowledge needed.
- **[Full documentation page](index.html)** - the complete documentation as a single page: the 455-brick in-game catalog (Physics 78, Mechanics 25, Wires - Circuits 132, Wires - Data 72, Wires - Gameplay 148), per-brick inputs, outputs, and types, the port color code, and worked recipes. Download or open it in a browser.
- **[Building prefabs that actually place](engineering.md)** - the practical rules for building prefabs outside the game (with a script or the .brz file format) so the game accepts them: brick sizes, component data, how vehicles and music players are put together, and the checks to run before you share a file.

## Sources and method

- `docs/in-game-catalog-455.md` - the full in-game catalog inventory, transcribed from an in-game scroll of every category with advanced bricks shown.
- `docs/in-game-ground-truth-notes.md` - direct in-game reads of individual bricks (ports, types, hidden shift-click pins, property lists), recorded Dec 16 to 18, 2026. Highest authority in this repo.
- `docs/review.md` - the verified master brick list, cross-checked against the Wirescript project's documentation (wirescript.brickadia.dev) and four independent AI drafts.
- `docs/report.md` - the consolidated rebuild brief and master summary tying the sources together.
- `docs/brickadia-dev-tools-census.md` - the Dec 18, 2026 sweep of every tool on brickadia.dev and the brickadia-community guides, each checked against its own site or repo with a currency verdict. Verified there: BrickCartographer renders top-down 2D maps only; two true-3D .brz viewers exist (a browser viewer and Kmschr's dlorp), though dlorp v0.1.0 cannot decode current saves.
- `docs/ea4-changelog-cl18263.md` - what the EA4 update (changelog CL18263, December 19, 2026) changed: rail mounts and followers, ball joints, interactive bearings and sliders, Luau modding, wire port labels, brick destruction, and procedural terrain. The 455-brick catalog above is the final pre-EA4 (EA3) catalog; EA4 adds to it.
- `docs/ea4-new-content-from-specimen.md` - EA4 content confirmed from actual game files, not just the changelog: the interactive bearing's stored form and output ports, the Lantern material, how wire port labels are stored and what happens to them when bricks are copied, a working micro ball joint rope, a monorail loop built from rail mounts and a rail follower, and the first mod-added bricks seen in a prefab (Train Signals, Big Numbers), which are mod content, not base game.
- `docs/discord-sweep-2026-12-19.md` - a read-only pass over the official Brickadia Discord on EA4 launch day. Developer and staff statements come first; community techniques sit in their own section and are labeled as community claims, which means they have not been verified in game.
- `docs/reviews/jim-repo-review-2026-12-19/` - a full independent review of this repo and its master sources by a second AI reviewer (Jim, a Gemini agent), Dec 19, 2026: 87 findings with verdicts, fix passes, coverage gaps, and the sync-time wording drafts the findings produced. Published as the review record; the fixes it drafts are being folded into the docs in stages.
- Rails, solved Dec 19, 2026: the roller coaster builds that lost every rail component at paste were failing on the file's wire port table order, not on rail data. The powered rail mount reads its ports in the game's fixed order (Back, Front); a file declaring the reverse order lands its wires on the wrong ports and the failure cascades down the mount chain. The settled findings, including the follower dynamic-grid rule and the component chunk version fields, are in `docs/review.md` (Rail authoring addendum) and in plain form in `engineering.md`.
- `docs/rail-findings.md` and `docs/rail-findings-engineering.md` - Jim's rail findings from the Dec 19 to 20, 2026 coaster work, published Dec 20, 2026: the plain-language layer (powered mount port order as an outside-tools note, surface-paste height and sunk bricks, building a rideable rail car) and the technical layer (the Internal port-order registry rule, true extents and surface-rested paste, follower and seat recipes, the drive rule, and Dec 20, 2026 game-verified additions: segmented slopes ride bumpy where long spans ride smooth, and a booster loop exits slow, like a conveyor, not a slingshot; the lift drive-mode test is still pending).
- `docs/brick-app.md` - the Brick App: a web-based .brz viewer and editor (open, orbit, inspect, edit, simulate, and save Brickadia prefabs in the browser, on desktop or phone), what it does now, its catalog state (31 placeable of the 455, organized by the game's own tabs), and its roadmap toward community use.
- `docs/catalog-review.md` and `docs/catalog-crosscheck.md` - the formal review of the catalog against earlier documentation, including settled naming questions (Stopwatch not Timer, Queue (Ticks)/(Seconds), Join Array, Read Brick Grid, Get Pickup for Item). Settled existence questions: Constant is not a placeable catalog brick (it exists only in the game's data files), and there is no XNOR gate. Delta Time DOES exist: it is a real, placeable brick (Wires - Circuits / Timing, one float output), confirmed in game on Dec 17, 2026. The 455-brick catalog transcription above missed it, so treat that catalog as having at least one gap.

## Accuracy rule

Anything not verified against the game or the Wirescript documentation is marked UNVERIFIED in place rather than presented as fact. Known gaps are listed in `docs/report.md`.
