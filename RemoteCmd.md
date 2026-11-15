# Remote Commands

Since version 1.26.12, ART can be controlled from the command line, from
scripts and from other programs, in two ways:

- **the running GUI**: `ART --cmd <command> [args]` sends the command to the
  running instance of ART, which executes it;
- **a headless server**: `ART-cli --server` keeps one image open with no GUI at
  all, and `ART-cli --cmd <command> [args]` sends it commands. This works in a
  terminal, over ssh, in a container or from a service.

In both cases the command is executed by the process that is already running,
and its result is printed by the `--cmd` process, which then exits. With the
GUI, remote commands allow to browse folders, manage the [session](Session),
rate and label files, open images, read and change their edit parameters, step
through the history, manage snapshots, measure a white balance and render
previews. The server offers the commands that work on an image. They are meant
for scripts and for the integration with external tools (DAM applications,
file managers, automation scripts, or an LLM agent through the
[MCP server](MCP) shipped in `tools/mcp` in the ART source tree, which can
drive either).

Running `ART --cmd help` or `ART-cli --cmd help` prints a summary of the
commands.

## Which commands are available

| command | GUI | server |
|---|:---:|:---:|
| [`open-dir`](#open-dir-dir), [`get-dir`](#get-dir), [`rank`](#rank-n-file), [`label`](#label-n-file), [`session`](#session-gui-only) | yes | no |
| [`open`](#open-file), [`get-files`](#get-files) | yes | yes (see the reference) |
| [`get-info`](#get-info), [`get-params`](#get-params), [`apply`](#apply---append-profile), [`preview`](#preview-outfile---scale-f---crop-xywh), [`get-spot-wb`](#get-spot-wb-x-y-w-h) | yes | yes |
| [history](#history) and [snapshot](#snapshots) commands | yes | yes |
| [`save`, `ping`, `quit`](#server-only-commands) | no | yes |

The server has no file browser, so the commands about the file browser,
ratings, colour labels and the session are not available there.

## Behaviour common to both

- the output of a command goes to standard output (one item per line), errors
  go to standard error in the form `ART: error: <message>`;
- the exit status is `0` on success and `1` on failure;
- everything after `--cmd` is the command and its arguments, so other options
  cannot be mixed in, and arguments that start with `--` are fine;
- relative file and folder names are resolved against the working directory of
  the process that runs `--cmd`, not that of the running instance. Files that a
  command writes (such as the one of `preview`) are written by the running
  instance;
- commands that act on an image (`apply`, `preview`, `get-params`, `get-info`,
  `get-spot-wb`, the history and snapshot commands) work on the editor tab that
  is currently visible (the GUI) or on the image opened last (the server);
- commands that need the image to be ready wait for it to be loaded and for the
  processing to be idle, for up to 60 seconds; after that they fail with
  `timeout waiting for the editor`.

## How it works

### The GUI

ART is a single-instance application: when you start it a second time, the new
process hands its command line to the first one over the D-Bus session bus and
exits. `ART --cmd` uses the same mechanism. Therefore:

- an instance of ART with its main window must already be running; `ART --cmd`
  never starts a GUI. If no instance is found, it prints

      ART: error: no running instance

  to standard error and exits with status 1.

#### Requirements on each platform

The client and the running instance must share the same session bus.

- **macOS** (verified). The ART.app launcher (`ART.app/Contents/MacOS/ART`)
  starts a private session bus, whose socket is `$TMPDIR/ART-$USER/dbus.sock`
  (`/tmp/ART-$USER/dbus.sock` if `TMPDIR` is not set). Always run
  `ART.app/Contents/MacOS/ART --cmd ...`, i.e. the launcher of the same
  application that is running: the raw binary inside the bundle does not
  set up the bus. `TMPDIR` has to be the same for the running instance and for
  the client: this matters in contexts with a minimal or sandboxed environment
  (e.g. programs started from a GUI, which often have no `TMPDIR` at all);
  set `TMPDIR` explicitly there to the value that the running ART was started
  with.
- **Linux** (not tested). The bundle does not ship a bus daemon: the
  commands use the desktop session bus, so `DBUS_SESSION_BUS_ADDRESS` must be
  set in the environment of the client (this is normally the case in a
  terminal of the desktop session, but not, for example, over ssh, from `sudo`,
  from some services or inside a sandbox).
- **Windows** (not tested). GLib starts a per-installation bus automatically
  through the bundled `gdbus.exe`. Use the `ART.exe` of the same installation
  that is running.


The commands do not work if ART was started with the `-N`, `-s` or `-gimp`
options, which disable the single-instance mechanism.

### The headless server

`ART-cli` can run as a long-lived process that keeps one image open, and other
`ART-cli` invocations send it commands:

    ART-cli --server &
    ART-cli --cmd open photo.arw
    ART-cli --cmd apply look.arp
    ART-cli --cmd get-spot-wb 1500 2000 20 20
    ART-cli --cmd preview /tmp/p.jpg --scale 0.25
    ART-cli --cmd snapshot-add before-crop
    ART-cli --cmd save
    ART-cli --cmd quit

The server and its clients talk through a Unix domain socket: there is no
D-Bus, no desktop session and no network connection involved. Because the
process stays alive, the image, its processing pipeline and its caches stay in
memory between commands, so repeated previews of the same image do not pay the
loading cost each time. The server mode is available on macOS and Linux (it has
been tested on macOS only); it is not available on Windows yet.

| command | |
|---|---|
| `ART-cli [--socket PATH] --server [-V]` | runs the server in the foreground and prints `ART-cli server listening on <socket>` when it is ready to receive commands. With `-V` it logs every command on standard error |
| `ART-cli [--socket PATH] --cmd COMMAND [ARGS...]` | sends one command and exits |

`ART-cli --cmd` does not load any configuration, so it starts immediately. If
no server is running, it prints `ART: error: no running server (...)` and
exits with status 1. The server runs in the foreground, so a launcher or a
service manager can supervise it; to run it in the background from a shell, use
`&`. `quit`, `Ctrl-C` (SIGINT) and SIGTERM stop it. Set `ART_GPU` in the
environment of the server to choose explicitly whether the GPU is used, as for
batch conversions.

The commands act on the *active image*, the one opened last. Some things work
differently from the GUI:

- **One image, one command at a time.** Commands from several clients are
  executed in the order in which they arrive; a long one (opening a large
  image, a big preview) makes the others wait.
- **Nothing is saved unless you ask.** The GUI saves the sidecar when an image
  is closed; the server never writes to disk by itself. Opening another image,
  `quit`, Ctrl-C and SIGTERM all drop the changes that were not saved with
  `save`. When the image is opened, the starting parameters are those of its
  sidecar (snapshots included) if there is one, otherwise the default profile
  set in the preferences.
- **`preview` is not an export.** It renders the image with the same pipeline
  as the preview in the editor, which can differ slightly from a conversion of
  the same profile (on one test raw the mean difference was about 4 levels out
  of 255). To get the exact output, use `ART-cli` in batch mode (`-c`) with the
  profile obtained with `get-params`, or the queue of the GUI.
- A profile applied with `apply` is not trimmed to the image: the GUI's crop
  tool corrects a crop that exceeds the image, the server does not.
- The server cannot export, and it does not read arbitrary files, apart from
  the image you open, its sidecar and the profiles you pass to `apply`.

#### The socket

The server listens on a Unix socket, chosen in this order:

1. `--socket PATH`, if given (clients need the same option);
2. the `ART_SERVER_SOCKET` environment variable, if set;
3. `server.sock` in a private directory: `$XDG_RUNTIME_DIR/ART` if
   `XDG_RUNTIME_DIR` is set (the usual case on Linux), otherwise
   `$TMPDIR/ART-$USER` (`/tmp/ART-$USER` if `TMPDIR` is not set; the usual case
   on macOS). The directory is created readable by you only; ART refuses to
   use one that is a symbolic link or belongs to someone else.

Socket paths are limited to about a hundred characters by the operating
system: if the default one is too long, use `--socket` or `ART_SERVER_SOCKET`.
Clients and server must agree on the path, so they must run with the same
`TMPDIR`/`XDG_RUNTIME_DIR`, or use one of the two options.

If a server is already listening on the socket, a second `--server` fails with
`a server is already running`. A socket left over by a server that was killed
is detected and replaced; the socket is removed when the server exits normally.

**Security.** The socket is readable and writable by you only, and connections
from other users are refused, so a server can only be used by the user who
started it. There is no other authentication: any program running as you can
drive the server, which includes opening files and saving sidecars. Do not
expose the socket to other users or machines (for example by forwarding it).

## Command reference

In the following, `FILE` and `DIR` can be absolute or relative paths, and the
examples use `ART --cmd`: with a [server](#the-headless-server), use
`ART-cli --cmd` instead. Commands that print nothing on success are marked as
such. Unless noted, the commands below are available both in the GUI and in the
server.

### File browser (GUI only)

#### `open-dir DIR`

Opens the folder `DIR` in the file browser and brings the main window to the
front. Prints nothing. Error: `not a directory: <path>`.

    ART --cmd open-dir ~/Pictures/2024-05-01

#### `get-dir`

Prints the folder currently selected in the file browser.

    $ ART --cmd get-dir
    /Users/me/Pictures/2024-05-01

#### `rank N FILE...`

Sets the star rating of one or more files; `N` is a number from 0 (no rating)
to 5. Prints nothing. Files that are not currently shown in the file browser
are updated too, through the thumbnail cache. Errors:
`usage: rank 0..5 FILE...`, `no such file: <path>`,
`cannot read the image: <path>`.

    ART --cmd rank 3 IMG_0001.CR3 IMG_0002.CR3

#### `label N FILE...`

Sets the color label of one or more files; `N` is a number from 0 to 5:
0 none, 1 red, 2 yellow, 3 green, 4 blue, 5 purple. Same behaviour and errors
as `rank` (with `label` in the usage message).

    ART --cmd label 1 IMG_0001.CR3

If ART is configured to keep ratings and labels in the sidecar files
(the thumbnail rating mode in the preferences), the sidecar is updated.

### Session (GUI only)

The `session` command manipulates the [session](Session) of the running
GUI. The operation is the first argument:

| command | effect |
|---|---|
| `session add FILE...` | add the files to the session |
| `session remove FILE...` | remove the files from the session |
| `session clear` | empty the session |
| `session load [FILE]` | replace the session with the one saved in `FILE`; without argument, load the last session |
| `session save FILE` | save the session to `FILE` (one file name per line) |
| `session show` | switch the file browser to the session view |
| `session open FILE...` | add the files to the session, show the session and open the first file in the editor |

The `--show` option can be added to any operation (e.g.
`session --show add FILE...`) to also switch the file browser to the session
view after the operation. All the operations print nothing on success.
`session open` waits (up to 60 seconds) until the file is loaded in the
editor; on failure it reports `timeout while opening the file`. Other errors:
`usage: session add|remove|clear|load|save|open|show ...`,
`usage: session save FILE`, `usage: session open FILE...`,
`unknown session operation: <op>`.

    ART --cmd session add *.CR3
    ART --cmd session open IMG_0001.CR3

### Editor

#### `open FILE`

Opens `FILE` in the editor (showing its folder in the file browser) and waits
until it has been loaded. Prints nothing. With a server, `FILE` becomes the
active image, replacing the previous one (unsaved changes to it are dropped). Errors: `usage: open FILE`,
`no such file: <path>`, `timeout while opening the file`.

#### `get-files`

Prints the full path of each file open in the editor, one per line, the visible
one first. Prints nothing if no image is open. A server has only one image, the
active one.

    $ ART --cmd get-files
    /Users/me/Pictures/2024-05-01/IMG_0001.CR3

#### `get-info`

Prints information about the image shown in the editor, as `key: value` lines:

    $ ART --cmd get-info
    file: /Users/me/Pictures/2024-05-01/IMG_0001.CR3
    is_raw: true
    source_width: 6240
    source_height: 4160
    full_width: 6240
    full_height: 4160
    make: Canon
    model: Canon EOS R6
    lens: RF24-105mm F4 L IS USM
    iso: 400
    f_number: 5.6
    focal_length_mm: 50
    shutter_s: 0.004
    exposure_compensation: 0
    orientation: Horizontal (normal)

(The values above are only an example; the camera-related lines are printed
only if the image has metadata.) `full_width` and `full_height` are the size of the full image as seen by the processing pipeline, and are the coordinate space for the
`--crop` option of `preview`. Error: `no image is open in the editor`.

#### `get-params`

Prints the current processing parameters of the visible image, in the text
format of the `.arp` profiles (see below).

    ART --cmd get-params > current.arp

#### `apply [--append] PROFILE`

Applies the (partial) profile file `PROFILE` to the image in the editor, in the
same way as when a profile is chosen in the profile panel. The change is
recorded in the history of the image, with the name of the file as description
(followed by `+` with `--append`). Prints nothing.

`PROFILE` is an `.arp` file. It can be partial: *only the groups and keys it
contains are changed*, everything else is left as it is. For example, this file
sets the exposure compensation and turns on the saturation tool:

    [Exposure]
    Compensation=0.5

    [Saturation]
    Enabled=true
    Saturation=20

Note that, apart from `[Exposure]` and `[White Balance]`, every tool is
disabled by default, so you normally need to write `Enabled=true` for the tool
you want to take effect. Omit the `[Version]` group in hand-written files. To
get a template, use `get-params` or save a profile from ART.

Without `--append`, the settings of a tool in the file replace those of the
image. With `--append`, the region lists of the local-editing tools (Local
Contrast, TextureBoost, Smoothing, Color Correction) are merged with the
existing ones instead of replacing them (this is the same as the "append mode"
of the profile panel); all the other settings are replaced as usual.

Errors: `usage: apply [--append] PROFILE`, `no such profile: <path>`,
`no image is open in the editor`, `cannot load the profile: <path>`,
`cannot apply the profile`, `timeout waiting for the editor`.

    ART --cmd apply ~/profiles/warm.arp

#### `get-spot-wb X Y W H`

Measures the white balance that makes a rectangle of the image in the editor
neutral (for instance a grey card), and prints it as `key: value` lines: the
temperature and tint (the `Temperature` and `Green` keys of the
`[White Balance]` group of the profile) and the equivalent multipliers of the
red, green and blue channels, relative to green. The rectangle has its top-left
corner at `(X, Y)` and size `W` by `H`, in pixels of the full-size image (see
`full_width`/`full_height` in `get-info`); `X,Y,W,H` as a single argument is
accepted as well. The image is not changed.

    $ ART --cmd get-spot-wb 1500 2000 20 20
    temperature: 3735.61
    tint: 1.02108
    red_multiplier: 1.67118
    green_multiplier: 1
    blue_multiplier: 0.524421

To use the result, apply a profile with `[White Balance]`, `Setting=CustomTemp`
and the temperature and tint (`Green`) that were printed. The measurement is
the one of the white balance spot tool, on a rectangle instead of a square.
The rectangle must be inside the image and contain at most 1,000,000 pixels.
Errors: `usage: get-spot-wb X Y W H`, `the rectangle must not be empty`,
`the rectangle is too large (at most 1000000 pixels)`,
`rectangle out of bounds (full image is <W>x<H>)`,
`no image is open in the editor`, `timeout waiting for the editor`.

#### `preview OUTFILE [--scale F] [--crop X,Y,W,H]`

Renders the current edit of the image in the editor (including any change
made with `apply` or in the GUI) and saves it to `OUTFILE`. The format is
chosen from the extension: `.jpg` or `.jpeg` give a JPEG, anything else gives a
PNG.

- `--crop X,Y,W,H` renders only a region, with the top-left corner at
  `(X, Y)` and size `W` by `H`, in pixels of the full-size image (see
  `full_width`/`full_height` in `get-info`). The region must lie inside the
  image, otherwise the command fails with
  `crop out of bounds (full image is <W>x<H>)`.
- `--scale F` is a scale factor (a positive number, default 1): `0.25` gives
  an image a quarter of the linear size, `1` the full resolution.

On success it prints the output path and the size in pixels:

    $ ART --cmd preview /tmp/p.jpg --scale 0.25
    /tmp/p.jpg (1560x1040)

The image is a rendering in 8 bit of the current edit, produced like the
editor preview (not a full export). Other errors:
`usage: preview OUTFILE [--scale F] [--crop X,Y,W,H]`,
`invalid --scale: <value>`, `invalid --crop (expected X,Y,W,H): <value>`,
`timeout while rendering the preview`, or the error message of the image
writer.

### History

#### `get-history`

Lists the history entries of the image in the editor, oldest first, as
tab-separated lines: index, `*` if the entry is the selected one (`-`
otherwise), description, and value.

    $ ART --cmd get-history
    0	-	Initial	
    1	-	Exposure	Compensation 0.5
    2	*	Saturation	20

(Example only: the descriptions are those shown in the History panel.)

#### `undo [N]`, `redo [N]`

Select the history entry N steps (default 1) before or after the selected
one. They print the new state, e.g. `history: entry 1 of 2 (Exposure) selected`.
Errors: `nothing to undo`, `nothing to redo`, `usage: undo [N]` (N must be a
positive integer).

When a snapshot is active, no history entry is selected (the state is shown
as `history: 3 entries, none selected; active snapshot: <name>`). In that
case `undo` behaves like the Undo button of the History panel and starts
from the latest entry, while `redo` fails with `no history entry is selected
(a snapshot is active): use history-goto`.

#### `history-goto INDEX`

Selects the history entry with the given index (see `get-history`). Prints the
new state as `undo` does. Error: `no such history entry (valid: 0..<last>)`.

### Snapshots

#### `get-snapshots`

Lists the snapshots of the image, one per line, as `*` (the active one) or `-`
followed by a tab and the name.

    $ ART --cmd get-snapshots
    -	Snapshot 1
    *	before crop

#### `snapshot-add [NAME]`

Creates a snapshot named `NAME` and prints the name. If no name is given, the
first unused `Snapshot N` is used. The snapshot captures the *current* state of
the edit, which is not necessarily the history row that is selected in the
History panel. The error message comes from the program (for instance when the
name is already in use).

#### `snapshot-overwrite NAME`

Replaces the content of the snapshot `NAME` with the current state of the edit.

#### `snapshot-activate NAME`

Makes the snapshot `NAME` the current state. Error:
`no snapshot named "<NAME>"`.

#### `snapshot-remove NAME`

Deletes the snapshot `NAME`.

All the snapshot commands (apart from `snapshot-add`) print nothing on
success. They all need an image in the editor: `no image is open in the editor`.

### Server only commands

#### `save`

Writes the current parameters and the snapshots of the active image to its
sidecar (`FILE.arp`, replacing it) and prints the path of the sidecar. This is
the only command that writes to disk: see [above](#the-headless-server).

#### `ping`

Prints `pong`: checks that the server is running and answers.

#### `quit`

Stops the server.

## Scripting

### The ART_CMD_MARK variable

Programs that parse the output can set `ART_CMD_MARK=1` in the environment of
`ART --cmd`: every line the command prints on standard output is then prefixed
with the character `\x01` (control-A), so that it can be told apart from other
messages that the client process may print (for example the harmless GTK
warnings on startup on macOS).

    ART_CMD_MARK=1 ART --cmd get-info | grep -a $'^\x01' | tr -d '\001'

### Examples

Rate and label files from a script, e.g. mark as 5 stars the files listed
in a text file:

    xargs -d '\n' ART --cmd rank 5 < picks.txt

(`xargs -d` is a GNU extension; on macOS use `tr '\n' '\0' < picks.txt |
xargs -0 ART --cmd rank 5`.)

Apply a profile to an image and render a preview:

    ART --cmd open IMG_0001.CR3 &&
    ART --cmd apply ~/profiles/warm.arp &&
    ART --cmd preview /tmp/preview.jpg --scale 0.5

Check the result of an edit, and go back if you do not like it:

    ART --cmd snapshot-add before
    ART --cmd apply --append masks.arp
    ART --cmd preview /tmp/after.png --crop 1000,500,800,600
    ART --cmd snapshot-activate before

Integration with a DAM tool (an alternative to the `-So` and `-Sa` options, see
[Session mode](Session)): make the tool run these commands when the user selects
some images (`"$@"` are the file names):

    ART --cmd session add "$@"        # like: ART -Sa files...
    ART --cmd session open "$@"       # like: ART -So files...

Since `ART --cmd` does not start ART, a tool that wants to cope with ART not
being running can fall back to starting it itself:

    ART --cmd session open "$@" 2>/dev/null || ART "$1"

## From C and Python: libART

The commands of the [server](#the-headless-server) can also be run without
starting `ART-cli` for each of them, through **libART**, a C library (in
`src/libart` in the ART source tree, and installed in the `libART` folder of
the packages, with its header `ART.h`, a `pkg-config` file and its
documentation) that is easy to bind to other languages. An engine created with
it either talks to a running `ART-cli --server`, or, with the *in-process*
backend, hosts the server inside the calling process, so that no socket and no
other process are needed (for example in a sandboxed application). The commands,
their arguments and their output are those described on this page; what the
commands print goes to callbacks (or to a collected result), and the return code
is 0 on success, 1 if the command failed, and another value for a failure of the
library itself (no server, connection lost, timeout, ...).

In C:

    #include <ART.h>
    ART_engine *e = ART_engine_create(NULL);      /* the default server socket */
    const char *open[] = {"open", "photo.arw", NULL};
    const char *spot[] = {"get-spot-wb", "1500", "2000", "20", "20", NULL};
    ART_exec_cmd(e, open);
    ART_exec_cmd(e, spot);                        /* prints on stdout */
    ART_engine_destroy(e);

compiled with `cc prog.c $(pkg-config --cflags --libs ART)` (with
`PKG_CONFIG_PATH` set to the `libART/lib/pkgconfig` folder). In Python (a ctypes
module is provided):

    from artlib import Engine
    with Engine() as art:
        art.run("open", "photo.arw", check=True)
        print(art.run("get-spot-wb", 1500, 2000, 20, 20).out)

For the in-process backend, give the directory of ART's data files (the
`Resources` folder of the macOS application, for instance):
`Engine(inprocess=True, data_dir="...")` in Python, or
`ART_options_set_inprocess(opts, data_dir, NULL, NULL)` in C.

## Troubleshooting

- **`ART: error: no running instance`**: ART is not running, or the client does
  not see the same session bus. Start ART first. On macOS use the launcher
  `ART.app/Contents/MacOS/ART` of the running application and make sure that
  `TMPDIR` is the same for both (check that `$TMPDIR/ART-$USER/dbus.sock`
  exists). On Linux check that `DBUS_SESSION_BUS_ADDRESS` is set. On Windows use
  the `ART.exe` of the running installation. Also remember that instances
  started with `-N`, `-s` or `-gimp` cannot receive commands.
- **`ART: error: no running server (...)`**: start the server first, and check
  that the client uses the same socket (same `--socket`, `ART_SERVER_SOCKET`,
  `TMPDIR` or `XDG_RUNTIME_DIR`). The text in parentheses says why the
  connection failed (`No such file or directory`: no socket; `Connection
  refused`: a stale socket).
- **`ART: error: a server is already running on ...`**: there is a server on
  that socket; use `--socket` for a second one.
- **`socket path too long`**: choose a shorter one with `--socket`.
- **`no image is open in the editor`**: open an image first, with `open` (in the
  GUI, you can also open it yourself).
- **`timeout waiting for the editor`**: the image did not finish loading or
  processing within 60 seconds.
- **`no such file: ...`**: relative names are resolved against the working
  directory of the command, not that of ART.
- **`unknown command: ...`**: check the spelling with `ART --cmd help`. The
  server only has a subset of the commands of the GUI.
- **A change is made on the wrong image**: commands act on the visible editor
  tab; use `get-files` to see which images are open.
- Extra lines such as `objc: Class GdkQuartzView is implemented in both ...`
  on macOS are harmless warnings; use `ART_CMD_MARK=1` to filter them.
