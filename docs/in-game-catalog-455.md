# In-Game Catalog (455 Transcription, EA3-final) | Date: Dec 2026 | Provenance: Gemini transcription of Sean's in-game catalog video (missed Delta Time; see Dec 17 ground-truth update). For EA4 CL18263 changes, see docs/ea4-changelog-cl18263.md.

Complete catalog documentation covering all **455 bricks and wire gates** across Brickadia's **Physics**, **Mechanics**, **Wires - Circuits**, **Wires - Data**, and **Wires - Gameplay** tabs (with `SHOW ADVANCED` enabled).

| Catalog Category | Subcategories | Total Bricks / Gates |
| :--- | :--- | :---: |
| **Physics** | Joints, Micro Joints, Wheels, Flight, Physics Objects | 78 |
| **Mechanics** | Gameplay, Interactive, Seats, Audio, Control Units, Zone Projector, Hazards, Weaponry | 25 |
| **Wires - Circuits** | Organization, Logic, Comparison, Control Flow, Timing, Loops & Functions, Math (7 groups), Bitwise | 132 |
| **Wires - Data** | Variables, Arrays, Maps, Strings, Conversion, References | 72 |
| **Wires - Gameplay** | Events, Zones, Players, Teams & Scores, Inventory, Health & Ammo, Entity Movement, Entities, World, Bricks & Components, Messages, Effects | 148 |

---

## 1. Physics (78 Bricks)

### Joints (11)
Standard-scale mechanical joints. All joints support `Connect Joint` and `Disconnect Joint` wire inputs.
* **Rotational:** `Bearing` (free spin), `Bearing (Motor)` (powered rotation), `Bearing (Rigid)` (locked axial), `Bearing (Servo)` (angle-targeted), `Socket` (multi-axis pivot).
* **Linear:** `Slider` (free linear track), `Slider (Motor)` (powered actuator), `Slider (Rigid)` (locked linear), `Slider (Servo)` (position-targeted).
* **Wheeled:** `Wheel Joint` (standard axle), `Physics Wheel Joint` (physics-simulated suspension/wheel mount).

### Micro Joints (11)
Compact micro-brick equivalents of the standard joints:
`Micro Bearing`, `Micro Bearing (Rigid)`, `Micro Motor`, `Micro Physics Wheel Joint`, `Micro Servo`, `Micro Slider`, `Micro Slider (Motor)`, `Micro Slider (Rigid)`, `Micro Slider (Servo)`, `Micro Socket`, `Micro Wheel Joint`.

### Wheels (46)
Wheel meshes mounted onto wheel joints:
* **Utility & Specialty:** `Caster`, `Go-Kart`, `Landing Gear A`, `Railroad A`, `Skateboard`
* **Classic & Deep Dish:** `Deep A`, `Deep B`, `Deep C`, `Dog Dish A`, `Dollar Sign`, `Wagon A`, `Wagon B`, `Whitewall A`, `Whitewall B`
* **Performance & Racing:** `Muscle A`, `Muscle B`, `Racing A`, `Racing B`, `Sport A`, `Sport B`, `Sport C`, `Sport D`, `Super A`, `Super A (Inverted)`, `Super B`
* **Custom, Steel & Tuner:** `Salad-Spinner`, `Salad-Spinner (Inverted)`, `Stance A`, `Stance B`, `Stance C`, `Steel A`, `Steel B`, `Tuner A`, `Tuner B`, `Tuner C`, `Tuner C (Inverted)`, `Tuner D`, `Tuner E`, `Tuner F`
* **Heavy, Off-Road & Tracked:** `Off-Road A`, `Off-Road B`, `Tracked A`, `Tracked Sprocket A`, `Truck A`, `Truck B`, `Truck C`

### Flight (9)
Propulsion and wire-steerable aerodynamic lift/control surfaces:
* **Propulsion:** `2x2 Thruster`
* **Horizontal Surfaces:** `2x4 Aerodynamic Surface`, `2x8 Aerodynamic Surface`, `4x8 Aerodynamic Surface`, `4x16 Aerodynamic Surface`
* **Vertical Surfaces:** `2x4f Vertical Aerodynamic Surface`, `2x8f Vertical Aerodynamic Surface`, `4x8f Vertical Aerodynamic Surface`, `4x12f Vertical Aerodynamic Surface`

### Physics Objects (1)
* `Ball (Resizable)` — Dynamic physics sphere with resizable dimensions.

---

## 2. Mechanics (25 Bricks)

