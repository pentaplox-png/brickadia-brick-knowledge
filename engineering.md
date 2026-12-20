# Building prefabs that actually place

Notes for anyone building Brickadia prefabs outside the game, with a script or by writing .brz files directly. Everything here was learned by building prefabs, having the game refuse them, and working out why. Follow these rules and your prefab should place the way you wrote it.

## Brick sizes: whole studs and whole plates

For ordinary (non-micro) bricks, the full size has to come out even:

- Full size in X and Y divisible by 10 (whole studs)
- Full size in Z divisible by 4 (whole plates)

Micro bricks are exempt; they can take odd sizes. The game blocks bricks that break this rule, and it blocks them silently: the brick just does not appear, and every wire touching it fails too. Game-saved builds follow this rule without exception, which is how it was found.

## Component data: no empty scalar fields

A component field that holds a plain value (a number, a switch, text settings) must never be left empty (null) in the file. The game treats that component as invalid and drops it. Empty is only acceptable for optional references to assets, where "nothing" is a real choice.

Concrete example: a text display whose font field is empty gets rejected. Working builds store an actual font there.

## Two bricks in one spot are both lost

If two bricks sit at exactly the same position, the game blocks both of them, marks both components invalid, and refuses every wire that touches either one. Check your build for duplicate positions before you share it, including inside microchips, where a crowded layout makes this easy to do by accident.

## One wire per input

An input pin accepts exactly one wire. A second wire into the same input is refused when the prefab is placed. If two signals need to reach one input, merge them first with a gate (a Logical OR, or an Exec Union for exec signals) and wire the merged output in.

One known fault, still unexplained: a Logical OR feeding an exec toggle's Exec input has been refused at paste in four consecutive builds of ours (in a 429-brick chip, in a dedicated 8-brick chip, and in a full replica), while the identical pair connects in a minimal test chip. If a merged feed into a toggle refuses in your build, that is this known fault, not a wiring mistake; the cause is not established yet.

A related trap: when a gate stores a value into a variable, the stored value's type has to match the type of the value wired into it. If they disagree, the write quietly does nothing at runtime, even though every wire looks fine.

## Wheels are entities, not bricks

A working wheel is an entity attached to a wheel joint brick, never a brick parked next to the joint. A tire built out of bricks is decoration; the car will not drive on it.

Vehicle outline, the way game-saved cars are built:

- The build is a physics grid.
- Wheel joint bricks carry the wheels. Three joint families show up in real builds: suspension joints, micro wheel joints, and standard wheel joints.
- Each joint's data names its wheel entity and where the wheel sits relative to the joint. Leave those lists empty and the wheels are orphans: they appear, but they are not attached to anything.
- Wheel types seen in real builds so far: Sport2, GoKart, LandingGear1, Offroad1, Offroad2.
- Power comes from either the full-size engine brick or the slim engine gate (the slim gate is what most community builds use). The driver's seat wires into the engine, and the engine's drive/steer output wires to every wheel joint.
- Physics prefabs saved by the game carry a small extra grid-settings record. Builds written by outside tools should include it the same way.

One more file-level note for tool authors: in the main grid's chunk index, the game stores the grid offset as (1024, 1024, 1024). A file that stores (0, 0, 0) there will still place for small builds near the origin, but a vehicle build written in the game's usual coordinates will place only its entities and block every brick. Keep whatever per-chunk counts follow the offset; only the offset itself changes.

## Joints: a joint brick alone drives nothing

Motors, bearings, and sliders move a second grid only when the file also carries a joint link tying the joint brick to that grid. A joint brick placed by itself, with bricks piled on it, does nothing: the moving side is a separate grid, and the link is what connects them. Game-saved builds always carry the link. (Game-proven: a linked motor snapped its load to 45.586 units of rotation in testing; the identical unlinked control read 0.)

The link also carries a relative rotation, and that rotation composes with the joint brick's own orientation to set the moving grid's rest pose. When a joint brick is rotated, game-authored links store the inverse of that rotation, which keeps the moving part world-aligned at rest. Author the link rotation as identity against a rotated joint brick and the moving part spawns in the brick's rotated frame instead.

Servo axes, game-proven: an upright servo (the flat form, lying on a horizontal surface, top face up) turns around the vertical axis: it yaws. To pitch a part up and down, mount the servo sideways and give its link the inverse rotation described above.

