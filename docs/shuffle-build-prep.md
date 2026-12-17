# Shuffle All Music - build prep (NOT built yet)

Status: study and prep only. Sean, Dec 17, 2026: "don't do it now, just study up and prepare for us to do it later."

## The build Sean wants
A "shuffle all music" function in Brickadia. Bricks can play music when you select a song from a list, or when you pass the song's name into the brick as a reference. Plan: compile an array of every song name, pair each song with a track number, use an RNG to pick a random track number, and pass that song into the music brick.

## Inputs ready
- Track list: music-library-web-scour.md, Section 1, 37 numbered tracks in stable order (numbers are array indices; later additions append at the end so existing numbers never shift).
- Known gap in the list: 11 Vol. I track names unrecovered from Bandcamp's rendered page, and Lilyvert's in-game tracks unnamed anywhere on the web. The array starts at 37 and is designed to grow.

## What we already know (from the verified documentation)
- Audio gates take an Audio input typed as an asset reference (review.md, verified against Wirescript Builtins): PlayAudioAt, PlayGlobalAudio, PlayClientAudio patterns exist at the Wirescript layer.
- Array machinery is fully documented: Array Variable, Get Array Element (Index int in, Value + Out Of Bounds out), and the rest of the 25 array gates.
- Get Array Element is a pure read, so the shuffle picker can be: random index, get element, feed the music brick.

## Open questions - SETTLED Dec 17, 2026 by playground verification (browser, docs + live compile test)
1. Export: CONFIRMED. The Playground's blue Compile button (tooltip "Compile to .brz") downloads a .brz file, loadable in Brickadia via BR.World.LoadAdditive (Playground Help > Compile). Files are .ws, kept in browser localStorage, no account. Prefabs are uploaded .brz files referenced as $./name.brz, not authored in the playground.
2. Array elements: ASSET REFERENCES, not name strings. Music tracks are $BrickAudioDescriptor/BA_MUS_... references (docs example: $BrickAudioDescriptor/BA_MUS_Component_Basil_CoffeeShop). The display names from the in-game picker (and the web list) must be mapped to these BA_MUS_ identifiers; the full identifier list is NOT in the docs, but the playground editor autocompletes asset names from the embedded asset catalog, which is the way to enumerate them at build time.
3. Populating the array: literals work for value types (var scores: int[] = [10, 20, 30]) but NOT for asset references: a literal of assets silently drops the elements and warns WS024. Documented pattern: declare var songs: entity[] and .push(...) each track inside an exec handler (on load). Retrieval: arr.get(index) -> {Value, OutOfBounds}, same as arr[i].
4. Random: Random(min: int, max: int) -> int, inclusive both ends, an exec function (must run inside an event handler or chip). Random index = Random(0, songs.length() - 1).
5. Live compile test PASSED: a program declaring the songs array, pushing the one docs-named track twice, rolling Random, getting the element, and calling PlayGlobalAudio(track) compiled to a 27 KB .brz with no diagnostics. Syntax traps found: the handler is "on Loaded()" with a space ("onLoaded()" fails WS002); push/Random/audio calls outside an exec context fail WS007.

## Still genuinely open
- In-game playback: the docs describe PlayGlobalAudio and friends as ONE-SHOT sound gates whose audio argument is a $BrickOneShotAudioDescriptor. The compiler accepted a $BrickAudioDescriptor (music) value into PlayGlobalAudio, but whether a BA_MUS_ track actually plays as music in game through it is NOT confirmed by the docs and was not tested in game. This is the one thing to test first when we build.
- Display name -> BA_MUS_ identifier mapping for all 37+ tracks: comes from the editor autocomplete and/or Sean's in-game video list, not from any published page.
- Exact in-game steps for BR.World.LoadAdditive beyond the command name.

## Design sketch (to be verified at build time)
Array Variable (songs) -> random index in [0, count) -> Get Array Element -> music brick audio input, triggered by whatever event Sean wants to start a song (and optionally re-roll when a song ends).
