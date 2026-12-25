# In-Game Ground Truth Notes
Source: Sean, in the game, reading the catalog and brick ports aloud on the voice call, 2026-12-16 evening. This is the highest authority available - direct in-game observation by Sean. Entries here override model drafts and the Gemini transcriptions where they conflict.

Note (Dec 19, 2026): EA4 (CL18263) shipped Dec 19, 2026 and renamed or changed some items recorded here under their EA3 names: Item Spawn was renamed Item Pickup, and the engine Lift Multiplier was split into Horizontal and Vertical Lift Multipliers. Names below are as Sean read them in EA3; see ea4-changelog-cl18263.md for the EA4 changes.

## 2026-12-16, ~6:22 PM ET
- Physics: Sean confirmed the documentation should include all the Joints, Micro Joints, Wheels and Flight parts. (Consistent with the 455 catalog's Physics 78, and against the notebook chat source's 377 retraction that dropped Physics.)
- Mechanics: Sean said Mechanics are not too important for this pass. Main ones he named: Gyroscope, Seat Control Splitter.
- Seat Control Splitter (Mechanics, Control Units) - Sean's in-game read of its outputs:
  - Forward: float, -1 to 1. W key = forward (positive), S key = back (negative). (Sean first said integer, then corrected himself to float.)
  - Right: float, -1 to 1. A / D keys. (Sean said the port is "called Right, I think" - name as reported, slight uncertainty in his wording, but see the match note below.)
  - Up: float, -1 to 1. Space = up (+1), Shift = down (-1).
  Match note (Bungo, same evening): our documentation space and review.md already list exactly Forward: float (-1..1), Right: float (-1..1), Up: float (-1..1) for the Seat Control Splitter component (Component_Internal_InputSplitter, Wirescript InputReader()), plus Pitch, Yaw, Roll, MouseWheel and the Pressed* button outputs, 12 outputs in total, with GetInputs as the exec gate sampling the same fields. Sean's read CONFIRMS the three axis ports and the float type. His read did not cover Pitch/Yaw/Roll/MouseWheel or the button outputs in this pass.

## 2026-12-16, ~6:24 PM ET - Seat Control Splitter, full in-game output list (Sean, checking the brick in game)
- Input: Player / Character (Sean: "technically called player or character").
- Outputs, as displayed in game (the axis names carry the "Input" prefix in game; Sean read the first ones with it and then stopped saying it):
  1. Input Forward
  2. Input Right
  3. Input Up
  4. Input Pitch
  5. Yaw
  6. Roll
  7. Mouse Wheel
  8. Pressed Left Mouse
  9. Pressed Right Mouse
  10. Use Paint Tool
  11. Toggle Inventory
  12. Walk
- DIFF vs our documentation (Bungo, checked against the Documentation space text the same evening): our 12 outputs are Forward, Right, Up, Pitch, Yaw, Roll, MouseWheel, PressedC, PressedE, PressedQ, PressedLeftMouse, PressedRightMouse. Nine match Sean's list. Three differ each way: ours has PressedC, PressedE, PressedQ (the Wirescript InputReader field names) which do NOT appear in Sean's in-game list; the game instead shows Use Paint Tool, Toggle Inventory, Walk, which our documentation does not list at all.
- Verdict: CORRECTION NEEDED in the Documentation rebuild. In-game display outputs are the 12 Sean read. PressedC / PressedE / PressedQ stay only as Wirescript field names in the Wirescript subsection. Whether Use Paint Tool / Toggle Inventory / Walk correspond to specific key-press fields is UNVERIFIED - do not map them to keys by guessing.
- SUPERSEDED same evening, ~6:25 PM ET, by Sean's clarification: the reason the documentation says C, E or Q is that those action outputs ARE the C, E and Q presses respectively (in the order he read the in-game list: Use Paint Tool, Toggle Inventory, Walk). Sean's direction: "we can just leave them as C E or Q." So the documentation keeps PressedC / PressedE / PressedQ; no correction. At most, the rebuild may note the in-game action labels alongside. The UNVERIFIED flag above is resolved by Sean's statement.

