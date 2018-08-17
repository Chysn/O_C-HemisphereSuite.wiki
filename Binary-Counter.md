Binary Counter is weird. It takes four logic inputs (high or low) and provides a binary-summed output and a count output.

Controls
* Digital Ins: Digital 1 is Bit 0, Digital 2 is Bit 1,
* CV Ins: CV 1 is Bit 2, and CV 2 is Bit 3
* Outputs: A is the binary sum of the inputs, and B is the count of the inputs

## Binary Sum

Each bit contributes a value to Output A based on its bit number. Approximate voltages are as follows:

* Bit 0 contributes .33V
* Bit 1 contributes .67V
* Bit 2 contributes 1.33V
* Bit 3 contributes 2.67V

## Count

Each bit contributes the same value (approximately 1.25V) to Output B.

Binary Counter is in Hemisphere Suite from v1.4.