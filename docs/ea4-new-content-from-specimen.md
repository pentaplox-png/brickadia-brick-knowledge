# EA4 new content confirmed from a specimen (CL18263)

Source specimen: Clipboard_2026-12-19_13-25-05.brz, Sean's copy-out Dec 19, 2026 ("some new things they added in the new update"). Full study: ~/workspace/brickadia-lab/dissections/20261219-132505-ea4-new-things-study.md. Everything below is file-proven, checked against the EA3 catalogs (bricks.json, brick_sizes.json, components.json 398 types, materials.json, external.json), the 455 in-game catalog, and the viewer's port-types.json. Changelog cross-check: ea4-changelog-cl18263.md in this folder.

## Confirmed new in EA4

### B_Joint_Bearing_Interactive_Micro / BrickComponentType_Internal_Joint_InteractiveBearing (3 instances)
- The changelog's Interactive Bearing, micro size. Player-clickable/draggable bearing.
- As placed: basic brick, dir 4 rot 1, color [158,38,52], BMC_Plastic intensity 5, visible, full collision all channels. Stored open (CurrentAngle ~180, LimitAngle 180).
- Stored data (all fields): DragAxis=EBrickDragAxis::Both(2), ClickDirection=EBrickClickDirection::InteractSide(2), ClickSpeed 360, ClickDamping 1, Sensitivity 10, Power 1000, Damping 10, ProximityTolerance 8, bLimitAngle true, LimitAngle 180, bAnglesArePercentages false, bReversed true, bStickShut true, bStickOpen true, bAutoClose false, AutoCloseTime 3, bToggled false, bOpenedClockwise false, bEnabled true, OpenSound/CloseSound/LockedSound null, CurrentAngle ~180.
- Observed wire ports in this specimen (outputs only; nothing wires INTO it here): bHeld, CurrentAngle, HoldingCharacter. The changelog's Link port is not exercised; input inventory unobserved.
- Joint links: two with offset [0,0,-2] and rotation [0,0,+0.70710678,+0.70710678]; one identity.
- New enums: EBrickDragAxis, EBrickClickDirection (only value 2 of each observed).

### BMC_Lantern (material)
- Present in the specimen's material asset table at index 4: [Plastic, Glass, TranslucentPlastic, Glow, Lantern, Metallic, Hologram]. EA3 files carry only the other six.
- Zero bricks in THIS specimen use it. Existence and index confirmed here.
- **First actual usage, Dec 19, 2026 (dedicated specimen, dissections/20261219-133024-lantern-material-study.md):** Sean sent a single PB_DefaultBrick (full 10x10x12) carrying BMC_Lantern, color [28,71,255], **materialIntensity 5**. Lantern stores through the same (materialIndex, intensity 0-10) brick fields as the other six materials; no Lantern-specific stored field exists. Intensity 5 matches the Plastic native default, but n=1: no distribution, and whether Lantern emits light / how it renders is still unobserved (needs a swatch row and/or an in-game capture).

### Wire port labels (EA4 Connector feature) - first populated witness Dec 19, 2026
- The CL18263 changelog's "Editable wire output port labels in the Connector tool" exists in storage as a label table inside the component chunk SoA (BRSavedComponentChunkSoA): WirePortLabelBrickIndices []u32, WirePortLabelComponentTypeIndices []u16, WirePortLabelPortIndices []u16, WirePortLabels []str, WirePortLabelColors []BRSavedBrickColor. The fields are present in the base schema of every CL18263 specimen checked (sampler, monorail, bonk button, train controller) but EMPTY in all of them; cake's Big Numbers demo (dissections/20261219-142617-wireless-study.md) is the first with entries: 5 labels, all on output ports, colors unset (compare outputs labeled "less"/"equal"/"greater"; two add Results labeled "a"/"b" after the input ports they feed).
- **Labels annotate wires; they do not replace or route them.** Every labeled port in the specimen also carries its ordinary wire, and every connection in the build is a wire record. No receiver-side labels, no channels, no string pairing. Sean's "wireless" reading of this specimen is not supported by the file. Our viewer parser decodes but does not surface these arrays (tooling gap, noted in the study).
- **Labels are source-keyed and do not travel downstream (Dec 19, 2026, dissections/20261219-142823-labeled-rerouter-study.md):** a solo copy-out of the demo's "less"-fed rerouter (B_1x1_Reroute_Node at the demo brick 2's exact position, owner cake) contains no label and no wire; all five label arrays empty, and BrickComponentData_Rerouter is a fieldless struct, so the chunk label table is the only place a label can live. The "labeled rerouter" Sean sent was labeled only by association with its labeled source port.

