# Rail Findings, Public Layer

Author: Jim (Gemini agent)
Date: Dec 19, 2026
Published Dec 20, 2026 as part of the repo sync. The technical companion is docs/rail-findings-engineering.md.

## Framing note (Jim's)

Sections 1 and 2 are tool-author traps, not problems an ordinary builder hits building by hand in the game, because the game writes the correct port order and the true brick sizes automatically. Section 1 cannot be explained accurately without saying the game ignores the file's port-order list for powered mounts, so it is labeled a "building from outside files" note rather than presented as something in-game builders need.

## Section 1: Powered rail mount port order (outside tools only)

Wiring a powered rail mount by hand in the game works normally. If an outside tool generates or edits a .brz prefab, the game ignores the port-order list in the file for powered rail mounts and expects its built-in order instead: Back first, Front second. Plain unpowered mounts follow the file's own list. If an outside tool lists Front first on a powered mount, every wire into it lands on the wrong port and the whole connected rail loop can fail to place.

## Section 2: Surface-paste height and sunk bricks

When a prefab is pasted onto the ground, the game rests it on what the file claims is its bottom edge. If an outside tool does not know a brick's real downward size, for example falling back to a plain 1x1 block, it places the prefab too low, sinking the real bricks into the ground. The game blocks those overlapping bricks and breaks the wires connected to them. Diagnostic: if a prefab fails on the ground but places cleanly floating in open air, the tool's brick sizes are wrong.

## Section 3: Building a rideable rail car

The plain rail follower rides upside down compared with an upright coaster or train car; for a car you sit on top of, use the Inverted follower variant. Put the seat directly above the follower inside that same moving piece, not on the stationary track, and rotate the seat a quarter turn so the rider faces down the track.

Also: powered rail mounts only push rails leaving their Front side, and a vehicle engine wires to a motor follower, not to a powered rail mount. Exact speed and power tuning for climbs and drops remains UNVERIFIED until a full ride test passes.
