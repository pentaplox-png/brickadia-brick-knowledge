# Discord Sweep, Dec 19, 2026

Source: read-only sweep of the official Brickadia Discord (server ID 341536616759820298), run Dec 19, 2026, 3:17 to 3:29 PM EST. Nothing was posted, reacted to, or changed.

How to read this file: official statements (developers, staff, announcements, the published changelog) are in sections 1 and 2 and are labeled with who said them and where. Section 3 mixes official statements with community material; the community items there are labeled as community where they appear. Community claims are in section 4 and are labeled as community claims. A community claim is not a verified fact until it is checked in game or against a file. Sweep limits are at the end, in section 6.

## 1. Official: the EA4 / CL18263 changelog

Source: the official changelog on the brickadia.com blog, by durb and Zeblote, Dec 19, 2026, announced in #news on Dec 19, 2026, 11:09 AM EST by Brickadia Admin. This is the same changelog already filed in ea4-changelog-cl18263.md; this section records what the sweep read, grouped by topic.

### Terrain

- New Wilds map with procedural brick terrain, ocean, and Luau-scripted biomes.
- Instanced foliage can be edited into real bricks.
- New Drill tool.
- Terrain Settings live under Edit Game, with a live biome map preview and support for mod biomes.
- Hosts can edit a world's Luau terrain scripts and regenerate the terrain live.
- Terrain scripts save with the world and download to joining players.
- Chat commands /ClearTerrain and /ClearTerrainNear.
- Terrain editing has its own permissions.

### Destruction

- Multiplayer destruction: explosions, craters, vehicle crushing.
- Destroyed bricks become physics and GPU debris that floats on water.
- Destruction presets: Off, Light, Full, Custom. Light restores at round end. Full is permanent and includes fragmentation.
- An Indestructible option in the Applicator. This matches the bIndestructible field found in our specimen files.
- Save During Full Destruction server setting, off by default.
- Explode When Destroyed component.
- Demolitions prefab pack and a Destructible City showcase.
- Brickzilla mod and game mode.

### Mods and Luau

- Initial Luau modding. Mods can add or modify weapons, bricks, logic gates, wire components, biomes, and game modes, but not custom models.
- Server scripts subscribe to hooks and call gameplay APIs.
- Live multiplayer Hot Reload with Ctrl+Alt+R.
- Built-in content moved into a base package that mods can extend or override.
- A Mods window in game: browse, create, remix, install, publish.
- Players auto-download a server's active mods on join.
- Localization support.
- Offline Luau API docs and automatic type definitions.
- brpack CLI for .brz and .brdb files; brshell Windows shell extension.
- Avatar and Mod galleries; a Discover page with tag filtering.
- An AI disclosure dropdown when publishing (matches the "aiDisclosure" field in CL18263 bundle files).
- galleryMod Steam launch links.

### Rails and joints

- Rail Mounts, Powered Rail Mounts, and curved Rails.
- Rail Followers: Standard, Motor, Servo, Rigid, in full and micro sizes.
- Vehicle engines can drive rail motors.
- Rail mounts expose follower wire outputs.
- Ball Joints (Standard, Motor, Servo, Rigid), full and micro sizes.
- Interactive Bearings and Sliders, plus Rigid variants.
- Draggable component.
- Interactive joints support click and drag modes, locking, sounds, and a Link port for synced double doors.

### Wires

- Editable wire output port labels in the Connector tool.
- The Connector explains why a connection cannot be made.
- Wire function references, and direct wiring into callable microchips.
- Counter Reset input; Count 0 means indefinite.
- New loop and function microchip boards place the entry gate automatically at the top-left.
- Microchip boards auto-expand.
- Wires leave collapsed microchip ports from the side.
- Make Color Oklab is unclamped.

### New gates

- Brick and Component gates: query, place, delete, move, rotate, resize.
- Player Rule and Team Rule gates.
- Music Reference, Bot AI Reference, Set Bot AI, Get Drop Contents.
- Inventory gates work with item stacks.
- Title and Text on Show Hint, and Role Name on Has Role, are wireable.

### Bricks and materials

- Lantern material.
- Resizable Octo brick; fixed octagonal bricks were converted to it.
- Inverted Tile family and Smooth Side Wedge Tile.
- Catalog reorganization: Joints split into Bearings, Sliders, Ball Joints and more; Pole moved to Micro-Bricks.
- Procedural shader bevels replace texture bevels.

### Vehicles

- Hold left or right while upside down to roll upright; this replaces the floating flip behavior.
- Vehicle Camera Assist.
- Per-wheel friction multiplier.
- Engine Lift Multiplier split into Horizontal and Vertical, with migration of old values.
- A checkbox to silence legacy wheel setup warnings.
- Wheel joints without an engine roll freely.
- Sleeping wheeled vehicles wake when the ground changes beneath them.