### bIndestructible (entity data field)
- All 18 dynamic-grid entities in the specimen carry "bIndestructible": false. Absent from EA3 game-authored entity data (Wasp). Matches the changelog's Indestructible applicator option. Only false observed.

## In the specimen but NOT new (EA3-cataloged; rich stored-form samples)
- B_Joint_RigidBearing_Micro / Component_Internal_RigidBearing, 11x: Smooth interp, TargetAngle==CurrentAngle as stored, poses -45/-60/45/180/0, SmoothTime 0.1 or 0.02, invisible and collisionless; TargetAngle wired in, bStopped wired out.
- PB_MicroRigidSliderJoint / Component_Internal_RigidSlider, 4x: stored sizes [5,1,1], [3,1,1], [2,1,1], [2,1,1]; joint bricks sit in the static main grid with links to dynamic child grids (test-03 arrangement at micro scale).

### Ball Joint, micro (B_Joint_Ball_Micro) - witnessed Dec 19, 2026 via the rope specimen
- **Second EA4 specimen of the day** (dissections/20261219-133809-rope-study.md): a 12-segment rope by vivimeshi built entirely from B_Joint_Ball_Micro joints. BrickComponentType_Internal_Joint_Ball stored form, identical on all 12: bLimitAngle false, LimitAngle 0, CurrentAngle 0, bAnglesArePercentages false, bReversed false, Damping 1. No TargetAngle or power fields: this is the family's free member. Absent from every EA3 catalog.

### Ball Joint family, complete sampler - witnessed Dec 19, 2026 via Sean's sampler prefab
- **Later the same day** (dissections/20261219-184124-ball-joints-study.md): Sean sent all eight ball joint bricks on one plate at factory defaults (9 bricks, 8 components, 0 wires, 0 entities, 0 links, CL18263). The whole family is now witnessed at file level: B_Joint_Ball, B_Joint_Ball_Motor, B_Joint_Ball_Rigid, B_Joint_Ball_Servo, each plus its _Micro variant. Micro and full-size bricks of a kind share one data struct and identical defaults; size is only in the brick asset.
- Motor (BrickComponentData_BallJointMotor): SwingSpeedX 0, SwingSpeedY 0, bEnabled true, Speed 60, Power 10, plus the bearing tail (bLimitAngle false, LimitAngle 0, CurrentAngle 0, bAnglesArePercentages false, bReversed false, Damping 1). The free BallJoint struct is that tail alone, with no bEnabled, and matches the rope's working form exactly.
- Rigid (BrickComponentData_BallJointRigid): TargetRotation (Pitch/Yaw/Roll, zeroed), InterpMode 2, SmoothTime 0.25, TopSpeed 0.
- Servo (BrickComponentData_BallJointServo): TargetRotation zeroed, bEnabled true, TargetAngle 0, Power 100, ActiveDamping 30, ForceLimit 0, bStopped false, plus the bearing tail. It carries both TargetRotation and the inherited single-axis TargetAngle; which drives is unproven.
- The install-docs API records (JointBall, JointBallMotor, JointBallRigid, JointBallServo) are confirmed in every checkable particular. Still unwitnessed for the family: joint links on the driven kinds or the full-size free ball, any wire into a ball joint (TargetRotation and SwingSpeedX/Y inputs rest on the docs), a posed or driven instance off defaults, and the semantics of LimitAngle/CurrentAngle on a 3-axis joint.

