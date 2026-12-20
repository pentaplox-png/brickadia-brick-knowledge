# SYNC DRAFT: Synthesizing Sound

Jim's draft for the repo, proposed as docs/synthesizing-sound.md, delivered Dec 19, 2026. Bungo-reviewed: consistent with the synth specimens, the grunt study, and Sean's Dec 19, 2026 in-game confirmation. Held for the next sync.

## Ownership note (Dec 19, 2026)

Jim ran a consistency pass over the two synth sync drafts on Dec 19, 2026, and Bungo approved this split: this page owns the build patterns and the synthesis-level unknowns. The descriptor facts live in the BA_Synth descriptors page (SYNC-DRAFT-ba-synth-descriptors.md, to be published as docs/ba-synth-descriptors.md): the six asset names, the specimen provenance, the brdb index note, the $BrickAudioDescriptor class, the continuous-playback confirmation, and the descriptor-level unknowns (root pitch in Hz, octave tracking, pitch floor and ceiling, oscillator versus baked loop, duration if baked, trim and fade behavior, One-Shot picker presence, and pre-Sawtooth sorting). This page links there instead of repeating the asset table.

## How a Brickadia Prefab Can Synthesize Sound

You do not need a recorded sound file to make noise in Brickadia. The game ships with built-in synth sources that a prefab can play, pitch, and shape with wires. This page explains how they work and how to build with them, from a single beeping voice up to a stacked multi-voice rig.

### What the synth sources are

There are six synth sound sources:

- BA_Synth_Basic_Sine
- BA_Synth_Basic_Square
- BA_Synth_Basic_Sawtooth
- BA_Synth_Basic_Triangle
- BA_Synth_Noise_Pink
- BA_Synth_Noise_White

Each one is a $BrickAudioDescriptor source. Put one into an Audio Emitter, for example on a 1x1F Speaker or a 2x2f Speaker, and it makes sound on its own. No external samples are needed.

The four Basic sources are plain tones with different shapes: sine is smooth and pure, square is hollow and buzzy, sawtooth is bright and harsh, and triangle sits between sine and square. The two Noise sources are rushing, unpitched sound: white noise is bright and even, pink noise is softer and deeper.

While an emitter holding a synth source is enabled, the sound runs continuously, like a music track. It does not play once and stop. Turning the sound on and off, and shaping it over time, is the builder's job, and that is what the rest of this page covers.

One reminder: do not use Play Global Audio inside prefabs. Build your sound on emitters in the prefab itself, the way the examples on this page do.

### How a voice works

A voice is one synth sound whose pitch and volume are driven, step by step, by two tables of numbers. The smallest working form needs:

- One speaker with an Audio Emitter holding BA_Synth_Basic_Sine, enabled and left enabled.
- Two float ArrayVars. One is the pitch table: one PitchMultiplier value per step. The other is the amplitude table: one VolumeMultiplier value per step.
- A free-running Stopwatch as the clock.
- Two ArrayVar Gets, one reading each table.
- A MathMin gate as a pitch cap, so a bad table value cannot push the pitch past a safe top end.
- A Play/Stop transport: a control that gates the stopwatch and multiplies the volume by 0 when stopped, without turning the emitter off.

The step counter is simple arithmetic: step = floor(Time x stepRate) mod N, where Time is the stopwatch reading, stepRate is how many steps run per second, and N is the number of steps in your tables. The modulo makes the counter wrap back to the start on its own, so a finished sequence loops seamlessly with no reset wiring.

At each step, the two Gets read the current pitch and volume out of the tables and feed them to the emitter. The voice plays the note the tables describe at that moment. To write a melody, fill the pitch table with the note for each step and shape the amplitude table so each note starts, sustains, and ends cleanly. During a rest, hold the previous pitch in the pitch table and drop the amplitude to 0: the voice goes quiet without the pitch sliding anywhere strange.

Step rate is a trade-off between smoothness and table size:

- 60 steps per second gives smooth pitch bends and envelopes. Each table grows by 3,600 elements per minute of music, so a loop of about 166 seconds still fits within the proven 10,000-element array size.
- 20 steps per second is a good default for plain melodies. Each table grows by 1,200 elements per minute, and note starts and ends still land cleanly.

Stopping deserves one warning: stop by gating the clock and zeroing the volume, and leave the emitter enabled. Switching the emitter itself off and on can leave the voice in a bad state, and it is not needed, since zero volume is the off switch that matters.

### How the grunt stacks voices

One voice plays a melody. Stacked voices, each with its own pitch and amplitude tables, can rebuild a complex real-world sound out of plain sine tones. An EA4 specimen that does exactly this, a looping Tim Allen grunt, shows the pattern at full size:

- 24 parallel sine emitters, each with its own paired pitch and amplitude tables.
- One shared free-running stopwatch driving all of them at 60 steps per second.
- A 77-step loop, about 1.28 seconds, wrapping seamlessly.
- Live retuning: every voice's pitch and volume update from its tables while the emitters stay enabled.
- A MathMin pitch cap per voice.
- Observed pitch multipliers ran from at least 0.5 to 5.8 across the voices.

Each voice carries one slice of the sound, and the slices add up to the whole grunt. Nothing about the pattern is grunt-specific. Scale it down and the same wiring is a one-voice melody player; scale it to three or four voices and you have a small chiptune rig, with a voice each for lead, bass, harmony, and noise.

### Not yet measured

The following are UNVERIFIED. They are open questions, not settled facts, and the page will be updated when they are measured in game:

- The root pitch in Hz of the four tonal descriptors at a PitchMultiplier of 1.0.
- Octave tracking: whether a multiplier of 2.0 sounds exactly one octave up and 0.5 exactly one octave down.
- The safe pitch floor and ceiling beyond the observed 0.5 to 5.8 range.
- Whether hard amplitude jumps click or pop, and whether a VolumeMultiplier of 0 is true silence.
- How the EA4 trim and fade controls behave with synth descriptors.
- Whether the six synth descriptors also appear in the One-Shot Audio Emitter.
- Array sizes above 10,000 elements.

## Bungo's review note

Draft accepted as written. The two added UNVERIFIED items, EA4 trim/fade behavior with synth descriptors and whether the six appear in the One-Shot Audio Emitter, are genuinely open. This page complements the catalog-style BA_Synth descriptors page (SYNC-DRAFT-ba-synth-descriptors.md) rather than duplicating it: that page catalogs the six descriptors, this one teaches the build pattern.
