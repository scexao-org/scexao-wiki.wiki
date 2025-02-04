To log a stream, the logging process must be started on the same computer where the stream (`sname`) lives. For GLINT, the relevant streams are all on `scexao5`, but `scexao6` may need to be logged for lab testing.

Streams on `sc5`:
* `apapane`: science detector/GLINT WFS
* `palila`: PSF
* `dmptt`: GLINT DM

Streams on `sc6`:
* `apapane`: science detector/GLINT WFS
* `palila`: PSF
* SCExAO DM
* pWFS

See this [wiki](https://github.com/milk-org/milk/wiki/user-stream.md) for more information on the Multi-purpose Imaging Libraries toolKit (MILK). Below is a summary of functions necessary for logging GLINT data.

```
------------------------------------------------------------------------
 milk-streamFITSlog : log stream to disk as FITS files  
 /usr/local/milk/bin/milk-streamFITSlog
------------------------------------------------------------------------


Log stream to disk as FITS cubes.

Logging processes are running in tmux session milkFITSlogger.
User can connect to tmux session to control logging processes.

List of actions:
	pstart  start log process
	rstop   stop log RUN process
	rstart  start log RUN process
	kill    kill log process and tmux
	on      set logging ON
	off     set logging OFF
	offc    set logging OFF after cube complete
	set     set parameters, no other action

Logs stream to filesystem as FITS cubes.

====== EXAMPLE USE ============

To start logging process for stream sname, 1000-deep cubes :

$> milk-streamFITSlog -d "/mnt/log" -z 1000 sname pstart
$> milk-streamFITSlog sname on


Files will appear in: /mnt/log/YYYYMMDD/sname
where TTTMMDD is the current UT day (20250204) and sname is the stream name.

$> milk-streamFITSlog -D "/mnt/log/ustom" -z 1000  sname pstart
Files will appear in: /mnt/log/custom

Turn logging on :
$> milk-streamFITSlog im on

Turn logging on, save 100 cubes :
$> milk-streamFITSlog -c 100 im on

Turn logging on, save 100 frames into 2 cubes of 50 frames :
$> milk-streamFITSlog -z 50 -c 2 im on

Turn logging off:
$> milk-streamFITSlog im off

Turn logging off, but complete last cube:
$> milk-streamFITSlog im offc

LOW-LEVEL CONTROL FROM TUI :
$> FPS_FILTSTRING_NAME="streamFITSlog" milk-fpsCTRL

NOTES:
- All paths relative to directory /milk/shm/FITSlogger
- The cube size (-z) can only be decreased after the pstart step



 USAGE:
     milk-streamFITSlog [OPTION(S)]  stream action
     option(s): [-h][-hs][-chkp][-d][-D][-z][-n][-c][-t][-r][-rtp][-wrtp][-cset]

 ARGUMENTS:
  stream [string]
     stream name
  action [string]
     action

 OPTIONS:
 -h, --help 
     print help and exit
 -hs, --helpshort 
     print 1-line help and exit
 -chkp, --check-prerequ 
     check all prerequisites and exit
 -d, --logdir directory[string]
     construct logging directory from root, date and stream
 -D, --logdir directory[string]
     full logging directory
 -z, --cubesize csize[int]
     max cube size (default 30000)
 -n, --nbframe nbframe[int]
     max number of frames to log (default 100000000)
 -c, --nbcube nbcube[int]
     max number of cubes to log (default 1000000)
 -t, --cubetimeout cubetimeout[float]
     timeout to end cube. must include dec point [s]
 -r, --resetsettings 
     reset to default settings, otherwise keep from previous call
 -rtp, --realtimeprio realtimeprio[int]
     real-time priority (default 20))
 -wrtp, --writerrealtimeprio writerrealtimeprio[int]
     writer real-time priority (default 30))
 -cset, --CPUset cset[string]
     CPU set (default system))
```



## Set up and configure a logging process

Directory for `scexao5`: `/mnt/stash/[...]`

Directory for `scexao6`: `/mnt/userdata/[...]`

To initialise a process:

```
milk-streamFITSlog -d [directory] sname pstart
```

This will add `./[yyyymmdd]/sname/` to the defined directory. 

Running `pstart` again will not change the logging parameters. Instead, use `set`. For example:

```
milk-streamFITSlog -z 100 sname set
```

## milk-fpsCTRL GUI

Rather than controlling the logger from the terminal line, it can alternatively be done using the GUI. In any directory, run:

```
milk-fpsCTRL
```

Logging process names will appear as `streamFITSlog-sname`, along with any AO loop processes. Note that `scexao5` often has no other processes running, but `scexao6` will have many as this is where the main SCExAO AO loop is run.

Use the arrow keys to navigate in the GUI, and hit `x` to exit back to terminal.

Logger parameters can also be set using the GUI. To do so:
1. Have the parameter highlighted.
2. Hit `Enter`.
3. Type what you wish the parameter to be changed to.
4. Hit `Enter` again.


## Saving data

To save data, it is important to check that the defined directory is being updated with new files. There should be `.fits` and `.txt` files with the filename `sname_hh:mm:ss`.

To begin saving, navigate to `sname -> saveON` and hit `spacebar`. This will continue to save data until `maxframecnt` is reached, or if a specific number of frames and cubes were specified, until they have been filled. 

If you wish to stop the data logging, hit `spacebar` again. This will save the last file even if the specified number of frames have not been filled, unless `lastcubeON` is `ON`.  













