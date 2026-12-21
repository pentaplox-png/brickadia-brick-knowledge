# The Brick App

A web-based viewer and editor for Brickadia `.brz` prefab
files: open a build in the browser, orbit it in 3D, inspect
its bricks, components, and wires, edit it, and save it back
out. It runs as a single HTML/JavaScript application, so the
same build works on a desktop browser and on a phone, and it
is being built toward community use: anyone should be able
to open, inspect, test, and edit their creations with it.

The Rust `brz-tool`/`brdb` stack is the reference
implementation and test oracle. The app is verified against
it continuously; a round-trip diff test over a corpus of
real files (game saves, community prefabs, and generated
builds) is the conformance gate, and it currently stands at
zero failures.

## What it does now (December 20, 2026)

- **Reading**: full EA4 `.brz` decoding - bricks, components,
  wires, wire port labels (including orphan labels that no
  wire uses), entities, and joint links - across the file
  shapes the game and other tools produce.
- **Viewing**: orbit and perspective cameras, a view cube,
  flat and shaded rendering, a top-down map view, a ground
  reference grid on the brick lattice, and a free camera
  (pointer-lock mouse look, WASD flight) for moving around
  inside a build instead of only orbiting it.
- **Inspecting**: click any brick for its asset, size,
  position, orientation, color, material, and collision and
  visibility flags; a wire overlay with per-type filtering
  and single-wire selection.
- **Editing**: place bricks from a catalog with a live ghost
  preview (green where the placement is legal, red with the
  reason where it is not), rotate by key or on-screen button,
  move, recolor, resize, re-material, duplicate, and delete
  (deleting a brick cascades to its components, wires, and
  labels as one undoable step). Full undo and redo.
- **Wire simulation**: a built-in simulator runs a build's
  logic (switches, gates, synths, the music player family of
  builds) so circuits can be tested without opening the
  game.
- **Saving**: two routes. The bridge save exports a spec to
  the Rust toolchain, which builds and verifies the file.
  The in-app Export writes a real `.brz` directly in the
  browser for brick-only builds; a build carrying components
  or wires is refused by name rather than written lossy, and
  the bridge remains the route for those.

## The catalog

The editor's placeable catalog is organized the way the
game's own catalog is: tabs (Bricks, Physics, Mechanics,
Wires - Circuits, Wires - Data, Wires - Gameplay), each with
its subcategories. 31 structural bricks are placeable today,
out of the 455 entries in the full in-game catalog
(`docs/in-game-catalog-455.md`). Bricks that carry default
components join the placeable set as the editor learns to
author those component sets; until then they are listed in
their game categories as known-but-not-placeable, never
silently absent.

## Roadmap

- Component bricks and wire editing in the editor (the E6
  pass), then the broader editing surface after it.
- Catalog growth from 31 placeable toward the full 455, fed
  by prefab dissections: every build taken apart for study
  contributes its assets, sizes, and techniques.
- Growth of the in-browser writer: multi-grid builds, then
  wire port labels, then components and wires.
- A wrapped desktop build of the same HTML/JS app.
- Public use as the end state, with the round-trip
  conformance gate as the quality bar throughout.

## Status

In active development. Editing, simulation, and both save
routes are working and proof-tested against the reference
toolchain; the in-game paste test remains the final word on
any exported file, and results are recorded as they land.
