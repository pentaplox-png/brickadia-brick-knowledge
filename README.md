# Brickadia Brick Knowledge

Community documentation for Brickadia's wire system: every brick in the in-game catalog, what it does, and its exact ports and data types.

## Start here

- **[Every brick, explained for beginners](bricks.html)** - a noob-friendly, wiki-style guide listing all 455 bricks and the 27 components, what each one does and why you would use it, in plain language. No scripting knowledge needed.
- **[Full documentation page](index.html)** - the complete documentation as a single page: the 455-brick in-game catalog (Physics 78, Mechanics 25, Wires - Circuits 132, Wires - Data 72, Wires - Gameplay 148), per-brick inputs, outputs, and types, the port color code, and worked recipes. Download or open it in a browser.

## Sources and method

- `docs/in-game-catalog-455.md` - the full in-game catalog inventory, transcribed from an in-game scroll of every category with advanced bricks shown.
- `docs/in-game-ground-truth-notes.md` - direct in-game reads of individual bricks (ports, types, hidden shift-click pins, property lists), recorded Dec 16, 2026. Highest authority in this repo.
- `docs/review.md` - the verified master brick list, cross-checked against the Wirescript project's documentation (wirescript.brickadia.dev) and four independent AI drafts.
- `docs/report.md` - the consolidated rebuild brief and master summary tying the sources together.
- `docs/catalog-review.md` and `docs/catalog-crosscheck.md` - the formal review of the catalog against earlier documentation, including settled naming questions (Stopwatch not Timer, Queue (Ticks)/(Seconds), Join Array, Read Brick Grid, Get Pickup for Item; no Constant, XNOR, or DeltaTime brick in the catalog).

## Accuracy rule

Anything not verified against the game or the Wirescript documentation is marked UNVERIFIED in place rather than presented as fact. Known gaps are listed in `docs/report.md`.
