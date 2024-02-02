The GLINT camera is connected to `scexao5` by cameralink (via a fibre optics extender). Images are transferred to `scexao6` for logging and are also transferred (at a low rate, ~10 fps) to the GLINT computer via SMB. All this is handled by scexao software built around the SCExAO camera stack. 

## Initial setup for laboratory testing

Follow the SCExAO setup procedure for lab testing (link [here](https://docs.google.com/document/d/1XkNXctWceMMb-MQ4VHzt0knYiTTiek80Mz9cIRzkmy0/edit?usp=sharing)). You should end up with your local VNC window showing the main `scexao2` computer GUI desktop, with the artificial source powered on, like this:

![Scexao2 main screen](/images/scexao2_screen.jpg)
![Scexao2 main screen](https://github.com/scexao-org/scexao-wiki/blob/main/images/scexao2_screen.jpg)

Send the light to GLINT: 
> nuller_pickoff in

The pickoff is labeled as the 'IR Bench Photonics / Photonics PO' (red arrow in the above screenshot). You should see the PSF on Pelila deform as the pickoff moves in.

## Alignment camera setup

In a separate VNC window on your local machine, connect to the `scexao5` computer, where the GLINT cameras are. You might see something like this:

(TBD PIC)

The cameras are controlled via a tmux session on `scexao5`, in the same way that other SCExAO cameras are controlled. To enter the tmux session, on `scexao5` do
> tmux a -t glint_ctrl

This tmux does flow control for the cameras. Two underlying tmuxes `glintpg1_fgrab` and `glintpg2_fgrab` actually are performing the freerun acquisition under the hood.

To start taking data from both cameras, do this in the `glint_ctrl` tmux:

> conda activate pycapture

> ipython

>> from camstack.cams.flycapturecam import Chameleon3

>> pg1 = Chameleon3('glintpg1', 'glintpg1', 'FULL', 15322651)

>> pg2 = Chameleon3('glintpg2', 'glintpg2', 'FULL', 15322653)

To display the images, anywhere else where you have graphics (e.g. any other terminal on the VNC desktop), open the SHM viewers of your choice:

> shmImshow.py glintpg1 &

> shmImshow.py glintpg2 &

While in the tmux, you can use the following commands:
* Set the camera to the GLINT subwindow (default): `set_camera_mode(12)`
* Set the camera to the full frame: `set_camera_mode(FULL)`
* Get framerate: `get_fps()`
* Set framerate: `set_fps(framerate)`
* Get integration time: `get_tint()`
* Set integration time: `set_tint(inttime)`
* Get detector temperature: `get_temperature()`

For example, 

> pg1.get_fps() (TBD fill this in)

For further details on the commands, see the `camstack` repo.

To exit the tmux and return to the terminal, press `CTRL+b` and then `d`.

## Science camera setup

(TBD)

## Logging data
* On `scexao6`, do `cd ~/AOloop/AOloop0` and then do `./aolconf -n`.
* Press `R` to fo to the 'Record and Analyse' menu
* Scroll down to option which says `START logging glint`. Press enter to start logging, and press enter again to stop.

## Aligning the DM

The DM tmux also lives on `scexao5``. 

(TBD)

Here are some initial checks to make:
- Is there another instance running? 
    > ` ps aux | grep bmc111 `
- Is the DM controller showing up in the device tree?
    > `ls -l /dev/ | grep bmc`