The visible pyramid AO loop is controlled from the `scexao6`/`scexaoRTC` computer, and is running from the directory /home/scexao/AOloop.
The loop name is vpyr, and loop number is 7.

Conventions:
- ROOTDIR is /home/scexao/AOloop/vpyr-rootdir
- RUNDIR is /home/scexao/AOloop/vpyr-rootdir/vpyr-rundir

# Initializing the loop processes

The loop will be controlled from two separate TUIs:
- milk-fpsCTRL, running within tmux session "vpyr_fpsCTRL"
- aolconf, running from /home/scexao/AOloop/AOloop0

Note that you should not need to interact with the milk-fpsCTRL within the tmux session. You can start your own milk-fpsCTRL instance for manual control.


To start processes, from ROOTDIR, run :
```
$ cacao-setup vispr
```

From `milk-fpsCTRL` you should see a list of processes and tasks. The right PID column will be green if the process is running.


# Running the loop
![Screenshot from 2023-06-26 12-47-47](https://github.com/scexao-org/scexao-wiki/assets/5598733/ef0f292a-a0ea-4ddc-9f29-6702c3ca7e3e)

## Taking a dark

Block the light and run:
```
$ cacao-aorun-005-takedark -n 10000
```

## Calibrations

From then onward, follow instructions on cacao [scexao cacao example page](https://github.com/cacao-org/cacao/tree/dev/AOloopControl/examples/scexao-vispyr-bin2-conf)

Run steps up to (including) 070.



# Operating/tuning the loop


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

# Applying artificial turbulence

The artificial turbulence generator can apply a filtered Kolmogorov phase screen directly to the DM allowing testing of realistic observing scenarios. The phase screens are generated using the parameters in `aolconf`

```
# from scexao6
cd ~/AOloop/AOloop0
./aolconf -n
```

go to "Test Mode" (hotkey `t`), then go to the second heading (hotkey `2`).

> 📁 You can stream directly from the generator, or from a file. It is much faster and more stable to write to file first, and then stream that file.

Some of the settings only apply during screen generation (i.e., when written to file), and others are effective when streaming. The table below roughly describes the parameters

| Parameter | Typ. Value | Description |
|-|-|-|
| DMtamp | 0.08 um | Total RMS amplitude of phase screen *AFTER* filtering, only applied when writing to file |
| DMtampmult | 1.0 | Multiplier for phase screen RMS amplitude during streaming |
| DMtws | 15 m/s | Wind speed (using frozen-flow hypothesis) of a single layer, only applied when writing to file |
| DMtlo | 0.1 | High-pass filter attenuation factor for removing low-order Zernike modes, like tip and tilt. This helps mimic the filtering accomplished by AO188, only applied when writing to file. Note: the RMS amplitude (`DMtamp`) is normalized *AFTER* this filtering |
| DMttint | 300 us | Interval between frames in the generated file. Must be shorter than the DM loop speed to avoid aliasing, but too short generates a very large file |
| DMttintmult | 1.0 | Multiplier to affect interval between phase screen frames during streaming, effectively changing the wind speed |


# Calibration speckles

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