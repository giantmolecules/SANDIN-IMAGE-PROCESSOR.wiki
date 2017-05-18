![differentiator](https://github.com/giantmolecules/SANDIN-IMAGE-PROCESSOR/blob/master/MODULES/DIFFERENTIATOR/DIF-01/DIF-01.jpg)

The differentiator produces an output which is proportional to the rate of change of the input signal. Fast rates of change correspond to edges in a picture and are preferentially amplified by the module. 

  * JI6 amplifies only the sharpest edges...
  * JI5 amplifies the sharpest edges and slightly softer edges...
  * JI4, JI3 and JI2 amplify progressively softer and softer edges until by JI1 almost all of the whole picture is amplified.

There are three electrical modules in one chassis box. One diagram is supplied, so replicate work three times. Remember to buss (connect) +12, -12 and ground from the center board to the upper and lower boards; soldering directly to the foil or connecting corresponding bypass capacitors is convenient.

## TEST STUFF:

The module should amplify high frequency (greater than 20 kHz) sine waves with greater gain than lower frequency sine waves. The sine waves should be undistorted. 

Square waves should be differentiated; that is, there should be a positive spike associated with the rising edge of the square wave, and a negative spike associated with the falling edge of the square wave.

No input should result in 0V output + or - 0.05V.