# Gymnopédie No. 1

[Editable MIDI](gymnopedie-no1.mid) for Erik Satie’s 1888 composition. See the [score credits](../THIRD_PARTY_NOTICES.md#music-and-inspiration).

The 90-second loop carries the closing chord’s decay into the opening. Shadertoy’s 180-second playback window contains two passes. Reset playback to hear them again.

Export edits as a Standard MIDI File in format 0 or 1 with ticks-per-quarter-note timing. Start notes within the loop and keep enough space for their decay. Sound uses note onsets and velocities. Repeated strikes damp the preceding note on the same tine.

Run `node tools/pack-sound.mjs` to rebuild the note and lookup tables. Run `node tools/pack-sound.mjs --check` to verify them.
