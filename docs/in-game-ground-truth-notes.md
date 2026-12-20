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
