# BA_MUS_ Music Identifiers - CANONICAL reconciled list

Created 2026-12-17 (consolidation). This file supersedes the identifier lists in ba-mus-identifiers.md and wirescript-site-census.md section B2 as the single list to build from. Both source files remain in the folder as the records of how each list was captured.

Scope note: this list covers the EA3 identifier set. It does not yet cover EA4's Music Reference gate (CL18263); no EA4 music identifiers have been enumerated yet.

## Sources reconciled
1. **Playground autocomplete** (ba-mus-identifiers.md): 111 identifiers enumerated Dec 17, 2026 by walking the $BrickAudioDescriptor/ autocomplete dropdown in the Wirescript Playground editor, with prefix cross-checks (BA_MUS_O returned exactly the 12 BA_MUS_OST_ items; BA_MUS_N returned exactly one).
2. **brdb external asset catalog** (wirescript-site-census.md section B2): 114 identifiers from brdb::assets::external (docs.rs), the game's external asset catalog. Names there are SCREAMING_SNAKE constants; converted back to asset-name form here (BA_MUS_COMPONENT_APX_ALLEGRO = BA_MUS_Component_APX_Allegro).

## Reconciliation result
The two lists are **identical on all 111 BA_MUS_ identifiers**: every group and every name matches one for one (APX 42, Basil 13, JohnnyLedger 3, component OST 12, spzi 10, Retro 7, Thunderpunch 3, viwrap 3, singles 5 = 98 component; plus New_Beginning_Winter_Holiday and the 12 BA_MUS_OST_ = 111). Neither source has a BA_MUS_ name the other lacks.

The only difference is one family the autocomplete pass never probed: the brdb catalog also lists 3 identifiers under the separate **MUS_** prefix (see diff below). The autocomplete enumeration was scoped to $BrickAudioDescriptor/ names beginning BA_MUS_, so MUS_ assets were outside its sweep by construction, not missed inside it.

**Canonical total: 114 identifiers** (111 BA_MUS_ + 3 MUS_).

## The shuffle array set - BA_MUS_Component_* (98) - MARKED
These 98 are the brick-playable component music set. Written as full asset references ($BrickAudioDescriptor/<name>):

Reconciliation (Dec 19, 2026): an earlier version of this section called these 98 "the array for Sean's shuffle build." Sean's shipped v2.9 player drew index 103 in game, which a 98-entry array cannot produce. The bank the player actually used held 111 entries: the 98 component tracks plus 13 non-component identifiers (BA_MUS_New_Beginning_Winter_Holiday and the 12 BA_MUS_OST_ soundtrack tracks, listed under "Not in the shuffle set" below). 98 + 13 = 111. The 98 remain the component-only subset; the v2.9 shuffle bank was the full 111.

- **APX_ (42):** Allegro, Apogee, Arcadia, Arena, Canopy_of_Light, Carrier, Clockwork, Crypt, Elegant, Enchantment, Explorers, Frog, Fusion, LaRosa, Lux, Mainframe, Majestic, Mellow, Micro, Mission, Moment, Mood, Musicbox, Noir, Oasis, OpenRange, Pulse, Refraction, Sanctuary, Serenity, SetSail, Shadow, Spies, Stanced, Stroll, Testarossa, Tetsuzanko, TheEntertainer, ToTheEnd, Tranquil, Wings, Wonder
- **Basil_ (13):** BrainChatter, CoffeeShop, DriveAtDusk, HerWay, JourneyThroughTime, MarchingThroughTheClouds, MrAlbertson, Nights, OceanSide, Puzzled, Quantum, Spaced, SunsetCoffee
- **JohnnyLedger_ (3):** CrystalTower, LandingPage, UncouthMeeting
- **OST_ (12):** 90s, Aesthetics, Drifting_in_Space, Familiar, Frozen_Moo, Hard_Bass, Imposter, Pensive, SoundsGood, Spunky, Strategize, Vibe
- **spzi_ (10):** AtTheFair, Coral, Crypt, DeepSeaCreature, IcyHalls, SecretChamber, Serene, TheAcademy, TheLab, VineAlley
- **Retro_ (7):** Boss, Menu, Stage_1, Stage_2, Stage_3, Stage_4, Stage_5
- **Thunderpunch_ (3):** A, B, Drone
- **viwrap_ (3):** Shop, Swamp, Tension
- **Singles (5):** Custard, El_Duo, Fountaintail, Morning_Dream, Solution_Not_Forthcoming