## 2026-12-16, ~6:27 PM ET - Vehicle Engine, inputs (Sean, in game, reading the brick)
Sean read the Engine brick's inputs in order. No types were read in this pass; record names only, types UNVERIFIED. Two short segments were garbled as he read them and are flagged below; the rest is as read.
1. Enabled
2. Audio Descriptor
3. Disabled In World Diagnostics
4. Enable Mouse Input
5. Manual Control Mode
6. Custom Mass
7. Player
8. Auto Discover Wheels
9. Auto Discover Thrusters
10. Auto Discover Gyroscopes
11. Auto Discover Aero Surfaces
12. Manual Steer
13. Manual Drive
14. Manual Pitch
15. Manual Roll
16. Manual Brake
17. Mass Distribution
18. Mass Vertical Offset
19. Acceleration
20. Wheel Top Speed
21. Torque
22. Braking Torque Multiplier
23. Steer Power Multiplier
24. Steer Limit Angle
25. Damping Multiplier
26. Wheel Friction Multiplier
27. Center of Steering
28. Steer Target Interpolation
29. Steer Limit Speed Falloff
30. Tank Steering
31. Tank Steer Speed Multiplier
32. Auto Right
33. Handling Mode
34. Air Braking
35. Lift Strength Multiplier
36. Thrust Multiplier
37. Flight Top Speed
38. Automatic Glide Trim
39. Fly By Wire
40. Glide Trim Strength
41. Glide Trim Speed
42. Physical Roll Damping
43. Physical Pitch Damping
44. Physical Yaw Damping
45. Roll Input To Roll
46. Roll Input To Yaw
47. Yaw Input To Roll
48. Yaw Input To Yaw
49. Arcade Roll Rate
50. Arcade Pitch Rate
51. Arcade Yaw Rate
52. Arcade Response Time Turn [as read; wording slightly uncertain]
53. Arcade Air Grip Response Time
54. Arcade Maximum Lateral Acceleration
55. Arcade Minimum Control Speed
56. Arcade Full Control Speed
57. Water Drive Force
58. Water Steering Force
(Items 42-48 corrected by Sean's clean re-read at ~6:28 PM ET, see the double-check note below. Total input count is therefore 58, not 57.)
Note: our documentation had NO verified Engine ports before this read (catalog-review.md counted Vehicle Engine as group coverage only). This list is the first ground-truth record for the brick. Nature of the list, clarified by Sean ~6:29 PM ET: these are ALL the inputs or properties of the Engine, and every one of them can be controlled either way - through the component's properties menu with the Applicator tool, or by wires. So the list is both the property set and the wire-controllable input set; there is no separate hidden set.

Double-check pass (Sean asked Bungo to find his mistakes in the read, ~6:28 PM ET): Bungo searched the web for an authoritative Engine property list and found NONE - no wiki, Wirescript or changelog source publishes it. The following are pattern inferences from Sean's own read, NOT verified corrections:
- Items 42-44, the segment Sean stumbled over ("Physical roll pitch. Damping... sorry"): the parallel set is almost certainly Physical Roll Damping / Physical Pitch Damping / Physical Yaw Damping, one per axis. Item 43 as recorded ("Physical Roll Pitch Damping") is the conflation of the pitch and yaw entries. INFERENCE, pending Sean's in-game confirmation.
- Item 52 "Arcade Response Time Turn": word order likely scrambled; compare item 53 "Arcade Air Grip Response Time". Probable name: Arcade Turn Response Time. INFERENCE.
- Item 3 "Disabled In World Diagnostics": every other toggle in the list is a verb form (Enabled, Enable Mouse Input); probable name: Disable In-World Diagnostics. INFERENCE, low stakes.
- Items 45-47 (Roll Input To Yaw / Roll Input To Roll / Yaw Input To Yaw): Sean stumbled at the start of this group too. The three names as recorded are plausible, but a symmetric mapping set might also include Yaw Input To Roll, which he did not read. Do NOT add it on inference; flagged only so Sean can glance at that group in game.
Everything else in the list reads clean and internally consistent.
RESOLVED ~6:28 PM ET: Sean re-read the tangled segment cleanly. Damping set confirmed as inferred: Physical Roll Damping / Physical Pitch Damping / Physical Yaw Damping. Input mapping set confirmed as FOUR entries and includes Yaw Input To Roll, in this order: Roll Input To Roll, Roll Input To Yaw, Yaw Input To Roll, Yaw Input To Yaw. The numbered list above is corrected and the total is 58 inputs. Still open from the double-check: item 52's name (Arcade Response Time Turn vs Arcade Turn Response Time) and item 3's name (Disabled vs Disable In-World Diagnostics), both still inference only.

## 2026-12-16, ~6:30 PM ET - Vehicle Engine, outputs (Sean, in game)
Three outputs, as Sean described them:
1. Control Drive & Steer - connects the Engine to explicit wheel, thruster, gyroscope and aerodynamic surface endpoints.
2. Stalling - true when the vehicle has lost at least 25% of its aggregate available lift to aerodynamic stall. (Bool by Sean's description; he stated the 25% threshold explicitly.)
3. Speed - the vehicle's current linear speed at this Engine. (Numeric speed value; exact type not stated by Sean, UNVERIFIED.)
That completes the Engine record for this pass: 58 inputs/properties (both Applicator-menu and wire controllable) plus these 3 outputs.

## 2026-12-16, ~6:33 PM ET - Quaternion Slerp, actual in-game brick ports (Sean, in game)
Sean's correction to the Wirescript-level answer: at a glance the brick looks like 3 inputs (A, B, Alpha), but in game it exposes far more. His read of the brick's ports:
- Inputs: Input A; Input A.X; Input A.Y; Input A.Z; Input A.W; Input B; Input B.X; Input B.Y; Input B.Z; Input B.W; Alpha. (11 inputs total as read.)
- Output: Output.
So each quat input exists both as a whole-quat port (Input A, Input B) AND as four individual component pins (X/Y/Z/W). Wirescript signature Slerp(a: quat, b: quat, alpha: float) -> quat is the logical level only; the brick's real port list is the one above.
Visibility mechanic, clarified by Sean ~6:33 PM ET: the brick physically SHOWS only three ports (the whole-value inputs). The component pins are hidden inside the brick; with the wire tool equipped, shift-clicking the brick brings up the hidden ports, and they still connect normally. (Sean's wording was "I think you can" on the shift-click detail; recorded as he stated it.) So: visible ports = A, B, Alpha (+ Output); hidden, wire-tool-revealed ports = A.X/Y/Z/W and B.X/Y/Z/W. The rebuild should document both layers for composite-type bricks, visible and hidden. Names are Sean's ground truth; component pin types are float per the Wirescript quat definition (SplitQuat gives {X, Y, Z, W: float}), Alpha float, Output quat. Pattern to check on other composite-type bricks (vector, rotator, color) in the rebuild: they likely expose component pins the same way, and the Wirescript signature alone understates the port count.

## General mechanic (Sean, ~6:34 PM ET)
Shift-click hidden ports are NOT a Slerp quirk. Sean: a lot of bricks have this feature - shift-clicking with the wire tool brings up extra functions or extra inputs that are not shown on the brick by default. Rebuild rule: for every brick, the documented port list must cover both the default visible ports and the shift-click hidden ones where they exist; a Wirescript signature alone does not establish the full port list.

## Make Quaternion (Sean, ~6:34 PM ET)
Explicit exception to the hidden-ports pattern: Make Quaternion has NO extra features or ports hidden inside it. It is just the four component inputs X, Y, Z, W and the single quat output. Wirescript: Quat(x, y, z, w: float) -> quat. Do not document hidden ports for this brick in the rebuild.

## Rotate Vector (Sean, in game, ~6:37 PM ET) - Bungo correction
Sean tested Bungo on "Rotate to Vector"; Bungo answered with RotationTo (vector, vector -> quat). WRONG brick. Sean's in-game read of the brick he meant, Rotate Vector: inputs are an input quaternion (with X/Y/Z/W component pins) and an input vector (with X/Y/Z component pins), then the output. That is Wirescript v.Rotate(q): (vector, quat) -> vector, output the rotated vector. Catalog note: Rotate Vector and Rotation to Vector (RotationTo) are separate entries in the rotations group; do not conflate them in the rebuild. Also confirms the pattern Sean was describing earlier: a quaternion input port carries its X/Y/Z/W sub-pins with it, and a vector input its X/Y/Z.

## Port color code (Sean, in game, ~6:38 PM ET)
Sean's observed pattern for wire port colors:
- Green = integer
- Cyan / light blue = quaternion
- Yellow = vector
- Red = boolean
- Pink = color
Recorded as Sean's in-game observation. Note the conflict with Gemini Neon's web draft, which claimed bool red, float light green, string orange as current fact; review.md already flagged those UNVERIFIED for EA3.2. Sean's green = integer differs from that old scheme, so treat the old scheme as superseded unless Sean says otherwise. Float, string, exec, rotator and reference port colors were not covered in this pass; do not fill them in by guessing. On the color type: per the verified Wirescript docs, a color wire carries a color value (linear RGBA); RGB and hex are construction formats (Color / ColorSRGB / ColorHex gates), not separate wire types.
Port colors, continued (Sean, ~6:38 PM ET):
- Orange = string
- Solid blue = object
- Slightly purplish = brick
- White = component
Still not covered in this pass: float, exec, rotator, entity/character/controller reference colors. Do not guess them.
Port colors, refinement (Sean, ~6:38 PM ET, supersedes the "green = integer" line above):
- Solid green = number (int or float; Sean: "it can be a float"). So int and float share the solid green port color; there is no separate float color in this pass.
- Light green = rotation (rotator).
Remaining unknown after this pass: exec port color and entity/character/controller reference colors. Do not guess them.
Port colors, final pair (Sean, ~6:39 PM ET, refines the earlier "white = component" line):
- Exec = plain white.
- Component = the other near-white, grayish; Sean suggested calling it gray to keep the two apart. (His wording: "I think that's component.")
So the two whites are: exec white, component gray. Full color list as of this pass: red bool; solid green number (int/float); light green rotator; cyan/light blue quat; yellow vector; orange string; pink color; solid blue object; purplish brick; white exec; gray component. Not observed this pass: entity/character/controller reference port colors.

## Port color code, FINAL consolidated list (Sean, from the top, ~6:40 PM ET)
This list supersedes all the piecemeal color notes above where they differ:
- Boolean = red
- Integer = greenish blue, almost turquoise
- Float = green
- Color = pink
- Vector = yellow
- Rotation (rotator) = seafoam, light green
- Quaternion = cyan
- Object = blue
- String = orange
- Brick = purple
- Component = gray
- Exec = white (from the confirmed pair in the previous pass, not repeated in this run-through)
Changes vs the piecemeal version: integer and float have SEPARATE colors (turquoise vs green; the earlier "solid green = number, int or float" is superseded), and integer turquoise sits close to but distinct from quaternion cyan. This is the list the rebuild should use.
Object / reference clarification (Sean, ~6:42 PM ET): Entity is object. The blue object port is the general reference port: an object reference can be a player, an entity, the vehicle grid, or the brick grid. So the reference colors gap from the color pass is closed - references are blue object ports (the diamond-shaped reference ports noted in the catalog crosscheck are this same object type). Set Rotation of Entity therefore reads: white exec in, blue object (entity) in, seafoam rotation in, white exec out, matching Wirescript SetRotation(entity, rot: rotator).
Reference tree (Sean, ~6:42 PM ET): the tree goes references -> object, and an object can be a player or a vehicle (also entity and brick grid, per the clarification just before). Object is the parent reference type on the blue port.

## Slice Array, exact in-game ports (Sean, ~6:47 PM ET)
Inputs, in order: Exec; Array Variable Reference (the target array); Source; Start; Count.
Outputs: Exec Out; Out Of Bounds (bool).
Confirms the Wirescript reading (SliceArray(a, src, s, n); arr.slice(source, start, count) -> bool, true if out of bounds) and gives the brick's literal port names, which our documentation did not have. Use these names in the rebuild.

## Get Array Element, exact ports (confirmed by Sean ~6:47 PM ET)
Inputs: Array Variable Reference; Index (int).
Outputs: Value (the element, type = the array's element type); Out Of Bounds (bool).
No exec pins - it is a pure read (Wirescript arr.get(index) -> {Value: T, OutOfBounds: bool}). Bungo stated this layout and Sean confirmed it ("Perfect").

## Insert Array Element, exact ports (confirmed by Sean ~6:48 PM ET)
Inputs: Exec; Array Variable Reference; Index (int, inserts before this index); Value (the element, type = the array's element type).
Outputs: Exec Out; Out Of Bounds (bool, true if the index was out of range).
Wirescript: InsertArrayElement(a, i, x); arr.insert(index, value) -> bool. Bungo stated this layout by analogy with Slice Array and Sean confirmed it ("Perfect").

## Session consolidation, 2026-12-16 evening quiz (Sean testing Bungo against the game)
Verified correct against Sean's in-game checks, all recorded in this file or the catalog/review files:
- Make Quaternion: X, Y, Z, W float inputs -> quat output; NO hidden ports (explicit exception).
- Quaternion Slerp: visible A, B, Alpha inputs -> quat output; hidden component pins A.X/Y/Z/W and B.X/Y/Z/W revealed by shift-click with the wire tool; gate configs Shortest Path and Clamp Alpha (Wirescript).
- Rotate Vector (NOT RotationTo - Bungo's one miss, corrected by Sean): inputs Input Vector (X/Y/Z pins) and Input Quaternion (X/Y/Z/W pins) -> rotated vector output. Wirescript v.Rotate(q).
- General rules: composite-type inputs carry their component sub-pins hidden inside the port, revealed by shift-clicking with the wire tool; a lot of bricks have extra shift-click inputs/functions; a Wirescript signature alone does not establish a brick's full port list.
- Port colors, final: bool red; int turquoise (greenish blue); float green; color pink; vector yellow; rotator seafoam/light green; quat cyan; object blue (the reference type: player, entity, vehicle grid, brick grid); string orange; brick purple; component gray; exec white; control: solid royal blue.
- Category counts from the 455 catalog, all confirmed by Sean: Trigonometry 15; Math - Vectors 10 (ports per Wirescript: Make Vector 3-in/1-out, Split Vector 1-in/3-out, Scale 2/1, Magnitude 1/1, Magnitude Squared 1/1, Distance 2/1, Distance Squared 2/1, Normalize 1/1, Dot Product 2/1, Cross Product 2/1); Arrays 25; Maps 10; Strings 18 (3 formatting/construction, 5 search/inspection, 6 manipulation, 4 parsing/encoding).
- Format String: 8 inputs - Format (string) plus A-G (any, each optional) -> string output.
- Set Rotation of Entity: exec (white) in, object (blue, the entity) in, rotation (seafoam rotator) in, exec out. Wirescript SetRotation(entity, rot: rotator).
- Slice Array: inputs Exec, Array Variable Reference, Source, Start, Count; outputs Exec Out, Out Of Bounds (bool). Exact names from Sean.

## Seat, inputs/properties and outputs (Sean, in game, ~6:51 PM ET)
The Seat brick (Mechanics, Seats) - where the player sits and controls things from. Our docs previously had only a one-line catalog entry; this is the first port/property record. Sean read inputs/properties in order:
1. Allow Nearby Interaction
2. Hidden Interaction Prompt [segmentation as read: "Hidden interaction. Prompt custom label." - could split differently; flagged]
3. Custom Label
4. Exit Offset (with X, Y, Z)
5. Camera Rotates With Vehicle
6. Camera Origin
7. Camera Origin Offset (with X, Y, Z)
8. Scale With Zoom
9. Third Person Starting Zoom
10. Third Person Camera Rotation (with Roll, Pitch, Yaw)
11. Seat Mode - a NEW property type Sean flagged: the field is pink colored, and he believes it is an enumeration / enum. To be covered later per Sean. (Note: this pink is a property-field color for enums, distinct from the pink color-type wire port.)
12. Flying Ground Controls (bool) [as read; possibly two separate bools, Flying and Ground Controls - Sean said "the two Booleans flying ground controls and sticky throttle, those are two separate ones", so the pair is this plus Sticky Throttle; segmentation flagged]
13. Sticky Throttle (bool)
14. Three more enum inputs, of which only one name survived the read: Air A/D Control. The other two enum names were NOT captured - do not invent them; Sean to re-read.
15. Invert Flight X (type not stated in the read; likely bool, UNVERIFIED)
16. Invert Flight Y (same flag)
17. Allow Held Items In Interactions (bool, INPUT - per Sean's correction)
Outputs, ONLY two (per Sean's correction): Character (object); Is Occupied (bool).
Sean first said the last three were outputs, then corrected: Allow Held Items In Interactions is an input; the only outputs are Character and Is Occupied.

## Rigid Bearing, inputs (Sean, in game, ~6:52 PM ET; outputs not yet read at this point)
Physics joint. Like the other bearings, but it does not allow motion of whatever is attached to it. Sean's premise: the bearing family shares this pattern, so this record is the template for the other bearings.
Inputs as read:
- Connect (exec, white)
- Disconnect (exec, white)
- Angles Are Percentages (bool)
- Target Angle (float - Sean first read it as integer, then corrected on his double-check: see the resolution below)
- Mode (enum): Snap = jumps instantly; Linear = moves at a constant speed; Smooth = eases in. I.e. how the bearing drives to the target angle.
- Smooth Time (float - Sean first said integer, corrected himself to float)
- Top Speed (float - same correction)
RESOLVED (~6:53 PM ET): Sean confirmed after double-checking - none of the bearing bricks explicitly take integers as inputs; they are primarily floats (an integer can still be wired in, the numeric port accepts it, but float is the native type). Target Angle is therefore recorded as float. Sean's wording was "pretty sure", so this carries his confidence level, not absolute certainty.
Scope clarification (Sean, ~6:53 PM ET): the "primarily floats, not integers" point covers the bricks gone over in the last few minutes of this call - the Seat and the bearing family (property-style bricks). It does NOT rewrite the array gates: Index / Start / Count there are int per the Wirescript signatures and Sean's own Slice Array read earlier this call. Keep both facts; do not generalize the float remark over verified int ports.

## Rigid Bearing, outputs (Sean, ~6:55 PM ET)
- Welded (bool)
- At Target (bool)
- Current Angle (float)
That completes the Rigid Bearing record for this pass: 7 inputs (Connect exec, Disconnect exec, Angles Are Percentages bool, Target Angle float, Mode enum [Snap/Linear/Smooth], Smooth Time float, Top Speed float) and 3 outputs.

## Rigid Slider, inputs and outputs (Sean, in game, ~6:56 PM ET)
Slider family per Sean: Slider, Slider Motor, and Rigid Slider (he settled on three types). Only the Rigid was read in full; Sean expects the pattern to carry to the others.
Inputs (7): Disconnect (exec); Connect (exec); Positions Are Percentages (bool); Target Position (float); Mode (enum, same Snap/Linear/Smooth family as the bearings); Smooth Time (float); Top Speed (float).
Outputs (3): Welded (bool); At Target (bool); Current Position (float).
Exact mirror of the Rigid Bearing, with Position in place of Angle.

## NEW port color: Control (Sean, ~6:58 PM ET)
There is a port color not in the earlier list: a solid royal blue, "the most generic blue color", distinct from the object blue. It carries Control Drive & Steer: an Engine's or a Seat's control output goes INTO this blue port on endpoint bricks (Sean was reading the Aerodynamic Surface when he flagged it). This is the receiving end of the Vehicle Engine's "Control Drive & Steer" output recorded earlier. Recorded as its own type, Control, royal blue; do not conflate with the Object (blue) reference port - the final color list needs both blues kept separate.

## Aerodynamic Surface, inputs (Sean, in game, ~6:59 PM ET; outputs not yet read)
Physics, Flight. Inputs as read, aside from the Control Drive & Steer input (royal blue Control type, see the Control color note):
- Enabled (bool)
- Discoverable (bool)
- Lift Strength (float)
- Lift Boost (float)
- Control Type (enum)
- Force Behavior (enum)
- Air Resistance (float)
- Stall Angle (float)
- Steering Strength (float)
- Manual Steering Angle (float)
Sean is handling the royal blue Control ports himself; noted, not chased.

## Wheel Joint, inputs (Sean, in game, ~7:01 PM ET; outputs not yet read)
Physics, Joints/Wheels. Has the solid royal blue Control port like the Aerodynamic Surface; Sean is handling those himself, ignore it here. Inputs as read (Sean restarted mid-list at Discoverable; this is the clean restarted version):
- Disconnect (exec)
- Connect (exec)
- Enable Drive (bool)
- Discoverable (bool)
- Drive Speed (float)
- Drive Torque (float)
- Drive Dampening (float) [spelling as read]
- Steer Enable (bool)
- Steer (float)
- Steer Limit Angle (float)
- Steer Torque (float)
- Suspension Enabled (bool)
- Suspension Stiffness (float)
- Suspension Dampening (float) [spelling as read]
- Suspension Offset (float)
- Suspension Length (float)
- Joint Distance (object reference - Sean checked the port and confirmed it is an object reference, not a float)
Additional Wheel Joint inputs (Sean, ~7:01 PM ET, read after Joint Distance, all bool): Drive When Not Attached To Engine; Can Break; Allow Engine Steer Connect; Reversed; Wheel Visible.

## Universal brick properties (Sean, ~7:02 PM ET)
Properties that can exist within any brick. The booleans read so far:
- Visible (bool)
- Collision Channel 1 (bool), Collision Channel 2 (bool), Collision Channel 3 (bool), Collision Channel 4 (bool)
- Physics objects can collide with this brick (bool; described by function, exact in-game label not read)
- Interactable (bool; whether a player can click the brick)
- Projectiles and hitscan weapons can collide with this brick (bool; described by function, exact in-game label not read)
Next in Sean's walkthrough: components.

## Components (Sean, ~7:03 PM ET)
Components that can be attached to bricks, in four categories as read:
- Environment (5): Audio; Point Light; Spotlight; One Shot Audio Player; Text Decal.
- Gameplay (10): Bot Spawn; Checkpoint; Damage; Goal Point; Directional Aerodynamic Surface; Attached Zone; Item Spawn; Prefab Spawn; Projectile Spawner; Spawn Point.
- Utility (7): Brick Property Changer; Seat; Gyroscope; Teleport Destination; Thruster; Weight; Read Brick.
- Interactive (5): Button; Interactable; Switch; Target; Touch.
27 components total. Note the overlap: Seat, Gyroscope, Thruster, and Weight appear both as catalog bricks and as attachable components.
Component principle (Sean, ~7:03 PM ET): each component inside a brick adds the features that other bricks have on their own - i.e. attaching a component gives the host brick the behavior of the corresponding standalone brick/component type.

## Gyroscope, inputs (Sean, in game, ~7:05 PM ET; outputs not yet read)
Mechanics, Control Units (also a Utility component). Inputs as read:
- Control Drive & Steer (royal blue Control port; Sean handles these, noted only)
- Enabled (bool)
- Discoverable (bool)
- Strength (float)
- Damping (float) - Sean corrected himself mid-read: "Damping, not Dampening". FLAG: the Wheel Joint entries above were recorded as read ("Drive Dampening", "Suspension Dampening"); given this correction the game likely spells those Damping too, but they were not re-read - keep as read with this flag.
- Max Force (float)
- Target Axis (vector, X / Y / Z components)

## Thruster, inputs (Sean, in game, ~7:06 PM ET; outputs not yet read)
Utility component / Flight brick. Inputs as read:
- Enabled (bool)
- Discoverable (bool)
- Force (float) - unit as Sean read it: "KGCM/S squared", which he glossed as kilogram per centimeter squared. Recorded as read; the unit string is odd (reads like kg-cm/s^2), flagged, not corrected.
- Force Application (enum, per Sean's read): Center of Mass, or At Thruster.
- Throttle (float)
- Pitch (float)
- Yaw (float)
- Spawn Light (bool) - whether the thruster makes a light effect (Sean's gloss; he said not to worry about this one)
No Control port was mentioned in this read; do not add one.

## Session close, 2026-12-16 ~7:06 PM ET (Sean: "log this all in your documentation")
Second half of the call added: Seat (full property list, 2 outputs), Rigid Bearing (7 in, 3 out, complete), Rigid Slider (7 in, 3 out, complete), the Control port color (royal blue), Aerodynamic Surface (11 inputs incl. the Control port), Wheel Joint (23 inputs incl. the Control port and Joint Distance as object reference), universal brick properties (8 booleans), the 27 components in 4 categories plus the component principle, Gyroscope (7 inputs), Thruster (8 inputs).
Still open, marked in place, not guessed: outputs for Aerodynamic Surface, Wheel Joint, Gyroscope, and Thruster (not read this session); the Seat's two missing enum names and the Flying/Ground Controls segmentation; Seat Mode's enum values; Engine input types; Wheel Joint Dampening vs Damping spelling.
Sean's assessment at close: Bungo has "every single brick pretty much down." Per Sean's standing rule, all of this lives in the working notes only; the Documentation space, Gemini notebook, and Sandbox update at the very end.

## Final quizzes, 2026-12-16 ~7:07-7:13 PM ET
- Vehicle reference (Bungo's answer, not explicitly confirmed or corrected by Sean): to reference a vehicle you use the Brick Grid wire out of Read Brick Grid placed on the vehicle; the grid reference is the vehicle.
- Velocity is WORLD space (Bungo's answer, uncorrected): Add/Set Velocity on an entity applies in global axes. On a vehicle circling continuously, X pushes along world X (forward/sideways/backward relative to the vehicle as it turns), Y along world Y, Z straight up. None of them turn with the vehicle.
- Forward-relative push, full build (Bungo's answer, uncorrected): Read Brick Grid (vehicle ref) -> Get Rotation of Entity -> convert rotator to quaternion -> Rotate Vector applied to Make Vector (speed, 0, 0) -> Add Velocity to Entity, driven repeatedly by a Clock (Timing group, periodic pulse) so the push tracks the heading as the vehicle circles.
- The tighter build (Bungo's answer after Sean pushed for more specific bricks): Quaternion to Direction (Math - Rotations group) takes the vehicle's quaternion and outputs its forward direction vector directly; Scale Vector by speed, then Add Velocity to Entity. Drops Make Vector and Rotate Vector. Sean's closing verdict on the session: "I think you've got all of it now."

## FINAL PHASE AUTHORIZED (Sean, ~7:14 PM ET)
Sean directed the end phase, in this order: (1) everything learned this session assigned into the documentation notes; (2) update the Brickadia Wire Logic Documentation space; (3) update the Brickadia Wire Logic Sandbox space from it; (4) update the Gemini NotebookLM notebook "Brickadia Wire Documentation" with the finished documentation as the final home of the best version. This supersedes the earlier "spaces and notebooks only at the very end" hold - the end has arrived.

Documentation directive (Sean, 2026-12-16 ~8:01 PM ET): make sure this Sweep/Raycast (Advanced) record is in the documentation; if it is not, update the documentation and then update all the other documentation too, including the notebooks and spaces.

## Sweep/Raycast (Advanced) - full port read (Sean, in game, Dec 16, 2026, ~8:00 PM ET voice call)

Sean read the advanced sweep brick's ports in full. This is ground truth for the in-game brick and supersedes the Wirescript-only picture in review.md for this brick. The plain Sweep/Raycast was NOT read; its ports remain UNVERIFIED. Which Wirescript function (Sweep / SweepSimple) this brick maps to also remains UNVERIFIED.

INPUTS, in the order Sean read them:
1. Exec (exec, white) - trigger in.
2. Collision Channel (enum).
3. Detect Brick Grids (bool).
4. Detect Players 1 (bool).
5. Detect Players 2 (bool).
6. Detect Players 3 (bool).
7. Detect Players 4 (bool). Sean's side note: Players 1-4 here are the collision channels, the same Collision Channel 1-4 universal brick properties.
8. Detect Physics (bool).
9. Detect Map (bool).
10. Origin (vector, with X / Y / Z component pins).
11. Direction (vector, with X / Y / Z component pins).
12. Distance (float).
13. Radius (float) - the sweep has thickness; it is a swept volume, not an infinitely thin line.
14. Relative (bool) - read as "Relative"; presumably whether origin/direction are relative to the brick rather than the world, gloss UNVERIFIED.
15. Ignore Owning Grid (bool).
16. Ignore Entity (object port, light blue; Sean: "an entity or object, the light blue one").
17. Additional Ignored Entities (Sean first said object, then corrected to "the grey one"; grey is the Component color in the final color list, which does not obviously fit a list of entities, so the exact type is recorded as read with this flag: UNVERIFIED type, name as read).

OUTPUTS, in the order Sean read them:
1. Exec Out (exec, white).
2. Hit (exec) - fires when the sweep hits something.
3. Miss (exec) - fires when it hits nothing.
4. Hit Location (vector).
5. Hit Normal (vector).
6. Hit Distance (float).
7. Hit Entity (object).
8. Hit Brick (brick, purple).
9. Hit Color (color) - the color of whatever was hit (its paint/material color, per the call discussion).

## Get Angular Velocity of Entity - confirmed working (Sean, in game, Dec 16, 2026, ~8:21 PM ET)
Sean tested measuring a vehicle's horizontal rotation with Get Angular Velocity of Entity (Entity Movement group) fed by the vehicle reference: it works. The angular velocity comes back as a vector; the Z component is the yaw (horizontal rotation) rate. Units (degrees vs radians per second) NOT confirmed, still open.

## Variable brick, exact outputs (Sean, in main chat, Dec 17, 2026 ~10:35 AM ET)
The Variable brick has two outputs: Value, and Var Ref. The value stored can be any reference, such as object, bool, enum, etc.
This corrects the earlier gap in our notes, which had no literal pin layout for the Variable brick itself (only "stores T, internally ref T" from the Wirescript layer). Companion bricks unchanged: Get Variable reads via the reference, Set Variable and Increment Variable write via exec.

## Wheel construction model (Sean, chat, Dec 17, 2026, ~4:36 PM EST, after his buggy load test)

Wheels are built ON the wheel joints, as child objects of the wheel joint. The joint is the parent; the wheel bricks belong to it, not to the chassis grid. Confirmed by his deletion test the same hour: deleting the buggy's wheel joints left its brick-built "wheels" attached to the chassis, proving they had been chassis bricks all along, never children of the joints. Any future vehicle build must parent the wheel assemblies to their joints; the specimen rig (specimen-target-list.md Tier 1 item 2) is to be built this way so the dissection can capture how that parent-child structure is stored.

## Delta Time gate (Sean, Dec 17, 2026, in-game tooltip and picker)
Delta Time has a SINGULAR output, nothing else. Tooltip verbatim: "Delta Time - Returns the seconds elapsed during the latest world frame, useful for frame-rate-independent movement and animation." Category Wires - Circuits/Timing. This settles the gate's port inventory at the display layer: one output, float seconds.

## Game-authored file evidence (Dec 17, 2026, evening specimen batch)

Two facts from game-authored prefabs Sean provided and Bungo dissected the same evening. Provenance is the files themselves, not a picker read; treat with the same weight as other specimen-file evidence in this record.

- **Seat component, Davive's car:** the seat stores BrickComponentData_Seat_V2 and carries an ExitOffset field (stored value in that file: {X:0, Y:0, Z:50}). Earlier seat reads did not surface this field; it belongs in the Seat_V2 field inventory.
- **Container change monitoring pattern:** in the container-change monitor panel Sean provided, each channel wires a ContainerChangeDetector's OnChanged output directly to a PointLight's bEnabled input, with the detector's ContainerRef fed by a Variable gate holding a component reference. Detector fires, lamp lights. A working in-game pattern, file-proven end to end (7 of the panel's 9 channels wired this way; the rest are unwired spares).

## Rerouter, purpose and wire geometry (Sean, voice call, Dec 18, 2026, ~8:47 AM ET)

Sean's explanation from building experience. The Rerouter's real job is cable management: in a big wire-brick build the wiring turns into spaghetti, and rerouters are how you organize it into clean cable runs.

Wire geometry: you run a single wire through a rerouter; it does not have a fixed input side and output side. What it does have is direction of travel: where the wire comes from versus where it goes next decides how the wire curves. Chaining rerouters bends the run; two rerouters in a straight line give a straight run; move the outer one off to the side and the wire between them curves into an S shape. So rerouters shape the visual path of a wire run, not just its logical routing. The signal itself passes through unchanged (already documented: pass-through, Component_Internal_Rerouter, RER_Input to RER_Output at the serialized layer).

## Rerouter orientation: the node's facing must match the run's travel direction (Sean, in game, Dec 18, 2026, ~2:30 PM ET)

Sean cut a 5-brick segment out of the Gauntlet 2 Z5 rerouter chain (the button plus the first four nodes of the straight run), exported it, rotated the nodes to the proper facing, and exported it again so Bungo could see the difference. The pair is the evidence: Clipboard_2026-12-18_14-29-32.brz (as it came off the gauntlet) vs Clipboard_2026-12-18_14-29-57.brz (Sean-corrected). Lab copies: inbox/20261218-193051-rerouter-as-authored.brz and inbox/20261218-193052-rerouter-sean-corrected.brz; dissections alongside them in dissections/.

The segment: button at (-24059,-18765,2706), four B_1x1_Reroute_Node bricks at x = -24041, -24031, -24021, -24011, all at y=-18765, z=2706, a straight run traveling along +X. Wiring identical in both files: button Component_Button.bHeld -> node1 RER_Input, then each node's RER_Output -> next node's RER_Input.

- As it came off the gauntlet: all four nodes dir=4, rot=3.
- Sean-corrected: all four nodes dir=4, rot=0.
- The button is dir=4, rot=0 in both files; Sean changed nothing else. Positions, sizes ([0,0,0], basic bricks store no size), colors, component data (BrickComponentData_Rerouter is {} on every node in both), and all 4 wires are identical. The only other difference in the files is the bundle timestamps.

Sean's clarification (voice call, Dec 18, 2026, ~5:02 PM ET), his words: "they don't care which direction they face. It just makes it better when the wire goes straight instead of having a bunch of S shapes in between each rerouter because the wire is trying to go into the backside of one that's facing sideways." So facing is NOT functional: the signal passes regardless (proven independently by gauntlet-3 Z1, all three facings lit). Facing is cable-path quality: a node facing along the run lets the wire enter and exit straight; a sideways-facing node forces the wire to bend around into its backside port, drawing S-curves between nodes. The authoring rule below stands, as a routing-quality rule, not a conduction rule.

The rule: a reroute node has a through-axis. Its RER_Input and RER_Output faces sit on opposite sides of the brick, and the node's facing must line that axis up with the direction the cable run travels through it. With dir=4 (upright, facing axis +Z), rot steps the through-axis in 90-degree increments around vertical: rot=0 puts the through-axis along X, rot=1 along Y, and rot=2 / rot=3 are the same two axes with the input and output faces swapped (the 180-degree pairing is derived from the quarter-turn structure, not separately demonstrated). For a run traveling along +X the correct facing is rot=0. The gauntlet segment's rot=3 pointed every node's through-axis along Y, across the run instead of along it, so the cables entered and exited through the sides of the run. All four nodes were wrong the same way: uniformly one quarter-turn off, rot=3 where rot=0 belonged.

Corroboration from game-authored specimens (positional, not wire-traced): the jumping frog's reroute nodes sitting in a run along Y are rot=1 (dissection 20261217-212849, bricks #52-#55), and the jet's reroute nodes in Y runs are rot=1 (dissection 20261217-214650, bricks #34-#36 and others). Even rots go with X-axis runs, odd rots with Y-axis runs.

Authoring rule: set each reroute node's rot from the run's local travel direction at that node (X run: rot 0 for +X travel, 2 for -X; Y run: 1 for +Y, 3 for -Y; the travel-sign pairing within each axis is the derived part). Never blanket one rot across a chain that turns: a bend or a return leg needs its own rot. Which rot a bend node itself takes is not settled by this pair.

One provenance flag, recorded plainly: the shipped gauntlet-2.brz and Sean's own as-placed Gauntlet 2 return (dissection 20261218-192805) both read rot=0 on these same four nodes at these same positions. The rot=3 state exists only in Sean's first segment export. So the segment's "before" state matches neither G2 file on record. Sean confirmed Dec 18, 2026 that he is not sure what was responsible for the rot 3 change, he did not knowingly re-create it; his best guess, his words: "must have been a quirk from when i placed it," a placement-time transform not visible in the files. The orientation rule above is Sean's stated ground truth and matches the game-authored specimens; only the rot=3 export's provenance is unresolved.

## Game verdicts from the Dec 18, 2026 evening test round (Sean, in game; returns dissected in the lab)

Source: Sean's in-game tests and voice-call reports, plus copy-out returns dissected the same evening. Lab records: SEAN-GAME-TESTS.md items 48-62, the test-subjects folders, and the build REPORT.md files. Filed at the Dec 18, 2026 evening knowledge sync.

### Single-system tests 01-08 (all Dec 18, 2026)

- Test 01 (motor link): FULL HIT. A motor drives nothing without a written joint link tying the joint brick to its moving grid; with the link authored, the linked side snapped (45.586) and the unlinked control read 0. The joint-link question is closed.
- Test 02 (shuffle A/B): the AND-levels-into-Exec_Union merge is EXONERATED (CNT A=4, CNT B=4 over 4 fires). The music player's dead shuffle is not that merge pattern.
- Test 03 (slider): FULL HIT. The slider joint brick is static, mounted on the static brick below it; the child brick rides it.
- Test 04 (arch ladder): the placement separator was stored Y (depth), not the predicted axis: stored Y=10 blocked, Y=15 placed; the minimum stored Y is between 11 and 15.
- Test 05 (color scale): FULL HIT, every number exact. TextDisplay color values are BYTE scale 0-255.
- Test 06 (array banks): FULL HIT. Arrays of 100 / 1,000 / 10,000 elements all work; no cap at or below 10,000.
- Test 07 (bearing with load): instrument failure, not a bearing result: 4 wires were lost to three invented port names. Port names are load-bearing: CompareGreater's output is bOutput, ChangeDetectorExec's pulse is OnChanged, Branch's true output is ExecOutA.
- Test 08 (OR wire): the exact LogicalOR to Exec_Toggle pair CONNECTED in a minimal chip (59/59 wires); the pair, the port pair, and the run geometry are exonerated. (Stations A and C proved connection, not conduction: a tie-true input saturated their ORs from spawn, so no rising edge ever reached the toggles.)

### The play wire (music player v2.6 to v2.8, test-09)

One wire, orPlay.bOutput to tglPlay.Exec, has been refused at paste in FOUR consecutive builds: v2.6 and v2.7 (inside the 429-brick chip), v2.8 (inside a dedicated 8-brick playchip; return census 590/591 wires, that wire the only one missing), and test-09 (inside a full replica of the player's chip, 705/706). The refusal follows the wire and its circuit, not the host chip's size or population: the small-chip-context theory is FALSIFIED by the v2.8 return. Why the game refuses this wire is NOT established. Test-10 (built, awaiting Sean's test) discriminates the circuit differences against test-08 station A, the one connecting case.

### Shuffle (test-09, partial run)

Sean pressed RUN once instead of four times, so only step 1 (SHUFFLE ON) executed. Verdict from the return: the shuffle toggle tglShuf DOES flip (stored true, flip counter 1, driven through the branch's own inShuf to EdgeDetector path inside the full player-chip replica). The never-flips suspicion is dead. Whether the Random gate fires and whether its write lands in the track index were NOT tested by this run (the NEXT steps never ran); three more RUN presses on the same placed prefab decide both.

### Dune Buggy v4.3 / v4.4 (servo, light bar, switch)

- v4.3: the light bar rested horizontal (the joint link's relative-rotation compensation works) but faced BACKWARD, and the servo SWIVELED horizontally: a dir=4 servo's axis is VERTICAL (yaw), game-proven. The pitch form is dir=1 (sideways) plus the inverse link rotation.
- Driving is CONFIRMED for the v4 line (Sean: "it drives perfectly! nailed it.").
- v4.4: the light switch, moved to the cockpit ledge at the driver's left elbow, turns on ALL the lights (headlights, taillights, light bar), confirmed. The bar rests angled forward and slightly down with the switch on, consistent with the driven on-state; Sean did not observe pitch motion and directed that it be parked, not chased.

## Post-sync addendum (Dec 18, 2026, night): the play wire convicted, the player finished

Filed at the follow-up sync the same night; the section above was written before these tests ran.

### Test-09 second return: shuffle fully settled

Sean pressed RUN three more times on the same placed test-09 prefab, completing the script. Every prediction hit: REROLLS 2, draws 49.1104 and 56.0830, the index took 49 then 56, and the sequential control stepped 56 to 57. The Random gate fires and draws (exactly one draw per shuffle-on NEXT), and the random write lands in the track index. The shuffle branch is correct in its own chip; all three dossier unknowns are settled.

### Test-10: the feedback cycle is the convict

All four OR-to-toggle test wires connected. The one refused wire was the feedback loop's return leg (toggle output into the NOT gate) in the only station carrying the cycle. The refusal record is five for five loop wires across v2.6, v2.7, v2.8, test-09, and test-10; no loopless circuit in this line has ever lost a wire. The constant tie and the chip-output crossing are both cleared. Which leg gets refused varies; no engine mechanism is asserted.

### Test-11: two loop breaks, both game-proven

All three stations pasted clean (204/204 wires). Station V (state mirrored into a Var, skip leg reads the Var) read its exact predicted row and ends ON. Station B (the player's exact loop with BufferTicks(3) in the return leg) also read 1,1,0,1: a BufferTicks DOES hold a bool level at the downstream gate. The loopless control read its designed floor.

### Music player v2.9: CLOSED (superseded by v3.0)

Built on station V's shape. Sean's test return: 601/601 wires, play works, skip-while-playing changes track without pausing, and shuffle works end to end with the physical buttons (toggle flipped on his presses, Random drew 103.757, index 103 selected Vibe; Vibe is first in the game's listing but index 103 of 111 in the player's bank). Bank note: the 111 is the full BA_MUS_ identifier set, the 98 component tracks plus 13 non-component identifiers (BA_MUS_New_Beginning_Winter_Holiday and the 12 BA_MUS_OST_ soundtrack tracks), which is how index 103 was reachable; see the reconciliation note in music-identifiers-canonical.md. Sean confirmed Dec 18, 2026 that the design works as designed (the button arms shuffle mode; NEXT/PREV jump random while armed) and directed that work on the player stop. The player line is closed; v2.9 is the final build. [Superseded Dec 18, 2026: Sean chose the one-press design and the player line continued with v3.0; see the correction in this entry.] Correction (Sean, Dec 18, 2026, 8:48 PM ET): Sean then chose the one-press design as the design he wants - SHUFFLE jumps straight to a random song and plays it, NEXT/PREV always sequential, shuffle independent - and a v3.0 build on that design is in flight. The standing design going forward is one-press shuffle; v2.9 remains the proven mode-design build.

### Test-25: FormatText f64 rendering (Dec 19, 2026)

Game-confirmed by Sean's copy-out returns (two runs the same day). A FormatText gate with format string "{A}" fed an f64 renders the value TRIMMED: 30.0 renders as "30" and 30.25 renders as "30.25", not fixed-decimal ("30.000000"). Evidence: the stored runtime strings in the return files (Select pass-gates and latched Vars both hold "30" / "30.25"); first return PRESSED counter 78, second return (the Downloads-delivered copy) PRESSED counter 20, matching Sean's stated press counts, so the copy-outs captured true live state. This closes the last UNVERIFIED claim from the Dec 19, 2026 Gemini code peer review (final tally 19 confirmed, 6 refuted, 0 unverified) and settles the music player delay-readout format: FormatText readouts show trimmed numbers.

## Prefab Spawn velocity is spawner-local (Sean, in game, Dec 20, 2026, ~3:13-3:32 PM ET)

Sean mounted a prefab spawner on his character's shoulder, following him, to launch barrels where he looks. Feeding it a world-space aim direction scaled by 50 produced a launch direction that rotated twice as fast as he turned: facing forward it launched to his right, after turning 90 degrees right it came out slightly behind to the right, after another 90 degrees right it shot to his left. That pattern is the signature of a world-space vector being rotated a second time by the spawner's own facing, so Spawn Velocity is read in the spawner's local frame, not world space. Do not wire GetAim Direction (world space) straight into Spawn Velocity on a spawner that rides the character.

Constant-vector tests on that shoulder rig, Sean's reports:
- Spawn Velocity (0, 50, 0): barrel shoots out to the right, slightly forward. Local +Y is roughly his right, with a slight forward lean.
- Spawn Velocity (50, 0, 0): barrel comes out in front. Local +X is his forward on this rig.

So for a character-mounted spawner, "shoot where I look" starts as a constant local-forward vector, (speed, 0, 0) on Sean's rig, and the spawner turning with him supplies the yaw. The slight forward lean on +Y suggests the rig sits a few degrees off square; the offset size was not measured, and a small +Y mix into the forward vector would be the correction if the drift shows.

Still open from this session, not yet tested:
- Pitch: whether the constant (50, 0, 0) follows aim up/down, or stays flat while only yaw steers. Sean had not reported the sky/ground shots when this was filed.
- Speed scaling: Sean asked whether (100, 0, 0) launches faster than (50, 0, 0); expected yes, vector length is speed, but he had not confirmed it in game yet.
- Local +Z as up on this rig is assumed, not tested.

If pitch does not follow, the untested graft design: take the aim direction's pitch only and rebuild it in the local frame as velocity = speed * (sqrt(dx^2 + dy^2), 0, dz), where dx, dy, dz are the world aim direction components. That keeps yaw from the spawner's own turning and takes only elevation from the camera. Gate names and wiring for that chain are not verified yet; do not present it as proven.

## Game-authored file evidence (Dec 20, 2026, S1 Batch 1 specimen batch)

Source: Jim's S1 Batch 1 study of eight GalleryCache prefabs (four-in-a-row, kombi-vw, sf16-viper, piano-working, hex-color, state-dpad, 7-segment, number-display), verified item by item against the lab dissections by Bungo, Dec 20, 2026. Full verdict table: brickadia-lab/jim-competitor/S1-BATCH1-FINDINGS-VERDICTS.md. Batch totals 13,568 bricks / 8,442 components / 165 entities / 9,722 wires, all reconciled exactly.

### Coincident positions: rejection is volumetric, not center-based

Four shipped prefabs carry bricks at identical center coordinates inside one grid, in complementary shapes: four-in-a-row has 42 coincident PB_DefaultSideWedge pairs (dir=2, rot=1 red [245,2,2] against rot=3 yellow [245,204,2], all 84 carrying the file's SpotLights); number-display has 257 coincident PB_DefaultMicroWedgeInnerCorner + PB_DefaultMicroWedgeCorner pairs; kombi-vw has 252 coincident positions across 10 grids (mostly plain PB_DefaultMicroWedge pairs, some positions with 3+ bricks); sf16-viper has 2 coincident perpendicular PB_DefaultMicroWedge pairs. Rule refinement: the game blocks volumetric overlap, not shared centers. Two identical solids at one center overlap fully and both block (music player v2.5 incident); complementary wedge/corner shapes at one center occupy disjoint sub-volumes and coexist in game-saved files. Caveat: this is save/load evidence; fresh editor placement of coincident wedges is untested. Our authoring gate (position uniqueness across all grids) stays as a conservative build rule.

### Size quantization: exemption assets (specimen evidence)

Recomputed over all 13,568 bricks (full size = 2x stored; rule = full X/Y divisible by 10, full Z divisible by 4). PB_DefaultPole: 323 instances across 4 prefabs, all off-rule (corroborates the Dec 18, 2026 gauntlet settlement in open-items 49 at scale). New exemption assets: PB_AerodynamicSurface (11, sf16-viper), PB_RigidSliderJoint (2, sf16-viper), PB_Baguette (1, kombi-vw, stored [80,5,3]). All three break only the Z leg (full Z 2, 2, 6), never X/Y; across the batch, X/Y divisibility held for every non-micro asset except Pole. PB_DefaultBrick and PB_DefaultSideWedge: zero violations. Refined rule: the Z leg is asset-dependent (thin / half-plate Z forms exist); the X/Y legs are universal except Pole-class assets. The lab build gate stays strict for our own builds regardless.

### Microchip boundary pins in the wild

Both BrickComponentType_Internal_MicrochipInput and BrickComponentType_Internal_MicrochipOutput serialize both RER_Input and RER_Output ports, and both directions occur in shipped files (sf16-viper endpoints: Input.RER_Output sourced 81 wires, Input.RER_Input received 36, Output.RER_Output sourced 14, Output.RER_Input received 10). sf16-viper routes 41 REMOTE wires across MicrochipInput pins, including MicrochipInput.RER_Output -> Component_Internal_WheelEngine.bEnabled across grids (grid 302326 brick#98 to grid 302280 brick#4). At the wire layer the boundary pins behave as rerouter-style pass-throughs; pin direction is convention, not game enforcement. sf16's 10 MicrochipOutputs carry exactly one RER_Input feed each, the same shape as our authoring rule. Our boundary discipline (all I/O via labeled boundary pins, inputs along the bottom, one RER_Input feed per output) remains an authoring rule; this is evidence about game tolerance, not a reason to relax it.

### Notable specimen sightings (all verified in the dissections)

- kombi-vw: 5 Entity_Wheel_Whitewall1 for 4 wheel suspension joints; the 5th is an unmounted spare (rear, high, frozen=false). 223 Component_TextDisplay instances used as Unicode decal art.
- sf16-viper: 3 Entity_Wheel_LandingGear1; 4 BrickComponentType_Exec_PrefabSpawner references to Prefabs/Uploads/<SHA256>.brz hashes.
- 7-segment: Component_BrickPropertyChanger.Color.R / .G / .B wired as individual sub-pins (20 wires from MathMultiply outputs).
- number-display: 7-segment font decoding via packed 64-bit integer LUTs (repeated 19-digit constants, 249 BitwiseAND + 39 BitwiseShiftLeft, i64 Vars) instead of Boolean decoder trees.
- four-in-a-row: all 84 Component_SpotLights configured InnerConeAngle 80 / OuterConeAngle 1 (inner wider than outer), bUseBrickColor true.
- piano-working: 40 BrickComponentType_WireGraphPseudo_BufferSeconds at SecondsToWait 0.01 forming the per-key decay envelope of a 40-key synth.

## Game-authored file evidence (Dec 20, 2026, S1 Batch 2 specimen batch)

Source: Jim's S1 Batch 2 study of eight GalleryCache prefabs (rinziks-helicopter-controller, incom-t47-air-speeder, hot-rod-60485, 8x8-matrix-display-editor, keypad, demolition-timer, useful-logic-controllers, gundam), verified item by item against the lab dissections by Bungo, Dec 20, 2026. Full verdict table: brickadia-lab/jim-competitor/S1-BATCH2-FINDINGS-VERDICTS.md. Batch totals 5,175 bricks (4,097 procedural / 1,078 basic) / 1,526 components across 96 distinct types / 1,326 wires (1,168 LOCAL / 158 REMOTE, all REMOTE multi-grid) / 90 entities / 93 grids, all reconciled exactly.

### Size quantization: the slider family is a second X exception (specimen evidence)

Recomputed over all 374 non-micro procedural bricks in the batch. PB_ServoSliderJoint in useful-logic-controllers sits at stored [47,5,1], full [94,10,2]: a non-Pole X break. All five slider bricks in the batch (4 PB_ServoSliderJoint + 1 PB_SliderJoint) carry the thin full-Z 2 form. PB_DefaultPole: 285 instances, off-rule as before (X 238, Y 234, Z 170 violations). PB_DefaultBrick (62), PB_DefaultTile (16), PB_DefaultSmoothTile (4) and PB_DefaultWedge (2): zero violations on any axis. Refined rule after Batch 2: full X/Y divisible by 10 is universal for non-micro procedural assets except Pole-class assets and the slider joint family; the full-Z leg remains asset-dependent. Save/load evidence, not a fresh placement test; the lab build gate stays strict for our own builds regardless.

### Nulls in game-saved component data (specimen evidence)

The game's own writer emits null in saved files, in three shapes only: unset optional asset descriptors (Component_Internal_WheelEngine.AudioDescriptor null, hot-rod-60485; Component_Button.ReleaseSound null on 11 buttons, demolition-timer) and uninitialized variant wrappers (one BrickComponentType_WireGraphPseudo_BufferSeconds in useful-logic-controllers carries Input/Output/Buffered/Queued as {"$variant":"WireGraphExec","value":null}). 13 component instances, 16 null fields, nowhere else in 5,175 bricks. Our authoring rule (no null scalar component fields in our specs) is unchanged: no specimen shows a null in a plain numeric/bool/string field, and readers/verifiers must tolerate the three witnessed shapes.

### Coincident positions, Batch 2 census

23 shared coordinates, 46 bricks, all multiplicity exactly 2, all micro wedge/ramp pairs (incom-t47-air-speeder 9, useful-logic-controllers 10, gundam 4; five prefabs have none). Consistent with the Batch 1 volumetric rule; same caveat (save/load tolerance, fresh editor placement untested); our position-uniqueness authoring gate stays.

### Microchip boundary pins are optional in the wild (T-47 bypass)

incom-t47-air-speeder has 6 microchip shells and 6 microchip interior grids but ZERO MicrochipInput/MicrochipOutput components or gate bricks in the whole file. Its 25 REMOTE wires run directly between chip-internal components and external components (BufferSeconds.Output -> ProjectileSpawner.bEnabled; Seat.SittingCharacter -> InputSplitter.Character inside another grid; WheelEngine.Speed -> MathMultiply.InputB inside a chip). Combined with Batch 1 (pins are pass-throughs, direction is convention), the picture is: the game does not enforce boundary pins at all. Our boundary discipline remains an authoring rule for our chips, because the labeled inspectable boundary is the point of it.

### Half micro wedge sightings (open-items 46)

incom-t47-air-speeder grid 569 carries PB_DefaultMicroWedgeHalfInnerCornerInverted at stored [12,6,11] dir=3 rot=1 and PB_DefaultMicroWedgeHalfInnerCorner at stored [11,12,6] dir=5 rot=3: two more wild instances at stretched sizes. Placement/scale were already settled Dec 18, 2026; the mesh term of item 46 stays open and a save cannot settle it (GLB route).

### Notable specimen sightings (all verified in the dissections)

- gundam: 81 Component_Internal_Servo joints across 45 dynamic grids, 0 wires; Power 55x 5000 / 12x 2000 / 12x 1000 / 2x 7000, ActiveDamping 69x 30 / 12x 100, exactly 8 non-zero posed TargetAngle values, no angle limits.
- hot-rod-60485: dual WheelEngine RPM idiom; the sound/driving engine at DriveSpeed 500, the curve engine at DriveSpeed 103.67 with AudioDescriptor null and its DriveSpeed fed by a MathMultiply loop. All 4 wheels are entities (Offroad1 x2, Truck2 x2).
- 8x8-matrix-display-editor: 64 switches + 64 spotlights packed by 64 BitwiseShiftLeft + 64 BitwiseOR into one MicrochipOutput labeled "64Bit Integer".
- keypad: BrickComponentType_WireGraphPseudo_Timer still serialized in a Jun/Sep 2026 save (2 instances); 17 MicrochipInput / 4 MicrochipOutput.
- demolition-timer (Dec 13, 2026, newest in batch): 14 MicrochipInput / 12 MicrochipOutput, 49 Component_TextDisplay.
- useful-logic-controllers: Component_Internal_ServoSlider Power 3901908931500310500 (an extreme outlier value saved without complaint); 42 Component_Interact circuit labels.
- rinziks-helicopter-controller: 53 Component_Interact README/tuning labels; a 4-wire REMOTE umbilical into the controller grid.
- incom-t47-air-speeder: 16 external asset references (5 fonts, Projectile_PulseRifle, WheelEngineAudio_Bomber, 7 one-shot + 2 looping audio).

## Game-authored file evidence (Dec 20, 2026, S1 Batch 3 specimen batch)

Source: Jim's S1 Batch 3 study of eight GalleryCache prefabs (piano-grand, aeroshuttle, blueren-camera, physics-stunt-plane, true-for-loop, setable-wall-clock, yogurt-mount, rotozeppelin), verified item by item against the lab dissections by Bungo, Dec 20, 2026. Full verdict table: brickadia-lab/jim-competitor/S1-BATCH3-FINDINGS-VERDICTS.md. Batch totals 11,616 bricks (10,820 procedural / 796 basic; 10,438 micro / 382 non-micro procedural) / 1,118 components across 96 distinct types / 818 wires (670 LOCAL / 148 REMOTE, all REMOTE cross-grid) / 190 entities / 196 grids, all reconciled exactly.

### Nulls in game-saved component data: a fourth shape, the whole-record null (specimen evidence)

yogurt-mount carries 2 Component_Internal_Socket records (grid 9, bricks #3/#4, on B_Joint_Socket_Micro) with struct=null and data=null: the component has a type but no struct and no data at all. The null is in the game's own data — the file's ComponentDataStructNames table carries the literal entry 'None' at the Socket's index. This is a fourth null shape, distinct from the three Batch 2 shapes (nulls inside a present struct: descriptor fields, variant-wrapper .value leaves). Batch 3 null census: 106 instances / 208 fields, all in two files — piano-grand's 102 sound-descriptor nulls (Component_Touch BeginTouchSound + EndTouchSound on all 51; Component_Button PressSound + ReleaseSound on all 51; the Batch 2 descriptor shape at scale) and yogurt-mount's 4 (Button ReleaseSound, WheelEngine AudioDescriptor, the 2 Socket records). Zero entity nulls. Readers/verifiers must tolerate the whole-record shape; our authoring rule is unchanged (no null plain scalars anywhere in three batches, and we emit none).

### Size quantization: Batch 3 sweep, no new X/Y exception (specimen evidence)

Recomputed over all 382 non-micro procedural bricks in the batch. Full X/Y % 10: 39 violators, 100% PB_DefaultPole (rotozeppelin 35, setable-wall-clock 3, yogurt-mount 1); no new X/Y exception class, the Batch 2 refined rule stands. Full Z % 4: 44 violators in 3 classes — PB_DefaultPole 26, PB_AerodynamicSurface 12 (rotozeppelin, stored [20,40,1], the Batch 1 Z-only class), PB_MotorSliderJoint 6 (physics-stunt-plane, stored [15,5,1], full [30,10,2], X/Y clean): a new asset name on the Z leg, in the slider family's established thin full-Z 2 form. Jim's half-extent caution verified exactly: testing raw stored values would falsely flag 278 bricks on X/Y and 281 on Z. Save/load evidence as before; the lab build gate stays strict.

### Coincident positions, Batch 3 census

624 shared (grid, position) groups, 1,262 bricks (yogurt-mount 3 groups / 6 bricks; rotozeppelin 621 / 1,256 with multiplicity {2: 607, 3: 14}; the other six prefabs zero). The roto population is micro wedge/ramp pairs (520x MicroRamp/MicroRamp leading), 610 of 621 groups inside the single main hull grid 14368 — not bearing or seat stacks (those are components on bricks and create no position coincidences). Decisive orientation check: zero of the 624 groups have all bricks at identical (dir, rot); every group mixes orientations and occupies complementary sub-volumes. The Batch 1 volumetric rule survives its largest test: 1,256 coincident bricks in one file, no fully overlapping pair. Same caveat (save/load tolerance, fresh editor placement untested); our position-uniqueness authoring gate stays.

### Microchip boundary pins: the mixed bypass, and a second total bypass (specimen evidence)

setable-wall-clock is a second T-47-pattern total bypass: its chip interior (grid 3512) has zero MicrochipInput/MicrochipOutput components anywhere in the file, and all 3 REMOTE wires run from interior Rerouters straight to grid-1 TextDisplay.Rotation. blueren-camera is a new form, a MIXED chip: grid 16786 has pins (2 MicrochipInput, 3 MicrochipOutput) and uses them (2 REMOTE out via MicrochipInput.RER_Output, 3 REMOTE in via MicrochipOutput.RER_Input), yet 2 REMOTE wires bypass the pins and land directly on the interior SetRotation gate (ReadBrickGrid.BrickGrid -> SetRotation.Entity; InputSplitter.bPressedLeftMouse -> SetRotation.Exec): pins for the data signals, bypass for one gate's exec trigger and entity reference. Controls: aeroshuttle's chip is clean (13/13 REMOTE wires touching grid 1825 pass through pins); true-for-loop is fully self-contained (0 REMOTE). The Batch 1+2 settlement stands (the game does not enforce boundary pins); our labeled-boundary authoring discipline is unchanged.

### PrefabSpawn / spawner usage: zero in Batch 3 (specimen evidence)

Case-insensitive scan of all eight dissections: Exec_PrefabSpawner 0 hits, Prefabs/Uploads 0 hits. "PrefabSpawn" occurs only as the two empty GlobalData schema arrays (PrefabSpawnInstanceIndices / PrefabSpawnInstanceParentIndices, both empty) in the four files whose GlobalData carries them. The only live spawner specimen in 24 GalleryCache prefabs remains sf16-viper (Batch 1): BrickComponentType_Exec_PrefabSpawner components on B_1x1_Gate_Exec_PrefabSpawner bricks carrying 4 distinct Prefabs/Uploads/<SHA256>.brz references in their data.

### Notable specimen sightings (all verified in the dissections)

- piano-grand: a working piano mechanism — 51 Component_Touch + 51 Component_Button keys feeding 66 LogicalOR, 37 BufferSeconds, 37 MathBlend and 37 Component_Internal_Servo across 37 dynamic key grids; 36 AudioEmitter.
- physics-stunt-plane: scripted physics with no aero controller — 6 lanes each of TeleportDestination, Exec_Entity_Teleport, Exec_Entity_SetVelocity, ReadBrickGrid and Component_Internal_MotorSlider.
- blueren-camera: a camera teleport rig — 2 TeleportDestination / 2 Entity_Teleport / 2 ReadBrickGrid / 2 GetLocationRotation / 1 SetRotation / 1 Clock around a seat and input splitter, plus the mixed-bypass chip above.
- true-for-loop: a self-contained for-loop chip — 5 labeled inputs (Restart, Start, End, Step, Inclusive), 3 outputs, 22 Rerouters, 5 Select, 4 Convert, 1 BufferTicks.
- setable-wall-clock: 34 Component_TextDisplay driven by a GetUnixEpoch / FormatDate / String_ParseInt time circuit inside the bypass chip.
- rotozeppelin: 114 Component_Internal_RigidBearing and 55 Component_Internal_Seat across 127 grids; micro-wedge census at roto-only scope (Jim's figures were batch-wide): TriangleCorner 484, MicroWedge 371, OuterCorner 270, WedgeCorner 198, HalfOuterCorner 84, HalfInnerCorner 35, HalfInnerCornerInverted 35, InnerCorner 16. Sightings only; open-items 46's mesh term is untouched.
- aeroshuttle: 5 Component_Internal_Thruster flight rig (8 in the batch with rotozeppelin's 3) behind the batch's one fully disciplined microchip.

## Game-authored file evidence (Dec 20, 2026, S1 Batch 4 specimen batch)

Source: Jim's S1 Batch 4 study of eight GalleryCache prefabs (musical-chair, holo-tps-counter, rng-lcg-min-max, forklift, banishment-gun, hl2-mudskipper-airboat, functional-horse, jvs-sliding-door), verified item by item against the lab dissections by Bungo, Dec 20, 2026. Full verdict table: brickadia-lab/jim-competitor/S1-BATCH4-FINDINGS-VERDICTS.md. Batch totals 2,886 bricks (2,468 procedural / 418 basic) / 663 components across 66 distinct types / 651 wires (598 LOCAL / 53 REMOTE, all REMOTE cross-grid, 0 true multi-fan-in violations) / 49 entities / 53 grids, all reconciled exactly.

### WireGraph integer math is true 64-bit: the $bigint serialization (specimen evidence)

rng-lcg-min-max (PhilXD, CL12960) implements the glibc/POSIX 31-bit LCG (state = state x 1103515245 + 12345 mod 2147483648) entirely in i64 wire math. The save's resting values freeze the computation mid-stream and close arithmetically to the digit: seed Var 45289890 x 1103515245 = 49,978,084,059,373,050 (the resting InputA of the following MathAdd), + 12345 = 49,978,084,059,385,395 (the resting InputA of the MathModulo against 2^31). Both values exceed the JS safe-integer limit (2^53 - 1 = 9007199254740991) and serialize wrapped as {"$variant":"i64","value":{"$bigint":"<decimal string>"}}; in-range i64 values in the same file serialize as plain numbers. Any tooling that routes wire values through a JS Number silently loses the low digits of such state. Lab tooling disposition: the viewer's parser and writer are exact (values.js keeps out-of-range i64 as BigInt, world.js stringifies at the JSON boundary, brz-writer writes via BigInt); the SIM layer rounds (sim.js converts i64 via Number), recorded as a sim limitation in brz-viewer-dev/SIMULATION.md. Range scaling in the same chip: MathModuloFloored by (Max + 1) - Min, then add Min (Min 5 / Max 10 as labeled Interact vars).

### WeightBrick sentinel: MassSize of INT32_MIN + 1 means unset (specimen evidence)

functional-horse's Component_Internal_WeightBrick (grid 1 brick#2) stores Mass=1, MassOffset {0,0,0}, and MassSize {X:-2147483647, Y:-2147483647, Z:-2147483647} — INT32_MIN + 1 on all three axes. No real mass size can be negative; this is a sentinel / unset marker, not a dimension. Readers must treat a MassSize axis of -2147483647 as "no explicit mass size stored" and never as geometry. The normal form is in the same batch: forklift's WeightBrick carries Mass=300 with MassOffset {0,-8,-5}.

### Passive hinges from unpowered servos (specimen evidence)

functional-horse's knee/hock joints (brick#13 in grids 11695 and 11697) are Component_Internal_Servo records with Power=0, ActiveDamping=0, Damping=0, bLimitAngle=true, LimitAngle=90 (TargetAngle=85): an unpowered, undamped servo is a free-swinging hinge with end stops. The same file steers without steering: all 4 Component_Internal_Joint_Wheel records carry bSteerEnabled=false, there are 0 Entity_Wheel_* entities, and turning/jumping are done in wires via Exec_Entity_AddLocationRotation (Yaw=-1) and Exec_Entity_AddVelocity (Z=365) on the grids.

### Nulls in game-saved component data: Batch 4 census

Zero whole-record nulls in the batch. Exactly 5 instances / 7 in-struct null fields, all audio descriptors: forklift grid 360 brick#16 Component_Button "Horn" (PressSound + ReleaseSound), banishment-gun grid 1 brick#8 Component_Touch (BeginTouchSound + EndTouchSound), functional-horse grid 1 brick#25 Component_Internal_WheelEngine (AudioDescriptor), functional-horse grid 11698 brick#61 Component_Button "Pet" (ReleaseSound) and brick#82 Component_Button "" (ReleaseSound). The Batch 2/3 picture holds: nulls live only in optional descriptor fields (and the Batch 3 whole-record Socket shape); no plain scalar nulls in four batches. Our authoring rule is unchanged.

### Size quantization: Batch 4 sweep, no new exception class

Recomputed over all 92 non-micro procedural bricks in the batch (full = 2x stored). Full X % 10: 85 violators — 82 PB_DefaultPole plus 3 PB_ServoSliderJoint (forklift, full X 32 / 78 / 78; the slider family's X leg, first attested in Batch 2, re-attested here). Full Y % 10: 82 violators, 100% PB_DefaultPole. Full Z % 4: 47 violators — 41 PB_DefaultPole plus 6 slider-family (3 ServoSliderJoint, 2 RigidSliderJoint, 1 MotorSliderJoint, all at thin full Z 2). No violator outside the Pole class and the slider joint family on any axis; the Batch 2 refined rule stands unchanged. Save/load evidence as before; the lab build gate stays strict.

### Coincident positions, Batch 4 census

35 shared (grid, position) groups, 70 bricks, all multiplicity 2: jvs-sliding-door 29 (PB_DefaultMicroRamp pairs), functional-horse 5 (MicroRamp pairs), banishment-gun 1 (PB_DefaultMicroWedge pair, dir 0, rot 1 vs 3), the other five prefabs zero. Zero of the 35 groups share identical (dir, rot); every pair is complementary. The Batch 1 volumetric rule holds for a fourth batch. Same caveat (save/load tolerance, fresh editor placement untested); our position-uniqueness authoring gate stays.

### Prefab JSON / GlobalData shapes, Batch 4

Key sets recomputed for all 8: shape 1 (8,9) forklift and hl2-mudskipper-airboat; shape 2 (4,9) holo-tps-counter, rng-lcg-min-max, banishment-gun, functional-horse; shape 3 GD-10 (6,10) musical-chair; shape 3 GD-12 (6,12) jvs-sliding-door. Thirty-two prefabs across four batches fit shapes 1-3 with the GD 10/12 sub-split inside shape 3; no fourth shape. The PrefabSpawn arrays remain schema presence only (jvs-sliding-door's are zero-length; sf16-viper from Batch 1 is still the only live Exec_PrefabSpawner specimen).

### Notable specimen sightings, Batch 4

- banishment-gun: a player-banishment weapon — Exec_Entity_SetLocation with Entity wired from Component_Touch.Character and Vector {1000000, 1000000, 1000000}, Exec gated by LogicalAND of an EdgeDetector pulse and Touch.bTouching.
- jvs-sliding-door vs the JVS manhole cover (same JVS family, two architectures): both use InterpMode 2 joints, bearing SmoothTime 0.25, and percentage slider positions; the manhole's joints are the INTERACTIVE variants with built-in bAutoClose / AutoCloseTime=3 and slider SmoothTime 0.25, while the door's are plain RigidSlider (SmoothTime 0.4) / RigidBearing components driven by a collapsed microchip, with a NAND window detector (CompareLess 0.05 / CompareGreater 0.95 / LogicalNAND, inverted for the in-motion loop) for travel sound, a brake burst at the stops, and a 3.5 s auto-close implemented in wire logic (BufferSeconds).
- holo-tps-counter: 9 dynamic digit grids (grids 32-40) held rigid by 9 servos at Power=750000, ActiveDamping=75, TargetAngle=0, lit by 176 Component_BrickPropertyChanger records; BufferTicks {TicksToWait:0} counts into a Var that BufferSeconds {SecondsToWait:1} snapshots each second. The author's Bundle description documents the +/-1 TPS buffer bug and its fix (reading 1 low: delete and undo the TICK buffer; 1 high: delete and undo the SECONDS buffer).
- musical-chair: a collapsed microchip (grid 512110) with 130 Component_Internal_Rerouter nodes, 3 labeled inputs (Player, Brick Grid, Seat Occupied) and 5 outputs (Volume, Playing Note, Base Octave, Pitch, Exec Out); a BufferSeconds loop at 0.016777 s (about 60 Hz) polls Seat.bIsOccupied through the chip's input pin, and MathPow {Input:2, Exponent:-0.75} feeds AudioEmitter.PitchMultiplier (resting 0.5946035385131836 = 2^-0.75), a 12-TET pitch chain.
- forklift: 5 MathBlend gates interpolating the mast/drive curves, and 4 Entity_Wheel_Offroad2 at asymmetric Scale 0.5 (2x) / 0.69 (2x), FrictionMode=1.
- hl2-mudskipper-airboat: a watercraft with 0 wheel joints and 0 wheel entities — fan drive from 1 Component_Internal_Motor, rudders from 2 servos, and a Component_Internal_WheelEngine carried strictly for CustomMass=500 / CustomMassVerticalOffset=-0.5 ballast and engine audio.

## Game-authored file evidence (Dec 20, 2026, S1 Batch 5 specimen batch)

Source: Jim's S1 Batch 5 study of eight GalleryCache prefabs (simple-walker-mech, rinziks-plane-controller, crawler, thingamabob, simple-signed-number-display, hsv-to-rgb, cosine-function, 9x11-16-segment-display), verified item by item against the lab dissections by Bungo, Dec 20, 2026. Full verdict table: brickadia-lab/jim-competitor/S1-BATCH5-FINDINGS-VERDICTS.md. Batch totals 2,689 bricks (1,784 procedural / 905 basic by the files' own registries; Jim's prefix count reads 1,780 / 909 because it files thingamabob's 4 BP_RoundPlate bricks as basic) / 914 components across 53 distinct types / 844 wires (801 LOCAL / 43 REMOTE, 26 multi-grid / 17 same-grid cross-chunk, all 17 in rinziks-plane-controller) / 67 entities / 56 grids, all reconciled exactly apart from that one split convention. Cumulative sweep: 40 GalleryCache prefabs across five batches.

### Bigint font masks: the $bigint rule on a second component family (specimen evidence)

9x11-16-segment-display decodes its glyphs with 16 BitwiseAND gates whose InputB constants are hardcoded 60-bit segment-font masks, AND-ed against a one-hot 1 << (idx mod 60) (MathModuloFloored by 60, one BitwiseShiftLeft with InputA 1). The serialization split is exactly at the JS safe-integer limit: the 9 masks over 2^53 - 1 (54 to 60 bits, largest 881636527321655298) serialize as {"$bigint": "<decimal string>"}; the 7 at or under the limit (33 to 53 bits, including two 53-bit values under the limit) serialize as plain integers. This is the Batch 4 $bigint rule on a second family: Batch 4's LCG carried arithmetic state at full width, these are static font tables, and the values sit at the top level of the IntInt_Int struct rather than inside a $variant wrapper. Parser/writer paths stay exact. Sim consequence: the sim has no Bitwise gate case at all today, so these masks are never evaluated by it; if bitwise gates are ever modeled through the sim's Number conversion path, the masks corrupt silently (measured: 593405893471905794 rounds to 593405893471905792, off by 2), so a future bitwise model must route through BigInt. Recorded in brz-viewer-dev/SIMULATION.md.

### Prefab JSON / GlobalData shapes, Batch 5: 40-prefab accounting closes

Key sets recomputed for all 8: shape 1 (8,9) cosine-function; shape 2 (4,9) 9x11-16-segment-display, simple-signed-number-display, hsv-to-rgb, rinziks-plane-controller; shape 3 GD-10 (6,10) crawler and simple-walker-mech; shape 3 GD-12 (6,12) thingamabob. Cumulative across all five batches: (8,9) 6, (4,9) 17, (6,10) 5, (6,12) 12 — 40 prefabs, shapes 1-3 only, the GD 10/12 sub-split inside shape 3 holds, no fifth pair. The PrefabSpawn arrays remain zero-length schema presence (thingamabob's included); sf16-viper from Batch 1 is still the only live Exec_PrefabSpawner specimen.

### Size quantization: Batch 5 sweep, no new X/Y exception class

Recomputed over all 228 non-micro procedural bricks in the batch (full = 2x stored). Full X/Y % 10: 78 violators, all in crawler — PB_DefaultPole 77 plus PB_ServoSliderJoint 1 (stored [8,5,1], full [16,10,2]; the slider family's X leg again). Full Z % 4: 84 violators — crawler PB_DefaultPole 64 and PB_ServoSliderJoint 4 (thin full Z 2), plus thingamabob PB_AerodynamicSurface 16, every one stored (10,60,1), full (20,120,2): the Batch 1 Z-only class at a new stored size. No violator outside the Pole class and the slider joint family on X/Y; the Batch 2 refined rule stands unchanged across 40 prefabs. Save/load evidence as before; the lab build gate stays strict.

### BP_RoundPlate: a legacy BP_ plate family in the game's own registry (specimen evidence)

thingamabob files BP_RoundPlate inside ProceduralBrickAssetNames and places 4 bricks (stored [20,20,2] and [10,10,2]). The asset is in the lab's brdb asset-registry catalog (bricks.json) as BP_ROUND_PLATE = "BP_RoundPlate", one of exactly four BP_-prefixed registry values (BP_LatticeThin, BP_RoundPlate, BP_SpikePlate, BP_SquarePlate): a small legacy plate family in the base game's own registry, not a mod asset on any available evidence. The catalog checker classifies it KNOWN (597-asset universe), not placeable in the Brick App catalog; it has no brick_sizes.json entry and does not appear in the 455-entry in-game catalog. First witnessed placement in a GalleryCache save; the registry had it all along.

### Nulls in game-saved component data: Batch 5 census

Zero whole-record nulls (the Batch 3 Socket shape does not recur). Exactly 7 instances / 7 in-struct null fields: crawler's Component_Internal_WheelEngine AudioDescriptor, and hsv-to-rgb's Component_Interact InteractSound on all 6 labeled input/rerouter bricks. Five batches in, nulls live only in optional descriptor/sound fields; no plain scalar nulls. Our authoring rule is unchanged.

### Coincident positions, Batch 5 census

7 shared (grid, position) groups, 14 bricks, all multiplicity 2: rinziks-plane-controller 4 (grid 4 micro wedge/corner pairs), crawler 3 (grid 1 PB_DefaultMicroRamp pairs), the other six prefabs zero. Zero of the 7 groups share identical (dir, rot) — crawler's pairs share rot and differ in dir, the rest differ in both. The Batch 1 volumetric rule holds for a fifth batch. Same caveat (save/load tolerance, fresh editor placement untested); our position-uniqueness authoring gate stays.

### Crawler joints: component records only, and what that proves (specimen evidence)

crawler carries 48 joint brick component records (32 Joint_Wheel, 7 Bearing, 4 Servo, 4 ServoSlider at Power/Damping 100000000, 1 Motor) plus 2 WheelEngine, 4 Entity_Wheel_Offroad1 wheel entities, and ZERO separate joint link records — the string "JointLink" does not occur in the file. Stated precisely: a game-saved vehicle whose joints each live inside a single grid serializes its joint mechanics entirely as brick component records. Separate link records are our authoring path's construct (brz-tool add_joint; open-items 50 proved an authored motor driving a separate rotor entity needs one), and the JVS manhole cover shows the game's own Link-port wires chaining interactive joint bricks across grids. The consistent reading: link records/wires appear where a joint binds two grids or a brick to a separate entity; a joint contained in one grid needs none. Crawler does not prove the game never writes link records; it proves they are not a per-joint constant. Our authored-build link rule stays.

### Output-only microchip: the boundary-pattern series completes (specimen evidence)

simple-walker-mech's chip (interior grid 85) has 0 MicrochipInput components/bricks and 6 MicrochipOutput: outputs leave through the pins, inputs arrive as direct cross-grid REMOTE wires (all 8 of the file's REMOTE wires are multi-grid). The five-batch series now witnesses every pin-style combination: full pins passing both directions (Batch 1 sf16-viper), total bypass (Batch 2 T-47, Batch 3 setable-wall-clock), mixed pins-plus-bypass (Batch 3 blueren-camera), and output-only (Batch 5 walker). The game enforces none of it; our labeled-boundary authoring discipline is unchanged.

### Notable specimen sightings, Batch 5

- simple-walker-mech: a gyroscope-bank mech — 13 Component_Internal_Gyroscope records (12 at Strength 100, 1 at 25) stabilizing 9 servos (hip class at Power 3000); the grid-85 chip runs the walk cycle (BufferSeconds 0.01 / 0.8 / 1.0 / 0.01, LogicalNOT/AND alternation, MathMultiply/Add angle sums) and yaw via CompareEqual into AddLocationRotation Yaw -5 / +5.
- rinziks-plane-controller: Rinzik's board pattern again (Batch 2 helicopter controller): a documentation-labeled controller board (23 Component_Interact labels, "based on Mose's design") on grid 1 and the aircraft on grid 4, bridged by 3 multi-grid REMOTE wires, no microchip wrapper; 59 MathMultiply / 28 MathAdd of inline orientation math driving SetVelocity x2 and SetRotation x3.
- simple-signed-number-display: the signed sibling of Batch 1's unsigned display — CompareLess(input, 0) selects MathBlend(1, -1) for absolute value and gates the minus segment through BitwiseShiftLeft, ahead of 35 BitwiseAND glyph decoders and 157 Rerouters.
- hsv-to-rgb: textbook modular HSV to RGB in 37 bricks — H/60, three phase offsets mod 6 (MathModuloFloored), S/255 scaling, written straight into Component_BrickPropertyChanger.Color R/G/B driving a SpotLight.
- cosine-function: a pure 10th-degree Maclaurin cosine — range reduction mod 2pi and mod pi with the stored constants (6.283185005187988, 3.1415929794311523), sign from CompareLess(r2, pi), denominators 2 / 24 / 720 / 40320 / 3628800; independent reconstruction puts the max error on [0, 2pi) at about 1.8e-03.
- thingamabob: a near-pure mechanism (13 RigidBearing, 10 Motor, 32 AerodynamicSurfaceVertical) whose only wires (18) run a velocity-to-pitch synth: mean velocity component divided by a Var toggling +60 / -60 into an AudioEmitter PitchMultiplier on a Basic Sine.

## Game-authored file evidence (Dec 20, 2026, S1 Batch 6 specimen batch)

Source: Jim's S1 Batch 6 study of eight GalleryCache prefabs (high-precision-tps-meter, plane-controller, halo-elephant, big-offroad-car, tps-display-terminal, compact-24x7-dot-matrix-display, subaru-legacy, m12-warthog), verified item by item against the lab dissections by Bungo, Dec 20, 2026. Full verdict table: brickadia-lab/jim-competitor/S1-BATCH6-FINDINGS-VERDICTS.md. Batch totals 17,502 bricks (16,674 procedural / 828 basic by the files' own registries, BP_RoundPlate included as procedural in halo-elephant and m12-warthog) / 1,235 components / 952 wires (848 LOCAL / 104 REMOTE, 0 same-grid, all 104 cross-grid) / 116 entities / 95 grids, every figure reconciled exactly, 0 true multi-fan-in violations. Cumulative sweep: 48 GalleryCache prefabs across six batches.

### A full-width 64-bit LCG in wire math: the $bigint series, third sighting (specimen evidence)

tps-display-terminal runs a complete 64-bit linear congruential generator in i64 wire gates with the classic constants: MathMultiply brick #219 computes state x multiplier (3643244002322875396 x 2862933555777941757), MathAdd brick #232 adds the increment 3037000493, and the Var (#263) and Var_Set (#266) both rest at the successor state. The chain closes arithmetically to the digit under mod 2^64, recomputed independently: the product wraps to 6544773523623229428 (the MathAdd's resting InputA) and the sum to 6544773526660229921 (both resting Var values); the result fits in positive signed i64. A BitwiseAND (#239) masks the state against 15 for digit extraction. The series across three batches: Batch 4's rng-lcg-min-max ran the glibc 31-bit LCG at full i64 width, Batch 5's 9x11 display carried static $bigint font masks to 60 bits, and Batch 6 iterates a true 2^64 recurrence. Wild authors do real 64-bit integer arithmetic in wire graphs, and the $bigint serialization past the JS safe-integer limit is lossless in every sighting. Sim consequence (already recorded in brz-viewer-dev/SIMULATION.md, now covering an iterative case): the Brick App sim's Number conversion of i64 would corrupt this generator's state on the first step; any sim modeling of i64 gates must route through BigInt. Parser and writer paths stay exact. Companion datum: high-precision-tps-meter in the same batch does all its math in f64 and 32-bit Int variants with 0 $bigint literals — the wide-integer technique is deliberate where it appears, not a save artifact.

### The unwired dot matrix: a static SpotLight projection, not a display (specimen evidence)

compact-24x7-dot-matrix-display (author Ranthos; the bundle name itself reads "Compact 24x7 dot matrix display (NOT WIRED)" and the description says the author will not wire it "until microchips are implemented") carries 168 Component_SpotLight records on invisible 1x1x1 micro-wedge hosts (96 on the static grid 1, 72 on the bearing-mounted dynamic grid 105604; the only other components are 2 Component_Internal_Bearing) and 0 wires. Every light is permanently bEnabled true with Brightness 0.5, Radius 10, bCastShadows false, bUseBrickColor true, OuterConeAngle 1, and InnerConeAngle strictly greater than outer (4.8 on 144, 2.8 on 24) — the cone-angle inversion first noted in Batch 1's four-in-a-row, here used as the pixel-forming trick. Ten distinct Rotation vectors (counts 24 x6, 6 x4) fan the cones out of 30 coincident host positions (24 groups of 6 + 6 groups of 4, 0 sharing (dir, rot)). Judgment from the file: this is a fixed projection, not a changeable display. No wire, gate, or component in the file can alter any light's state; the picture is whatever the 168 fixed cones draw, in the single host-brick color [156,2,3] (the component Color field is white, overridden by bUseBrickColor). The prefab holds no projection surface; Radius 10 makes the cones short, so legibility depends on a surface placed in the world. An optical display with the driver electronics simply absent — the author says as much.

### Prefab JSON / GlobalData shapes, Batch 6: 48-prefab accounting

Key sets recomputed for all 8: shape 1 (8,9) plane-controller (worldRootTransform present, empty gameVersion); shape 2 (4,9) high-precision-tps-meter, tps-display-terminal, compact-24x7-dot-matrix-display, halo-elephant, subaru-legacy, big-offroad-car; shape 3 GD-12 (6,12) m12-warthog. Cumulative across all six batches: (8,9) 7, (4,9) 23, (6,10) 5, (6,12) 13 — 48 prefabs, shapes 1-3 only, the GD 10/12 sub-split inside shape 3 holds, no fifth pair, and the PrefabSpawn arrays are still zero-length everywhere (sf16-viper remains the only live Exec_PrefabSpawner specimen). Note: Jim's Batch 6 document renumbers the shapes (his "Shape 1" is standing shape 2, his "Shape 2" is shape 3 GD-12, his "Shape 3" is shape 1); the (keys, keys) pairs in his document are all correct, only his labels are permuted, the same slip as Batch 3's era renumbering.

### Size quantization: Batch 6 sweep, no new exception class

Recomputed over all 591 non-micro procedural bricks in the batch (full = 2x stored). Full X/Y % 10: 394 violators, 100% PB_DefaultPole (tps-display-terminal 13 of 13 poles, halo-elephant 189 of 190, m12-warthog 47 of 47, subaru-legacy 145 of 145). Full Z % 4: 295 PB_DefaultPole plus 16 PB_ServoSliderJoint (big-offroad-car, all stored [10,5,1], full [20,10,2]) — the slider joint family's established thin-Z form, already in the exemption record since Batch 2. No violator outside the Pole class on X/Y and none outside Pole plus the slider family on Z; the Batch 2 refined rule stands unchanged across 48 prefabs. Save/load evidence as before; the lab build gate stays strict.

### Nulls in game-saved component data: Batch 6 census

Zero whole-record nulls (the Batch 3 Socket shape does not recur). Exactly 7 instances / 10 in-struct null fields, all optional descriptor/sound fields: halo-elephant's Component_BotSpawn (BotWeapon), Component_Button (PressSound + ReleaseSound) and Component_Touch (BeginTouchSound + EndTouchSound); m12-warthog's two Component_Button sound fields (2 + 1), Component_ItemSpawn (ProjectileOverride) and Component_ProjectileSpawner (FireSound). Six batches in, nulls live only in optional descriptor/sound fields; no plain scalar nulls. Also: 0 occurrences of the INT32_MIN + 1 WeightBrick sentinel (-2147483647) anywhere in the batch. Our authoring rule is unchanged.

### Coincident positions, Batch 6 census

66 shared (grid, position) groups, 240 bricks: compact-24x7-dot-matrix-display 30 groups / 168 bricks (the spotlight stacks above), plane-controller 6 / 12, halo-elephant 12 / 24, m12-warthog 12 / 24, subaru-legacy 4 / 8, tps-display-terminal 2 / 4, the other two prefabs zero. Zero of the 66 groups share identical (dir, rot). The Batch 1 volumetric rule holds for a sixth batch. Same caveat (save/load tolerance, fresh editor placement untested); our position-uniqueness authoring gate stays.

### No-pin microchips at multi-chip scale: m12-warthog (specimen evidence)

m12-warthog carries 2 Component_Internal_Microchip records (interior grids 45399 and 45400, 22 and 15 bricks) with ZERO MicrochipInput or MicrochipOutput bricks inside either grid; 32 of the file's 34 REMOTE wires touch one of the two chip grids, crossing the chip walls directly. The boundary-pattern series: full pins passing both directions (Batch 1 sf16-viper), total bypass (Batch 2 T-47, Batch 3 setable-wall-clock), mixed pins-plus-bypass (Batch 3 blueren-camera), output-only (Batch 5 simple-walker-mech), and now total bypass again at multi-chip scale — the first specimen with two chips in one prefab, both pinless. Every pin-style combination was already witnessed by Batch 5; Batch 6 extends "none" from one chip to two. The game enforces none of it; our labeled-boundary authoring discipline is unchanged. No other Batch 6 prefab contains a microchip.

### Notable specimen sightings, Batch 6

- high-precision-tps-meter: measures tick delta from two Component_Internal_Motor records (Speed 30, Power 99999997952, Damping 100000) whose CurrentAngle values are differenced across a BufferTicks delay (resting Input 0.7859711647033691, Output 0.7692355811595917; dt 0.016735583543777466 s), giving TPS = 59.75292091752693 stored verbatim in the downstream MathDivide records, digits 5/9/7/5 extracted into a display decoder of 160 Rerouters (67.5% of its 237 components), 35 BitwiseAND and 8 BitwiseShiftLeft. All math f64 / 32-bit Int.
- plane-controller: a non-Rinzik flight controller as a single static grid (264 bricks, 0 entities, no microchips, no joints) — 90 Rerouters and inline orientation math (36 MathMultiply, 12 MathSubtract, 9 MathBlend) reaching the world through exactly 1 Entity_SetRotation and 1 Entity_AddLocationRotation. Contrast with both Rinzik controllers (Batches 2 and 5): multi-grid wrapper-free logic boards bridged by REMOTE wires to a vehicle grid; the Rinzik boards carry no aerodynamic-surface or servo components either — the difference is topology (board + vehicle grids vs one board and entity exec gates), not mechanism type.
- halo-elephant: the largest wired vehicle in the sweep (13,935 bricks, 19 grids, 34 entities: 18 DynamicBrickGrid, 12 Entity_Wheel_Offroad1, 4 Entity_Wheel_Offroad2). Seat #12088 .PlayerInput feeds WheelEngine #12096, whose Control_DriveAndSteer fans out to the 16 Component_Internal_Joint_Wheel records matching the 16 wheel entities; also 12 Motor, 4 Servo, 3 WheelEngine, 9 Seat.
- subaru-legacy: the most complete wired road car in the batch — 18 Component_Switch and 15 Component_Internal_Servo running doors/hood/trunk/steering/lights linkages, 12 MathBlend, 17 Rerouter, 4 BufferSeconds (blinkers), 1 WheelEngine across 16 grids.
- big-offroad-car: an articulated multi-link suspension held together by 43 grids (42 of them dynamic sub-grids) and 60 joint component records (40 Bearing, 16 ServoSlider, 4 Joint_Wheel) with ZERO separate joint link records — the crawler pattern again — and a complete drive path in just 7 wires: Seat and WheelEngine through two Rerouters on grid 1, then 4 REMOTE wires to the Joint_Wheels on grids 291 and 292.
- m12-warthog: beyond the pinless chips, 4 Component_Internal_Joint_Wheel_Suspension records (DriveSpeed 100, DrivePower 20, bSteerEnabled true) fed by one WheelEngine's Control_DriveAndSteer fan-out, binding the 4 Entity_Wheel_Offroad1 wheels; all joints are Component_Internal_* records, zero separate joint link records.

## Game-authored file evidence (Dec 20, 2026, S1 Batch 7 specimen batch)

Source: Jim's S1 Batch 7 study of eight GalleryCache prefabs (sa-9-kestrel, fa-18c-hornet, wire-display-tps-counter, micro-tps-display, tps-display-advanced, digital-number-display, boombox-radio, 1995-jeep-cherokee-xj), verified item by item against the lab dissections by Bungo, Dec 20, 2026. Full verdict table: brickadia-lab/jim-competitor/S1-BATCH7-FINDINGS-VERDICTS.md. Batch totals 12,589 bricks (12,087 procedural / 502 basic by the files' own registries) / 656 components / 707 wires (691 LOCAL / 16 REMOTE, 0 same-grid, all 16 cross-grid) / 53 entities / 55 grids, every figure reconciled exactly, 0 true multi-fan-in violations. Cumulative sweep: 56 GalleryCache prefabs across seven batches.

### Prefab JSON / GlobalData shapes, Batch 7: a fifth pair, (9,9)

Key sets recomputed for all 8: shape 1 (8,9) micro-tps-display; shape 2 (4,9) sa-9-kestrel, wire-display-tps-counter, digital-number-display, boombox-radio, 1995-jeep-cherokee-xj; shape 3 GD-10 (6,10) tps-display-advanced. fa-18c-hornet carries a new pair: PrefabKeys 9 (shape 1's eight plus globalGridPersistentId: 152) against the standard 9 GlobalData keys. The string globalGridPersistentId occurs in exactly one of all 56 gallery dissections — the hornet — so no earlier-batch file was missed. Cumulative across all seven batches: (8,9) 8, (4,9) 28, (6,10) 6, (6,12) 13, (9,9) 1 — 56 prefabs, the GD 10/12 sub-split inside shape 3 holds, and the PrefabSpawn arrays are still zero-length everywhere (sf16-viper remains the only live Exec_PrefabSpawner specimen). Full shape-evolution note in prefab-reverse-engineering.md.

### Size quantization: Batch 7 sweep, the legacy BP_ plates break X/Y

Recomputed over all 466 non-micro procedural bricks in the batch (full = 2x stored). Two genuinely new exemption classes, both legacy BP_ assets in sa-9-kestrel's ProceduralBrickAssetNames: BP_RoundPlate (2 bricks, stored [16,16,2], full [32,32,4]) breaks the X and Y legs while Z stays clean — the first X/Y break outside the Pole class and the slider family's X leg; and BP_LatticeThin (7 bricks, full [20,20,2], [20,30,2], [140,20,2]) breaks only the Z leg at the thin full-Z 2 form. Precision on novelty: the BP_ assets themselves are not new (BP_RoundPlate placed on-rule in Batch 5's thingamabob at full 40/20, the four-value BP_ registry family established there, re-attested in Batch 6); what is new is the X/Y-breaking size instance for the family and BP_LatticeThin's first witnessed placement anywhere. The exemption is at the size-instance level: the same asset sits on-rule in one save and off-rule in another. Refined rule after Batch 7: full X/Y divisible by 10 is universal for non-micro procedural assets except Pole-class assets, the slider joint family's X leg, and the legacy BP_ plate family; the full-Z leg remains asset-dependent, with BP_LatticeThin joining the thin-Z forms. All other Batch 7 exceptions are the known ones (PB_DefaultPole in five files; PB_ServoSliderJoint X/Z in sa-9-kestrel; PB_MotorSliderJoint Z in fa-18c-hornet). Save/load evidence as before; the lab build gate stays strict.

### Nulls in game-saved component data: Batch 7 census

Zero whole-record nulls (the Batch 3 Socket shape does not recur). Exactly 2 instances / 3 in-struct null fields, both in the established descriptor/sound families: fa-18c-hornet's Component_Internal_WheelEngine (AudioDescriptor) and 1995-jeep-cherokee-xj's Component_Button (PressSound + ReleaseSound, on the "Horn" button, brick #513). Seven batches in, nulls live only in optional descriptor/sound fields; no plain scalar nulls. Also: 0 occurrences of the INT32_MIN + 1 WeightBrick sentinel (-2147483647) and 0 $bigint literals anywhere in the batch. Our authoring rule is unchanged.

### Coincident positions, Batch 7 census

373 shared (grid, position) groups, 752 bricks: 367 pairs + 6 triples (sa-9-kestrel 220 / 440, fa-18c-hornet 40 / 80, wire-display-tps-counter 6 / 12, 1995-jeep-cherokee-xj 107 / 220 with all 6 triples, the other four prefabs zero). Zero pairs share identical (dir, rot). The Batch 1 volumetric rule holds for a seventh batch. Same caveat (save/load tolerance, fresh editor placement untested); our position-uniqueness authoring gate stays.

### Boundary pins, Batch 7: the textbook output-only chip

The batch's only microchip is tps-display-advanced's (interior grid 12, 44 bricks, Entity_MicrochipDynamicBrickGrid): 0 MicrochipInput bricks, 1 MicrochipOutput brick (PortLabel "TPS Output"), fed internally by exactly one wire (String_FormatText.Output -> MicrochipOutput.RER_Input) and crossing the wall exactly once (RER_Output -> grid 1 TextDisplay.Text, REMOTE). The boundary-pattern series gains its cleanest wild specimen: output-only like Batch 5's walker, but pin-fed rather than bypassed — exactly the shape our own authoring rule mandates (every output through a labeled pin with a single RER_Input feed). No other Batch 7 prefab contains a microchip or a pin brick. Our labeled-boundary discipline is unchanged.

### Notable specimen sightings, Batch 7

- boombox-radio: the sweep's first dedicated audio prefab — 5 Component_AudioEmitter records, all spatialized (InnerRadius 15, MaxDistance 400, bSpatialization true), zero PlayGlobalAudio gates. Four station switches ("Brickadia FM", "Urban Radio", "SKYbrick FM", "Goodnight Radio") feed a mutually exclusive AND/OR/NOT/XOR network (44 Rerouters) so one station plays at a time; a 0.5 s BufferSeconds fires the BA_Synth_Noise_White static emitter (VolumeMultiplier 0.2) on transitions; a fifth "Volume" switch toggles a MathBlend between 0.5 and 2.0 fanning to all five emitters; station pitch multipliers run 0.77 to 1.44 as a tuning dial.
- The TPS family across Batches 4, 6, 7: Batch 7 adds three counters. wire-display-tps-counter and micro-tps-display share one 3-digit segment-decoder core (21 BitwiseAND + 3 BitwiseShiftLeft + divide/modulo decomposition over a BufferTicks/BufferSeconds tick window) with opposite output stages — 57 rerouters and no light or text component at all, versus 21 PointLights driven directly behind 3 rerouters. tps-display-advanced (CL14731, the batch's modern file) drops the tick-window design for DeltaTime + two Pseudo_Timers (Limit 1 s and 1 us) sampling Avg/Min/Max into Pseudo_Vars and out through String_FormatText. Against the earlier record: Batch 4's holo-tps-counter counts with BufferTicks/BufferSeconds, Batch 6's meter does f64 math with 0 $bigint while its terminal sibling runs the $bigint LCG — Batch 7's three are all $bigint-free, and the wide-integer technique remains a deliberate per-author choice, not a save artifact.
- fa-18c-hornet: a physics-grid jet whose single REMOTE wire carries the cockpit Seat.PlayerInput (grid 162) to the main grid's InputSplitter; a MotorSlider throttle with CurrentPosition feedback drives 11 AudioEmitters modulated live (MathBlend into PitchMultiplier/VolumeMultiplier, CompareGreaterOrEqual into bEnabled) across 6 looping ambient BrickAudioDescriptor layers. Zero JointLink records — the crawler pattern again, as in sa-9-kestrel and the cherokee.
- sa-9-kestrel: the largest wired aircraft in the sweep (6,517 bricks, 28 grids) — 2 InputSplitters and 13 Seats routing crew input across 14 Servos, 8 Motors and 6 ServoSliders, all 10 REMOTE wires cross-grid to the rotor/pylon sub-grids.

## S1 Batch 8 specimen batch (Dec 20, 2026, verified)

Source: Jim's Drive document "S1 Batch 8 — GalleryCache Dissection Findings (8 Prefabs)", verified line by line against the lab's own dissections. Verdict table: jim-competitor/S1-BATCH8-FINDINGS-VERDICTS.md. Batch: m12-fav-warthog, dvd-tv, yogurt-powered-rng, functional-bong-v2, 16-segment-alphanumeric-display, for-loop-exec, turkey-walker, player-scanner. Batch totals (all exact against the dissections): 1,596 bricks (registry-true 1,438 procedural / 158 basic), 34 grids, 30 entities (23 DynamicBrickGrid / 4 Wheel_Offroad1 / 3 MicrochipDynamicBrickGrid), 227 components across 53 unique types, 216 wires (171 LOCAL / 45 REMOTE, all cross-grid, 0 same-grid), 0 true multi-fanin targets.

- Prefab shapes: dvd-tv and 16-segment carry (8,9); warthog, yogurt-powered-rng and turkey-walker carry (4,9); for-loop-exec carries (6,10); functional-bong-v2 and player-scanner carry (6,12). No new pair and no new (9,9) (globalGridPersistentId absent from all eight files). Cumulative across 64 prefabs: (8,9) 10, (4,9) 31, (6,10) 7, (6,12) 15, (9,9) 1. All three Shape 3 files in the batch carry GlobalGridEntityTypeIndex -1.
- Size sweep (non-micro procedural bricks): no new exemption class. Violators sit only in the two known classes: PB_DefaultPole (X/Y 48 instances — Warthog 37, bong 10, dvd-tv 1; Z 37) and PB_ServoSliderJoint (X/Y 10, Z 11, all at the family's thin full-Z 2 with Y on-rule). Jim's Pole X/Y count of 40 was corrected to 48: the 8 he missed are the Warthog's stored [1,1,8] poles (full [2,2,16]), X/Y-violating like the rest; his Pole Z and both ServoSlider counts match exactly. The refined rule is unchanged: X/Y universal except Pole-class and the slider joint family's X leg (plus the legacy BP_ plate family at size-instance level); Z asset-dependent. Save/load evidence; our authoring gate stays strict.
- Null census: exactly 2 instances / 2 fields, 0 whole-record. for-loop-exec's ArrayVar_Get carries Value {"$variant":"weak_object","value":null} (variant-wrapper shape), and player-scanner's Component_Touch carries EndTouchSound null (sound-descriptor shape). No new null shape. Sentinels: zero of any INT32 extreme in the batch.
- Coincident positions: 80 groups / 170 bricks (70 pairs + 10 triples), split m12-fav-warthog 38 groups / 86 bricks and yogurt-powered-rng 42 groups / 84 bricks, the other six files zero. 0 groups share identical (dir, rot). The volumetric rule holds for an eighth batch.
- Boundary pins: player-scanner completes the series in the other direction — an INPUT-ONLY chip. Its interior grid (5073617) holds 2 MicrochipInput records ("Input", "char") and 0 MicrochipOutput anywhere in the file; bIsMicrochipPrefab is false. The input side is not bypassed: Touch.bTouching and Touch.Character enter through the input pins' RER_Input ports on 2 REMOTE wires. The output side is bypassed by exactly one wire: interior String_FormatText.Output -> grid 1 TextDisplay.Text, cross-grid REMOTE, with no output pin existing to carry it. Interior chain: GetUserId -> GetUserName -> GetDisplayName -> String_FormatText. The series now stands: full pins (for-loop-exec, this batch), none (Batches 2/3), mixed (Batch 3), output-only bypassed (Batch 5), output-only pin-fed (Batch 7), input-only with output bypassed (Batch 8). functional-bong-v2 adds a third pinless form for the batch: a Component_Internal_Microchip host with 0 pin records anywhere. Our authoring rule is unchanged.
- $bigint: 16-segment-alphanumeric-display carries 16 BitwiseAND font masks (brick#21–#36): 9 serialize as $bigint at 54–60 bits, 7 stay plain at 33–53 bits, the split exactly at 2^53 − 1 — the Batch 5 font-mask pattern repeated (16 masks, 9 $bigint there too). Drive: Rerouter -> BitwiseShiftLeft (InputA = 1, InputB = index) -> the 16 ANDs -> 16 SpotLight bEnabled. The sim caveat stands: a Number-path bitwise model rounds these; route through BigInt.
- The EdgeDetector short form: dvd-tv's ComponentTypeNames registry serializes the edge detector's type as "BrickComponent_WireGraph_Expr_EdgeDetector" (no "Type"), byte-verified, on bricks #74/#75. The anomaly is the game's, not a transcription error; detail in prefab-reverse-engineering.md (naming layers).
- Functional Bong V.2 is NOT a serial chain: 12 BufferSeconds records sit in a 12-way parallel staggered timer bank, all 12 fed by REMOTE wires from one Component_Button.bHeld, with staggered (SecondsToWait, ZeroSecondsToWait) pairs. Outputs drive 5 MathBlend into 15 BrickPropertyChangers' MaterialAlpha, 2 OneShotAudioEmitters, and one direct bVisibility feed. Live runtime state is serialized in the save: buffer brick#1 carries CurrentTime 2.8122618198394775 with bHasQueued and bIsOffTimer true; brick#2 carries CurrentTime 0.306026428937912 with both flags true. A game save can hold mid-timer state, not just authored values.
- Notable sightings: yogurt-powered-rng is a physical chaos RNG (6 Motors on one grid at Speed −200/−500/60/200/500/60 counter-driving a spinner, a free Bearing feeding an abs/Floor/Var_Set circuit, zero PRNG nodes — the mechanical counterpart to Batch 4's gate-built LCG); turkey-walker runs a BufferTicks(25) gait clock into 8 MathBlend and 8 ServoSliders, triggered by an AnimatedSwitch labeled "Activate", no player input; for-loop-exec is a full-pin exec-driven loop (DeltaTime -> Exec_Branch, continuation i < len − 1), structurally distinct from Batch 3's rerouter loop; dvd-tv's 4 LogicalNOR bricks form two coupled SR latches and its 3 WeightBricks are clean (Mass 150/20/20, MassSize {10,10,4}, no sentinel, against Batch 4's horse); the FAV Warthog carries 6 WeightBricks (150/100/150/100 at MassOffset {0,−19,0}, 500/500 at {0,0,26}, all MassSize {5,5,5}), 4 Joint_Wheel records and no microchip host or pin bricks.

## S1 Batch 9 specimen batch (Dec 20, 2026, verified)

Source: Jim's Drive document "S1 Batch 9 — GalleryCache Dissection Findings (8 Prefabs)", verified line by line against the lab's own dissections, the intake census, and the lab viewer parser. Verdict table: jim-competitor/S1-BATCH9-FINDINGS-VERDICTS.md. Batch: lego-creator-house, offroad-buggy, mini-dragon, halo-plasma-rifle, eggbot, 3-piece-extension-ladder, for-loop, absolute-value. Batch totals (all exact against the dissections): 2,971 bricks (registry-true 2,788 procedural / 183 basic), 40 grids, 36 entities, 167 components across 42 unique types (full census recount identical, count for count), 90 wires (83 LOCAL / 7 REMOTE, all cross-grid, 0 same-grid), 0 true multi-fanin targets, 34 joint links (census; house 10 and mini-dragon 15 parser-verified — a line Jim's Batch 9 document omits entirely).

- Prefab shapes: offroad-buggy, halo-plasma-rifle, eggbot, 3-piece-extension-ladder and absolute-value carry (4,9); for-loop carries (6,10); lego-creator-house and mini-dragon carry (6,12). No new pair and no new (9,9). Cumulative across 72 prefabs: (8,9) 10, (4,9) 36, (6,10) 8, (6,12) 17, (9,9) 1. GlobalGridEntityTypeIndex readings: house -1, mini-dragon 0 (with bIsPhysicsGrid true), for-loop -1.
- Size sweep (non-micro procedural bricks): no new exemption class in a ninth batch. All 65 X/Y violators are PB_DefaultPole (offroad-buggy 35, ladder 24, house 2, halo-plasma-rifle 2, eggbot 2; batch pole census 69 total, 4 on-rule). Z violators 26: 23 PB_DefaultPole + 3 PB_ServoSliderJoint (eggbot [5,5,1], ladder [50,5,1] x2), the known thin-Z slider form. The refined rule is unchanged. Save/load evidence; our authoring gate stays strict.
- Null census: 7 instances / 8 fields, 0 whole-record, all descriptor/sound shape: house brick#1930 Button PressSound + ReleaseSound, halo-plasma-rifle brick#60 Button ReleaseSound, absolute-value five Interact InteractSound. No new null shape. $bigint: zero in the batch. Sentinels: zero.
- Coincident positions: 35 groups / 70 bricks, all pairs (offroad-buggy 19, mini-dragon 14, halo-plasma-rifle 2, other five files zero), 0 groups sharing identical (dir, rot). The volumetric rule holds for a ninth batch.
- Boundary pins and the legacy flag: lego-creator-house's doorbell chip (grid 16163, host grid 1 brick#1883) is pinless — zero MicrochipInput/Output records anywhere in the file — and wired straight across the wall: REMOTE Button.bHeld (grid 1 brick#1930) into the chip's Exec_Branch.Exec, REMOTE Exec_Branch.ExecOutA out to the same brick's OneShotAudioEmitter.Play; interior is 5 legacy nodes (Stopwatch, Exec_Branch, Var, 2x Exec_Var_Set). Its grid entity record carries bLegacyIOSlotOrder: true. Corpus sweep: the field is not new — it sits on the microchip grid ENTITY record in 6 of the 72 S1 files (kombi-vw 9 false / 1 true, sf16-viper 6 false / 6 true, demolition-timer false, aeroshuttle false, setable-wall-clock false, house true), and true coexists with fully pinned chips in the Batch 1 files, so the flag neither implies nor licenses a bypass; the house is one clean co-occurrence of true + pinless, entered as a boundary-series data point only. Full treatment in prefab-reverse-engineering.md. Batch 9's second chip (for-loop, grid 10946) is full-pin (inputs "array" and "exec pulse", output "Output", bIsMicrochipPrefab true). Our authoring rule is unchanged.
- Runtime state in saves is now a pattern, not an anecdote: eggbot's two BufferSeconds nodes carry live CurrentTime (0.020787712186574936 and 0.021357007324695587 — the second independent BufferSeconds sighting after Batch 8's bong), for-loop was saved mid-iteration (GetLength Length 4, Cycle Count 4 / Value 3, ArrayVar_Get Index 3 / Value "d", CompareLess 3 < 3, BufferTicks Buffered true), absolute-value holds a live 322 in MathMultiply and CompareLess, and the house Stopwatch sits at its completed state (Limit 2, Time 2, bRunning false). Five files across two batches and four component families: a .brz save snapshots live wire-graph runtime state; variant Input/Output, CurrentTime, Count/Value and Buffered fields in a dissection are save-moment values, not authored defaults.
- Mini-dragon is a zero-wire articulated build whose mechanism is joint links alone: 15 Entity_DynamicBrickGrid records (frozen split 9 true / 6 false — "frozen" is the parser's rendering of the entity SoA PhysicsLockedFlags bit, a physics-locked grid), 15 Component_Internal_Bearing records, and 15 joint link records, every link hosted on a B_Joint_Bearing_Micro brick with an entityReference to another grid (census count reproduced exactly by the lab viewer parser). The Batch 5 link rule (records appear where a joint binds two grids or an entity) here operates as the entire mechanism of a build.
- Notable sightings: halo-plasma-rifle packs 25 components into 77 bricks, 13 of them (9 Joint_Wheel, 4 Bearing) unwired sculpting, its one live circuit a Button -> Rerouter visibility toggle over 7 of 10 BrickPropertyChangers; the extension ladder runs TWO mirrored XOR chains (four Switch records across grids 1 and 52, each XOR fed one LOCAL and one REMOTE switch, MathBlend(0, 30) driving ServoSliders in grids 1 and 51) — Jim described one chain; offroad-buggy splits drive and steer by per-wheel flags under one WheelEngine (drive pair bSteerEnabled false; steer pair SteerLimitDegree 30 / SteerPower 20000; 4 Entity_Wheel_Offroad2), with only 2 of its 12 Rerouters wired; absolute-value is a pure gate |x| (CompareLess selects MathBlend 1 / -1 into MathMultiply) documented by 5 Interact labels; the three S1 loops now form two design generations — Batch 3's rerouter ring versus the exec/Cycle architecture shared, near-identically, by Batch 8's for-loop-exec and Batch 9's for-loop (same gate inventory, pins 2-in/2-out against 2-in/1-out). Jim's one numeric slip in the batch: his wild-microwedge disclaimer count (1,626) is 35 short of the direct count (1,661 across the same five files); the disclaimer's substance (does not close open item 46) stands.

## S1 Batch 10 specimen batch (Dec 20, 2026, verified; FINAL batch)

Source: Jim's Drive document "S1 Batch 10 — GalleryCache Dissection Findings (7 Prefabs)", verified line by line against the lab's own dissections, the intake census, and two independent binary reader passes (brs-js WorldReader and the lab viewer parser). Verdict table: jim-competitor/S1-BATCH10-FINDINGS-VERDICTS.md. Batch: simplelogic-toggle-switch, 7-segment-small, for-loop-microchip, giga-yogurt, tiny-lego-forklift, hanging-light-on-rope, testing-dummy-chair. Batch totals (all exact against the dissections): 282 bricks (registry-true 210 procedural / 72 basic; 189 micro instances exempt by class), 30 grids, 27 entities (22 DynamicBrickGrid, 4 Wheel_Caster, 1 MicrochipDynamicBrickGrid), 84 components across 33 unique types (full census recount identical, count for count), 58 wires (57 LOCAL / 1 REMOTE, the one REMOTE same-grid cross-chunk in giga-yogurt), 26 joint links on the standing binary basis (see below; Jim's document reports a dissect-text zero, corrected in the verdicts).

- Prefab shapes: simplelogic-toggle-switch and 7-segment-small carry (8,9); for-loop-microchip carries (6,10); giga-yogurt, tiny-lego-forklift, hanging-light-on-rope and testing-dummy-chair carry (4,9). No new pair and no new (9,9). FINAL S1 CENSUS across 79 prefabs: (8,9) 12, (4,9) 40, (6,10) 9, (6,12) 17, (9,9) 1. The lab's dissected total is 80 files, counting the JVS manhole cover studied outside Jim's batches; the two counts stay distinct. Full corroboration in prefab-reverse-engineering.md.
- Size sweep (non-micro procedural bricks, independently re-run): no new exemption class in a tenth consecutive batch. 21 tested, 7 pass (6 PB_DefaultBrick + 1 PB_DefaultPole), 14 fail, all in the known classes: PB_DefaultPole 13 and PB_ServoSliderJoint 1 (the X-leg form). The refined rule closes the study unchanged. Save/load evidence; our authoring gate stays strict. Open-items item 49 carries the Batch 10 update.
- Null census: 3 instances / 3 fields, 0 whole-record, all the known descriptor/sound shape (Component_Interact.InteractSound on the toggle switch's three label annotations). No new null shape in ten batches. Sentinels: zero. Coincident positions: zero groups batch-wide, the batch's clean sheet on that axis.
- The $bigint family gains its third member, and it is a computed residue: in 7-segment-small, the leading-zero blanking path sat at input 0 when the save was taken, so MathBlend output its authored -1 sentinel into BitwiseShiftLeft.InputB, and all seven BitwiseAND gates store that shift's output on their wire-fed InputA as {"$bigint":"-9223372036854775808"} — INT64_MIN. The identity is exact under the standard 64-bit shift semantics (count taken modulo 64; -1 mod 64 = 63; 1 << 63 = INT64_MIN as signed), the whole upstream chain's stored values sit independently at the input-0 state, and the downstream effect is the designed one (INT64_MIN AND any of the seven segment masks is 0, a blank digit). Runtime state in save again, not an authored constant: Batch 4's LCG carried arithmetic state at rest, Batch 5's font tables were static, this is a value caught mid-pipeline, and the first negative $bigint in the record. Jim's reading (the live result of 1 << -1) is confirmed as the batch's best catch.
- Joint-link counting basis, settled at the close: the count is the summed length of the component chunk SoA's JointBrickIndices array (the census / viewer-parser basis used in every batch). dissect.mjs never decodes the joint arrays, so its text shows zero joint links for every file; Jim's Batch 10 standing total of "0 explicit" measured the dissector, not the files, and is corrected to 26 (giga-yogurt 4 on its four Motor records, tiny-lego-forklift 5, hanging-light-on-rope 7, testing-dummy-chair 10 on its ten Bearing records), each reproduced by direct reader runs. His open question is answered: yes, the linkage indices exist in the binary, as the four parallel Joint* arrays in BRSavedComponentChunkSoA. The basis ruling is also recorded in prefab-reverse-engineering.md beside the array documentation.
- Hanging Light on Rope is a rope built from wheel joints: all seven joint records are Component_Internal_Joint_Wheel (struct BrickComponentData_Joint_Wheel), no bearings anywhere. The anchor (grid 1, full-size B_Joint_Wheel) is bEnabled=false with JointDistance=3 and SuspensionStiffness=500; the five mid-chain micro joints run SuspensionStiffness=5829.20361328125 at JointDistance=0; the last micro joint returns to 500. Drive and steer are inert (no engine, no wires); the suspension spring (bSuspensionEnabled=true throughout, SuspensionDamping=50 uniform) is the rope, tuned roughly 11.7x stiffer mid-chain than at the ends. A vehicle joint family doing structural duty, its elasticity the point.
- Runtime state in saves, closing census: Batch 10 adds four more files to the pattern — 7-segment-small's blanking residue (above), for-loop-microchip saved with GetLength Length 4 and Cycle Count 4 / Value 0 behind its BufferTicks state, giga-yogurt's complete oscillator loop stored mid-swing (BufferSeconds CurrentTime 0.4778653085231781, every downstream math value derivable from the others, AudioEmitter PitchMultiplier the f32 of the divide output), and tiny-lego-forklift's dynamic-grid seat saved bIsOccupied=true against its own grid-1 seat's false — an occupancy snapshot, someone sitting in the forklift when it was saved. The pattern is now attested across at least nine files, five batches' worth of sightings, and five component families: variant Input/Output fields, timer CurrentTime/CurrentTicks, Cycle Count/Value, math-gate operands and seat occupancy in a dissection are save-moment values, not authored defaults.
- Notable sightings: for-loop-microchip packages the exec/Cycle loop as a collapsed, frozen microchip prefab (frozen=true, bCollapsed=true, GlobalGridEntityTypeIndex -1, pins "Array Var Ref" / "Exec" in and "Output Exec" / "Index" out, 1-tick-buffered through BufferTicks with ZeroTicksToWait -1) — the third loop generation form, completing the series against Batch 3's rerouter ring and Batch 8/9's open exec loops; simplelogic-toggle-switch is a complete T flip-flop in 8 bricks and 10 components whose three Component_Interact records are pure prompt-label annotations; giga-yogurt's single REMOTE wire (Motor.CurrentAngle across chunks into MathMultiply.InputA) is the cleanest minimal specimen of the cross-chunk form in the study; testing-dummy-chair's ten bearings are tuned per joint (LimitAngle 0/50/90, Damping 1 to 1000) as a ragdoll's articulation spec. Jim's slips in the batch: the joint-link zero (above), and a size-sweep section that files its own double-check hesitation in the finished text — his final figures verified row for row regardless.

## S1 GalleryCache study — closing note (Dec 20, 2026)

The S1 study is closed. Ten batches, 79 prefabs through Jim's findings documents (80 files dissected lab-wide, counting the JVS manhole cover studied on Bungo's side), every batch's findings verified item by item against the lab's own dissections, catalogs, census, and binary readers before anything entered this record; verdict tables at jim-competitor/S1-BATCH1 through S1-BATCH10-FINDINGS-VERDICTS.md. What the series established, in one place: (1) the Prefab/GlobalData shape system is five (keys, keys) pairs — (8,9), (4,9), (6,10), (6,12), (9,9) — stable from the 40-file mark onward, the last five batches adding no pair; (2) the size rule in its refined form (X/Y %10 universal except the Pole class, the slider family's X leg, and the legacy BP_ plate family at size-instance level; Z %4 asset-dependent) survived 79 files without a new exemption class after Batch 2; (3) game saves tolerate nulls only in descriptor/sound fields, uninitialized variant wrappers, and the whole-record Socket shape, a tolerance our authored specs do not use; (4) coincident positions in game saves are volumetric, not center-based, and complementary wedge pairs at identical positions are routine; (5) REMOTE wires are same-grid cross-chunk as readily as cross-grid, and one wire per input pin is the game's own habit, not a paste gate; (6) saves snapshot live wire-graph runtime state — timer residues, mid-iteration loop state, computed math values, seat occupancy, and a negative-shift INT64_MIN — so stored component data is evidence about the moment of saving, not about authored defaults; (7) the microchip boundary is convention, not enforcement: the corpus witnesses full pins, no pins, mixed use, output-only, and input-only chips, and our labeled-boundary rule stands as authoring discipline because the boundary is the point; (8) joint links are binary records (the JointBrickIndices family in the component chunk SoA), counted on that basis throughout, and in builds like the mini-dragon, the testing dummy, and the rope light they are the entire mechanism; (9) exact type strings are load-bearing — the corpus carries legacy and modern naming families side by side, including the game's own short-form BrickComponent_WireGraph_Expr_EdgeDetector, and every catalog in the lab now keys on byte-exact strings. Jim's contribution across the study: totals exact in all ten batches, the flagged-item hit rate high and improving (Batches 8-10 are his most accurate), and the corrections he took were framing corrections — novelty claimed without a corpus sweep, labels drifting from the files, one omitted line, one wrong-instrument zero — never arithmetic. The study's method is the durable part: nothing entered this master on a single reader's word, and every rule above names the specimens it rests on.

## Dec 23, 2026: mod brick find + version CL18384
- Sean pasted a single-brick prefab (his clipboard copy-out,
  dissected 20261223-201535) containing asset
  `froggyqol:get_weight`, component `froggyqol-get_weight`.
  NOT a vanilla brick: the bundle declares a Required
  dependency on the mod "Quality-of-Life Logic Gates"
  (modId froggyqol, v1.0.1). Get Weight is a mod wire gate.
  Prefabs using it will not work for players without the mod.
- The same bundle stamps gameVersion CL18384, newer than
  CL18263 + hotfixes (CL18323/18348/18366) previously
  tracked. Sean's game has updated past our last record.

## Dec 24, 2026: frozen entity behavior (Sean, in game, tested)

Source: Sean's own in-game testing, reported on the Dec 24, 2026 voice call during the My Buddy Follower design session. Ground truth, Sean-tested:

- **Set Rotation and Set Quaternion DO rotate a frozen entity.** Freezing (Set Entity Frozen) blocks only the additive/physics-driven paths: **Add Rotation and Add Velocity do nothing while frozen.** Direct setters still write the transform.
- **Microchips keep running while frozen.** A microchip on a frozen/locked entity continues executing normally; freezing the entity does not shut down chip logic. This is what makes the Buddy Follower's parked/sleep design work: the body can sit frozen at zero physics cost while the chip keeps watching distance and command inputs, and the look-at can still turn the body via the Set Rotation / quaternion path.
