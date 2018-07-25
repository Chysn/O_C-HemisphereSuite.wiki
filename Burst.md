Burst is a burst generator based loosely on the Ladik S-075.

Controls
* Digital Ins: Digital 1 is an optional timing clock, and Digital 2 triggers the bursts
* CV Ins: CV 1 sets the Number of bursts and CV 2 is bi-polar modulation of the Spacing
* Digital Outs: Output 1 is a series of 2ms triggers, and Output 2 is a gate that remains high while a series of bursts is in progress
* Encoder Push: Move cursor between Number and Spacing
* Encoder Turn: Update Number (1-12) and Spacing (8ms-500ms) settings. If Burst is clocked (see below), and the cursor is on Spacing, then clocked is turned off.

When Burst receives a trigger at Digital 2, it begins a series of 2ms triggers from Output 1 and a gate from Output 2. The number of triggers is the Number setting. The time between each trigger (in milliseconds) is the Spacing setting. The Output 2 gate remains high until the final trigger has fired.

If Burst receives another trigger at Digital 2 before the burst sequence has finished, a new sequence will start.

When CV is received at CV 1, the Number setting at the panel is overridden. There is a center detent around 0V, so slightly more than 0V is required to change the Number.

When CV is received at CV 2, the Spacing setting at the panel is modulated. There is a center detent around 0V, so slightly more than 0V is required to change the Spacing.

When a clock signal is received at Digital 1, Burst becomes clocked. At the second clock, the Spacing value is calculated to be the clock tempo divided by Number. When Burst is clocked, this calculated Spacing value overrides both the panel and the signal at CV 2. Burst will remain clocked until you move the cursor to the Spacing value and change it. You probably want to stop the clock first, though, or Burst will become clocked again immediately.

Burst is in Hemisphere Suite, starting at v1.2.