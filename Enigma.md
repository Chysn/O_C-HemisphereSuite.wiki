__Please Note: This documentation is in progress, and is for an unreleased feature. Release date will be Sept. 28, 2018__

Enigma is a Shift Register (a.k.a. "Turing Machine") Workstation, designed to enable (nearly) repeatable full compositions by curating a Turing Machine library and chaining them into songs. Enigma is in Hemisphere Suite starting with v1.5.

## Workflow

Enigma's workflow involves four screens:

* **Library** contains 40 Turing Machines (hereafter called a "Register"). As you audition a Register in the Library, you may change its length, probability, and rotation. You may "lock" a Register by designating it as a Favorite.

* **Assign** allows you to choose the function of each of the Ornament and Crime's four outputs (A, B, C, D). Each output may be assigned to a source track, a type (note, modulation, gate, or trigger), a scale (for note types), and a MIDI channel (1-16, or Off). On the Assign screen, you may choose whether you're auditioning the Library or the current Song.

* **Song** allows you to chain Registers together on up to four tracks. Each track may contain up to 99 steps, for a total of 396 steps. Each step specifies a _Register,_ the number number of times that Register __repeats__, the __probability__ of a bit flip at each step (see "How a Turing Machine Works," below), and the __transposition__ of notes played.

* **Play** allows you to control the playback of the song by choosing clock divide and loop per track, resetting and starting the song. It also allows you to visually monitor the song's position.

## Control Overview

The left encoder chooses screens and screen-level selection. Each press of the left encoder button moves to the next screen (in the order Library -> Assign -> Song -> Play). Turning the left encoder selects items as follows:

* Library Screen: The Register (A-1 through E-8)
* Assign Screen: The output (A, B, C, D)
* Song/Play: The track (Track 1 through Track 4)

The right encoder chooses parameters and values on each screen. Each press of the right encoder button moves to the next parameter from left-to-right, top-to-bottom. Turing the right encoder changes the selected value.

The up and down buttons have different functions on each screen. Each screen will display the function of these buttons for a few seconds. You can dismiss this help by moving any control. During each session, Enigma will pay attention to how long you view the help text and will adjust the time accordingly. If you dismiss a help screen within one second, Enigma will stop showing them to you.

Long-pressing the down button allows you to erase the current song and start over. You will be asked to confirm this action. On the confirmation screen, press the right encoder to erase the song, and the left encoder to cancel.

Long-pressing the left encoder button will send data related to the screen via system exclusive (SysEx) dump. Library, output assignment, and song data can be sent and received separately. Long-pressing the right encoder will return you to th main menu, and send _all_ data via SysEx dump.

## How a Turing Machine Works

Enigma uses Turing Machine-like registers as its source material for composition. The original Turing Machine circuit, by Music Thing's Tom Whitwell, works like this: A random sixteen-bit number is generated. On an incoming clock signal, the binary representation of that number is moved to the left by one bit. A probability check determines whether the last bit (bit 15) is moved back to the beginning (bit 0) during this rotation, or changes its value. Then, an output value is determined based on the new sixteen-bit number. Originally, this was the bottom eight bits scaled to a voltage output.

The starting register is different with each session. So if your Turing Machine hits upon a melody or modulation pattern that you like, you need to record it somehow, either with an audio recorder or CV recorder. The philosophy of Enigma is that Turing Machines can be durable and re-usable. When you find something you like, you can lock it in place and save it for later.

## Library

The Library is where you manage your Registers. Registers are arranged in five banks (A-E) of eight registers (1-8). Use the left encoder to select a register. When you first select a register, it starts with a random sixteen-bit number.

Registers are stored with three pieces of information: The register value itself, the length, and the Favorite status of the Register. Two other controls in the Library (probability and rotation) are only used for shaping the Register.

### Auditioning the Register

A clock signal into Digital 1 will advance the register and calculate a change based on the probability value. The CV at Outputs A-D will be updated. The voltage present at the outputs is determined by the output assignments (see the **Assign** screen). By default, the assignments are as follows:

* Output A: A note quantized to a semitone scale
* Output B: A modulation amount from 0V-5V
* Output C: A gate (goes high when bit 0 is on, and low when bit 0 is off, capable of spanning multiple advances)
* Output D: A trigger (fired when bit 0 is on)

### Favorites

If you find a melody, modulation pattern, or trigger pattern that you want to keep, press the up button. This will mark the pattern as a Favorite (a heart icon will indicate this status for each pattern). When a pattern is a Favorite, the following things apply:

* Probability will no longer alter the pattern
* The pattern cannot be overwritten by single-Register SysEx dumps
* The pattern may now be reset using the down button
* The pattern may now be rotated with the right encoder when the "rotate" icons are shown

When a Register is a Favorite, you may turn off Favorite status by pressing the up button again. When you do this, the probability will always start out at 0%.

## Assign

The Assign screen is used to specify how the Ornament and Crime's outputs are used. You select the output with the left encoder, and choose and change parameters with the right encoder. The parameters on the Assign screen, from top to bottom, are as follows:

* **Source**: Specifies which Track is routed to the output. A Track may be assigned to any number of outputs.
* **Type**: Specifies the type of CV that will be generated by the output.  See the **Types** section below.
* **Scale**: Available only for note Types, chooses the scale to which the output is quantized
* **MIDI Channel**: Specifies the MIDI channel for the output, or Off

While you are on the Assign screen, you may audition from two sets of data, the Library or the Song. Press the up button to audition from the Library (default), and the down button to audition from the Song. If the song isn't playing, all CV outputs will be at 0V.

### Types

The following types of CV output are available, based on the current state of the Register that's being auditioned:

* **Note**: There are five depths of note data, from 3 bits to 7 bits. At 3-bit depth, melodies will be constrained to 8 notes of the selected scale. At 4-bit depth, 16 notes; at 5-bit depth, 32 notes; at 6-bit depth, 64 notes; and, at 7-bit depth, 128 notes (or the entire MIDI note range) is available. The note types look at the least-significant bits of the current Register.
* **Modulation/Expression**: The least-significant 8 bits are used to generate a modulation value that's scaled to 0-5 volts. Modulation and Expression are identical for CV, but generate different MIDI messages (see below).
* **Gate**: When bit 0 is 1, the assigned output emits 5V until the next time bit 0 is 0. That is, a high gate will span multiple rotations of the Register
* **Trigger**: When bit 0 is 1, a trigger pulse is emitted at the assigned output

When the MIDI channel is set (that is, it's not Off), the Type also determines the MIDI event that's generated:

* **Note**: Sends a Note Off for the output's previous note (if any), and a Note On message based on the specified bit depth. For depths of 3-6, the note is above Middle C (that is, if a three-bit value is 5, the MIDI note number is 65 (Middle C, 60, plus 5). For a depth of 7, the seven-bit value determines the raw MIDI note number.

If you want to play notes in rhythm, then set the MIDI Channel of the output to "Off" and specify a MIDI Channel for the next Gate or Trigger output (see below).

Note that MIDI output does not observe the Scale setting used by the CV output.

* **Modulation/Expression**: The least-significant 8 bits are scaled down to a seven-bit number (0-127) for sending a MIDI modulation or expression event. Modulation is a continuous controller number of 1, and Expression is a continuous controller number of 11, which is often used for relative volume changes.
* **Gate/Trigger**: If a Note value was calculated in a previous output, but the MIDI Channel is Off, then that note is considered "deferred." A deferred note will be played if a MIDI Channel is assigned to a subsequent Gate or Trigger output. For MIDI output, Gate and Trigger do the same thing.