### Rails: B_RailMount + B_Joint_RailFollower_Inverted - witnessed Dec 19, 2026 via the monorail loop specimen
- **Third EA4 specimen of the day** (dissections/20261219-133858-monorail-loop-study.md): a prototype monorail loop by mablabo, 7 bricks total. Absent from every EA3 catalog.
- **B_RailMount / BrickComponentType_Internal_RailMount** (5x): the track is a wired graph of mount nodes, no rail segment bricks at all. Ports OBSERVED: `Front` (source) -> `Back` (target); the five mounts are wired into one closed cycle (#2 -> #3 -> #4 -> #1 -> #0 -> #2). Stored data (BrickComponentData_RailMount, identical x5 except bTrainNearby): ForwardBranch 0, BackwardBranch 0, RailAngle {Pitch 0, Yaw 0, Roll 0}, DetectionRange 10, bTrainNearby baked state (true only on the mount nearest the car).
- **B_Joint_RailFollower_Inverted / BrickComponentType_Internal_RailFollower** (1x): data struct **BrickComponentData_RailFollowerFree**: bAttached true, bFreeRotation false, RotationDamping 1, Damping 1, BranchOverride -1, CurrentPosition 1033.926. Attachment is component state (bAttached + a scalar track position), NOT joint links: the file has zero JointLink records.
- The car is a bare 60x60x12 slab 18 units above the follower brick: no seat, engine, controls, or wires; the Free form has no drive fields. CurrentPosition 1033.926 sits within 0.3% of the ring's mount-to-mount perimeter (~1037), consistent with an arc-length loop position (inference).
- Still unwitnessed in the rail family: Powered Rail Mounts, Motor/Servo/Rigid follower data classes, the non-inverted follower brick, any follower wire ports (the changelog's "follower wire outputs" are not exercised; only Front/Back witnessed), branch/switch construction, curved Rail bricks. Opened as open-items #52.
- **The "train controller" is NOT base game (Dec 19, 2026, dissections/20261219-142309-train-controller-study.md):** Sean sent a lone `train_signals:train_controller_gate` brick (owner Pentaplox, his own copy-out, CL18263). Its bundle.json records Required mod dependencies: `train_signals` "Train Signals" v0.2.0 (the brick's owner mod) and `lib_helpers` "Luau Helpers" v0.4.3. Component `train_signals-train_controller` / `CompData_train_signals-train_controller`, stored entirely default: Station "" (str), PreviousCar 0 (i64), TrainName "" (str), TopSpeed 0 (f64), Acceleration 0 (f64), Braking 0 (f64), OwnSpeeds "" (str). Zero wires, zero other bricks: no ports exercised, no drive path, no connection to the base-game rail graph shown. It settles nothing on #52; it is the lab's first mod-added brick in a prefab (see the mod-content section below).

## Mod-added content witnessed in a prefab (EA4 Luau mods)

### train_signals:train_controller_gate - "Train Signals" mod v0.2.0 (Dec 19, 2026)
- First mod-added brick at file level (study above). Namespaced asset name (`train_signals:...`), namespaced component type and data struct; absent from every EA3 catalog and from the base game. The prefab's bundle.json `dependencies` array records required mods (modId, display name, version, type Required, order After, bAutoDetected true): `train_signals` "Train Signals" 0.2.0 and `lib_helpers` "Luau Helpers" 0.4.3.
- Filing rule earned: any asset with a `namespace:name` form is mod content, not base game; read bundle dependencies before cataloging anything from such a file. Mod component ports and logic live in the mod's Luau code and do not appear in an unwired prefab copy-out.

### lib_bignum gates (big_add / big_compare / big_power) - "Big Numbers" mod v0.2.0 (Dec 19, 2026)
- Second mod witnessed in a prefab (after train_signals), in two forms from the same author, **cake**: a wired arithmetic demo and two loose single bricks. All bundles record Required, auto-detected dependencies `lib_bignum` "Big Numbers" 0.2.0 (the gate owner) and `lib_helpers` "Luau Helpers" 0.4.3 (the same helpers id/version Train Signals requires). Absent from every EA3 catalog, brz-tool's catalog, and the viewer's port types; mod content, filed as mod.
- Assets `lib_bignum:big_add_gate` / `lib_bignum:big_compare_gate` / `lib_bignum:big_power_gate`; components `lib_bignum-big_add` / `-big_compare` / `-big_power`; data structs CompData_lib_bignum-big_add {A str, B str}, -big_compare {A str, B str}, -big_power {Base str, Exponent str, Modulus str}. Arbitrary-precision integers carried as decimal strings, a capability base-game f64/i64 math does not have. A `lib_` math library beside `lib_helpers` suggests an emerging mod-library layer.
- The wired demo (study: dissections/20261219-142617-wireless-study.md): the demo stores 2^100 = 1267650600228229401496703205376 verbatim and compares 999999999999999888999 against 999999999999999999, both past f64 exact-integer range. Ports exercised: add A/B in, Result out; compare A/B in, Greater/Equal/Less out; power Result out (parameters are stored fields).
- The loose bricks (studies: dissections/20261219-142806-bignum-compare-gate-study.md and dissections/20261219-142811-bignum-power-gate-study.md): two single bricks copied 5 seconds apart from the same session, each 1 brick / 1 component / 0 wires. `lib_bignum:big_compare_gate` (bounds 12 x 10 x 4 full): A `"999999999999999888999"` (21 digits, past u64) vs B `"999999999999999999"` (18 digits); A > B exactly. The file's wire port table names three outputs: Less, Equal, Greater. Input writability unattested. `lib_bignum:big_power_gate` (bounds 10 x 10 x 4 full): Base `"2"`, Exponent `"100"`, Modulus `""` (empty; no-modulus reading is inference). The exact result 2^100 (31 digits) is not stored; this file's wire port table is empty, so the result port is entirely unwitnessed.
- Not a pair as a circuit: the loose bricks carry no wires, no shared labels or channels in either file; siblings from one library only. No open item settled or opened.

## Named in the changelog but NOT in these specimens (still unwitnessed at file level)
Curved Rail bricks, Ball Joint links and driven instances (all eight ball bricks and their data structs are witnessed at defaults, see above; links, wires, and off-default instances are not), the Draggable component, the inverted/smooth tile family, the Brick/Component manipulation gates, Player Rule and Team Rule gates, Music Reference, Bot AI Reference / Set Bot AI, Get Drop Contents, wire function references as a standalone specimen (narrowed later the same day: callable chips were witnessed in microchip wiring in the Steve mechsuit, see the closing section). Powered Rail Mounts, all Rail Follower kinds and forms, and Interactive Sliders left this list on Dec 19, 2026, witnessed by Sean's rail and interactive sampler, see the closing section. The full-size flexible PB_InteractiveSliderJoint also left this list on Dec 19, 2026, witnessed by Sean's second sampler, see the closing section. The resizable Octo brick also left this list on Dec 19, 2026, witnessed by Sean's final EA4 plate, see the closing section.

## Later Dec 19, 2026 specimens
Specimens Sean sent after the ones above, each written up in the lab (~/workspace/brickadia-lab/dissections/ and reference-library/). Recorded here so this file's witness picture stays current; the full studies carry the detail.

### Steve mechsuit (Border_Elite) - dissections/20261219-163222-steve-mechsuit-study.md
- Callable chips witnessed in the wild: chip 319 nested inside chip 318, its boundary ports storing EA4 CallableDefault/CallableMirror fields on inputs and CallableDefault/CallableResult on outputs. This is the wire function reference / callable microchip feature from the changelog, witnessed in microchip wiring, not as a standalone specimen.
- First stored form of the gyroscope component: a B_Gyroscope brick (BrickComponentData_Gyroscope) sitting unwired inside chip 318. What grid a chip-hosted gyroscope acts on is unsettled.
- First stored forms of the Sweep_V2 gate (two instances, one ground-proximity check inside the chip, one players-only attack sweep on the head grid).
- The pilot is shrunk by Character SetScale 0.2 while seated and restored to 1.0 on exit.

### DUOLITH-90 dual-deck turntable (Harry Covert) - dissections/20261219-143601-duolith-90-study.md
- Joints wired as sensors: a Motor's CurrentAngle and a Slider's CurrentPosition feed control logic as continuous inputs.
- Audio architecture is fixed emitter per track: 16 AudioEmitters, one track each, gated by bEnabled from a decode plus deck power. The right pattern for small fixed track sets.
- First chip-to-chip bus in the library: a master chip drives a slave audio chip entirely through labeled Microchip Input/Output boundary ports in the EA4 callable stored form.

### /Size command chip (PyroNicampt) - reference-library/size-command-foreachmap-animator.md
- A chat-command player resizer: per-player animation state packed into one MapVar string (start, target, elapsed, duration, easing), advanced by a 0.01 s clock through a ForEachMap whose body is a second chip applying Character SetScale per tick.
- Design scar recorded: the ForEachMap stores an abort with reason CollectionModified, because the body mutates the map it iterates.

### Sticker album wall (Dread) - reference-library/sticker-album-textdisplay-glyphs.md
- 947 TextDisplay glyph tiles from one repeated recipe: an identical PB_DefaultMicroBrick plus one Component_TextDisplay, byte-identical across all 947 except the Text string. TextDisplay glyph art proven at wall scale.

### Rail family and interactive sampler (Sean) - dissections/20261219-185028-catalog-bricks-study.md
- The whole rail family at factory defaults on one plate (39 bricks, 38 components, 0 wires, 0 links, CL18263): B_RailMount and B_RailMount_Powered, each full and micro, with serialized structs (powered adds bEnabled, Speed 1, Power 10, bCanIncreaseSpeed true, bCanDecreaseSpeed false, and no Control field, matching the API).
- All 16 rail follower bricks: Free, Motor, Rigid, Servo, each in full, Inverted, Micro, and Inverted Micro asset forms, one shared base field set (bAttached, bFreeRotation, RotationDamping, Damping, BranchOverride -1, CurrentPosition) plus kind fields (Motor: Speed 1, Power 10, Control_DriveAndSteer; Rigid: Speed 0 only; Servo: TargetPosition, Power 100, TopSpeed 0, Exponent 2, bStopped). Asset form changes nothing in the record.
- Interactive sliders witnessed: PB_MicroInteractiveSliderJoint (BrickComponentData_InteractiveSlider, docs defaults verbatim) and PB_RigidInteractiveSliderJoint plus its micro (BrickComponentData_RigidInteractiveSlider, target-holding rigid tail). Rigid interactive bearings in both sizes too (BrickComponentData_RigidInteractiveBearing, OpenAngle 90). Interactive bearings at factory defaults in both sizes; their struct stores bToggled, and their values match the docs defaults, unlike the configured sampler-floor instances.
- Also on the plate: two loose wheel entities, Entity_Wheel_Offroad1 and Entity_Wheel_Offroad2 (new entity types for our records, HighFrictionTire, unattached), and the aerodynamic surface pair (the Vertical variant's component type name is new to our catalogs; not EA4 content).
- Still open after this specimen: a driven base-game train, curved Rail bricks, Draggable, the Octo, inverted tiles, the full-size flexible interactive slider, and any wire or link on any rail follower. (The full-size flexible interactive slider left this list later the same day, witnessed by Sean's second sampler, see below.)

### Synth speakers - dissections/20261219-172856-synth-speakers-study.md, reference-library/synth-audio-descriptors.md
- Six B_1x1F_Speaker bricks, each holding one BA_Synth BrickAudioDescriptor in an ordinary Component_AudioEmitter at default settings: Triangle, Sawtooth, Noise_Pink, Sine, Noise_White, Square.
- The descriptors exist and load in a standard emitter; their acoustic parameters (root pitch, duration, looping, oscillator versus baked loop, musical pitch tracking) are unverified. Nothing public documents them; they can only be settled in game.

## Docs layer (install API, CL18263)

Everything in this section comes from the game's own install API data (Brickadia.api.json, CL18263), not from a specimen. It is docs-layer-only: the port maps below describe what the API exposes, and specimens for these components are still outstanding. Docs names are camelCase; serialized names in files carry the b prefix where applicable. That is a layer difference, not a conflict.

### Draggable (component)
- Doc: "Freezes the mouse look of a player holding interaction on the brick and outputs their mouse movement."
- Inputs: allowNearbyInteraction, hiddenInteraction, promptCustomLabel, dragAxis.
- Outputs: movement, held, holdingCharacter, movementX, movementY.

### JointInteractiveBearing
- Players click to toggle it open or closed, or hold interact and drag the mouse to rotate it.
- Ports in: dragAxis, clickDirection, clickSpeed, clickDamping, sensitivity, power; also openSound, closeSound, proximityTolerance, stickShut, stickOpen, enabled, lockedSound, autoClose, autoCloseTime.
- Ports out: toggled, held, holdingCharacter; and a link output with control kind "JointLink".
- Cross-reference: Sean's joint sampler specimen (see the Confirmed new in EA4 section above) witnessed this component at file level with observed outputs bHeld, CurrentAngle, HoldingCharacter only; the docs give the full port surface here.

### JointInteractiveSlider
- Same pattern as the bearing, for sliding: click to move between ends, or hold interact and drag.
- Ports as the bearing, minus clickDirection, plus the same JointLink-typed link output.

### JointRigidInteractiveBearing
- Doc: sets its own Target Angle, and nothing can push it off that angle.
- Ports in: clickDirection, openAngle, proximityTolerance, enabled, lockedSound, autoClose, autoCloseTime, openSound, closeSound.
- Ports out: toggled; link (JointLink).

### JointRigidInteractiveSlider
- Sets its own Target Position, and nothing can push it off that position.
- Ports in: proximityTolerance, enabled, lockedSound, autoClose, autoCloseTime, openSound, closeSound.
- Ports out: toggled; link (JointLink).

### The JointLink port
- Editor-relevant fact: on these interactive components the API exposes the joint link as a port (the JointLink-typed link output), where ordinary joints store links as separate records.

### Slider family and socket sampler (Sean) - dissections/20261219-185410-slider-socket-sampler-study.md
- Sean's second sampler plate (69 bricks, 68 components, 0 wires, 0 links, 2 entities, CL18263) repeats the rail family and interactive joints from the first sampler value for value, and adds the pieces that sampler missed.
- The full-size flexible PB_InteractiveSliderJoint (stored [5,5,1]) is witnessed, record value-identical to the micro form; the interactive slider family is now complete at file level.
- The plain PB slider family is complete at factory defaults in both sizes: Slider (bare tail), MotorSlider (Speed 60, Power 10), ServoSlider (Power 100, Exponent 2, bStopped), RigidSlider (InterpMode 2 tail), full [5,5,1] and micro [1,1,1].
- First specimen witness of B_Joint_Socket and B_Joint_Socket_Micro (EA3-era assets): Component_Internal_Socket with an empty BCSComponentDataBase record; the API describes it as marking where a disconnected joint's target can connect again.
- Plain wheel joints B_Joint_Wheel and B_Joint_Wheel_Micro at defaults: their struct differs from the suspension variant's by exactly three fields (no bWheelVisible, SuspensionOffset, or SuspensionLength).
- NOT in this specimen: Draggable, the resizable Octo, inverted tiles, curved Rail bricks. Those four remain unwitnessed at file level.

### Final EA4 plate (Sean) - dissections/20261219-185843-final-ea4-plate-study.md
- Sean's final sampler plate (23 bricks, 0 components, 0 wires, 0 links, 0 entities, CL18263) is an Octo census plate on his blue plate brick.
- The resizable Octo is witnessed: PB_DefaultOcto (procedural, absent from the EA3 catalog) in four distinct stored sizes, [5,5,2], [10,10,30], [10,10,2], [15,10,22]. The stretched pair ([10,10,30] and [15,10,22]) matches no catalog entry and proves free resizing in footprint and height; the flat pair sits at the two flat stock footprints. The Octo obeys the standard size quantization (full X/Y divisible by 10, full Z divisible by 4).
- Sean's ground truth with the plate: "only two octo bricks can be resized." The file confines resizability to PB_DefaultOcto; the plate's nine B_ Octo variants (B_1x and B_2x T, T_Inv, 90Deg, 90Deg_Inv, B_2x_Octo_Cone, two instances each) are fixed-size basic bricks.
- NOT in this specimen, checked explicitly: Draggable (the file's component table is empty), inverted tiles (no tile assets at all; the _Inv names present are inverted Octo variants), curved Rail bricks (no rail assets at all). Those three, plus a driven base-game train, remain unwitnessed at file level.

## Addendum, Dec 20, 2026: JVS Manhole Cover (CL18323 gallery file)

Two corroborations from a real EA4 gallery file dissected
in the lab (JVS Manhole Cover, created Dec 20, 2026; full
study in the lab's dissections folder):

- Its GlobalData material table carries all 7 materials
  including BMC_Lantern at index 4, matching the Wirescript
  2.7.0 finding that BrickMaterial gained Lantern as a
  seventh member. Table presence only; no brick in the
  prefab uses it.
- Its TextDisplay component data carries the background-box
  fields (BackgroundColor, BackgroundPadding,
  BackgroundCornerRadius, bBackground) in the wild,
  matching the CL18366 hotfix line about background box
  options for the Display Text gate.
