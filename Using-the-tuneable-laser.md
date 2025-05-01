### To use the tuneable laser source do the following:

1. Put the tuneable laser source in using a scexao2 terminal:

```
src_select tfs
```

2. Open VNC sc2:5

3. In the VNC for charis:
```
charis laser enable
```
```
charis laser power=100
```

3. Open the remote desktop (not VNC) 1XX.XX.XXX.XX6 and enter the username and password (ask if not already noted).

4. In the control panel, set the wavelength. To see light, you will likely require the ND filters to be out.

Note:
* Flux will vary with wavelength
* Min = 1000nm, Max = 2400nm, stepsize = 0.01nm

### When finished using the tuneable laser:
1. Return the ND filters to default position.

```
src_flux default
```

2. In the charis VNC:

```
charis laser power=0
```

```
charis laser disable
```

3. Put the supercontinuum source back in position

```
src_select sks
```

4. If you do not see light, it will need to be homed.