| Subcategory | Bricks | Purpose |
| :--- | :--- | :--- |
| **Gameplay (5)** | `Bot Spawnpoint`, `Checkpoint`, `Goalpoint`, `Prefab Spawn Point`, `Spawnpoint` | Player/bot spawning, course checkpoints, goal triggers, and dynamic prefab spawning. |
| **Interactive (4)** | `Button`, `Square Button`, `Target`, `Toggle Switch` | Momentary buttons, latching switch, and impact-detecting target. |
| **Seats (1)** | `Seat` | Player seating brick for vehicles and control rigs. |
| **Audio (2)** | `1x1f Speaker`, `2x2f Speaker` | World-space audio emitter bricks. |
| **Control Units (5)** | `Gyroscope`, `Seat Control Splitter`, `Vehicle Engine`, `Vehicle Engine (Slim)`, `Weight Brick` | Rotational stabilization, seat input routing (WASD/mouse/scroll), vehicle powertrains, and adjustable mass ballast. |
| **2x2f Zone Projector (1)** | `2x2f Zone Projector` | Projects configurable trigger volumes paired with `Wires - Gameplay > Zones` gates. |
| **Hazards (6)** | `1x1f Spike Plate`, `2x2 Spike`, `2x2f Spike Plate`, `4x4 Spike`, `4x4f Spike Plate`, `Spike` | Contact-damage hazard bricks and plates. |
| **Weaponry (1)** | `2x2 Cannon` | Mounted projectile-firing cannon. |

---

## 3. Wires - Circuits (132 Gates)

### Organization (4)
* `Microchip` — Collapsible sub-circuit container with an internal virtual grid (nestable and copyable).
* `Microchip Input` / `Microchip Output` — Exposes external input/output ports on the parent Microchip.
* `Rerouter` — Pass-through node for organizing wire paths.

### Logic (6)
Pure boolean gates: `NOT`, `AND`, `OR`, `XOR`, `NAND`, `NOR`.

### Comparison (7)
Pure comparators outputting `bool`: `Equal`, `Not Equal`, `Greater`, `Greater/Equal`, `Less`, `Less/Equal`, `Nearly Equal` (tolerance-based float comparison).

### Control Flow (11)
* **Exec Routing:** `Branch` (boolean exec split), `Union` (merges multiple exec pulses).
* **Value Selection & State:** `Select` (pure multiplexer), `Swap` (swaps values/paths), `Toggle` (flips boolean state), `Counter` (increments/decrements/cycles integer state).
* **Signal & Container Detection:** `Edge Detector`, `Edge Detector (Exec)`, `Change Detector`, `Change Detector (Exec)`, `Change Detector (Array/Map)` (fires exec when a connected Array or Map is modified).

### Timing (11)
* **Delays & Queues:** `Buffer (Ticks)` (required for cross-tick feedback loops), `Buffer (Seconds)`, `Queue (Ticks)`, `Queue (Seconds)`.
* **Clocks & Timers:** `Clock` (periodic pulse), `Stopwatch` (elapsed time tracker).
* **Interpolation & Filtering:** `Tween` (duration-based animation), `Dampen` (smoothly filters rapid input changes).
* **System Time:** `Date Time`, `Server Uptime`, `Unix Time`.

### Loops & Functions (12)
Same-tick multi-execution microchips and reusable subroutines:
* **Loops:** `For Loop`, `For Loop Entry`, `For Each Array`, `For Each Array Entry`, `For Each Map`, `For Each Map Entry`, `Break`.
* **Functions:** `Function Definition`, `Function Entry`, `Function Input`, `Function Call`, `Function Output`.

### Math — Core, Rounding, Advanced & Trig (39)
* **Math (9):** `Add`, `Subtract`, `Multiply`, `Divide`, `Negate`, `Modulo`, `Modulo Floored`, `Pow`, `Random`.
* **Math - Rounding & Limits (8):** `Floor`, `Ceil`, `Round`, `Abs`, `Sign`, `Min`, `Max`, `Clamp`.
* **Math - Advanced (7):** `Sqrt`, `e^x`, `Ln`, `Log`, `Blend` (linear interpolation via alpha), `Remap` (range-to-range mapping with extrapolation), `Easing` (easing curves).
* **Math - Trigonometry (15):** `Degrees To Radians`, `Radians To Degrees`, `Sin`, `Cos`, `Tan`, `Asin`, `Acos`, `Atan`, `Atan2`, `Sinh`, `Cosh`, `Tanh`, `Asinh`, `Acosh`, `Atanh`.

