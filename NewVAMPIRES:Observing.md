# 🚧 VAMPIRES: Observing Procedures

Procedures for VAMPIRES observations.

**Observation Modes**

The following observation types are supported with VAMPIRES
* Single-camera imaging
* Dual-camera imaging
* Dual-camera spectral differential imaging
* (🔭 WFS-mode only): Dual-camera phase-diversity imaging

**Observation Techniques**

The following techniques can be used with a variety of the above observing modes
* Coronagraphy
    * Suite of four classic Lyot coronagraphs
* Polarimetric differential imaging
    * Exposures shorter than 1s can use an FLC which switches every frame
    * Only 🧪 experimentally available with spectral differential observations
* (🧪 Experimental) Multi-band imaging
    * Use dichroics to image four fields simultaneously
    * Not compatible with spectral differential imaging
* Sparse aperture masking
    * Not compatible with coronagraph
* (🧪 Experimental): Pupil imaging
    * not compatible with multi-band imaging

## Single-cam Imaging

In this mode, the beamsplitter is removed allowing 100% of the light to fall onto camera 1.

## Dual-cam Imaging

In this mode, a non-polarizing beamsplitter splits the light 50/50 between camera 1 and camera 2. 

## Multi-band Imaging (MBI)

In this mode, a stack of dichroics splits light into four fields on the detector, arranged into a row of three fields and a row with a single field. When not in use, a mirror replaces the dichroic stack.

To insert the MBI stack
```
vampires_mbi mbi
```
and to remove the MBI stack
```
vampires_mbi mirror
```

To tweak the angle of the MBI stack, which will deflect the field left/right on the detector, use
```
vampires_mbi wheel (status/home/goto/nudge/stop/reset)
```

### MBI Reduced

The reduced mode crops out the lone field to double the maximum achievable frame rate for the remaining three fields. Reduced mode is achieved by following the procedure above and additionally setting

```
vampires mode mbi-reduced
```

which will crop the cameras to the reduced field preset.

## 😎 Polarimetric Differential Imaging (PDI)

In this mode, a polarizing beamsplitter transmits horizontally polarized light to camera 1 and reflects vertically polarized light to camera 2. For fast exposure times (tint < 1 s), an FLC will modulate every exposure synchronously with the two cameras.

> 🤯 Automatic FLC usage (⛔️ THIS DOES NOT EXIST YET)
> 
> The acquisition timing controller automatically disables triggering of the FLC for long exposures. If you aren't sure if the FLC is in use, check the `U_FLCON` header.

## 🏳️‍🌈 Spectral Differential Imaging (SDI)

In this mode, the non-polarizing beamsplitter is combined with the differential spectral filters, either the H-alpha/Continuum pair or the SII/Continuum pair. The differential filters are swapped between consecutive image cubes to allow double-differential analysis.

## (🧪 Experimental) 🏳️‍🌈 Polarimetric-Spectral Differential Imaging (PSDI)

In this mode, a polarizing beamsplitter is combined with the differential spectral filters, in addition to the FLC for fast exposures.

## Sparse Aperture Masking (SAM)

In this mode, an aperture mask is placed in the pupil plane to measure interferometric visibilites.

## Coronagraphy

VAMPIRES has four classic Lyot coronagraphs comprising a focal plane mask and Lyot stop. The four masks are

| Name | IWA (mas) | Pupil Stop | 5σ contrast at 0.1" | 5σ contrast at 1" | Notes |
| - | - | - | - | - | - |
| CLC2 | 36 | LyotStop | | | |
| CLC3 | 55 | LyotStop | | | Recommended for PDI |
| CLC5 | 92 | LyotStop | | | Recommended for most observations |
| CLC7 | 129 | LyotStop | | | |

To insert a coronagraph use the `vampires_fieldstop` command

```
vampires_fieldstop clc3
```

### Fine adjustment to position

TODO
