# EA4 Release, Changelog CL18263 (published 2026-12-19)

Source: https://brickadia.com/blog/changelog-cl18263-ea4-release/ (read in full 2026-12-19).
Devlog #9 (terrain deep dive) was already summarized separately. This note records only what changes our lab work. The 455-brick catalog is now the EA3-final catalog; EA4 adds to it.

## New joints (catalog additions)
- Rail Mounts, Powered Rail Mounts, curved Rails.
- Rail Followers: Standard, Motor, Servo, Rigid, in full and micro sizes. Vehicle engines can drive rail motors; rail mounts expose follower wire outputs.
- Ball Joints: Standard, Motor, Servo, Rigid, full and micro sizes.
- Interactive Bearings, Interactive Sliders (plus Rigid variants), and a Draggable component: players click or drag attached assemblies with the mouse. Click and drag modes, locking, sounds, and a Link port for synced double doors.

## Catalog reorganization
- Joints and Micro Joints split into Bearings, Sliders, Ball Joints, Wheel Joints.
- Vehicles tab renamed to Physics, with a Sockets category.
- Bricks and Micro-Bricks split into 0.2x and 1x sections; Pole moved to Micro-Bricks.

## New bricks and materials
- Lantern brick material (a 7th material for our materials census; also added to Text Display).
- Resizable Octo brick; existing fixed-size octagonal bricks converted to it.
- Inverted Tile, Inverted Smooth Tile, Inverted Side Wedge Tile, Smooth Side Wedge Tile, Inverted Smooth Side Wedge Tile.
- Bevels are now procedural shader-based instead of texture-based, fixing missing bevels on round and diagonal edges. (Viewer fidelity note: our synthesized bevels are now compared against a shader bevel in game.)

## Logic gates (biggest wiring changes)
- Brick and Component gates: query, place, delete, move, rotate, resize bricks from wires.
- Player Rule and Team Rule gates (Add, Remove, Has, Get and Set property).
- Music Reference, Bot AI Reference, Set Bot AI, Get Drop Contents gates.
- Wire function references and direct wiring into callable microchips. (Witnessed Dec 19, 2026 in the Steve mechsuit: a callable chip nested inside another chip.)
- Counter gate: new Reset input; setting Count to 0 counts indefinitely.
- Editable wire output port labels in the Connector tool.
- The Connector now explains why a wire connection cannot be made. (Directly relevant to our paste-refusal research: the game now names its reason in the editor.)
- Make Color: channel clamping removed, Oklab values pass through.
- Inventory gates renamed: the "Character" prefix dropped from inventory gate names. Add/Set Inventory Brick and Add/Set Inventory Entity gates work with item stacks.
- Show Hint Title and Text, Has Role Role Name now wireable.
- Loop and function microchip boards place their entry gate automatically (top left); microchip boards expand automatically to fit pasted/moved bricks; wires leave collapsed chip ports from the side.
- Callable microchip boards fixed: inputs/default changes between runs now update.

## Components
- Audio Emitter and One-Shot Audio Emitter: start/end trim and fade-in/fade-out controls. Later specimens: six BA_Synth descriptors witnessed in ordinary AudioEmitters (synth speaker copy-out, Dec 19, 2026; acoustic parameters unverified), and DUOLITH-90's fixed emitter-per-track pattern (16 emitters, one track each, gated by bEnabled).
- Text Display: Lantern material, rounded background boxes, axial facing mode. Later specimen: the sticker album wall, 947 TextDisplay glyph tiles from one repeated recipe (Dec 19, 2026), glyph art at scale.

## Vehicles and physics
- Wheel joints: per-wheel friction multiplier; wheels with no engine connected roll freely.
- Vehicle Engine Lift Multiplier split into separate Horizontal and Vertical Lift Multipliers; existing builds migrate automatically. (Check buggy engine data on next copy-out for the migrated fields.)
- Gyroscopic torque computation enabled (spinning wheels and flywheels stay stable). A gyroscope brick component is also witnessed at file level in the Steve mechsuit specimen: BrickComponentData_Gyroscope, sitting unwired inside a microchip; what grid it acts on from there is unsettled.
- Bearings and sliders enforce a minimum damping value.
- PhysX 5.13; brick collision storage rewritten; fewer ghost collisions on brick edges.

## Official tooling (affects brz-tool's niche)
- `brpack` command line tool for .brz and .brdb files, plus optional `brshell` Windows Explorer extension (thumbnails, folder browsing).
- `-RemoteConsole`: external tools connect over TCP to read logs and run console commands and Luau scripts on a running game or dedicated server.
- `br.DrawDebug.Collision` debug draw for exact colliders between brick grids.
- `-WorldFile` now supports .brz archive worlds in addition to .brdb databases.

## File format watch
- zstd updated to 1.6.0 in the engine. Our parser reads EA3-era files; the parser and brz-tool were validated against the initial CL18263 specimens on Dec 19, 2026 (the item 51 fix: CL18263 moved bundle.json/prefab.json from Meta/ to the archive root), and later saves still get watched for schema or compression changes.
- UE 5.10; brick renderer rewritten entirely (GPU-driven, mesh shaders); brick text is now GPU vector text (Slug library), sharp at any zoom.

## Terrain and destruction (headline systems)
- Wilds map: large-scale procedural brick terrain, ocean water, Luau-scripted biomes, instanced procedural foliage (editable into real bricks). Drill tool for sculpting. Hosts can edit a world's Luau terrain scripts and regenerate live; scripts save inside the world file. Still wanted: an EA4 terrain world save from Sean to dissect the script layer.
- Destruction: multiplayer brick destruction, explosions, craters, vehicle crushing, breakaway chunks, structural stress collapse; presets Off/Light/Full/Custom; Indestructible applicator option; Explode When Destroyed component; Demolitions prefab tab; Destructible City showcase world.
- Inventory: full Inventory screen, item dropping (incl. on death), Item Spawn renamed Item Pickup, new Brick/Entity/Prefab Pickup components. Prefab Groups keep placed prefab bricks grouped. Default Max Prefab Entities raised 10 to 25.
- Mods: Luau mods can add or modify bricks, logic gates, wire components, biomes, game modes (no custom models). The brick catalog is no longer a closed set.