### Physics and bots

- Per-channel collision flags.
- Physics runs in parallel by default.
- Gyroscopic torque.
- Brick collision storage rewritten; ghost collisions on brick seams significantly reduced.
- Bots: multithreaded voxel pathfinder, custom Bot AIs, wire and Luau interaction, spawn scale and nametags.

### Inventory and prefabs

- Full Inventory screen with item stacking.
- Item dropping, including on death.
- Item Spawn renamed to Item Pickup.
- Brick, Entity, and Prefab Pickup components.
- Prefab Groups: placed prefabs stay grouped, tools act on the group, Hammer right-click ungroups.

### Worlds and BRZ files

- The -WorldFile launch option accepts .brz worlds.
- A dedicated server stays up in an empty world if the requested world fails to load.
- File locking.
- Engine updates: Unreal Engine [starting version UNVERIFIED; 5.8.4 not corroborated in changelog] to 5.10.0, FSR [version UNVERIFIED; 4.1.2 not corroborated], DLSS [version UNVERIFIED; 8.9.1 not corroborated], PhysX 5.13, zstd 1.6.0.
- -RemoteConsole over TCP.
- br.DrawDebug.Collision visualizes colliders.

## 2. Official: developer posts in #dev-media

Channel: #dev-media (developers only).

- Dec 13, 2026, Sixmorphugus, on wire labels: "you can now tidy messy wires without rerouters by clicking a wire and giving it a label, which will hide the middle part of the wire and take it into/out of a text label instead." Note: this is the developer description of the feature. Sean's editor ground truth differs in detail: the label renders as a tag on the output port covering the start of the wire, and clearing the label shows the wire again. See docs/ea4-new-content-from-specimen.md for verified BRSavedComponentChunkSoA wire-label behavior (source-keyed annotations only; no wireless routing)
- Dec 15, 2026, Zeblote: "microchip inputs are no longer required to wire external data into loops," posted with an image of a loop. This is relevant to our chip practice. File it as an official claim to verify, not as a rule change: our builds keep the microchip boundary brick rule until a game test says otherwise.
- Dec 12, 2026, Zeblote: ghost collisions on brick seams. "ghost collisions on seams between bricks are finally a thing of the past!"
- Dec 12, 2026, Zeblote: a destruction demo became a full game mode, using destruction and Luau scripting to track progress, shared on the gallery.
- Dec 8, 2026, Zeblote: a 9-million-brick city running on a Steam Deck.
- Dec 16, 2026, vblanco (staff): terrains are fully customizable in Lua mods, with new biomes and world settings.

## 3. The Luau modding surface

There is no single modding channel. The surface is: #luau-modding (new for EA4, first messages Dec 19, 2026, 1:36 PM EST), the #luau-api-requests forum (new, 2 posts), #wires, the #guides-tools-etc forum, #dev-media, the blog, and an external community mod index.

### Official statements and staff answers

- #luau-modding pin, Zeblote, Dec 19, 2026, 3:04 PM EST: if you want to do something the game can already do but find there are no APIs or hooks for it, post it in #luau-api-requests.
- Docs location, Zeblote, Dec 19, 2026, 2:14 PM EST: the Luau docs are offline, in the install folder at Brickadia/Luau/Web/index.html. The in-game docs button opens it on the terrain tab.
- Tooling: the official Brickadia Luau LSP VSCode extension is on the VSCode Marketplace; a manual VSIX is at github.com/Brickadia/luau-lsp/releases/latest. It is not on Open VSX or code-oss: fiend asked, and Zeblote (Dec 19, 2026) said he had never heard of code-oss and can check later. The manual VSIX route means manual updates.
- PyroNicampt (moderator), Dec 19, 2026: pointed to the docs path index.html#/content/alias/Prefab.
- Mod file layout, Fly, Dec 19, 2026 (community member, posting a working example): a mod folder with assets/terrain/biomes/basic_hills.luau; content is registered with mod-id-prefixed paths, for example Content.TerrainBiome.Define("fly_test_mod:biomes/basic_hills", {file=..., displayName=LOCTEXT(...), description=LOCTEXT(...)}).
- announce vs print, PyroNicampt (moderator), Dec 19, 2026, 2:52 PM EST: use announce instead of print to post in chat instead of the console log.
- LSP gap, Zeblote, Dec 19, 2026, 2:19 PM EST: biome support was added to mods but initially forgotten in the LSP; the extension was updated the same day. BlueStaggo (community) fixed a Terrain.d.luau placement conflict by restarting VSCode after the update.
- Terrain system warning, vblanco (staff), Dec 19, 2026, 3:04 PM EST: the terrain script system is "a bit scuffed" because it was hooked into the modding system last minute; it needs better error messages and docs.
- Missing feature, vblanco (staff), Dec 19, 2026, 3:08 PM EST: texture samples in the biome system missed the deadline and "will come soon," so heightfield sampling from modded scripts is not in EA4.
- Hot reload gap, BlueStaggo (community, unconfirmed), Dec 19, 2026: hot reload does not work for biomes, against the changelog's general Hot Reload claim. Treat this as a biome-specific gap, not a general failure.

