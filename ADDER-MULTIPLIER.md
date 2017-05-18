![AC-01](https://github.com/giantmolecules/SANDIN-IMAGE-PROCESSOR/blob/master/MODULES/ADDER-MULTIPLIER/AM-01/AM-01.jpg)

The adder multiplier is used to add (superimpose), fade and gain control (multiply) signals.

JI1, JI2, JI3 and the inverted signal of JI7 are added together to form input channel A.

JI4, JI5, JI6 and the inverted signal of JI8 are added together to form input channel B.

The knobs above the connectors control the gain (contrast) of each individual input.

The amount of channel A and B mixed into the output, JO1 through JO4, is dependent on the position of R9 and the voltage inputted to JI9.
The effect of the knob position and the voltage are additive; the knob to the left and/or a maximum negative voltage on JI9 will cause channel B to be outputted only, similarly, the knob to the right and/or a maximum positive voltage will cause channel A to be outputted only.
The knob at approximately the center with no voltage applied to JI9 will cause half-of channel A and half-of channel B to be added together and outputted.

## TEST STUFF:

The adder multiplier should have a net gain of slightly greater than 1. That is, a (+) or (-) 0.5V signal into the module should result in an undistorted output of approximately the same magnitude into a 75 OHM load.

With no input the output should be approximately 0V (+ or - 0.05V). Adjust 20k trimmer pot so with R( in center position and no input to JI9 channel A and channel B have equal gain.

C1* STUFF:

The capacitor, C1, is used to filter the bias control, R9. One may choose a value which will vary the 'feel' of the knob.

  - 20uF is a minimum value which will remove some noise...

  - 50uF is the minimum that I use; it doesn't affect the feel of the knob...

  - 100uF removes some shakiness of the hand (included in the parts list)...

  - 500uF is Phil's recommendation (very slushy feeling)...

