# Observing in Halpha SDI mode

This is mostly the same as the PDI mode (so read those instructions), with some differences a detailed here.

## Setup for SDI mode
1. Insert the non-polarised beamsplitter: `vampires_beamsplitter 6`
2. Insert the first differential filter pair `vampires_diffwheel 4`
3. Set internal VAMPIRES filter to `Open`
4. Set integration time and EM gain as desired. **Maximum integration time is 1 second**. Be sure to put this in the `Acquisition settings` box in microseconds (so 1 second is 1000000).


## Acquiring data
1. Set desired num frames and integration time. **Don't make total cube acqusition time more than 1 or 2 minutes**
2. Set `Ha cubes/pos` to a value >1 if you want several cubes for each differential filter position. Total time per filter should be 5 - 10 minutes (optimum still TBD).
3. Put number of loops in `Loop` box.
4. Press **Ex. Ha Series** to begin!


## Finishing SDI mode
1. Insert the polarised beamsplitter: `vampires_beamsplitter 2`
2. Remove the differential lens pair `vampires_diffwheel 2`