A slider joint brick is the static side: mount it on the static brick below, and the child brick rides it.

## Music: use a real speaker

The Play Global Audio gate is refused when a prefab is placed, even with a song properly set on it. Prefab music players that work use a physical speaker brick instead:

- One speaker brick with an audio emitter component is the output.
- The song list lives in the chip as one Audio Reference gate per song.
- Logic picks a reference and feeds it to the speaker's audio input; the speaker plays whatever it is fed and can be switched while it plays.

Volume and how far the sound carries are ordinary emitter settings (volume, inner radius, max distance), so wire those to your controls the same way.

## Microchips: everything crosses at the boundary

Build chips so every input and output goes through a Microchip Input or Microchip Output brick. No signal should cross a chip's wall anywhere else. Chips built this way can be picked up and plugged into other builds without opening them up.

## Feedback loops: a wire that circles back can be refused

Game-proven across five builds (Dec 18, 2026): when a circuit contains a loop, a gate's output wired back around to feed its own input chain (for example a toggle whose output feeds a NOT and an AND that feed the OR that fires the toggle), the game refuses one of the loop's wires at paste. Which wire it picks varies. Circuits with no loop have never lost a wire this way, and the same gates connect fine without the loop.

Two fixes are game-proven:

- Hold the state in a variable instead: mirror the toggle into a Var with small set gates, and let the return leg read the Var. No gate wires directly back into its own chain.
- Put a BufferTicks gate in the return leg. A tick buffer holds a true/false level, so the downstream gate still sees the state it needs, and the loop pastes clean.

## Text displays: glyph size is a field, colors are 0 to 255

A text display's glyph size is its LineHeight field, in world units per line. The default is 10, which makes stud-tall letters; real game-authored labels run roughly 0.5 to 2.6. Set LineHeight explicitly on every display you author.

Color values wired into a display's color inputs are byte scale, 0 to 255 per channel, not 0 to 1 floats. Game-proven: a display fed 255 stored and showed full intensity; a display fed 1 stored 1.

## Rails: the wire port order matters, and followers need their own grid

Game-proven Dec 19, 2026, the hard way (a 23-mount roller coaster refused all 24 of its rail components, six probe builds to find out why):

- **The file's wire port name table has an order, and some components read it differently.** The game writes that table as Back first, then Front. Our tool wrote Front, then Back. Ordinary components follow the table in the file, but the powered rail mount (an "Internal" component type) looks its ports up in the game's fixed order instead. With the table flipped, both wires into every powered mount landed on the wrong ports, the game marked them invalid, and the failure spread down the connected chain of mounts. If your build wires any Internal component type, write the port table in the game's order (for rails: Back, Front). Our own tool now takes this as an explicit setting and refuses to build if the setting does not match the ports actually used.
- **Values are not the trap.** The same build failed with the powered mounts at their factory speed and power settings, and passed with only the port order changed. A powered mount's stored speed and power do not affect whether the prefab places.
- **A rail follower needs its own moving grid.** A follower parked in the main static grid never attaches to the rail, even when the rail itself draws correctly. Put the follower in its own dynamic (physics) grid, the way the game's own monorail builds do, and it sits on the mount and rides.
- **Component chunks need their full trailing data.** Files written for the current game version carry extra per-type version fields at the end of each component chunk. Omit them and the newest component types (the whole rail family among them) are rejected as invalid even when their own data is perfect.

## Pre-share checklist

Run these checks on the finished file before sharing a prefab:

1. Sizes: every non-micro brick obeys the stud/plate rule above.
2. Overlaps: no two bricks intersect. The game cannot hold colliding bricks.
3. Positions: no two bricks share an exact position.
4. Components: no empty scalar fields anywhere.
5. Wires: no input has more than one wire; no wire points at a brick that is not there.
6. Stored values: every value a gate stores matches the type of what is wired into it.
7. Vehicles: every wheel joint names its wheel entity, and the seat and engine are wired as described above.
8. Joints: every motor, bearing, or slider that should move a grid carries a joint link to that grid, with the link rotation set as described above.
9. Rails: the wire port table is written in the game's order for any build wiring an Internal component type, and every rail follower sits in its own dynamic grid.

*Distilled from build reports and game tests, December 2026. If the game proves any of this wrong, the correction wins.*
