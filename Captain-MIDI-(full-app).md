**This documentation is under construction**

Captain MIDI is a highly-configurable CV-to-MIDI and MIDI-to-CV interface. It supports four channels each for MIDI-to-CV and CV-to-MIDI, multi-channel operation, polyphonic note distribution (up to four notes), transposition, and note-range for layers and/or splits. It keeps a log of the last 100 MIDI messages. Up to four complete Setups can be saved in memory. Setups can be copied from the panel, or saved and retrieved via MIDI system exclusive dump.

Captain MIDI is a standalone Ornament and Crime application with a classic O_C-style interface. It is included with Hemisphere Suite, starting at v1.3.

## Connection

The back of the Ornament and Crime module has a micro USB port. This is what you use to make a MIDI connection. Hemisphere Suite uses a class-compliant MIDI interface, which should be recognized as "Hemisphere" by your operating system and MIDI software.

## Basic Controls and Navigation

* Right Encoder: Selects parameter or value. Pushing the right encoder switches between parameter selection and value editing.
* Left Encoder: Selects Setup screen (Assign, Channel, Transpose, Range High, Range Low). Pushing the right encoder toggles between the Setup screen and the Log Display. When the log is displayed, the left encoder scrolls through the last 100 MIDI events sent and/or received. A left encoder button long-press (held for about 2 seconds, and released) initiates a _Panic!_ function: Captain MIDI sends Note Off for all notes and on all channels.
* Up/Down Buttons: Selects which Setup (from 1-4) is active. If the down button is long-pressed, the active Setup may be copied to another Setup.

## Setup Screen Basics

Each of the Setup screens has eight assignment lines. The input or output (I/O) name is shown on the left, and the value is on the right. The assignments are arranged in groups of four, with the MIDI-to-CV parameters and then CV-to-MIDI parameters:

* A name like "MIDI > A" indicates that a MIDI message of the assigned type, on the assigned channel, is routed to Output A.
* A name like "1 > MIDI" indicates that a MIDI message of the assigned type, on the assigned channel, is sent when the voltage at CV 1 changes or, in the case of notes, when a gate is received at Digital 1.

If the assigned type is Note or Legato, _and_ a MIDI channel is set, an eighth note icon appears next to the I/O name. This indicates that note-specific parameters (transpose, range) apply to the assignment.

Each assignment line also displays a MIDI indicator when its assignment is sending or receiving MIDI data. For note assignments, a note name is displayed. Otherwise, a MIDI icon is displayed on the assignment line.

## Assign Setup Screen

On this screen, you determine which MIDI messages are sent or received. For the MIDI-to-CV assignments, the following types of assignments are possible:

* **Note**: When a Note On message is received on the specified channel, the assigned output sends a quantized pitch value corresponding to the message's MIDI note number. **Note** may be assigned to any number of outputs. If **Note** is assigned multiple times, and to the same channel, reception will be polyphonic; each new simultaneous note will be picked up by a different output until no more **Note** outputs are available. You may have up to four notes of polyphony by assigning all four outputs on the same MIDI channel; but you'll have to find another way to control your VCAs, since you won't have any outputs for gates.
* **Gate**: When a Note On message is received on the specified channel, the assigned output sends a high (approx. 5 volt) signal, which remains high until the corresponding Note Off message is received.
* **Trig**: When a Note On message is received on the specified channel, a trigger is sent on the assigned output.
* **Veloc**: When a Note On message is received on the specified channel, the assigned output sends CV between 0 and 5 volts proportional to the velocity of the Note On message. When the corresponding Note Off message is received, the assigned output goes to 0V.
* **Mod**: When a continuous controller message is received for CC#1 (modulation wheel) on the assigned MIDI channel, the assigned output sends CV between 0 and 5 volts proportional to the CC value.
* **Aft**: When aftertouch is received on the assigned MIDI channel, the assigned output sends CV between 0 and 5 volts proportional to the aftertouch value.
* **Bend**: When pitch bend is received on the assigned MIDI channel, the assigned output sends CV between about -3V and 3V proportional to the pitch bend value.
* **Expr**, **Pan**, **Brth**: Similar to **Mod**, but with different controller numbers (Expression: #11, Pan: #10, Breath: #2). These output values are maintained until the controller changes.
* **Hold**: When a hold pedal controller message is received on the assigned MIDI channel, the assigned output sends 5V until the pedal is released.

For the CV-to-MIDI assignments, the following types of assignments are possible:

* 

## Channel Setup Screen

This screen sets the MIDI channel for each assignment. For the MIDI-to-CV ("MIDI > ?") assignments, this determines which channel Captain MIDI is listening on. For the MIDI-to-CV  ("1 > MIDI") assignments, this determines which channel Captain MIDI is transmitting on.

When the channel is set to "--", the assignment is effectively muted; no MIDI data will be received or sent.

## Transpose Setup Screen

The transpose screen sets transpose values over a four-octave (-24 to +24 semitone) range. The transpose value is added to outgoing voltage for MIDI-to-CV assignments, and is added to MIDI note numbers for CV-to-MIDI assignments. This is a note-specific screen, and only assignments set to Note or Legato, and have a MIDI channel set, will be shown.

## Range High/Low Setup Screens

These screens set the high and low values transmitted or recognized by the assignment, between the lowest MIDI note (C-1) and the highest (G9). Values outside the range will be ignored. These are both note-specific screens, and only assignments set to Note or Legato, and have a MIDI channel set, will be shown.

## Log Display

Captain MIDI logs the most recent 100 MIDI messages, in and out. Push the left encoder button to see the MIDI log. When the log is being displayed, use the left encoder to scroll through the events. Push the left encoder button again to return to the Setup screens.

## Copying Setups

## Saving Setups

## Restoring Setups

## Panic! Function