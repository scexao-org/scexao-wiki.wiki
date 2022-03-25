A quick reference for how to set frequently used bench configurations and run useful commands (useful for n00bs).

# General Bench

# VAMPIRES
Run commands on VAMPIRES computer (`sonne`)

### Beamsplitter wheel
Check current position: `conex 8 TP`  

Move to position: `conex 8 PA XX`
where XX is the desired position angle, as per

\# | Name | Angle
-|-|-
1 | Polarised beamsplitter cube | 45
2 | Unpolarised beamsplitter cube | 224.65

### Differential filter wheel
Check current position: `conex 9 TP`  

Move to position: `conex 9 PA XX`
where XX is the desired position angle, as per
\# | Name | Angle
-|-|-
1 | Differential focusing lenses | 0
2 | Open | 45
3 | Halpha differential filter pair, position 1 | 135
4 | Halpha differential filter pair, position 2 | 315

### Coronagraph/Field stops

Field stop commands are run on `scexao2`. The recommended way to control the field stops is with the `vampires_coronagraph` bash TUI, which has menus for fine-alignment and adjusting focus. This calls the `vampires_fieldstop` command behind the scenes. This script can take `x` or `y` as sub-commands for the respective stages. Note that `x` and `y` **do not** correspond to the axes as seen on vControl from cam1. The Lyot stop is controlled by the VAMPIRES pupil wheel (use `vControl`).

