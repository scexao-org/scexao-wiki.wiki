The GLINT camera is connected to `scexao5` by cameralink (via a fibre optics extender). Images are transferred to `scexao6` for logging and are also transferred (at a low rate, ~10 fps) to the GLINT computer via SMB protocol. All this is handled by scexao software built around the SCExAO camera stack. 

## Initial setup for laboratory testing

Follow the SCExAO setup procedure for lab testing (link [here](https://docs.google.com/document/d/1XkNXctWceMMb-MQ4VHzt0knYiTTiek80Mz9cIRzkmy0/edit?usp=sharing)). You should end up with your local VNC window showing the main `scexao2` computer GUI desktop, with the artificial source powered on, like this:

<!---
[Scexao2 main screen](/images/scexao2_screen.jpg)
-->
![Scexao2 main screen](https://github.com/scexao-org/scexao-wiki/raw/main/images/scexao2_screen.jpg)


Points of courtesy: 
- Schedule your bench use in the SCExAO calendar.
- When you start, tell people on the Slack *bench-use* channel that it's being used, and continue to monitor the channel.
- Always leave things in the same state as you found them. It might help to take a screenshot as you start.


Now, use one of the `scexao2` xterm windows to send the light to GLINT: 
```bash
nuller_pickoff in
```

The pickoff is labeled as the 'IR Bench Photonics / Photonics PO' (red arrow in the above screenshot). You should see the PSF on Pelila deform as the pickoff beamsplitter (red arrow below) moves in. 

<!---
[Photonics pickoff](/images/ir_bench_pickoff.jpg)
-->
![Photonics pickoff](https://github.com/scexao-org/scexao-wiki/blob/main/images/ir_bench_pickoff.jpg)

Note that Palila is the CRED2 used for general stuff. Apapane is the more sensitive CRED1 which takes fibers from various instruments, and another alignment is required to send GLINT's outputs to it:

(( TBD: INSTRUCTION FOR PUTTING IN THE RIGHT SLIT FOR GLINT TO ROUTE TO APAPANE ))

1. Select spectroscopic mode
2. Palila will display 'GLINT H-band'
3. Ctrl-P switches the Palila display from focal to pupil plane
4. Photonics PO: '90:10 BS' means '90% goes to photonics, 10% to PALILA'

## Alignment camera and DM setup

In a separate VNC window on your local machine, connect to the `scexao5` computer, where the GLINT cameras and DM tmuxes are. You might see something like this:

<!---
[SCExAO5 VNC](/images/scexao5_vnc.jpg)
-->
![SCExAO5 VNC](https://github.com/scexao-org/scexao-wiki/blob/main/images/scexao5_vnc.jpg)


Check the DM controller showing up in the device tree:
```bash
ls -l /dev/ | grep bmc
```

Check that the MEMS process is running:

```bash
ps aux | grep bmc111
```

Check that the camera and MEMS tmuxes are running:

```bash
tmux ls | grep glint
tmux ls | grep bmc
```

There should be `glintpg_ctrl` (cameras) and `bmc` (MEMS) tmux sessions running. 

- If `glintpg_ctrl` is NOT running:
    ```bash
    tmux new -s glintpg_ctrl
    ```

    In that tmux session,
    ```bash
    conda activate pycapture
    ipython
    > from camstack.cams.flycapturecam import Chameleon3
    > pg1 = Chameleon3('glintpg1', 'glintpg1', 'FULL', 15322651)
    > pg2 = Chameleon3('glintpg2', 'glintpg2', 'FULL', 15322653)
    ```
    In another terminal, launch the camera windows:
    ```bash
    shmImshow.py glintpg1 &
    shmImshow.py glintpg2 &
    ```

- If `bmc` is NOT running:
    ```bash
    tmux new -s bmc
    ```

    In that tmux session,
    ```bash
    hwint-bmc111 -g
    ```

To enter the `glintpg_ctrl` session, on `scexao5` do
```bash
tmux a -t glintpg_ctrl
```

This tmux does flow control for the cameras. Two underlying tmuxes `glintpg1_fgrab` and `glintpg2_fgrab` actually are performing the freerun acquisition under the hood.

To control the DM, enter a new terminal (not a tmux) in `scexao5`, and migrate to the directory
```bash
/home/scexao/steph
```

Run the memsControl script in ipython:
```bash
ipython -i memsControl.py
```

While in the tmux, you can use the following commands, prepended with `pg1` (pupil plane) or `pg2` (focal plane):
* Set the camera to the GLINT subwindow (default): `set_camera_mode(12)`
* Set the camera to the full frame: `set_camera_mode(FULL)`
* Get framerate: `get_fps()`
* Set framerate: `set_fps(framerate)`
* Get integration time: `get_tint()`
* Set integration time: `set_tint(inttime)`
* Get detector temperature: `get_temperature()`

For further details on the commands, see the `camstack` repo.

To exit the tmux and return to the terminal, press `CTRL+b` and then `d`.

### Gettings FITS images of the alignment camera readouts

The quickest way to take data from both cameras (without metadata) is to do this in the `glint_ctrl` tmux: load the shared memory object, take frames as numpy arrays, then save those arrays to disk with astropy.fits:

```bash
from pyMilk.interfacing.isio_shmlib import SHM
from astropy.io import fits
import numpy as np

shm = SHM(“the name of the SHM for your camera goes here”)
data = np.array(data)
data = shm.multi_recv_data(nframes)
fits.writeto(“filename.fits”, data)
```

The shared memory (SHM) names can be seen in a regular terminal with 
```bash
milk-streamCTRL
```

(Note that to transfer the images to local, you may have to transfer them to scexao6 first.)


## Science camera setup

(TBD)

Note: As of February 2024, the fibres leading from the chip and the ones leading to the CRED1 are connected with random numbering on either side of the mating sleeve. This table shows how they are connected:

| CHIP end | CRED1 end |
|----------|-----------|
|     1     |     3      |
|     2     |     4      |
|     3     |      5     |
|     4     |      6     |
|     5     |     7      |
|     6     |     11      |
|     9     |     8      |
|     10     |     9      |
|     11     |     19      |
|     12     |      14     |
|     13   |      10     |
|     14   |      12     |

## Logging data
* On `scexao6`, do `cd ~/AOloop/AOloop0` and then do `./aolconf -n`.
* Press `R` to fo to the 'Record and Analyse' menu
* Scroll down to option which says `START logging glint`. Press enter to start logging, and press enter again to stop.

## Cheatsheet

Here's a handy cheatsheet for the above:

<!---
[Diagram](/images/Turning_on_SCExAO_Cam.pdf)
-->
![Diagram](https://github.com/scexao-org/scexao-wiki/blob/main/images/Turning_on_SCExAO_Cam.png)

