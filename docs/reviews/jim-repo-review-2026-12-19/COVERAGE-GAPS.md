# Coverage gaps: master settled claims with no public-layer counterpart (Jim, Dec 19, 2026)

Jim's master-vs-public coverage gap list, Dec 19, 2026: settled claims in the master (docs/review.md) with no counterpart in the public layer (README.md, bricks.md, engineering.md, index.html) at repo head 75eb63a8. Bungo's dispositions follow each group. Filed Dec 19, 2026.

## Jim's list

### Bugs, removals, limits, and behaviour
- BrickChanged / BrickRemoved (review.md L137): they lost their brick output; index.html still lists brick: brick. Jim cautions that review.md L137 itself contradicts the Dec 18 correction in the site census, section G, finding 33, and says to fix review.md, not index.html.
- EndRound removed (L141), replaced by PlayerWins / TeamWins; zero hits for EndRound in the public layer.
- Sweep bodyPartsOnly / bOnlyHitPlayerBodyParts removed (L165); zero hits in the public layer.
- String and array limits (L57, L220): the 32,768-byte string cap, the 8,192-char fold limit, and the 65,536 WS127 note. index.html still calls the 32 KB and 65,536 figures "Not verified" (zero hits for 32,768, 8,192, WS127, @display). Test-06 verified arrays up to 10,000.
- Sweep collisionChannel enum 0 to 8 (L165), default 8 = NoAdditionalRestriction; zero hits in the public layer.
- ControllerLeft userId teardown stability (L134): index.html mentions userId; zero hits for disconnect or teardown stability.
- Audio asset-class split (L169): index.html has BrickOneShotAudioDescriptor; zero hits for BA_MUS_ or BrickAudioDescriptor.
- Random overloads (L173): component-wise vector, rotator, quat, and color rolls only summarized lightly.

### Serialized and layer-split IDs and port tables
Zero hits in all four public files for each of the following:
- Timer / Stopwatch serialized IDs (BrickComponentType_Stopwatch, B_1x1_Gate_Stopwatch, WireGraphPseudo_Timer, L123).
- EnumToInteger / IntegerToEnum plus bWrap (L175).
- Queue (Ticks) / (Seconds) serialized ports and the no-Wirescript-builtin note (L181).
- CallableEntry_Function / _CountFor / _ForEachArray / _ForEachMap, IterationsExecuted, bAborted (L187).
- BrickComponentType_Expr_DeltaTime (L174, L244).
- BrickComponentType_WireGraph_PlayAudioAt, bSpatialization, PitchMultiplier, VolumeMultiplier (L169).
- SendGlobalCustomEvent vs owner-scoped personal events (L140, partial).
- Get Player serialized IDs (L176).
- admin-gates.json / bIsAdminGate scope correction (L16, L54).

### Serialized catalog corroborations (census B1, L223 to L230)
Zero hits in the public layer for:
- Component_Internal_WheelEngine, ArcadeResponseTime, bDisableInWorldControlDiagnostics (L223).
- Seat Control Splitter bPressedC / E / Q (L224).
- Rigid Bearing / Slider bStopped, bWelded, bAnglesArePercentages, bPositionsArePercentages (L225).
- The "no wire outputs" note for Aero Surface, Wheel Joint, Gyroscope, Thruster (L229).
- Wheel Joint DriveDampening vs DriveDamping / SuspensionDamping spelling split (L230).

### Wasp addendum and micro-wedge geometry
Zero hits in the public layer for the Wasp addendum items (Dec 18, L246): Component_Internal_Servo stored fields plus live TargetAngle; BrickComponentType_Dampen Target / Value plus SmoothTime plus Vector4 Velocity; serialized Exec_Entity_Get / SetVelocity and AngularVelocity fed by ReadBrickGrid; SeatControlSplitter struct BrickComponentData_Internal_InputSplitter_V2; Tween enum instances; TextDisplay.Rotation at 100 Hz; Thruster Force as a live wire input.
Also zero hits for PB_DefaultMicroWedgeInnerCorner, PB_DefaultMicroWedgeOuterCorner, and the PB_DefaultMicroWedge geometry rules (L189 to L191).

## Bungo's dispositions

### BrickChanged / BrickRemoved: NO ACTION
Bungo checked the master. The review.md Brick Changed / Brick Removed row already carries the Dec 18 correction inline: the events bind `brick` and `character`, and the earlier lost-output claim is marked superseded there. index.html agrees with the corrected form. Jim's caution appears to rest on a stale line read. Nothing to fix on either side.

### String limit: REAL sync item (array figure is not)
index.html L443 calls the 32 KB string limit "Not verified," but the 32,768-byte cap is settled in our records. Upgrade that badge at the next sync.
The array figure is different: index.html L437's 65,536 stays honestly unverified. Test-06 proved arrays up to 10,000 elements with no cap found; that proves a floor, not the 65,536 figure. Only the phrasing could note the proven floor at sync.

### Serialized-ID and port-table gaps: LAYER-APPROPRIATE, not defects
The public beginner layer deliberately omits brdb serialized names except where sourced; index.html's own honesty note says so. The serialized-ID groups, the census B1 corroborations, and the Wasp addendum items live in the master and engineering layers by design. They become sync items only if the public layer's scope changes.

### Master-only knowledge: engineering-layer candidates at sync
EndRound removal, the Sweep removals (bodyPartsOnly), the collisionChannel enum, ControllerLeft userId teardown stability, and the audio asset-class split are genuine master-only knowledge. They are candidates for the engineering layer at the next sync, not for the beginner guide.
