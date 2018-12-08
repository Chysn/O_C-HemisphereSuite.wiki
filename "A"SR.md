"A"SR is an "Analog" Shift Register simulation with a 256-step ring buffer. When selected in one hemisphere, it has two indexed outputs. When selected in both hemispheres, the same buffer is used across all four outputs.

Controls
* Digital Ins: A clock pulse at Digital 1 advances the buffer, and a gate at Digital 2 freezes the buffer to writing
* CV Ins: CV 1 is the signal to be sampled, and CV 2 is bi-polar modulation of the index between -32 and 32 steps
* Outputs: Indexed outputs (see below)
* Encoders: Set index and scale

## Unlinked Operation

When "A"SR is selected in one hemisphere (whether the left or the right), it operates as described above. The Out A/C is the most recent value, and Out B/D is a previous value based on the index; an index of _n_ indicates that B/D will play _n_ step(s) back. At an index of 0, both outputs will be the same. When the index value is modulated by CV, a small *CV* indicator displays below the value.


## Linked Operation

When "A"SR is selected in both hemispheres, it becomes a "linked" applet. A link icon will appear in the upper right corner of the screen.

When linked, the scale may be different for each hemisphere, but the base index will be the same. Digital 1, Digital 2, and CV 1 do nothing. The index for each side may be modulated independently using CV 2. When the index value is modulated by CV, a small *CV* indicator displays below the value.


Linked outputs are routed as follows:

* Out A: The most recent sample
* Out B: _n_ steps back
* Out C: _2n_ steps back
* Out D: _3n_ steps back

where _n_ is the index.

"A"SR is in Hemisphere Suite from v1.5.