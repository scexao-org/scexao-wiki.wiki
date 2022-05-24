# Troubleshooting VAMPIRES

> The beast *can* be tamed <br/> - B. Norris

## `vControl` crashed / unresponsive / cameras not spinning / serial port issues

The following procedure will reset the cameras and the serial devices that seem most likely to cause hangups with `vControl`. You should not need to restart Matlab, but if you do first check if there are any running processes and kill them

```bash
lestat@sonne $ ps aux | grep matlab
lestat@sonne $ kill <the PID from the line above>
```

### 1. Power cycle cameras

From `scexao2`

```bash
scexao@scexao2 $ restartVampCameras
```

### 2. Reset USB locks

First, we need to remove the lock files for the devices so they can be reset.

> ⛔️ be diligent when issuing `rm` commands

From `sonne`

```bash
lestat@sonne $ rm -f /var/lock/LCK*usb*
```

then call

```bash
lestat@sonne $ usb_reset.sh
```

You may see some errors corresponding to individual devices, don't worry- this is what a successful output might look like

```
0000:00:1a.0tee: /sys/bus/pci/drivers/xhci_hcd/unbind: No such device
0000:00:1a.0tee: /sys/bus/pci/drivers/xhci_hcd/bind: No such device
0000:00:1d.0tee: /sys/bus/pci/drivers/xhci_hcd/unbind: No such device
0000:00:1d.0tee: /sys/bus/pci/drivers/xhci_hcd/bind: No such device
0000:08:00.00000:08:00.00000:0a:00.00000:0a:00.0
```

at this point, you should be able to restart `vControl` from the Matlab command window
