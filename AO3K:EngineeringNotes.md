# Engineering notes for AO3K

**Reminder: this page is public -- no IPs, no credentials**

### RTS repo:

See [RTS repo](https://www.github.com/scexao-org/ao3krts) repository, that is cloned under `/home/aorts/src/rts`.
This is configured as such in `.env`:
```bash
# RTS PACKAGE (g2if and consort)
export RTS_PACK_ROOT=${HOME}/src/rts
export PATH=${RTS_PACK_ROOT}/bin:${PATH}
```

More notes are available in [The rts_start.md](https://github.com/scexao-org/ao3krts/blob/main/bin/rts_start.md)


## Boot sequence

Run `cc-rightafterboot` (from computer_config repo / `${HOME}/computer_config`) immediately upon login and only once.

#### Reminder

- Customize post-boot sequence: `${HOME}/computer_config/bin/cc-rightafterboot-thiscomputer`
- Add more VNC desktops: `${HOME}/computer_config/bin/cc-vncspawn`
- Customize VNC desktop startups: `${HOME}/computer_config/bin/cc-vncpopulate-<X>`

If `cset set` yields any information, it has been run already.
If it has crashed / partially run / not sure, reboot and start over.


### (AO) Boot sequence - 2

Script `rts_start.sh`:
- Starts camera acquisition (can be achieved standalone with just `cam-iiwistart`)
- Starts DM write **on loopback (not real) hardware channel**
- Configures AO loops.
- Start RTS/OBCP net server.


Should be run only once after the rightafterboot.

A good idea if stuff starts going wrong is to patrol the various tmuxes and check stuff around the place is still running.



## AO.

See again:
[rts_start.md](https://github.com/scexao-org/ao3krts/blob/main/bin/rts_start.md)

#### DM units

1 DM unit = 10 V
1 TT unit = 1V
1 WTT unit = 1V

Best starting flat: -2 unit on all of BIM188.

Limits and safeties are:
- defined in `${HOME}/src/hardwaresecrets/interfaces/cw-nsl/dac40_safety.h`.
- recompile `cd ${HOME}/src/hardwaresecrets/interfaces/cw-nsl; ./install.sh`
- Re-run (tmux `fpdp_dm`). Dont forget to promote cset and RT priority.




#### Flattening

## Tools:

DM viewer:
```bash
dm_displouf 00 --bim
```

Camera viewer:
```
apapane.py # Is that gonna work.
```