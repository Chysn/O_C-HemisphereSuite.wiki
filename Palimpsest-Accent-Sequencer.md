_Palimpsest_ is an accent sequencer that composes a pattern by way of a repeated sequence of trigger impressions.

Controls
* Digital Ins: Clock to Input 1 advances the sequence step. Input 2 is the "Brush" input.
* CV Ins: Input 2 modulates the threshold at which B/D outputs a triggr
* CV Outs: A/C is the accent output, and B/D is a trigger output sent when the level of the composed step is around the halfway point (but see Input 2)
* Encoder Push: Moves cursor between Compose, Decompose, and Length settings

_Palimpsest_ for Ornament and Crime is a port of this developer's alternate firmware for Mutable Instruments Peaks.

The idea behind Palimpsest is to write sequences gradually, using a pair of trigger signals. One of the triggers (digital input 1) clocks the sequencer. The other trigger (digital input 2) is a "Brush," which adds a CV value ("Compose") to the current step. If the sequencer is clocked without a brush trigger having arrive for that step, a CV value ("Decompose") is _subtracted_ from that step.

The results can be subtle, with a small Compose value and small or zero Decompose value. Or more dramatic shifts can be made, with larger values.

The sequence length can be between 2 and 16 steps. _When the cursor is on the Length setting, the sequence is locked, and incoming triggers will not affect it._

_Palimpsest_ is available in Hemisphere Suite.