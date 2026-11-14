# Remote Commands

Since version 1.26.12,
ART can be controlled from the command line while it is running, with

    ART --cmd <command> [args]

The command is sent to the running instance, executed there, and its result is
printed by the `ART --cmd` process, which then exits. Remote commands allow to
browse folders, manage the [session](Session), rate and label files, open
images, read and change their edit parameters, step through the history,
manage snapshots and render previews. They are meant for scripts and for the
integration with external tools (DAM applications, file managers, automation
scripts, or an LLM agent through the MCP server shipped in `tools/mcp` in the
ART source tree).

Running `ART --cmd help` prints a summary of the commands.

## How it works

ART is a single-instance application: when you start it a second time, the new
process hands its command line to the first one over the D-Bus session bus and
exits. Remote commands use the same mechanism. Therefore:

- an instance of ART with its main window must already be running; `ART --cmd`
  never starts a GUI. If no instance is found, it prints

      ART: error: no running instance

  to standard error and exits with status 1;
- the output of a command goes to standard output (one item per line), errors
  go to standard error in the form `ART: error: <message>`;
- the exit status is `0` on success and `1` on failure;
- everything after `--cmd` is the command and its arguments, so other ART
  options cannot be mixed in;
- relative file and folder names are resolved against the working directory of
  the process that runs `ART --cmd`, not that of the running instance;
- commands that act on an image in the editor (`apply`, `preview`, `get-params`,
  `get-info`, the history and snapshot commands) work on the editor tab that is
  currently visible;
- commands that need the image to be ready wait for it to be loaded and for the
  processing to be idle, for up to 60 seconds; after that they fail with
  `timeout waiting for the editor`.

### Requirements on each platform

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

## Command reference

In the following, `FILE` and `DIR` can be absolute or relative paths.
Commands that print nothing on success are marked as such.

### File browser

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

### Session

The `session` command manipulates the [session](Session) of the running
instance. The operation is the first argument:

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
until it has been loaded. Prints nothing. Errors: `usage: open FILE`,
`no such file: <path>`, `timeout while opening the file`.

#### `get-files`

Prints the full path of each file open in the editor, one per line. Prints
nothing if no image is open.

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

## Troubleshooting

- **`ART: error: no running instance`**: ART is not running, or the client does
  not see the same session bus. Start ART first. On macOS use the launcher
  `ART.app/Contents/MacOS/ART` of the running application and make sure that
  `TMPDIR` is the same for both (check that `$TMPDIR/ART-$USER/dbus.sock`
  exists). On Linux check that `DBUS_SESSION_BUS_ADDRESS` is set. On Windows use
  the `ART.exe` of the running installation. Also remember that instances
  started with `-N`, `-s` or `-gimp` cannot receive commands.
- **`no image is open in the editor`**: open an image first, with `open` or from
  the GUI.
- **`timeout waiting for the editor`**: the image did not finish loading or
  processing within 60 seconds.
- **`no such file: ...`**: relative names are resolved against the working
  directory of the command, not that of ART.
- **`unknown command: ...`**: check the spelling with `ART --cmd help`.
- **A change is made on the wrong image**: commands act on the visible editor
  tab; use `get-files` to see which images are open.
- Extra lines such as `objc: Class GdkQuartzView is implemented in both ...`
  on macOS are harmless warnings; use `ART_CMD_MARK=1` to filter them.
