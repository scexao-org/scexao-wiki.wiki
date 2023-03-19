# 🚧 VAMPIRES: Device Controls Procedures

Procedures for controlling VAMPIRES optics.

> 🖥 **GUI**
> 
> For GUI-based access, use the `vampires-gui`

## Filters

Filter options:
1. Broad
2. 625-50
3. 675-50
4. 725-50
6. 750-50
7. 775-50

> ⛔️ This does not exist yet

```
vampires_filter <filtname>
```

## Field Stop / Focal Plane Mask

Field stop options:
1. Field stop
2. CLC2
3. CLC3
4. CLC5
5. CLC7

> ⛔️ This does not exist yet

```
vampires_fieldstop <posn>
```

## Pupil Wheel

Pupil wheel options:
1. Open
2. Mirror
3. LyotStop-S
4. LyotStop-L
5. 7hole
6. 9hole
7. 18hole
8. Annulus

## Differential Wheel

Differential wheel options
1. Open / Open
2. H-alpha / Continuum
3. SII / Continuum
4. Open / Open
5. Continuum / H-alpha
6. Continuum / Sii

## Beamsplitter Wheel

Beamsplitter wheel options
1. Polarizing beamsplitter
2. Open
3. Non-polarizing beamsplitter

## Stack Wheel

Stack wheel options
1. Mirror
2. Dichroic

## Focus Stages

Focus position options
1. Standard
2. Sky
3. Defocus

There are two focus stages in VAMPIRES, the first is the absolute focus, which controls the objective lens focusing the collimated beam into the beamsplitter cube. It should affect both camera's focii. The second is the differential focus, which is a motorized stage on camera 1. The `Defocus` mode uses the differential focus to add (TODO) waves of defocus on camera 1 for phase-diversity focal plane wavefront sensing.

```
vampires_focus <posn>
```

## Polarization Optics

### QWPs

The quarter wave plates can be directly set with
```
vampires_qwp (1|2)
```
As a pair, though, they can also be set with the following tracking laws:

### FLC

TODO do we actually need this control, or can it be put inside the arduino interface code (i.e., add a flag that disables FLC switching if exptime greater than value)

For non-polarimetric observations, or for exposure times longer than (UNKNOWN)s, the FLC cannot be operated and should be disabled with

> ⛔️ This does not exist, yet

```
vampires_flc disable
```

