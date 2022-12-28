# General software tools information

`$` at the beginning of a line represents the bash prompt.
`>>>` is a python or ipython prompt.

## Killing stuff.
<a name="sec_kill"></a>

Generally, `Ctrl+C` kills a program that is running in a terminal, releases the terminal, and presenting a bash prompt to you again.

Sometimes, you need be more agressive than that!
See below in [#jobs](#sec_jobs)

## tmux
<a name="sec_tmux"></a>

## Jobs.
<a name="sec_jobs"></a>

Jobs are background tasks that run in any terminal. A terminal has 1 foreground task but can have many background tasks running.

Basic example: you may start `chuckcam` in attached mode.
```bash
$ chuckcam
pygame 2.0.1 (SDL 2.0.14, Python 3.7.3)
etc etc...
```
In that case, you can't use this terminal anymore.

But... you can do the same in detached mode by adding an ampersand `&`:
```bash
$ chuckcam &
pygame 2.0.1 (SDL 2.0.14, Python 3.7.3)
etc etc...
```
Now if you press `Enter`, you see that beneath all the text, you still have a working bash prompt.

The `jobs` command will show all detached (background) jobs in the terminal:
```bash
$ jobs
[1]+  Running                 chuckcam &
```

The commands `fg` and `bg` let you manipulate these background jobs. They take the `<job number>` as given by the jobs command (but which is optional if you only have one).

**Attaching**
In the above, running `fg` or `fg 1` *attaches* chuckcam back to the terminal. I don't have my bash prompt anymore.
**Detaching**
Pressing `Ctrl+z` *detaches* the currently attached job. It is now in the background, and the bash prompt is back.
*BUT* it also stops it by default. The `bg` commands puts the last detached process (or a given job number) back into running state.

Example:
```bash
$ chuckcam
pygame 2.0.1 (SDL 2.0.14, Python 3.7.3)
etc etc...
# Oh noooo I forgot the "&" ! I was planning to re-use this terminal!

# Press Ctrl+z
^Z
[1]+  Stopped                 chuckcam
$  # Hey we have a prompt again but the display froze!

$ jobs # FYI
[1]+  Stopped                 chuckcam
$ bg # Resume execution of my background job.
[1]+ chuckcam &
$ jobs # FYI again
[1]+  Running                 chuckcam &
```
And now this is equivalent to if I had not forgotten the `&` in the first place!