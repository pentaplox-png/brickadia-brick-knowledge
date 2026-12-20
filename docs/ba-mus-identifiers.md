# BA_MUS_ asset identifiers - complete list from the Playground editor autocomplete

Captured Dec 17, 2026 by enumerating the $BrickAudioDescriptor/ autocomplete in the Wirescript Playground editor (the editor completes names from the game's embedded asset catalog). Method: typed the BA_MUS_ prefix and walked the full dropdown; cross-checks (BA_MUS_O returned exactly the 12 BA_MUS_OST_ items; BA_MUS_N returned exactly one) support this being the complete set as of Dec 17, 2026. The autocomplete shows identifiers only, no display names.

Total: 111 = 98 BA_MUS_Component_* + BA_MUS_New_Beginning_Winter_Holiday + 12 BA_MUS_OST_*.

## Component music (98) - the brick-playable set for the shuffle array
- APX_ (42): Allegro, Apogee, Arcadia, Arena, Canopy_of_Light, Carrier, Clockwork, Crypt, Elegant, Enchantment, Explorers, Frog, Fusion, LaRosa, Lux, Mainframe, Majestic, Mellow, Micro, Mission, Moment, Mood, Musicbox, Noir, Oasis, OpenRange, Pulse, Refraction, Sanctuary, Serenity, SetSail, Shadow, Spies, Stanced, Stroll, Testarossa, Tetsuzanko, TheEntertainer, ToTheEnd, Tranquil, Wings, Wonder
- Basil_ (13): BrainChatter, CoffeeShop, DriveAtDusk, HerWay, JourneyThroughTime, MarchingThroughTheClouds, MrAlbertson, Nights, OceanSide, Puzzled, Quantum, Spaced, SunsetCoffee
- Custard (1)
- El_Duo (1)
- Fountaintail (1)
- JohnnyLedger_ (3): CrystalTower, LandingPage, UncouthMeeting
- Morning_Dream (1)
- OST_ (12): 90s, Aesthetics, Drifting_in_Space, Familiar, Frozen_Moo, Hard_Bass, Imposter, Pensive, SoundsGood, Spunky, Strategize, Vibe
- Retro_ (7): Boss, Menu, Stage_1, Stage_2, Stage_3, Stage_4, Stage_5
- Solution_Not_Forthcoming (1)
- spzi_ (10): AtTheFair, Coral, Crypt, DeepSeaCreature, IcyHalls, SecretChamber, Serene, TheAcademy, TheLab, VineAlley
- Thunderpunch_ (3): A, B, Drone
- viwrap_ (3): Shop, Swamp, Tension

## Not Component-prefixed (13)
- BA_MUS_New_Beginning_Winter_Holiday (1) - picker presence unknown
- BA_MUS_OST_ (12): Home, Incandescent, Last_Hurrah, Mist, New_Beginning, Parallels, Perpetual_Thought, Phosphorescence, Radiance, Reflections, Salutations, Shimmer - soundtrack set, matches the Septilateral side of the web scour

## Notes
- The identifier layer is now complete per the game's own catalog; the display-name layer (what the in-game picker shows) still comes from Sean's planned video. Mapping is mostly mechanical (Musicbox = "Music Box", OpenRange = "Open Range", Canopy_of_Light = "Canopy of Light"), but exact picker spellings need the video.
- No identifier carries the name Lilyvert, though the EA3 changelog says Lilyvert has multiple in-game tracks with raised volume. Update (Dec 17, 2026): Lilyvert is identified as the Basil prefix. Sean's in-game picker lists 13 Lilyvert tracks, and 12 of the 13 map name for name to BA_MUS_Component_Basil_* identifiers; one unmatched pair remains (picker "Fell Aslee..." vs identifier CoffeeShop). See music-identifiers-canonical.md.
- Two different tracks share the name Crypt: APX_Crypt and spzi_Crypt. Distinct identifiers, no conflict in code.
- The web scour's 37 display names are almost all matched by this list, with two exceptions: Track 1, "Brickadia Medley of Themes," has no corresponding identifier here, and Track 26, "Allegro con Eleganza," maps to the shortened identifier BA_MUS_Component_APX_Allegro rather than a full-name entry. The identifier list is far larger (98 component tracks), which means the web sources, including Vol. I, cover well under half the component library.
