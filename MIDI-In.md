MIDI In is a monophonic MIDI-to-CV applet.

Controls
*Outputs: Assignable
*Encoder Push: Cycle cursor between MIDI channel, Out A assignment, and Out B assignment
*Encoder Turn: Change channel or assignment

Accepts MIDI data from the USB port on the back of the O_C module. If you installed Hemisphere Suite from a hex file, the MIDI driver will be called Hemisphere. If you compiled Hemisphere Suite from source, it will probably be Teensy MIDI.

The following types of MIDI data are assignable to the outputs:

* **Note#**: The output is a quantized value based on the MIDI note number
* **Trg**: The output is a trigger signal on a MIDI note on message
* **Gate**: The output is a 5 volt gate signal, starting at a note on, and ending at the corresponding note off. Since the applet is monophonic, the gate will only pay attention to one note at a time.
* **Vel**: The output is a scaled voltage corresponding the to last note's velocity
* **Clock**: The output is a trigger signal on a MIDI real time clock message. This doesn't work at the moment, but I'm on it.

_Please note: You should have one MIDI In applet running at a time, or they'll fight for the MIDI data. This limitation may be lifted at some point, but right now, there can be only one._

MIDI In is available in Hemisphere Suite.