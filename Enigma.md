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