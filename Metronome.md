Metronome is a master clock for Hemisphere's clocked applets. Once started, it runs in the background as you select other applets.

Controls
* CV Outs: Out 1 sends a clock pulse on the specified multiples of the beat, and Out 2 sends a clock pulse on each beat.
* Encoder Push: Advances the cursor between tempo, beat multiplier, and play mode.

## Starting Metronome

Once you set the tempo and multiplier, move the cursor to the play mode. Turn the encoder to start or stop Metronome. When Metronome is playing, a Metronome icon will be displayed at the top of the screen.

When the Metronome is playing, other applets that listen for clock pulses (triggers) at Digital 1 will instead be controlled by Metronome. You may switch from Metronome to a different applet, and Metronome will continue to play (and control other applets) in the background.

## Controlling Metronome

When Metronome is running, [Master Clock Forwarding](https://github.com/Chysn/O_C-HemisphereSuite/wiki/_Hemisphere-Basic-Instructions#4-master-clock-forwarding) is disabled. This will be indicated by a metronome icon where the Master Clock Forwarding icon would be.

In this running state, you may pause Metronome by long-pressing the left encoder button and releasing it. You may restart Metronome by repeating this action. You can do these things whether or not the Metronome applet is selected.

To completely stop Metronome, return to the Metronome applet, move the cursor to the play control, and turn the encoder until the Stop icon (a solid square) appears. The metronome icon will disappear from the top of the screen, and you may use Master Clock Forwarding again, if you wish.

Metronome is in Hemisphere Suite starting at v1.6.