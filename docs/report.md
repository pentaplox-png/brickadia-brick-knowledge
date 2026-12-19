# Brickadia Wire Logic Documentation - Rebuild Brief and Master Summary

This folder is the source of truth for rebuilding the Brickadia Wire Logic Documentation space. Read every file in it. Priority order when sources conflict: (1) in-game-ground-truth-notes.md (Sean's direct in-game reads, highest authority), (2) review.md (verified master brick list against Wirescript Builtins/Types), (3) in-game-catalog-455.md (the in-game catalog inventory), (4) catalog-review.md and catalog-crosscheck.md, (5) the four model drafts (gemini.md, perplexity.md, claude.md, copilot.md) only where the higher sources confirm them.

## Structure (Sean's direction, game-first)
- Organize by the in-game catalog: Physics (78), Mechanics (25), Wires - Circuits (132), Wires - Data (72), Wires - Gameplay (148). 455 catalog bricks total; the wire core is 352 gates.
- Catalog (in-game) brick names are primary. Wirescript function names are listed second as mappings. Wirescript gets a credited reference subsection, it is not the primary focus.
- Keep the current design of the space, which Sean likes. Apply Better UI guidance.

## Settled items (apply all)
- Timer is renamed Stopwatch (no Timer gate in the catalog).
- Queue is two gates: Queue (Ticks) and Queue (Seconds), in Timing.
- Join Array is a standalone gate in Wires - Data / Arrays.
- Read Brick Grid is a standalone gate in Wires - Gameplay / World.
- Get Pickup for Item (References) is the correct name; not "Item Asset to Pickup Asset".
- Function Entry exists (Loops & Functions). Round End Event exists alongside Player Wins / Team Wins.
- Do NOT add a Constant/Const brick entry; it exists only at the brdb save-file layer, not as a placeable catalog brick.
- No XNOR gate. DeltaTime: SETTLED Dec 17, 2026 by Sean in game: the Delta Time brick EXISTS and is placeable (Wires - Circuits / Timing, single float output, seconds elapsed during the latest world frame). The 455-brick catalog transcription missed it. See in-game-ground-truth-notes.md and open-items.md item 1.

## Ground truth from Sean's in-game session (2026-12-16 evening, in in-game-ground-truth-notes.md)
- Full port/property records for: Seat Control Splitter (12 outputs), Vehicle Engine (58 inputs/properties, 3 outputs: Control Drive & Steer, Stalling, Speed), Seat (full property list; outputs only Character and Is Occupied), Rigid Bearing (7 in, 3 out), Rigid Slider (7 in, 3 out), Aerodynamic Surface (11 inputs), Wheel Joint (22 inputs), Gyroscope (7 inputs), Thruster (8 inputs).
- Port colors, FINAL: bool red; int turquoise (greenish blue); float green; color pink; vector yellow; rotator seafoam/light green; quaternion cyan; object blue (references: player, entity, vehicle grid, brick grid); string orange; brick purple; component gray; exec white. PLUS a distinct Control type: solid royal blue, carries Control Drive & Steer from an Engine or Seat into endpoint bricks (wheels, thrusters, gyros, aerodynamic surfaces). Keep the two blues separate.
- Enum is a real property type (pink field), e.g. Seat Mode, bearing/slider Mode (Snap/Linear/Smooth), Thruster Force Application (Center of Mass / At Thruster), Aerodynamic Surface Control Type and Force Behavior.
- Hidden ports rule: composite inputs (vector, quaternion, rotator) carry their component sub-pins hidden inside the port; shift-clicking a brick with the wire tool reveals extra pins and functions. Document visible ports AND shift-click hidden pins per brick where known. Make Quaternion is the explicit exception: only X, Y, Z, W in and one quat out, no hidden ports.
- Quaternion Slerp: visible A, B, Alpha; hidden A.X/Y/Z/W and B.X/Y/Z/W component pins.
- Rotate Vector: input vector (X/Y/Z pins) rotated by input quaternion (X/Y/Z/W pins), output the rotated vector. Not RotationTo.
- Universal brick properties (any brick): Visible, Collision Channel 1-4, physics objects collide, Interactable, projectiles/hitscan collide, all booleans.
- Components (attachable to any brick; a component gives the host brick the features that brick type has standalone): Environment 5 (Audio, Point Light, Spotlight, One Shot Audio Player, Text Decal); Gameplay 10 (Bot Spawn, Checkpoint, Damage, Goal Point, Directional Aerodynamic Surface, Attached Zone, Item Spawn, Prefab Spawn, Projectile Spawner, Spawn Point); Utility 7 (Brick Property Changer, Seat, Gyroscope, Teleport Destination, Thruster, Weight, Read Brick); Interactive 5 (Button, Interactable, Switch, Target, Touch).
- Property-style bricks (Seat, bearings, sliders) use floats natively for numeric inputs; integers can be wired in but float is native. Array Index/Start/Count remain int.
- Exact array ports confirmed by Sean: Slice Array (Exec, Array Variable Reference, Source, Start, Count in; Exec Out, Out Of Bounds out), Get Array Element (Array Variable Reference, Index in; Value, Out Of Bounds out; no exec), Insert Array Element (Exec, Array Variable Reference, Index, Value in; Exec Out, Out Of Bounds out).
- Format String: 8 inputs, Format plus A-G (any, optional), string out.
- Velocity gates apply in WORLD space; a forward-relative vehicle push is built as Clock -> Get Rotation of Entity -> Quaternion to Direction -> Scale Vector -> Add Velocity to Entity, with Read Brick Grid on the vehicle supplying the vehicle grid reference.

## Marking rule
Anything not verified by the sources above stays marked UNVERIFIED in the space, never presented as fact. Known open items: outputs for Aerodynamic Surface, Wheel Joint, Gyroscope, Thruster (not read); Vehicle Engine input types; two Seat enum names not captured; the Sweep vs SweepSimple Wirescript mapping (the in-game Sweep/Raycast (Advanced) brick itself was fully read by Sean Dec 16, 2026, ports in the ground truth notes and review.md; the plain Sweep/Raycast brick's ports are still UNVERIFIED).

## Addendum: settled record since the brief (Dec 18, 2026 evening sync)

Appended at the Dec 18, 2026 knowledge sync so this summary stays the consolidated record. Detail lives in the lab records; brick-level facts are in review.md and in-game-ground-truth-notes.md.

- **Placement tests 01-08 (Dec 18, 2026):** joint links are required for motors, bearings, and sliders to drive anything (Test 01); the slider brick is the static side (Test 03); TextDisplay colors are byte scale 0-255 (Test 05); arrays work to 10,000 elements (Test 06); the AND-into-Exec_Union merge is exonerated in the shuffle hunt (Test 02); port names are load-bearing, and three invented names cost Test 07 its exec chain. Full verdicts in in-game-ground-truth-notes.md, evening test round section.
- **The music player's play wire:** one wire (a LogicalOR feeding the play toggle) has been refused at paste in four consecutive builds (v2.6, v2.7, v2.8, test-09), in the 429-brick chip and in a dedicated 8-brick chip alike. The chip-context theory is falsified; the circuit discrimination (test-10) is built and awaiting its test. The rest of the player is proven live: track stepping, volume, and distance work, and the speaker plays when a working build enables it (v2).
- **Shuffle:** the toggle flips, proven by test-09's instrumented replica (step 1 of its 4-step script). Whether Random fires and whether its write lands in the track index is still open; the remaining steps of the same placed test decide both.
- **Dune Buggy v4.3/v4.4:** driving confirmed. A dir=4 servo yaws (vertical axis); pitch takes the sideways form plus the inverse link rotation. V4.4's driver-reachable switch lights everything, confirmed; pitch motion is parked at Sean's direction.
- **Label standard:** labels on test and build panels follow rules S1-S11 with Sean's own label kit (GlacialIndifferencePlus, LineHeight 2.6) as the default copy kit. Root fact: a TextDisplay's glyph size is its LineHeight field. Record: lab test-subjects/TEST-LIBRARY.md.
- **Learning sweep (Dec 18, 2026):** every tool on brickadia.dev and the brickadia-community.github.io guides checked against their own sites and repos, with per-item currency verdicts; the census is docs/brickadia-dev-tools-census.md. Headlines: BrickCartographer is verified top-down 2D (Sean's belief holds); Wirescript's load trigger is on Loaded() now (ReadBrickGrid no longer runs at load); .bp palette files store linear RGB while saves store sRGB, so color numbers never copy across layers unconverted; our held brdb and brs-js copies are current.
- **The BRZ viewer:** true-3D .brz viewers exist (danteori/brick-viewer in the browser; Kmschr's dlorp as a downloadable binary), but dlorp v0.1.0 cannot decode current saves (verified on our machine: 9 of 10 test files rejected). Sean's decision (Dec 18, 2026): build our own interactive viewer and logic simulator for full creative freedom, informed by a reverse-engineering sweep of the existing tools.
