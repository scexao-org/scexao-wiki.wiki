# VAMPIRES Settings

Run commands on VAMPIRES computer (`sonne`)

### Beamsplitter wheel

The beamsplitter wheel can be controlled via the `vampires_beamsplitter` command on `sonne`.

```
# move to polarized beamsplitter
vampires_beamsplitter 2
```

For more granular control, use the `conex` command directly
* Check current position: `conex 8 TP`
* Move to position: `conex 8 PA XX` where XX is the desired position angle

The most up-to-date positions are stored in the configuration file `/home/lestat/code/script/conf/conf_vampires_beamsplitter.txt`

\# | Name | Angle
-|-|-
1 | Open | 0
2 | Polarised beamsplitter cube | 45
3 | Open | 90
4 | 700 nm SP beamsplitter | 133.95
5 | Open | 180
6 | 50/50 beamsplitter cube | 224.65
7 | Open | 270
8 | 750 nm SP beamsplitter cube | 315

### Differential filter wheel

The differential filter wheel can be controlled via the `vampires_diffwheel` command on `sonne`.

```
# move to Continuum/H-alpha pair
vampires_diffwheel 4
```

For more granular control, use the `conex` command directly
* Check current position: `conex 9 TP`
* Move to position: `conex 9 PA XX` where XX is the desired position angle

The most up-to-date positions are stored in the configuration file `/home/lestat/code/script/conf/conf_vampires_diffwheel.txt`

\# | Camera 1 | Camera 2 | Angle
-|-|-|-
1 | Open | Defocus lens | 0
2 | Open | Open | 45
3 | 775-25 | 675-25 | 90
4 | Continuum | H-alpha | 135
5 | Defocus lens| Open | 180
6 | Open | Open | 225
7 | 675-25 | 775-25 | 270*
8 | H-alpha | Continuum | 315

\* *Position suitable for the 700nm SP / 750nm SP beamsplitters. Beamsplitter 4 (700nm SP) has the best alignment of the two.*

### Coronagraph/Field stops

The coronagraphs and field stops are common path with FIRST and RHEA, be mindful when moving them.

Field stop commands are run on `scexao2`. The recommended way to control the field stops is with the `vampires_coronagraph` bash TUI, which has menus for fine-alignment and adjusting focus. This calls the `vampires_fieldstop` command behind the scenes. This script can take `x` or `y` as sub-commands for the respective stages. Note that `x` and `y` **do not** correspond to the axes as seen on vControl from cam1. The Lyot stop is controlled by the VAMPIRES pupil wheel (use `vControl`).

> ⚠️ When using the focal plane masks for the coronagraph, the focus will change because of inserting glass into a converging beam. More detailed testing needs to be done, but it seems like the offset is around -6 mm

### Camera Focus

There are two focusing commands, one controls the absolute focus by moving the objective lens assembly, the other controls the differential focus between cam1 and cam2.

> ‼️ DO NOT MESS WITH THE DIFFERENTIAL FOCUS (expert mode only)

to change the absolute focus, you can either use the interface within `vControl` ("Steer Im/Pup" and use the `Abs+` and `Abs-` buttons/text field) or you can use the `conex` command directly (device 5)

```bash
lestat@sonne $ conex 5 <command>
```
For example, to change the focus to 16 mm

```bash
lestat@sonne $ conex 5 pa 16
```
