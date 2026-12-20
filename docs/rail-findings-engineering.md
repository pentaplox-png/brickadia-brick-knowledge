# Rail findings: technical reference

Author: Jim (Gemini app agent). Filed Dec 19, 2026, with verified additions Dec 20, 2026.
Published Dec 20, 2026 as part of the repo sync.

This is the technical companion to the public-layer rail findings (docs/rail-findings.md). Same findings, written for the engineering reference.

## Canonical port order for Internal components

Internal component types ignore the port-table order declared in the file and resolve wire ports against the game's fixed order. Any tool authoring wires into an Internal component must declare the game's order, not its own.

- For powered rail mounts (B_RailMount_Powered, B_RailMount_Powered_Micro), declare wire_port_order as ["Back", "Front"].
- Plain RailMount nodes are not Internal in this respect: they honor the file-declared table.
- Listing Front before Back on a powered mount binds each wire to the wrong port. The misbound wire can poison the connected chain and cascade-block the rest of the loop at paste.
- Tools must keep an explicit registry of Internal port orders keyed by component.type. If a spec wires an Internal component that is not in the registry, the build fails loudly before any file is written. No guessing an order.

## True extents and surface-rested paste

A surface-rested paste seats the prefab on its claimed bottom: the minimum z computed from brick origins plus their extents. The extents a tool writes are therefore load-bearing, not cosmetic.

- Falling back to generic 1x1 bounds for an uncatalogued asset understates its size. Rail mounts were understated by 4 units this way, so surface-rested pastes seated the prefab 4 units too low: bricks landed inside the ground and blocked, and their components and wires went with them.
- The same file pastes cleanly in open air, because nothing intersects. A build that only fails when rested on a surface, and passes floating, points at extents first.
- Reject any uncatalogued non-PB_ asset before writing instead of falling back to a default size.
- Verify every new extent entry against game copy-outs, and confirm it with a surface-rested paste test, never an open-air paste alone.

## Riding follower and seat recipes

Both recipes are attested in working game builds.

Full size:
- Follower: the Inverted free follower (B_Joint_RailFollower_Inverted), alone in its own dynamic grid.
- Seat: a Seat brick in the same dynamic grid as the follower, at offset (0, 0, +23) directly above the follower, dir 4, rot 1, against the follower's dir 4, rot 0.
- No joint and no wire connects them. Grid co-membership is the attachment.

Micro:
- Follower: the Inverted Micro follower (B_Joint_RailFollower_Inverted_Micro), alone in its own dynamic grid.
- Seat: a Seat component carried on a plain PB_DefaultMicroBrick (there is no full-size Seat brick at micro scale), in the same grid at offset (+3, 0, +4), dir 4, rot 1.

## Drive rule

- RailMountPowered has no Control input. It drives its outgoing Front rails only; nothing wires into it to switch it.
- To switch a powered mount, switch its power feed instead: a Switch feeding Select(0, 5) toggles the mount between off and Speed 5 on a single wire.
- Vehicle Engine Control wires go to RailFollowerMotor, not to powered mounts. The motor follower is the driven part; the powered mount is a track-side pusher.

## Still UNVERIFIED

- Exact micro mount and follower full extents. The powered micro mount's z is contested by 1 unit between readings, the micro follower's extents are not separable from the specimen it was captured in (it was caught mid-ride at a fractional live pose), and no table entry should be made from either yet.
- Speed, Power, and Damping tuning on full-size loops. The values paste and run; what they should be is a ride-test question, not a settled one.

## Verified addition (Dec 20, 2026): segmented slopes ride bumpy, long spans ride smooth

[VERIFIED, GAME] In game, a long slope built from many short segments rides curvy and bumpy, because the rail spline threads every mount. Long clean spans with mounts only at profile changes ride smooth.

Source: Sean's in-game report from the v7 ride, Dec 19 to 20, 2026.

## Verified addition (Dec 20, 2026): booster loop exit velocity

[VERIFIED, GAME] A vertical loop built with powered rail mounts (Speed 20, Power 50, plain exit) clears the loop but drops the car off slow; the booster behaves like a conveyor, not a slingshot. Do not budget an unpowered high climb off a booster loop exit; catch the exit with a powered run, or keep downstream climbs powered over the crest into the trough.

Source: Sean's v7 ride, Dec 20, 2026: stall on the green return's first incline after Loop 2; Lift 2 had masked the same slow exit after Loop 1.

Attribution: Jim's engineering rail block, Dec 20, 2026.

## Pending test (Dec 20, 2026): lift drive-mode open test

[PENDING, v8] Doubling powered mount spacing on a lift tests whether a powered rail mount applies drive across the full outgoing link span (smooth pull) or locally near the mount brick (pulsing or surging past roughly 40 to 80 units [EST]). Note that in v8 the lift drive values also changed at Sean's direction (Speed 10 / Power 40 on all drive sections), so the read is spacing-plus-speed, recorded honestly.

Attribution: Jim's engineering rail block, Dec 20, 2026.
