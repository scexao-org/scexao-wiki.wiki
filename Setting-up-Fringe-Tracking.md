https://cacao-org.github.io/docs/cacao_about.html

Fringe-tracking is run on `scexao5`. The AO loop directory is `/home/scexao/AOloop/`. Within this folder there should be `glint1-conf` which is the configuration folder of the GLINT AO loop for the cred1 camera. There are other variations of loops such as `glint1sky-conf` (a copy of `glint1-conf` but with different loop number and used if setting up a loop on-sky) and other archived versions such as `glint2...-conf` which can mostly be ignored. 

Follow the steps below to set up the fringe-tracking loop:

1. In `/home/scexao/AOloop`, if re-initialising a previously setup loop, run:

```
rm.glint1conf.cacaotaskmanager-log/*
```

2. Also in `/home/scexao/AOloop`, deploy the loop which will create (or overwrite) `glint1-rootdir`:

```
cacao-loop-deploy -r glint1
```

3. cd into `/home/scexao/AOloop/glint1-rootdir` and run the DM process. You can do this by either:

a) 

```
cacao-fpsctrl-TUI
```

Hit CTRL+R over `DMch2disp-03`. 

OR

b) Run 

```
cacao-aorun-000-dm start
```

3. Create a symbolic link between dmptt and dm03disp. Note: the DM must **not** be initialised in the `glint_dm` tmux yet. 

```
ln -sf /milk/shm/dm03disp.im.shm /milk/shm/dmptt.im.shm
```

4. Start DM in `glint_dm` tmux:

```
milk-makecsetandrt $$ g_work 45
```

```
hwint-bmc111 -r -g 
```

5. Make sure there is a dmmask and wfsmask applied. I have created scripts that allow you to easily update them. Navigate to `/home/scexao/AOloop/glint1-rootdir/conf` and run

```
python update_dmmask.py dmmask.fits
```

and

```
python update_wfsmask.py wfsmask_allbaselines.fits
```

6. Now in `cacao-fpsctrl-TUI`, go to `acquWFS-1` -> `comp` -> check the following are **ON**: `darksub`, `WFSnormalize`, `compWFSmask`, `WFSrefsub`. The rest should be **OFF**.

7. In `/home/scexao/AOloop/glint1-rootdir`, take a dark:

```
cacao-aorun-005-takedark -n 2000
```

8. Start WFS aquisition process

```
cacao-aorun-025-acqWFS -w start
```

9. In `cacao-fpsctrl-TUI`, go to `mlat-1`. I suggest making `OPDamp = 0.15`, `NBiter = 300`, `CPA = 50`, `wfsNBramemax = 10`, but you can play around with these. Then:

```
cacao-aorun-020-mlat -n 2000
```

10. Investigate the mlat and make sure you see a nice curve.

```
cacao-aorun-021-mlatshow
```
<img width="372" height="235" alt="image" src="https://github.com/user-attachments/assets/99c6d477-d904-4df4-8b1c-ac3c031665fa" />


11. Take a reference image. Note: you **must** be at the white light null. 

```
cacao-aorun-026-takeref -n 2000
```

12. In `cacao-fpsctrl-TUI` navigate to `measlinresp-1` and set `ampl = 0.05`. Try change number of cycles too. Take a response matrix:

```
cacao-aorun-030-acqlinResp two_poke20_31
```

This is a poorly named script found in `../glint1-rootdir/conf/RMmodesDM/two_poke20_31.fits` which is just masking the two piston values of segments 20 and 31. 


13. Check the response matrix in `.../glint1-rootdir/conf/RMmeas_modesWFS.fits`. This will be 2 frames similar to below:

<img width="341" height="271" alt="image" src="https://github.com/user-attachments/assets/44ad9f5d-aefc-4951-9fd6-c9b51e472782" />
<img width="336" height="265" alt="image" src="https://github.com/user-attachments/assets/a060b2f3-ea3b-46c1-bbf4-3e9812c58e74" />

Note the bottom fringe-tracking channels both change in each frame, whereas only one of the other pairs of fringe-tracking channels changes in either frame.

14. Calculate the control matrix:
```
cacao-aorun-039-compstrCM
```

15. Close the loop.

```
cacao-fpsctrl setval wfs2cmodeval GPUindex 99
cacao-fpsctrl setval mvalC2dm GPUindex 99
```

```
cacao-aorun-050-wfs2cmval start
```

```
cacao-aorun-060-mfilt start
```

```
cacao-aorun-070-cmval2dm start
```

```
# Set loop gain
cacao-fpsctrl setval mfilt loopgain 0.1
# Set loop mult
cacao-fpsctrl setval mfilt loopmult 0.98
# Close loop
cacao-fpsctrl setval mfilt loopON ON
```

16. Monitor the loop performance by running the following in `.../glint1-rootdir`

```
cacao-modalstatsTUI
```

17. Turn on [message logging](https://cacao-org.github.io/docs/cacao_message_logging.html). You can check the log in `/home/scexao/AOloop/logdir-glint1`

18. Consider taking a selfRM. In `cacao-fpsctrl-TUI` navigate to `mfilt-1` -> `selfRM` and set `pokeampl = 0.02`, `nbiter = 256`. Then `enable`. You can find the result in `...glint1-rootdir/glint1-rundir/selfRM.fits`. In ds9, set the scale to be between `0` and `1`. 