### Math — Vectors, Rotations & Colors (32)
* **Math - Vectors (10):** `Make Vector`, `Split Vector`, `Scale`, `Magnitude`, `Magnitude Squared`, `Distance`, `Distance Squared`, `Normalize`, `Dot Product`, `Cross Product`.
* **Math - Rotations (14):** `Make Rotation`, `Split Rotation`, `Make Quaternion`, `Split Quaternion`, `Angle Between Quaternions`, `Direction to Quaternion`, `Invert Quaternion`, `Quaternion Between Vectors`, `Quaternion Dot Product`, `Quaternion from Axis and Angle`, `Quaternion Slerp`, `Quaternion to Axis and Angle`, `Quaternion to Direction`, `Rotate Vector`.
* **Math - Colors (8):** `Make Color`, `Split Color`, `Blend Colors`, `Color to Hex`, `Convert Color`, `Make Color from Hex`, `Make Color from sRGB`, `Split Color to sRGB`.

### Bitwise (10)
`NOT (Bitwise)`, `AND (Bitwise)`, `OR (Bitwise)`, `XOR (Bitwise)`, `NAND (Bitwise)`, `NOR (Bitwise)`, `Bit Count`, `Shift Left (Bitwise)`, `Shift Right (Arithmetic)`, `Shift Right (Logical)`.

---

## 4. Wires - Data (72 Gates)

### Variables (4)
`Variable` (typed storage container), `Set Variable` (exec write), `Increment Variable` (exec numeric increment), `Get Variable` (reads value via reference).

### Arrays (25)
Supports up to 65,536 elements, including `"Any Value"` and persistent Brick/Component references.
* **Lifecycle:** `Array Variable`, `Clear Array`, `Copy Array`, `Fill Array`, `Resize Array`.
* **Element Operations:** `Get Array Element`, `Set Array Element`, `Get Array Length`, `Find Array Element`, `Insert Array Element`, `Remove Array Element`, `Push to Array`, `Pop from Array`, `Swap Array Elements`.
* **Combining & Slicing:** `Append Array`, `Join Array`, `Slice Array`.
* **Ordering:** `Reverse Array`, `Shuffle Array`, `Sort Array`, `Sort Arrays Together` (parallel sort preserving index alignment).
* **Aggregations:** `Array Maximum`, `Array Minimum`, `Average Array`, `Sum Array`.

### Maps (10)
Key-value dictionaries supporting `int64`, `string`, and `object` keys with any value type:
`Map Variable`, `Clear Map`, `Copy Map`, `Get Map Element`, `Set Map Element`, `Remove Map Element`, `Has Map Element`, `Get Map Keys`, `Get Map Values`, `Get Map Length`.

### Strings (18)
Supports up to 32 KB of UTF-8 text:
* **Formatting & Construction:** `Append String`, `Format String`, `Format Date as String`.
* **Search & Inspection:** `Get String Length`, `Find in String`, `String Contains`, `String Starts With`, `String Ends With`.
* **Manipulation:** `Get Substring`, `Replace in String`, `Split String`, `Trim String`, `String to Lower`, `String to Upper`.
* **Parsing & Encoding:** `Codepoint to String`, `String to Codepoint`, `String to Int`, `String to Number`.

### Conversion (4)
`Convert` (type casting), `Enum to Integer`, `Integer to Enum`, `Get Value Type` (inspects runtime type on variant wires).

### References (11)
Diamond-port asset and resource references:
`Audio Reference`, `Brick Asset Reference`, `Entity Type Reference`, `Font Reference`, `Get Pickup for Item`, `Item Reference`, `One Shot Audio Reference`, `Pickup Reference`, `Projectile Reference`, `Weapon Resource Reference`, `Wheel Engine Audio Reference`.

---

## 5. Wires - Gameplay (148 Gates)

### Events (18)
* **World & Round Lifecycle:** `Load Event`, `Round Start Event`, `Round End Event`, `Player Wins`, `Team Wins`.
* **Player Events:** `Chat Command Event`, `Player Damaged Event`, `Player Died Event`, `Player Fired Weapon Event`, `Player Joined Event`, `Player Left Event`, `Player Joined Team Event`, `Player Left Team Event`, `Player Spawned Event`.
* **Wireless Custom Events:** `Global Custom Event`, `Send Global Custom Event`, `Personal Custom Event`, `Send Personal Custom Event`.

### Zones (10)
Trigger events and spatial queries for `2x2f Zone Projector` volumes:
* **Bricks:** `Brick Changed in Zone Event`, `Brick Removed from Zone Event`.
* **Entities:** `Entity Entered Zone Event`, `Entity Left Zone Event`, `Get Entities in Zone`.
* **Players:** `Player Entered Zone Event`, `Player Left Zone Event`, `Get Players in Zone`.
* **Projectiles:** `Projectile Entered Zone Event`, `Projectile Left Zone Event`.

