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