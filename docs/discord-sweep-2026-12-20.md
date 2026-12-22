# Discord sweep, Dec 20, 2026 (sweep #2)

Read-only pass over the official Brickadia Discord as GO0PY,
Dec 20, 2026, about 5:34-5:48 PM ET. Nothing posted or
changed. Scope per Sean's conditional (fired when Jim
confirmed he has no Discord access): #luau-modding,
#luau-api-requests, #news (the announcement channel; no
channel is named announcements/changelog/updates), and pins
in the building/logic channels. Staff statements first;
community claims are labeled and unverified in game.

## The pins gap

The pinned-messages view for #wires and the building
channels (#builders-guild, #lookat-my-prefabs,
#lookat-my-worlds) could NOT be opened in the sweep browser
(the narrow window's Discord header exposes no pin or
search button, and keyboard search did not open). The only
pin verified is in #luau-modding: Sixmorphugus (staff)
pinned PyroNicampt's Dec 19, 12:19 PM message on reaching
the mods menu and the documentation. Whether any pin in
#wires or a building channel is new since Dec 19 is
UNVERIFIED, not "no change".

## #news: EA4 hotfixes since the Dec 19 sweep

- CL18263 (EA4 release), Dec 19, 11:09 AM: the release
  itself, already covered by the changelog doc.
- CL18323 (hotfix), Dec 19, 5:43 PM: Luau gains Role
  objects with role lookup, grant, and revoke APIs on Game
  and Player; icon/screenshot added to the Brickzilla mod.
- CL18348 (hotfix), Dec 19, 11:51 PM: Luau gains
  Prefab:Spawn and Prefab:Place (spawn dynamic prefabs or
  place prefabs into brick grids without a player or
  transaction); fixed cloned mod logic gate bricks sharing
  the wrong gate icon.
- CL18366 (hotfix), Dec 20, 1:01 PM: Timed Destruction and
  Full Destruction starter game modes; Linear Damping and
  Angular Damping settings on dynamic brick grids and
  physics entities (also exposed in Luau as massScale,
  linearDamping, angularDamping); Display Text gate gains
  background box options (also in Luau DisplayText); fixed
  rail followers being able to move the global brick grid.

## #luau-modding (channel created Dec 19, 2026)

Staff (Zeblote unless noted):
- The Luau preview is NOT final: "don't ship your mods yet,
  they may not work after the next update"; some APIs might
  change; the channel is a preview and things can break at
  any time (Dec 19, repeated overnight in short form:
  "Please read the changelog, everything else is wrong").
- The API docs are generated from comments in the source
  code and were not finished at launch (Dec 19, 2:26 PM).
- The docs website will be at docs.brickadia.com and
  searchable; it goes live when the update releases
  (Dec 19, 2:30-2:32 PM).
- Sixmorphugus: in-game, the mod menu's "show
  documentation" button opens the Luau docs (Dec 19,
  11:56 AM). Dec 20: "keybinds and ui will have to wait for
  the client api" (1:27 PM); "full tasks and coroutines"
  (3:13 PM).

Community and moderators (UNVERIFIED in game):
- Chat scripting: a leading "$" runs a line in chat
  ($ctx.me.displayName prints your name); medium scripts
  start with "--$"; the chatbox supports multiple lines;
  Ctrl+Alt+R hot-reloads mods (PyroNicampt, Dec 19).
- define.luau vs server.luau: Define is where new content
  is registered (Content API: weapons, bot AI, chat
  commands, prefabs, components); server.luau is the
  Runtime API giving those things behavior, and it runs
  once on load; per-tick behavior is hand-rolled with a
  coroutine or task; task.delay(seconds, callback) exists
  (PyroNicampt, Dec 20).
- The game's built-in content scripts can be viewed with
  brpack.exe (in the Brickadia Binaries/Win64 folder)
  against Content/Packages/base.brz (PyroNicampt, Dec 20).
- Asset IDs: lowercase letters, numbers, underscores
  (PyroNicampt, Dec 20).
- Tooling links posted Dec 19: github.com/Brickadia/luau-lsp
  and the VS Code extension brickadia.brickadia-luau.
- Open community questions with no staff answer seen:
  whether gate-controlled tags are exposed to Lua (jessss);
  an upper limit on Explosion:Spawn() strength (jessss).

## #luau-api-requests (forum, all 16 posts Dec 19-20)

Staff-answered:
- Get/set character avatar: Zeblote, "will add after
  hotfix" (Dec 19, 3:17 PM).
- Persistent values across sessions: Zeblote, "a storage
  system is planned" (Dec 19, 3:31 PM).
- Writable projectile position/transform/velocity: the
  requester reports the docs claim writable but writes
  error ("cannot set velocity on Projectile"); Zeblote:
  most projectiles are spawned predicted on the client and
  never replicate, so writable projectiles would be "highly
  scuffed"; he has plans for a both-sides sim script type
  for correctly predicted player and projectile movement
  (Dec 19, 8:38-8:52 PM).

Unanswered (community): Projectile:Explode(); Weapon.Fired
returning the spawned projectile; OpenSimplex 2 noise for
the Terrain API; Component.Interact returning the click
position (and a hit normal, per a reply); Guard()/Intercept()
on Grid.Destruction; full camera control (10 upvotes);
TextDisplay font size exposure; Brick:Kill() and
Brick:Restore(); a Zone Ref ScriptFieldType; a Gizmo/
drawing API (7 upvotes); a terrain shapes API; Prefab.bricks
(a PlacedPrefab has the brick list, a Prefab does not, per
the thread); inspecting and changing game rule values.

## Since the Dec 19 sweep

The Dec 19 sweep predates the #luau-modding channel's
existence and the three hotfixes. The EA4 Luau surface is
moving daily; treat every Luau API claim older than the
current build as provisional, per Zeblote's own warning.