### API in use

Community examples unless marked otherwise. These are claims from working sessions, not verified by us.

- Terrain.registerBiome takes a name, label, color, covers, unresolved ranges, hills = Terrain.fbm(2400, 4), hillsHeight, and hillsPower.
- The shipped default Moss Hills example was broken as shipped (Fly, Dec 19, 2026). The fix, per Zeblote (Dec 19, 2026, 2:17 PM EST): the biome needs a label field, an unresolved = { { 280, 2400 } } entry, and Terrain.fbm(2400, 4) instead of Terrain.noise(2400, {octaves=4}).
- Failure mode, BlueStaggo (community), Dec 19, 2026: a biome that "gives no unresolved terms" errors out.

### Community mods index

- cake, #guides-tools-etc, Dec 19, 2026, 1:25 PM EST: mods.brickadia.dev and github.com/brickadia-community/mods hold source, docs, and licenses for community mods, focused on big public libraries that other mods build on. cake reviews and edits all code and tests locally. cake disclosed that AI was involved in the initial set.

### API requests (the official route)

Both in #luau-api-requests, by Lizard Beeboy, Dec 19, 2026:

- Persistent values (get and set) do not exist. The leaderboard is integer-only and is the current workaround. World-level persistence, separate from players, was also requested.
- Avatar get and set, plus a hook on avatar change: Zeblote replied "will add after hotfix."

## 4. Community techniques and help answers

All items in this section are community claims from #wires, #guides-tools-etc, and help threads. None are verified in game by us.

- Servo slider snapping, Zaxabock and toval, #wires, Dec 19, 2026: to snap a servo slider to fixed steps, run current position through multiply by n, round, divide by n, back to current position, with a weak servo, so a player can drag it by hand and it still settles on release. Concrete 4-step form: percentage, times 4, round, divide by 4, giving 0, 0.25, 0.50, 0.75, 1. The problem it solves: jitter when position is set every tick.
- Boids, toval, #wires, Dec 19, 2026: thousands of TextDisplay bricks inside a black box, with text offset moving the dots in 3D. Spatial hashing with precomputed 3-bin ranges, a single iteration over 9 cells, and spans copied into one contiguous array.
- FOV detection, rerere284, #wires, Dec 18, 2026: the featured wire tutorial world has the exact math. The same poster claims the Speaker brick has a look-at loudness setting, marked "iirc" by the poster.
- Wirescript tip, messem10, in cake's Wirescript thread in #guides-tools-etc, Dec 19, 2026: declare string vars with an explicit type, var iinput: string = "", because a bare "" is stored as null, has no type, and errors with WS004.
- Spawn fix after biome edits, PyroNicampt (moderator), Dec 19, 2026: place a Player Spawn brick, which the game looks for first. The asker confirmed it worked.
- Keybinds, PyroNicampt (moderator), Dec 19, 2026: keybinds are fully rebindable, including Pick Object.
- Avatar migration, fluorescent frog (community), Dec 19, 2026: add .bp files to Saved/Presets/Avatars/ and delete Saved/Avatars/.legacy_migrated.
- Casual-reading correction, N0VA, Dec 19, 2026, 2:44 PM EST: wished for "a train or just a rail system" hours after EA4 added exactly that. Rails are in.

## 5. Not found in this sweep

- The Luau Helpers library (lib_helpers), the Train Signals mod, and the Big Numbers mod were not found in any scanned channel. Our records of those three rest on prefab files only (the train controller specimen and cake's Big Numbers specimens, Dec 19, 2026). This sweep neither confirms nor contradicts them. They may live in the community mods repo, which the sweep did not open.

## 6. Sweep limits

- The pinned-messages panel did not open in the mobile web layout, so pins were verified only for #luau-modding, via its pin notice. Other channels' pin lists were not directly read.
- Image and video posts are reported by caption, not by content.
- The community mods repo (github.com/brickadia-community/mods) and mods.brickadia.dev were not opened.
