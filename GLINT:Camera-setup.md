The GLINT camera is connected to `scexao5` by cameralink (via a fibre optics extender). Images are transferred to `scexao6` for logging and are also transferred (at a low rate, ~10 fps) to the GLINT computer via SMB. All this is handled by scexao software built around the SCExAO camera stack. 

## TLDR - It's broken how do I fix it?!
The brute-force approach is to restart the entire stack. This takes a couple of minutes to complete but should fix most things.
Connect to `scexao5` and do
> cam-glintstart

## Adjusting camera settings
The camera is controlled via a tmux session on `scexao5`, in the same way that other SCExAO cameras are controlled. To enter the tmux session, on `scexao5` do
> tmux a -t glint_ctrl

Everything you type into this terminal will now go into the camera tmux. 

To exit the tmux and return to the terminal, press `CTRL+b` and then `d`.

While in the tmux, use the following commands:
* Set the camera to the GLINT subwindow (default): `set_camera_mode(12)`
* Set the camera to the full frame: `set_camera_mode(FULL)`
* Get framerate: `get_fps()`
* Set framerate: `set_fps(framerate)`
* Get integration time: `get_tint()`
* Set integration time: `set_tint(inttime)`
* Get detector temperature: `get_temperature()`


## Logging data
* On `scexao6`, do `cd ~/AOloop/AOloop0` and then do `./aolconf -n`.
* Press `R` to fo to the 'Record and Analyse' menu
* Scroll down to option which says `START logging glint`. Press enter to start logging, and press enter again to stop.

Testing

