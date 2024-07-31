The Boston Micromachine DM tmux also lives on `scexao5`, like the alignment cameras.

## Initial checks

Is there another instance running? 

> ` ps aux | grep bmc111 `

Is the DM controller showing up in the device tree?

> `ls -l /dev/ | grep bmc`

## Aligning the DM

In a scexao2 xterm window, get to the menu showing
- Move pickoff in: TBD which pickoff is this?
- Move pickoff out
- IRSPECTRO photometric mode: just re-image the fibre outputs (no dispersion)
- IRSPECTRO spectroscopic mode: put in prism and disperse

Select 'IRSPECTRO spectroscopic mode'. This change will be reflected in the status display, under 'IR bench photonics' > 'IR spectro mode' and 'IR spectro fiber'
- This moves the input fibre of the spectrograph to the GLINT V-groove

'IR bench photonics' > 'IR Spectro Col' refers to the collimating lens focus. This typically has to be changed after each camera change. To do so, in the scexao2 xterm window go to 'Manual Fibre Alignment'
- Amplitude: step size
- Focus in/out: small steps are recommended (<=0.1 mm)
- Move up/down/left/right: movements of V-groove on detector

'< Back >' will save new position as the default. 'IR Spectro Col' should then show 'GLINT V-groove.'

![Photometric mode, saturated](https://github.com/scexao-org/scexao-wiki/blob/main/images/photom_saturated.jpg){ width=3cm }

If you see something like the above on the detector, use an ND filter; this is photometric mode with saturated and unfocused blobs. To focus them, in scexao2 xterm window, do 'Manual Fibre Alignment' and 'Focus in/out' (note there is a bit of delay). You should eventually get something that looks like this:

![Photometric mode, nonsaturated](https://github.com/scexao-org/scexao-wiki/blob/main/images/photom_nonsaturated.jpg){ width=3cm }

Now, go 'IRSPECTRO spectroscopic mode'. You should see something like this:

![Photometric mode, nonsaturated](https://github.com/scexao-org/scexao-wiki/blob/main/images/dispersed.jpg){ width=3cm }

When done with testing, in scexao2 xterm window, it's recommended to select 'IRSPECTRO out'. Then, 'Move pickoff out'.

--------------------

Here is handy BM documentation: 
- [BM SDK](https://drive.google.com/file/d/1jWN1vs-syo4SM_P9ULmyWTnoW_qfC1BK/view?usp=drive_link)
- [BM SDK Python](https://drive.google.com/file/d/1VJfWVqTzb-u0dUPR1jNTpz3xFGaPxvAw/view?usp=drive_link)
- [BMC index page](https://drive.google.com/file/d/1uSXSkKnwEL9OBWyK1HrI6PWm2FNABqDu/view?usp=drive_link) (Need to open separately in a browser)
- [BMC page](https://drive.google.com/file/d/1fWl5NYDKBy3yo4QCmDSIpLJR27k7trH1/view?usp=drive_link) (Need to open separately in a browser)
