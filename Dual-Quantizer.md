Dual Quantizer converts CV input to pitches of specific musical scales.

Controls
* Digital Ins: Clock for each channel
* CV Ins: Unquantized CV for each channel
* Outputs: Quantized CV for each channel
* Encoder Push: Alternate cursor between Channel 1 and Channel 2
* Encoder Turn: Select scale and reset channel to continuous operation

Each channel begins in continuous operation. That is, the incoming CV is quantized at a rate of about 16667 times per second. This might result in undesirable slippage between notes, so clocked operation is available on a per-channel basis.

To enter clocked operation, send a clock signal to a digital input. A clock icon will appear next to the selector for the corresponding channel to indicate that that quantizer is in clocked mode.

To return to continuous operation, stop sending clock to the channel, and then change the scale. As long as no additional clock signals are received at the channel, the quantizer will remain in continuous operation.

Dual Quantizer is available in Hemisphere and Hemisphere Suite.