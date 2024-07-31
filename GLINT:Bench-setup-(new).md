There are various SCExAO computers. GLINT users will need to directly use scexao2 & scexao5. To ssh between SCExAO computers, use `ssh sc2`, `ssh sc5` etc. into any `xterm` terminal.

Points of courtesy:

* Schedule your bench use in the SCExAO calendar
* At the start of the session, message the `#bench-use` Slack channel that you are using the bench, and continue to monitor the channel.
* At the end of the session, message the `#bench-use` Slack channel that you have finished.
* Always leave things in the same state as you found them. It might help to take a screenshot as you start.

If any issues are encountered, feel free to message `#bench-help`. 

# `scexao2` setup: main user bench
`scexao2` is controlled and accessed by numerous SCExAO users, but only portions of the VNC bench are useful for GLINT. Below is a screenshot of the `scexao2` bench, but do not to get too comfortable with a particular layout as this can change between different users. If there are missing terminals, you can open a new one by: 

`right-click -> Applications -> Terminal Emulators -> xterm`

![image](https://github.com/user-attachments/assets/a4f73cf7-d8cf-47cc-b23f-34007d536003)

### SCExAO status display

This display shows the status of various components and instruments that are part of `scexao2`. If this is not shown, run `scexaostatus disp` in a new terminal. 

Most of the time, only the starred rows will need to be looked at for GLINT use. However, since there are many SCExAO users, they may not necessarily return the bench to a usable state for others, in which case looking at all of the rows and seeing which ones have changed is required. 

## SuperK control

The light source used when testing GLINT is the supercontinuum laser called SuperK 2 SCExAO, which covers Vis & IR wavelengths. 

To control the source, use an ordinary `scexao2` terminal.

### Turning the source on/off

To turn this source on:
`superk power on`

To turn the source off:
`superk power off `


### Changing filters

There is one source filter wheel and three source ND filter wheels with numerous positions that are described in the below command help list. Ideally, when turning on the SuperK, these filters should be in their default position to ensure no camera pixels are burned. Running `src_flux default` will return the filters to this default position i.e. `nd1`, `nd2`, and `nd3` will be `OD 2.5`, and `filter` will be `Open`. When decreasing these filters, begin decreasing with `nd3`, then `nd2`, then `nd1`. Monitor apapane simultaneously, and add an [IR camera block](https://github.com/scexao-org/scexao-wiki/wiki/GLINT%3ABench-setup-%28new%29/_edit#palila-camera) to prevent pixel damage.

Note that it is not unusual to blast light into GLINT. Spectra are typically seen for filters `nd1 6`, `nd2 1`, `nd3 1`, `filter 1` (with an IR camera block in).

```
---------------------------------------
Usage: src_flux <dev>  <command>
---------------------------------------
DEV:
    nd1     move nd1 stage
    nd2     move nd2 stage
    nd3     move nd3 stage
    filter  move filter stage
    default  default NDs (7.5)
    min     minimum flux, max NDs
    max     maximum flux, no NDs. CAUTION!
    more    more flux by factor ~2
    less    less flux by factor ~2
    waymore  more flux by factor ~10
    wayless  less flux by factor ~10
COMMAND:
    status  displays status
     1 - 6 defined positions
ARG:
    numerical value for position
CONTENT:
    nd1
    1 Open            
    2 OD 0.3          
    3 OD 1.0          
    4 OD 1.3          
    5 OD 2.0          
    6 OD 2.5          
    nd2
    1 Open            
    2 OD 0.3          
    3 OD 1.0          
    4 OD 1.3          
    5 OD 2.0          
    6 OD 2.5          
    nd3
    1 Open            
    2 OD 1.3          
    3 OD 2.5          
    4 1500nm LP       
    5 900nm LP        
    6 VIS OD 4.0      
    filter
    1 Open              
    2 800nm SP          
    3 1250nm 25nm BW    
    4 1300m, 25nm BW    
    5 1350nm 25nm BW    
    6 OD 2.0            
---------------------------------------  
```

### Sending light to GLINT
To get light into GLINT, move the photonics pickoff mirror (Photonics PO in the SCExAO status display), which directs 90% of light to photonics. The PSF on Palila will temporarily diffract as the mirror moves, but will return to an point source once complete.

To send light into GLINT, in the `scexao2` xterm run `photonics_pickoff in`. Alternatively, in the same terminal run `photonics_pickoff out`.

### Using IR only
GLINT uses IR light only, as do most instruments downstream of SCExAO, so most of the time the bench is set up for IR use. In this case, the SCExAO status display will show `Dichroic IN`, and `Comp. plate OUT`. 

If this is not the case, in the `scexao2` xterm run `dichroic in`, then run `compplate`. If the compensator plate was originally displayed as `IN`, this command will move it `OUT`, but if it was initially `OUT`, this will move it `IN`.


The dichroic splits IR and visible light. When this is not used, there is a compensator plate to account for the change in optics.

### Using IR & Visible

The dichroic must be `OUT` (run `dichroic out`), and the compensator plate must be `IN`.

### Using Visible only
The dichroic must be `OUT`, the compensator plate must be `IN`, and a 800nm short pass filter must be used by running `src_flux filter 2`. This is an eye-safe setting used during alignment.


## Palila camera
Palila uses a CRED2 camera, and is primarily used to show the SCExAO PSF. Below are help commands which are printed when `h` is pressed on the palila camera window. 

If the palila window is not displayed, in a new `xterm` terminal (not the terminal used to control the laser source) run `camstart -s palila`. The command `camstart` is run on `scexao5`, but this command can be run on `scexao2` when using the flag `-s`. Then in `scexao2` run `palila &` to display the camera window.

```
PALILA's INSTRUCTIONS
-------------------

camera controls:
---------------
q           : increase exposure time
a           : decrease exposure time
CTRL+q      : increase number of NDR
CTRL+a      : decrease number of NDR
CTRL+SHIFT+<number>: jump to NDR 2**<number>
CRTL+o      : increase frame rate
CTRL+l      : decrease frame rate
CTRL+h      : hotspotalign
CTRL+p      : camera to pupil plane/focus plane
CTRL+i      : REACH mode in/out
CTRL+b      : take new darks
CTRL+SHIFT+b: take new dark for current exp
CTRL+r      : save a reference image
CTRL+s      : start/stop logging images
CTRL+SHIFT+s: start/stop archiving images
CTRL+d      : save a HDR image
CTRL+n      : switch to external/internal trigger
CTRL+1-6    : change filter wheel slot:
              1. OPEN
              2. y-band
              3. 1550 nm, 25 nm BW
              4. 1550 nm, 50 nm BW
              5. J-band
              6. H-band
CTRL+7      : ircam block
CTRL+ARROW  : move PSF in focal plane
CTRL+SHIFT+ARROW  : move PSF in focal plane (more)
CTRL+ALT+f  : change to full frame
CTRL+ALT+0-=: change window size:
  [0]  320 x 256    ( 160-479 x  128-383)  fps = 1500.1 Hz
  [1]  224 x 188    ( 192-415 x  160-347)  fps = 2050.2 Hz
  [2]  128 x 128    ( 256-383 x  192-319)  fps = 4500.6 Hz
  [3]   64 x  64    ( 288-351 x  224-287)  fps = 9203.6 Hz
  [4]  192 x 192    ( 224-415 x  160-351)  fps = 2200.0 Hz
  [5]   96 x  72    ( 256-351 x  220-291)  fps = 8002.6 Hz
  [6]  320 x 256    ( 128-447 x  128-383)  fps = 1500.1 Hz
  [7]  224 x 188    ( 160-383 x  160-347)  fps = 2050.2 Hz
  [8]  128 x 128    ( 224-351 x  192-319)  fps = 4500.6 Hz
  [9]   64 x  64    ( 256-319 x  224-287)  fps = 9203.6 Hz
  [-]  192 x 192    ( 192-383 x  160-351)  fps = 2200.0 Hz
  [=]   96 x  72    ( 224-319 x  220-291)  fps = 8002.6 Hz
display controls:
----------------
d         : subtract dark for display
c         : display hotstpot crosses
l         : linear/non-linear display
m         : color/gray color-map
o         : bullseye on the PSF
i         : history of PSF positions
v         : start/stop accumulating and averaging frames
g         : seeing measurement (averaging must be on)
t         : Strehl measurement (averaging must be on)
z         : zoom/unzoom on the center of the image
r         : subtract a reference image

mouse controls:
--------------
mouse     : display of the flux under the mouse pointer
left click: measure distances in mas

ESC       : quit Palila
```
## Apapane camera
Apapane uses a CRED1 camera, and is used to display spectrograph outputs. Below are help commands which are printed when `h` is pressed on the apapane camera window. 

If the apapane window is not displayed, in a new `xterm` terminal (not the terminal used to control the laser source, nor the terminal used for palila) run `camstart -s apapane`. Then in `scexao2` run `apapane &` to display the camera window.

```
APAPANE's INSTRUCTIONS
-------------------

camera controls:
---------------
q           : increase exposure time
a           : decrease exposure time
e           : display  CRED1 gain
w           : increase CRED1 gain
s           : decrease CRED1 gain
CTRL+q      : increase number of NDR
CTRL+a      : decrease number of NDR
CTRL+SHIFT+<number>: jump to NDR 2**<number>
CTRL+o      : increase frame rate
CTRL+l      : decrease frame rate
CTRL+h      : hotspotalign
CTRL+i      : REACH mode in/out
CTRL+b      : take new darks
CTRL+SHIFT+b: take new dark for current exp
CTRL+r      : save a reference image
CTRL+s      : start/stop logging images
CTRL+SHIFT+s: start/stop archiving images
CTRL+d      : save a HDR image
CTRL+n      : switch to external/internal trigger
CTRL+1-6    : change filter wheel slot:
              1. OPEN
              2. y-band
              3. 1550 nm, 25 nm BW
              4. 1550 nm, 50 nm BW
              5. J-band
              6. H-band
CTRL+7      : ircam block
CTRL+ARROW  : move PSF in focal plane
CTRL+ALT+f  : change to full frame
CTRL+ALT+0-=: change window size:
        FULL/0:
        [0] 320 x 256    (   0-319,  0-255 ) fps =  1738.15 Hz
        [1]  64 x  64    ( 128-191, 96-159 ) fps = 20679.01 Hz
        [2] 128 x 128    (  96-223, 64-191 ) fps =  7008.36 Hz
        [3] 160 x 160    (  64-223, 48-207 ) fps =  4926.47 Hz
        [4] 192 x 192    (  64-255, 32-223 ) fps =  3570.15 Hz
        [5] 224 x 224    (  32-255, 16-239 ) fps =  2704.52 Hz
        [6] 256 x 256    (  32-287,  0-255 ) fps =  2117.12 Hz
        [7] 160 x  80    (  64-223, 88-167 ) fps =  9305.55 Hz
        [8] 192 x  80    (  64-255, 88-167 ) fps =  8065.61 Hz

display controls:
----------------
d         : subtract dark for display
c         : display hotstpot crosses
l         : linear/non-linear display
m         : color/gray color-map
o         : bullseye on the PSF
i         : history of PSF positions
v         : start/stop accumulating and averaging frames
g         : seeing measurement (averaging must be on)
z         : zoom/unzoom on the center of the image
r         : subtract a reference image

mouse controls:
--------------
mouse     : display of the flux under the mouse pointer
left click: measure distances in mas

ESC       : quit apapane
```

## IR Spectrograph fiber manual alignment (spectrograph control)

If GLINT is aligned and light is entering the photonic chip, spectra should be seen on apapane. The IR Spectro Fiber manual alignment GUI can be used to control this view

From the root display, click `6 GLINT`. 

# `scexao5` setup: GLINT user bench

All code and data can be found in `/home/scexao/glint/`.

## Camera setup

### Initialising cameras

### Camera controls

## GUI setup


# **Troubleshooting**
* Apapane died
* Palila died
* How to move optics unrelated to GLINT
* PID error
* Cameras aren't initialising!



