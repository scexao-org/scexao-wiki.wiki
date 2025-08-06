## MEMS DM

The Boston Micromachine DM tmux also lives on `scexao5`, like the alignment cameras. To locate the source code for setting up the DM in SHM, on sc5 go to:

```
/home/scexao/src/hardwaresecrets/interfaces/bmc111/runBMChex111.c
```

## Initial checks

Is there another instance running? 

> ` ps aux | grep bmc111 `

Is the DM controller showing up in the device tree?

> `ls -l /dev/ | grep bmc`

Here is handy BM documentation: 
- [BM SDK](https://drive.google.com/file/d/1jWN1vs-syo4SM_P9ULmyWTnoW_qfC1BK/view?usp=drive_link)
- [BM SDK Python](https://drive.google.com/file/d/1VJfWVqTzb-u0dUPR1jNTpz3xFGaPxvAw/view?usp=drive_link)
- [BMC index page](https://drive.google.com/file/d/1uSXSkKnwEL9OBWyK1HrI6PWm2FNABqDu/view?usp=drive_link) (Need to open separately in a browser)
- [BMC page](https://drive.google.com/file/d/1fWl5NYDKBy3yo4QCmDSIpLJR27k7trH1/view?usp=drive_link) (Need to open separately in a browser)



### Launching the DM driver

Enter the `glint_dm` tmux and run:

```
milk-makecsetandrt $$ g_work 45
```

```
hwint-bmc111 -r -g 
```


#### Invalid Driver Error

This requires a reboot of scexao5. To reboot sc5:

1. Run `cam-killall` on sc5 for good measure.
2. Check `milk-streamCTRL` and kill anything else manually if the cameras are still spinning.
3. `sudo reboot`

### Mega Mount 5000

### Conex Mirrors
It is unlikely that you will have to realign the Conex stages, because they are upstream of everything else in GLINT and will break the alignment across the system. But if you do, here's the help message on scexao5 that explains commands:

```bash
scexao@scexao5:✘INT:~/src/device_control [vdeo/glint_agap|✚ 5]$ glint_steering1
```

```bash
GLINT Conex AGAP control. X = 1 or 2 for either stage.

Usage:
    glint_steeringX [-h | --help]
    glint_steeringX status
    glint_steeringX u (status|target|goto|nudge|stop|reset) [<pos>]
    glint_steeringX v (status|target|goto|nudge|stop|reset) [<pos>]
    glint_steeringX <configuration>

Options:
    -h, --help   Show this screen

Stage commands:
    status          Returns the current position of the stage
    target          Returns the target position of the stage
    goto  <pos>     Move the stage to the given angle
    nudge <pos>     Move the stage relatively by the given angle
    stop            Stop the stage
    reset           Reset the stage

Configurations:
     1: MySave                 {u=0.000 unit, v=0.000 unit}
```

***

### Cameras

#### Point grey cameras


Manufacturer: Point Grey Research, Inc. 

Product: Chameleon3 CM3-U3-13Y3M

Pixel size: 4.3um x 4.3um

Sensor: ON Semi PYTHON 1300

See the below QE plot for the imaging sensor. GLINT pt grey cameras are monochromatic.

<img width="800" height="523" alt="point grey sensor qe plot" src="https://github.com/user-attachments/assets/ab04e115-f960-4ef0-bbc0-59ff916064ac" />