Notes on the set:
- Two distinct tracks share a suffix: APX_Crypt and spzi_Crypt. Distinct identifiers, no conflict in code.
- The web scour's 37 display names (music-library-web-scour.md) are a subset of this set; the identifier layer is far larger than anything the web publishes.
- Apogee, Canopy of Light, and Micro (web scour tracks 35-37, whose component placement the changelog alone left ambiguous) all exist here as BA_MUS_Component_APX_ assets, which settles their existence at the asset layer. Their in-game picker display still rests on Sean's video, like every display name.

## Not in the shuffle set (16)
- **BA_MUS_New_Beginning_Winter_Holiday** (1) - a BA_MUS_ asset without the Component infix; picker presence unknown.
- **BA_MUS_OST_ (12):** Home, Incandescent, Last_Hurrah, Mist, New_Beginning, Parallels, Perpetual_Thought, Phosphorescence, Radiance, Reflections, Salutations, Shimmer - the soundtrack set, matching the Septilateral side of the web scour. Not component music on current evidence.
- **MUS_ (3, brdb only):** MUS_APX_Apogee, MUS_APX_Canopy_of_Light, MUS_APX_Micro - per the census, menu/OST versions of three APX tracks, distinct assets from the BA_MUS_Component_APX_ ones. Not component music; do not put in the shuffle array.

## Diff - identifiers appearing in only one source
- **Only in brdb (3):** MUS_APX_Apogee, MUS_APX_Canopy_of_Light, MUS_APX_Micro. Reason: different asset prefix (MUS_, not BA_MUS_); the autocomplete pass enumerated only the BA_MUS_ prefix under $BrickAudioDescriptor/.
- **Only in the autocomplete list (0):** none. Every BA_MUS_ name from the editor is also in the brdb catalog, and vice versa.

## Still open (unchanged by this reconciliation)
- **Lilyvert:** RESOLVED Dec 17, 2026. Lilyvert is the Basil prefix: Sean's in-game picker lists 13 Lilyvert tracks and 12 of the 13 map name for name to BA_MUS_Component_Basil_* identifiers; one unmatched pair remains (picker "Fell Aslee..." vs identifier CoffeeShop), flagged unresolved rather than forced. See the "Lilyvert identified" section below.
- **Display names:** this file is the identifier layer only. What the in-game picker shows for each identifier comes from Sean's picker video; the mapping is mostly mechanical (Musicbox = "Music Box", OpenRange = "Open Range", Canopy_of_Light = "Canopy of Light") but exact picker spellings are not confirmed here.

## Lilyvert identified (Dec 17, 2026, Sean's in-game picker screenshot)

The picker organizes Music by Contributor. Lilyvert's section lists 13 tracks. The BA_MUS_Component_Basil_* prefix has exactly 13 identifiers, and 12 map to her picker tracks name for name: BrainChatter, DriveAtDusk, HerWay, JourneyThroughTime, MarchingThroughTheClouds, MrAlbertson, Nights, OceanSide, Puzzled, Quantum, Spaced, SunsetCoffee. Conclusion: **Lilyvert = the Basil prefix.** One unmatched pair remains on both sides (picker "Fell Aslee..." vs identifier CoffeeShop), flagged unresolved rather than forced. Cross-check: Johnny Ledger's 3 picker tracks (Crystal Tower, Landing Page, Uncouth Meeting) map exactly to the 3 JohnnyLedger identifiers, and spzi's section opens with At The Fair, Coral, Crypt, Deep Sea..., consistent with the spzi prefix set.
