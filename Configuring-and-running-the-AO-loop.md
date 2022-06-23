The visible pyramid AO loop is controlled on `scexao6`/`scexaoRTC`.


## Initializing the loop

First, start the function parameter structure (FPS) control

```
$ milk-fpsCTRL
```

From `fpsCTRL` you should see a list of processes and tasks. The right PID column will be green if the process is running. You should see two processes running already: 

* `acquWFS-0` - ocam acquisition process
* `DMch2disp-00` - DM combinator process

To initialize the DM loop start the following processes (by pressing `R` on the keyboard)

1. `wfs2cmodeval-0` - Calculate the mode coefficients from the WFS
2. `mfilt-0` - Apply modal filter
    * Pressing the right arrow will show a context menu
    * Set the loop gain to an appropriate value (enter, type value, enter)
    * Set `loopON` (press enter)
3. `mvalC2dm-0` - Apply calculated correction to DM

To stop the any of these processes, press `ctrl-R` over the process. It is recommended to stop the processes in the reverse order that they were started.

**Loop frequency**

To change the loop frequency change the pyramid modulation in `aolconf > align > pyfr*`.

## Applying artificial turbulence

## Calibration speckles

Calibration speckles are generated using `astrogrid`, which dynamically creates tip and tilt patterns which, when applied to the DM, create copies of the central PSF. This is extremely useful for coronagraphic imaging as a means to calibrate the photometry and astrometry of the star behind the focal plane mask. See [Sahoo et al. (2020)](https://ui.adsabs.harvard.edu/abs/2020AJ....159..250S) for more technical details.

Astrogrid commands are run from the visible pyramid loop `scexao6:~/AOloop/AOloop-vispyr/vispyr`

> :warning: The AO loop must be running for these scripts to take effect.

```bash
~/AOloop/AOloop-vispyr/vispyr $ ./scexao-astrogrid-on <amp>
```

where the `<amp>` is modulation amplitude in micron. This uses the default pattern (bin 0 XY grid). To use a different pattern you will have to edit the script manually, or use one of the aliases present in that directory.

To stop the grid

```bash
~/AOloop/AOloop-vispyr/vispyr $ ./scexao-astrogrid-off
```