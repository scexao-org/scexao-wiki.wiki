# General software tools information

## What's a terminal?

Many things! It's the preferred way to talk to a _server_, ie a remote computer without a screen.

It's the _window_ on a computer desktop into which you type commands.

It's also the _program_ that's running inside that window; the program that will actually interpret the text you type and send with `Enter` and make it do something meaningful. This one is also called the _shell_ or the _prompt_ (cuz' it prompts you for commands).

There are different kind of shells, and you will often start a shell of a given type within another one.
Mainly, you'll encounter the:
- bash shell, used to talk to a Linux system -- it will accept commands to work on files (`cd`, `ls`, `find`, `mv`, `pwd`) and can start other programs.
- the python shell, which accepts any valid command in python such as `pi = 2 + 2` or `print('Swaggity.')`.
- Its big brother the Ipython shell, which does the same but looks nicer.


## Conventions

`$` at the beginning of a line represents the bash prompt.
`>>>` is a python or ipython prompt.

## Killing stuff.
<a name="sec_kill"></a>

Generally, `Ctrl+C` kills a program that is running in a terminal, releases the terminal, and presenting a bash prompt to you again.

Sometimes, you need be more agressive than that!
See below in [#jobs](#sec_jobs)

## tmux
<a name="sec_tmux"></a>

Tmux (terminal multiplexer) is a persistent, virtual terminal. That means it's stays there even if you quit your actual terminal to go do something else. Just like `screen`, but better.

Remember the `Ctrl+b`, that's the magic key that lets you talk to the tmux engine rather than the terminal inside of it.

#### Basic useful commands:

```bash
$> tmux new -s <session_name> # Creates a new session called session_name
$> tmux ls # List all tmux sessions on the machine
$> tmux a -t <session_name> # Attaches session <session_name> into your terminal
```

- `Ctrl+b, d` detaches a tmux session
- `Ctrl+b, s` lets you browse tmux sessions
- `Ctrl+b, |` splits current session in two *panes* side-by-side. You can split panes further. With panes, you can have many virtual terminals inside a single tmux session.
- `Ctrl+b, -` same, up and down.
- `Ctrl+b, arrows keys` lets you navigate between the panes in case the mouse doesn't do it.

More info: [tmux for dummies (youtube)](https://www.youtube.com/watch?v=Yl7NFenTgIo) [tmux cheat sheet](https://tmuxcheatsheet.com/).


## Jobs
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


## SSH, hosts, keys, and git.

### Hosts

You can use the `/etc/hosts` file to let your system know about IP aliases

e.g., mine and the scexao computers contain a number of lines (IP redacted) such as:
```bash
X.Y.Z.T sc6 scexao6 scexaoRTC scexaoPROC
```

Then, network related commands will resolve those names, and this enables e.g.
```bash
ping sc6
```
instead of 
```bash
ping X.Y.Z.T
```

### SSH

Furthermore, you can configure you `$HOME/.ssh/config` to know the appropriate logins and options for ssh. E.g.:
```bash
Host sc6
	Hostname X.Y.Z.T # Or just sc6, since it will resolve from /etc/hosts
	User scexao
```

Now, `ssh sc6` has become a shorthand for `ssh scexao@X.Y.Z.T`

You can also add options in `.ssh/config`:
```bash
ForwardX11     no
```
will always add `-X` by default to all your ssh connections.

**Passwordless**

You can configure and generate SSH keys and register them on the remote server. No more password prompts.

### SSH ForwardAgent

Now, the ssh config option `ForwardAgent yes` is particularly useful. You forward your identity *from* your laptop/host into your SSH session.
Basically, in your SSH session terminal, every *other* computer will behave as if you're your laptop, not the server.

This is useful to configure bounces. Assuming you've set passwordless login to hosts `A` and `B`. But A and B don't know each other yet.
```bash
# No ForwardAgent
laptop $> ssh A # passwordless
A $> ssh B # B doesn't know the keys from A. Password prompt
```
But with `ForwardAgent`:
```bash
# No ForwardAgent
laptop $> ssh A # passwordless
A $> ssh B # you're now using the keys from laptop to connect to B. B knows these keys. Passwordless.
```

**Very useful for github** for private repositories. Why? For 3rd party services, keys are meant to authenticate you as a __user__, not authenticate a __machine__.

Example:
Alice and Bob work on a SCExAO server, using a private github repo.
Alice does the initial clone on server `scexao`, using her agent.
```bash
alice_laptop $> ssh scexao
scexao $> git clone git@github.com/scexao-org/private-stuff # All good; this works because Alice has registered the SSH key from *her laptop* on her github account. Not the key from server scexao.
scexao $> cd private-stuff
scexao $> git pull # All good
```
Bob comes in to work on this. No ForwardAgent:
```bash
bob_laptop $> ssh scexao
scexao $> cd private-stuff
scexao $> git pull # Rejected: git looks at the SSH keys registered by everyone permitted with private-stuff. The server keys from scexao are not here.
```
With ForwardAgent
```bash
bob_laptop $> ssh scexao
scexao $> cd private-stuff
scexao $> git pull # Approved: Bob has his laptop's SSH keys linked into his github account AND Bob has permissions to this repository.
```


**CAVEAT**
Unexpected behavior sometimes happens, because you will *NOT* have your laptop's agent in VNC terminals. Nor in tmuxes.
So if you're expecting passwordless because it does passwordless *for you normally*, that may not be the case.

One way to check: don't forward your agent this one time:
```bash
alice_laptop $> ssh -oForwardAgent=no scexao
```
and now you can check the expected behavion in tmux/VNC sessions.