### Players (17)
* **Lookup & Arrays:** `Get Player (Temporary)`, `Get Player (Persisted)`, `Find Player by Name`, `Fill Array from Players`.
* **Identity & Permissions:** `Get User Display Name`, `Get User Name`, `Get User Id`, `Has Permission`, `Has Role`, `Is Trusted By Brick Owner`, `Set Character Team Permission`.
* **Controls, Scale & Spawning:** `Get Aim`, `Get Inputs`, `Get Player Scale`, `Set Player Scale`, `Force Respawn Player`, `Set Can Respawn`.

### Teams & Scores (15)
* **Teams:** `Fill Array from Team Members`, `Get Player Team`, `Get Team By Name`, `Get Team Name`, `Is Builder Team`, `Is Unaffiliated Team`, `Set Player Team`, `Set Player Team Pinned`.
* **Rounds & Leaderboards:** `Get Current Round`, `Get Leaderboard Value`, `Set Leaderboard Value`, `Increment Leaderboard Value`, `Get Team Leaderboard Value`, `Set Team Leaderboard Value`, `Increment Team Leaderboard Value`.

### Inventory (12)
* **Add:** `Add Character Inventory Brick`, `Add Character Inventory Entity`, `Add Character Inventory Entry`, `Add Character Inventory Item`, `Add Character Inventory Item (Advanced)`.
* **Read:** `Get Character Inventory Entry`, `Get Current Inventory Slot`.
* **Set:** `Set Character Inventory Brick`, `Set Character Inventory Entity`, `Set Character Inventory Entry`, `Set Character Inventory Item`, `Set Character Inventory Item (Advanced)`.

### Health & Ammo (9)
* **Damage:** `Get Player Damage`, `Set Player Damage`, `Inc Player Damage`.
* **Ammo:** `Get Player Ammo`, `Set Player Ammo`, `Grant Player Ammo`, `Get Weapon Chamber Ammo`, `Set Weapon Chamber Ammo`, `Inc Weapon Chamber Ammo`.

### Entity Movement (25)
* **Transform:** `Get Location of Entity`, `Set Location of Entity`, `Get Rotation of Entity`, `Set Rotation of Entity`, `Get Location and Rotation of Entity`, `Set Location and Rotation of Entity`, `Get Own Location and Rotation`, `Add Location and Rotation to Entity`.
* **Teleportation:** `Teleport Entity`, `Relative Teleport Entity`, `Entity Teleport Point`.
* **Velocity & Gravity:** `Get Velocity of Entity`, `Set Velocity of Entity`, `Add Velocity to Entity`, `Get Linear Velocity of Entity`, `Set Linear Velocity of Entity`, `Get Angular Velocity of Entity`, `Set Angular Velocity of Entity`, `Get Speed of Entity`, `Get Velocity of Entity at Point`, `Set Gravity Direction of Entity`.
* **Physics State & Visibility:** `Is Frozen`, `Set Entity Frozen`, `Set Entity Visible`, `Set Entity Visible To`.

### Entities (6)
* **Custom Properties:** `Copy Entity Custom Properties`, `Get Entity Custom Property`, `Remove Entity Custom Property`, `Set Entity Custom Property`.
* **Tags:** `Get Entity Tag`, `Set Entity Tag`.

### World (12)
* **Prefabs & Entities:** `Spawn Prefab`, `Destroy Spawned Prefab`, `Destroy Spawned Entity`, `Get Entity Team`, `Set Entity Team`.
* **Environment & Grids:** `Get Environment Property`, `Set Environment Property`, `Read Brick Grid`, `Whole Grid Interaction`, `Whole Grid Targeted Event`.
* **Raycasting:** `Sweep/Raycast`, `Sweep/Raycast (Advanced)`.

### Bricks & Components (7)
* **Bricks:** `Get Brick Property`, `Set Brick Property`.
* **Components:** `Add Component`, `Get Component`, `Remove Component`, `Get Component Property`, `Set Component Property`.

### Messages (11)
* **Chat, Status & Console:** `Broadcast Chat Message`, `Show Chat Message`, `Broadcast Status Message`, `Show Status Message`, `Show Hint`, `Print to Console`.
* **HUD:** `Display Text`.
* **Interactive Dialogs:** `Show Message Box`, `Show OK/Cancel Box`, `Show Yes/No Box`, `Show Text Input Box`.

### Effects (6)
* **Audio:** `One Shot Audio`, `Play Audio at Entity`, `Play Client Audio`, `Play Global Audio`.
* **Explosions:** `Spawn Explosion`, `Spawn Explosion At`.
