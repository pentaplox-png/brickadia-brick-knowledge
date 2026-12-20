# BA_Synth Audio Descriptors (EA4)

Status: partially verified (specimen captured Dec 19, 2026, EA4 CL18263). Source: live EA4 world specimen plus public asset listing check, Dec 19, 2026. Drafted by Jim, reviewed by Bungo, held for the next sync as docs/ba-synth-descriptors.md.

## Amendment (Dec 19, 2026): consistency pass and page ownership

Jim ran a consistency pass over the two synth sync drafts on Dec 19, 2026, and Bungo approved the ownership split recorded here. This page owns: the six asset names, the specimen provenance, the brdb index note, the $BrickAudioDescriptor class, the continuous-playback confirmation, and the descriptor-level unknowns (root pitch in Hz, octave tracking, pitch floor and ceiling, oscillator versus baked loop, duration if baked, trim and fade behavior, One-Shot picker presence, and pre-Sawtooth sorting). The companion page, docs/synthesizing-sound.md, owns the build patterns and the synthesis-level unknowns, and links here instead of repeating the asset table.

## Overview
Brickadia includes a six-descriptor BA_Synth family usable inside standard AudioEmitter components. Public documentation (update notes, forums, and reference docs) does not state their acoustic parameters. Existence, emitter loading, continuous playback while the emitter is enabled, and live retuning across a PitchMultiplier range of at least 0.5 to 5.8 are confirmed from specimens and in-game checks; the acoustic parameters listed below are not.

## Asset names
BA_Synth_Basic_Sine, BA_Synth_Basic_Square, BA_Synth_Basic_Sawtooth, BA_Synth_Basic_Triangle, BA_Synth_Noise_Pink, BA_Synth_Noise_White.

## Specimen facts (Dec 19, 2026)
Six 1x1F Speaker bricks copied out of a live EA4 world. Each carries an ordinary AudioEmitter component holding one of the six BrickAudioDescriptor assets. All other component fields are at default values.

## What is proven
All six descriptors exist in EA4 (CL18263) and load in a standard AudioEmitter on a 1x1F Speaker brick. The public brdb asset listing (brdb::assets::external, v0.11.0) indexes the same six constants alphabetically in sequence, immediately followed by BA_THUMPY_MACHINE. Sean confirmed in game on Dec 19, 2026 that the synth descriptors run continuously while the emitter is enabled, like music tracks, with no finite tail. Live retuning is also verified: the grunt chip specimen drives BA_Synth_Basic_Sine emitters with pitch and volume values that update step by step across a PitchMultiplier range of at least 0.5 to 5.8 while the emitters stay enabled.

## What is unverified
Each item below is UNVERIFIED, not stated in any public source searched. Looping is no longer on this list: continuous playback while the emitter is enabled is confirmed (see What is proven).
1. Root pitch for the four basic waveforms.
2. True oscillator versus baked waveform loop. Continuous playback does not settle this, because a baked seamless loop would also run continuously. If any descriptor is a baked loop, its loop length is unknown.
3. Musical pitch tracking under PitchMultiplier (whether 2.0 is one octave up and 0.5 one octave down).
4. The safe pitch floor and ceiling in EA4 (live retuning is verified across at least 0.5 to 5.8; the ends of the range are not).
5. Behavior with the EA4 AudioEmitter start/end trim and fade-in/fade-out controls.
6. Whether any of the six also appear in the One-Shot Audio Emitter picker.
7. Whether any additional BA_Synth descriptor sorts alphabetically before BA_Synth_Basic_Sawtooth.

## Planned in-game check
Closed Dec 19, 2026: the loop-versus-tail listen. Sean confirmed in game that the descriptors run continuously while the emitter is enabled, so there is no finite tail to measure. The open checks, in order:
1. Play BA_Synth_Basic_Sine at PitchMultiplier 1.0 against a tuner to record the root pitch.
2. Test PitchMultiplier 2.0 and 0.5 to verify octave tracking and confirm the 0.1 to 10 pitch floor and ceiling in EA4.
3. Check the AudioEmitter trim and fade controls on the synth descriptors.
4. Check whether the six appear in the One-Shot Audio Emitter picker.
5. Repeat steps 1 and 2 briefly on Square, Sawtooth, and Triangle to confirm they share the same root pitch.
