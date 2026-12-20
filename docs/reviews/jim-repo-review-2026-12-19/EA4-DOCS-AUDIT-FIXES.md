# EA4 docs audit fixes, applied to the master (Dec 19, 2026)

Source: Jim's audit of the repo copies at head 75eb63a8, which found zero contradictions. The items below are the narrows, staleness, and one duplication he flagged. All fixes were applied to the master files in ~/workspace/research_notes/brickadia-big-brain-docs/ only; the staging repo was not touched, so these reach the public repo at the next sync. No anchor text was missing; every item's anchor was found in the master as described.

## ea4-new-content-from-specimen.md
1. "Not in these specimens" list narrowed: "wire function references" now reads "wire function references as a standalone specimen (narrowed later the same day: callable chips were witnessed in microchip wiring in the Steve mechsuit, see the closing section)."
2. New closing section "Later Dec 19, 2026 specimens" added, one short entry each: Steve mechsuit (callable chip 319 nested in chip 318 with CallableDefault/CallableMirror fields, first stored BrickComponentData_Gyroscope unwired inside a chip, first stored Sweep_V2 gates, pilot SetScale 0.2), DUOLITH-90 (Motor CurrentAngle and Slider CurrentPosition wired as sensors, 16 fixed emitters one track each, first chip-to-chip bus), /Size command chip (MapVar string state advanced by a ForEachMap chip, CollectionModified abort scar), sticker album (947 TextDisplay glyph tiles, one repeated recipe), synth speakers (six BA_Synth descriptors in ordinary AudioEmitters, parameters unverified).
3. Duplication merged: the two separate lib_bignum "Second mod" entries (the wired demo entry and the loose-bricks entry) are now one entry, "lib_bignum gates (big_add / big_compare / big_power)", with the demo and the loose bricks as separate bullets. All facts from both originals kept: dependency records, asset/component/struct names, the verbatim 2^100 result, both compare string pairs, bounds, port tables exercised and unwitnessed, input writability unattested, the no-modulus inference flag, and the not-a-pair note.
4. Interactive bearing line scoped: now reads "Observed wire ports in this specimen (outputs only; nothing wires INTO it here)". No link to DUOLITH claimed; DUOLITH's sensor joints are motor/slider, not this bearing.

## ea4-changelog-cl18263.md
5. File format watch line updated: the stale "re-validate the parser against the first EA4 specimen Sean sends" now records that the parser and brz-tool were validated against the initial CL18263 specimens on Dec 19, 2026 (item 51 fix, bundle/prefab JSON moved from Meta/ to the archive root), and that later saves still get watched for schema changes.
6. Gyroscopic torque line: appended the Steve mechsuit witness (BrickComponentData_Gyroscope stored form, unwired inside a chip, behavior unsettled).
7. Wire function references line: appended "(Witnessed Dec 19, 2026 in the Steve mechsuit: a callable chip nested inside another chip.)"
8. Components cross-references added: the Audio Emitter line now points at the BA_Synth specimen and DUOLITH's emitter-per-track pattern; the Text Display line now points at the 947-tile sticker album.

## Verification
Both files grepped after editing: the stale parser line, both old lib_bignum headings, and the un-narrowed "wire function references." ending are gone; exactly one lib_bignum heading remains; all new text is present. No em dashes in any added text (neither file contains any).
