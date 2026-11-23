*(This is currently available only on a development version of ART)*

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

The output of every command is **one line of JSON**, which makes the commands
easy to use from scripts (see [Output format](#output-format)). Running
`ART --cmd help` or `ART-cli --cmd help` prints a summary of the commands.

## Which commands are available

| command | GUI | server |
|---|:---:|:---:|
| [`open-dir`](#open-dir-dir), [`get-dir`](#get-dir), [`rank`](#rank-n-file), [`label`](#label-n-file), [`session`](#session-gui-only) | yes | no |
| [`open`](#open-file), [`get-files`](#get-files) | yes | yes (see the reference) |
| [`get-info`](#get-info), [`get-metadata`](#get-metadata---makernotes----no-makernotes), [`get-params`](#get-params), [`apply`](#apply---append---merge-key-profile-apply-neutral-apply-default), [`preview`](#preview-outfile---scale-f---crop-xywh), [`get-spot-wb`](#get-spot-wb-x-y-w-h) | yes | yes |
| [`get-clut-params`](#get-clut-params-file), [`thumbnail`](#thumbnail-infile-outfile-size---no-profile), [`get-version`](#get-version), [`get-config`](#get-config) (need no image) | yes | yes |
| [`export`](#export-outfile-options) | yes (queues the image) | yes (writes the file) |
| [history](#history) and [snapshot](#snapshots) commands | yes | yes |
| [`save`, `ping`, `quit`](#server-only-commands) | no | yes |

The server has no file browser, so the commands about the file browser,
ratings, colour labels and the session are not available there.

## Behaviour common to both

- the standard output of a command is one line of JSON and nothing else, the
  [reply](#output-format) of the command; a failed command also prints
  `ART: error: <message>` on standard error;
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
  never starts a GUI. If no instance is found, it prints the failure reply
  `{"ok":false,"error":"no running instance"}` on standard output and
  `ART: error: no running instance` on standard error, and exits with status 1.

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
loading cost each time. Only what a change affects is
recomputed: after an `apply` the raw is not decoded again, and the pipeline
resumes from the first tool whose settings changed (see
[`preview`](#preview-outfile---scale-f---crop-xywh)). The server mode is available on macOS and Linux (it has
been tested on macOS only); it is not available on Windows yet.

| command | |
|---|---|
| `ART-cli [--socket PATH] --server [-V]` | runs the server in the foreground and prints `ART-cli server listening on <socket>` when it is ready to receive commands. With `-V` it logs every command on standard error |
| `ART-cli [--socket PATH] --cmd COMMAND [ARGS...]` | sends one command and exits |

`ART-cli --cmd` does not load any configuration, so it starts immediately. If
no server is running, it prints the failure reply (`{"ok":false,"error":"no
running server (...)"}`) and `ART: error: no running server (...)` on standard
error, and exits with status 1. The server runs in the foreground, so a launcher or a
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
  of 255). To get the exact output, use [`export`](#export-outfile-options).
- A profile applied with `apply` is not trimmed to the image: the GUI's crop
  tool corrects a crop that exceeds the image, the server does not.
- The server does not read arbitrary files, apart from the image you open, its
  sidecar and the profiles you pass to `apply`; the only files it writes are
  those of `preview`, `export` and `save`.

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

## Output format

The standard output of `ART --cmd` and `ART-cli --cmd` consists of exactly one
line of JSON, the reply of the command, and of nothing else (no start-up
messages and no diagnostics: the client does not load the configuration):

    {"ok":true}                        success, nothing to return
    {"ok":true,"result":<value>}       success
    {"ok":false,"error":"message"}     failure

A failed command also prints `ART: error: <message>` on standard error (which is
free for messages meant for people) and exits with status 1; so does a failure
of the client itself, such as `no running server (...)`. The only exception is
`--cmd help`, which prints the help text. Strings are UTF-8, and `null` stands
for a missing value. For example:

    $ ART-cli --cmd get-spot-wb 1500 2000 20 20
    {"ok":true,"result":{"temperature":3735.6147766113281,"tint":1.0210771229425262,"red_multiplier":1.6711792696011167,"green_multiplier":1,"blue_multiplier":0.524420945538329}}
    $ ART-cli --cmd get-info | jq .result.full_width
    6240
    $ ART-cli --cmd preview /tmp/p.jpg --scale 0.25 | jq -r .result.file
    /tmp/p.jpg

The result of each command is described in the reference below.

## Command reference

In the following, `FILE` and `DIR` can be absolute or relative paths, and the
examples use `ART --cmd`: with a [server](#the-headless-server), use
`ART-cli --cmd` instead. The *result* of a command is the `result` member of
its [reply](#output-format); commands that return nothing reply `{"ok":true}`.
Unless noted, the commands below are available both in the GUI and in the
server.

### File browser (GUI only)

#### `open-dir DIR`

Opens the folder `DIR` in the file browser and brings the main window to the
front. No result. Error: `not a directory: <path>`.

    ART --cmd open-dir ~/Pictures/2024-05-01

#### `get-dir`

Returns the folder currently selected in the file browser, as
`{"directory": ...}`.

    $ ART --cmd get-dir
    {"ok":true,"result":{"directory":"/Users/me/Pictures/2024-05-01"}}

#### `rank N FILE...`

Sets the star rating of one or more files; `N` is a number from 0 (no rating)
to 5. No result. Files that are not currently shown in the file browser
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
view after the operation. All the operations return no result.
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
until it has been loaded. No result. With a server, `FILE` becomes the
active image, replacing the previous one (unsaved changes to it are dropped). Errors: `usage: open FILE`,
`no such file: <path>`, `timeout while opening the file`.

#### `get-files`

Returns the full path of each file open in the editor, as an array, the visible
one first; the array is empty if no image is open. A server has only one image,
the active one.

    $ ART --cmd get-files
    {"ok":true,"result":["/Users/me/Pictures/2024-05-01/IMG_0001.CR3"]}

#### `get-info`

Returns information about the image shown in the editor, as an object:

    $ ART --cmd get-info
    {"ok":true,"result":{"file":"/Users/me/Pictures/2024-05-01/IMG_0001.CR3","is_raw":true,"source_width":6240,"source_height":4160,"full_width":6240,"full_height":4160,"make":"Canon","model":"Canon EOS R6","lens":"RF24-105mm F4 L IS USM","iso":400,"f_number":5.6,"focal_length_mm":50,"shutter_s":0.004,"exposure_compensation":0,"orientation":"Horizontal (normal)"}}

(The values above are only an example; the camera-related members are present
only if the image has metadata.) `is_raw` is a boolean, the sizes, `iso`,
`f_number`, `focal_length_mm`, `shutter_s` and `exposure_compensation` are
numbers, the others strings. `full_width` and `full_height` are the size of the
full image as seen by the processing pipeline, and are the coordinate space for
the `--crop` option of `preview`. Error: `no image is open in the editor`.

#### `get-metadata [--makernotes | --no-makernotes] [--edits | --no-edits]`

Returns the metadata of the image in the editor as one flat object, like the
metadata panel shows it. The keys are tag names:

- `Exif.<Group>.<Tag>`: the tags read by exiv2, with the basic tags filled in
  and, unless `--no-edits` is given, the changes made by the current parameters
  (the metadata edits of the image's `.arp`: the Exif edits, and the PPI of the
  Resize tool when it is copied to the Exif data) applied. **Values keep their type**: integer
  types are integers, rationals and floating point values are numbers (`null`
  if a rational has a zero denominator; `16/1` is printed as `16`), text is a
  string, a tag with several values is an array, and an "undefined" value is a
  string if it is printable text (`"0232"`) and an array of bytes otherwise.
  Binary blobs (non-text values of 256 bytes or more) are left out;
- `ExifTool.MakerNotes.<Name>`: the maker notes read by ExifTool, **always
  strings** (as ExifTool prints them).

The maker notes are included if the preferences ask for them (as the panel
does), unless `--makernotes` or `--no-makernotes` says otherwise. Reading them
runs ExifTool, which takes longer and must be installed; `--no-makernotes` is
the quick form. The edits are included by default, as in the panel; with
`--no-edits` the tags are those of the file as it is (plus the basic tags),
which is what to use to read the original metadata. The keys are sorted.

    $ ART --cmd get-metadata --no-makernotes | jq '.result["Exif.Photo.FNumber"]'
    2.8
    $ ART --cmd get-metadata | jq -r '.result["ExifTool.MakerNotes.LensMount"]'
    E-mount

Errors: `no image is open in the editor`,
`usage: get-metadata [--makernotes | --no-makernotes] [--edits | --no-edits]`,
`cannot read the metadata: ...`.

#### `get-params`

Returns the current processing parameters of the visible image, in the text
format of the `.arp` profiles (see below), as `{"params": "<text>"}`.

    ART --cmd get-params | jq -r .result.params > current.arp

#### `apply [--append] [--merge KEY] PROFILE`, `apply :neutral`, `apply :default`

Applies the (partial) profile file `PROFILE` to the image in the editor, in the
same way as when a profile is chosen in the profile panel. The change is
recorded in the history of the image, with the name of the file as description
(followed by `+` with `--append`). No result.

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

With `--merge KEY`, consecutive `apply` commands with the same non-empty `KEY`
update a single history entry instead of adding one each. This is meant for a
client that applies a profile at every step of a gesture (for example while
dragging a slider), which would otherwise fill the history with one entry per
step. The entry is updated only if it is still the selected, last one: after an
`undo`, a history jump, an `apply` without `--merge` or with another `KEY`, a
new entry is started. Use a new `KEY` (e.g. `exposure#17`) for each gesture, so
that each gesture is one undo step. The profiles are still applied one by one,
so the resulting parameters are the same as with plain `apply` commands.
`--merge` cannot be used with `:neutral` and `:default`. In the GUI
(`ART --cmd`) the option is accepted, but one history entry per command is
recorded, as without it.

    ART --cmd apply --merge exposure#17 step1.arp
    ART --cmd apply --merge exposure#17 step2.arp   # same history entry

Two special names can be given instead of a file, for profiles that are not
files (a file with such a name can still be applied as `./:neutral`):

- `:neutral` is the internal neutral profile, with every tool at its default
  value;
- `:default` is the default profile set in the preferences for this kind of image
  (the one for raw images, or the one for other images). It can be a profile
  file, the neutral profile, or the *dynamic* profile, whose rules are evaluated
  on the metadata of the image.

Both are complete profiles: they **replace all the parameters** of the image
(including the metadata edits, and the general settings stored in the
parameters such as the colour label), exactly as choosing them in the profile
panel does. They are recorded in the history as `Neutral` and `Default`.
`--append` cannot be used with them.

    ART --cmd apply :neutral     # start again from scratch
    ART --cmd apply :default     # back to what a newly opened image starts from

Errors: `usage: apply [--append] [--merge KEY] PROFILE | apply :neutral | apply :default`,
`no such profile: <path>`, `no image is open in the editor`,
`cannot load the profile: <path>`, `cannot load the default profile`,
`--append cannot be used with :neutral`, `--merge cannot be used with :neutral`, `cannot apply the profile`,
`timeout waiting for the editor`.

    ART --cmd apply ~/profiles/warm.arp

#### `get-spot-wb X Y W H`

Measures the white balance that makes a rectangle of the image in the editor
neutral (for instance a grey card), and returns it as an object: the
temperature and tint (the `Temperature` and `Green` keys of the
`[White Balance]` group of the profile) and the equivalent multipliers of the
red, green and blue channels, relative to green. The rectangle has its top-left
corner at `(X, Y)` and size `W` by `H`, in pixels of the full-size image (see
`full_width`/`full_height` in `get-info`); `X,Y,W,H` as a single argument is
accepted as well. The image is not changed.

    $ ART --cmd get-spot-wb 1500 2000 20 20
    {"ok":true,"result":{"temperature":3735.6147766113281,"tint":1.0210771229425262,"red_multiplier":1.6711792696011167,"green_multiplier":1,"blue_multiplier":0.524420945538329}}

To use the result, apply a profile with `[White Balance]`, `Setting=CustomTemp`
and the temperature and tint (`Green`) that were returned. The measurement is
the one of the white balance spot tool, on a rectangle instead of a square.
The rectangle must be inside the image and contain at most 1,000,000 pixels.
Errors: `usage: get-spot-wb X Y W H`, `the rectangle must not be empty`,
`the rectangle is too large (at most 1000000 pixels)`,
`rectangle out of bounds (full image is <W>x<H>)`,
`no image is open in the editor`, `timeout waiting for the editor`.

#### `get-version`

Returns the version of ART, and the build information if available. It needs
no image:

    $ ART --cmd get-version | jq -r .result.version

The result is an object with the member `version` (a string) and, only if the
file `AboutThisBuild.txt` exists in ART's base directory, `about`, a string with
its contents (the text shown in the "About" dialog). Error: `usage: get-version`
if any argument is given.

#### `get-config`

Returns how the process that executes the commands is configured. It needs no
image:

    $ ART --cmd get-config
    {"ok":true,"result":{"mode":"gui","data-dir":"/Applications/ART.app/Contents/Resources","user-config-dir":"/Users/me/.config/ART","cache-dir":"/Users/me/.cache/ART"}}

The result is an object with the members:

- `mode`: what executes the commands: `"gui"` (the running ART), `"cli"` (an
  `ART-cli --server`) or `"lib"` (the in-process backend of
  [libART](#from-c-and-python-libart));
- `data-dir`: the directory of ART's data files (profiles, LUTs, ...);
- `user-config-dir`: the directory of the user's configuration (the options
  file, ...);
- `cache-dir`: the directory of the cache.

The directories are absolute, normalised paths (no `..`, `.` or repeated
slashes; symbolic links are not resolved), and empty if not set.

The directories are those of the process that executes the command, which is
not necessarily the one of the client (see `ART_SETTINGS` and `ART_CACHE`).
Error: `usage: get-config` if any argument is given.

#### `get-clut-params FILE`

Returns the parameters that Film Simulation (and the LUT mode of Color/Tone
Correction) shows for a LUT, as read from the file by the engine: the
`@ART-param` definitions of a CTL script, with the defaults of its `ART_main`,
or the parameters of a JSON LUT. A plain LUT (CLF, Hald CLUT, cube, ...) has
none. This is what a client needs to build the controls for a LUT. The command
does not change the image and **does not need an image to be open**.

The result is an object with a list of `params` and a list of `presets`:

    {"params":[{"name":"gain","type":"float","label":"Gain","group":"","tooltip":"",
                "min":-1,"max":1,"step":0.1,"default":[0.5]},
               {"name":"mode","type":"choice","label":"Mode","group":"","tooltip":"",
                "min":0,"max":0,"step":1,"default":[1],
                "choices":[{"label":"A","value":0},{"label":"B","value":1}]}],
     "presets":[{"key":"warm","label":"Warm","values":{"gain":[0.8]}}]}

Each parameter has:

- `name`: the name of the parameter in the script;
- `type`: `int`, `float`, `bool`, `choice`, `curve`, `flatcurve`,
  `flatcurve_periodic` or `huesat` (hue in radians and saturation, so two
  values);
- `label`, `group`, `tooltip`: the texts shown in the GUI;
- `min`, `max`, `step`: the range and the step of the control;
- `default`: the list of the default values of the parameter (for a curve, its
  points as they are stored in the profile);
- `choices` (only for `choice`): a list of `{"label", "value"}` objects.

Each preset has a `key`, a `label` and the `values` it sets, as an object
that maps parameter names to lists of values.

Labels, groups, tooltips and preset labels are translated into the language of
the preferences, as in the GUI. A script can give a label as `$KEY;text` or
`$KEY`, where `KEY` is a key of the translations of the GUI: the text is used
when the language has no entry for the key.

The values of the parameters are stored in the profile as
`[Film Simulation] ClutParams=name=v1,v2;...`, so the result can be used to
build a profile for [`apply`](#apply---append---merge-key-profile-apply-neutral-apply-default).

    $ ART --cmd get-clut-params ~/luts/mylook.ctl | jq -r '.result.params[].name'
    gain
    mode

The file must exist; an unreadable or unsupported file gives empty lists.
Errors: `usage: get-clut-params FILE`, `no such file: <path>`.

#### `thumbnail INFILE OUTFILE SIZE [--no-profile]`

Writes a thumbnail of the image file `INFILE` to `OUTFILE` (a JPEG for `.jpg`
or `.jpeg`, a PNG otherwise), as quickly as possible. The command **does not
need an image to be open** and does not touch the one that is: it is meant for
looking at many files, for instance to choose one.

`SIZE` is the size of the box: the longest edge of the result is **at most**
`SIZE` pixels (it can be one pixel less because of rounding). The image is never
enlarged, so it is smaller if the best source available is: the preview embedded
in a raw file is often smaller than the image. The colours are always sRGB.

What the thumbnail is made from depends on the profile:

- by default, if `INFILE` has a sidecar (`INFILE.arp`, or the name that the
  preferences give it), its profile is applied, as in the thumbnails of the file
  browser: a raw file is decoded at a reduced size and processed (an
  approximation of the full rendering), other files are reduced and processed;
- with `--no-profile` the sidecar is ignored, and so is any profile. A raw file
  gives the preview embedded in it, decoded already reduced, which is the
  fastest way (typically well under 0.1 s). If it has none, the raw is rendered
  quickly with the neutral profile. Other files are just reduced;
- if there is no sidecar, the result is the same as with `--no-profile`.

The orientation of the file is taken into account. The result is the output
path, the size in pixels, where the pixels come from (`embedded`, `raw` or
`image`) and whether a profile was applied:

    $ ART-cli --cmd thumbnail IMG_0001.CR3 /tmp/t.jpg 256 --no-profile
    {"ok":true,"result":{"file":"/tmp/t.jpg","width":256,"height":171,"source":"embedded","profile":false}}

Errors: `usage: thumbnail INFILE OUTFILE SIZE [--no-profile]`,
`no such file: <path>`, `cannot read <path>`, `cannot write <path>`.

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

On success the result is the output path and the size in pixels:

    $ ART --cmd preview /tmp/p.jpg --scale 0.25
    {"ok":true,"result":{"file":"/tmp/p.jpg","width":1560,"height":1040}}

The image is a rendering in 8 bit of the current edit, produced like the
editor preview (not a full export).

With a server, a `preview` after an `apply` recomputes only what the change
affects. The server compares the new parameters with the previous ones: the raw
is not decoded again, denoise, spot removal, dehaze and the geometric transform
are redone only if their own settings (or those of the tools they depend on)
changed, and the tools that follow are redone from the first one that changed.
Changing a late tool (saturation, local contrast, ...) is therefore much faster
than changing an early one (exposure, denoise). The result is the same as when
everything is recomputed. Anything that the server does not know to be
independent (colour management, crop, transform, raw, white balance, ...)
recomputes everything, and so does asking for another region or scale. Setting
`ART_NO_INCREMENTAL=1` in the environment of the server turns this off.

**The colours are always sRGB.** The preview is converted to sRGB (relative
colorimetric intent, with black point compensation), whatever the *Output
profile* of the Color Management tool, the working profile, the monitor
profile or operating system display settings, or the preferences about the
histogram are. It is not the image that you see on screen if your display is
not sRGB, and it is not what an export with another output profile would
contain. The file does not embed an ICC profile (untagged JPEG and PNG files
are taken as sRGB by practically every program), so it can be passed to a
viewer, or to a language model, as it is. Use [`export`](#export-outfile-options)
if you need the colour space of the output profile, with its profile embedded.

Other errors:
`usage: preview OUTFILE [--scale F] [--crop X,Y,W,H]`,
`invalid --scale: <value>`, `invalid --crop (expected X,Y,W,H): <value>`,
`timeout while rendering the preview`, or the error message of the image
writer.

#### `export OUTFILE [options]`

Renders the active image with its current parameters (changes that were not
saved included) at full size, with the same processing as a conversion with
`ART-cli`. With a server it writes the file to `OUTFILE` and waits; with the
GUI it adds the image to the [queue](#export-in-the-gui) instead. Unlike `preview`, the result is the
actual output: for the same parameters it is the file that `ART-cli` would
write. The server reads the raw file again for it, and the image is not
affected (history and snapshots are untouched).

| option | meaning |
|---|---|
| `--format F` | `jpg`, `tif`, `png`, or one of the other formats of the installation (`export --list-formats`). By default the format is that of the extension of `OUTFILE` (`jpeg` and `tiff` are accepted) |
| `--quality N` | JPEG only: 0 to 100, default 92 |
| `--subsampling N` | JPEG only: 1 (best compression) to 3 (best quality, the default) |
| `--bits N` | PNG: 8 (default) or 16; TIFF: 8, 16 (default) or 32. 32 bits are floating point |
| `--float` | TIFF: 16-bit floating point (with `--bits 16`) |
| `--compression none\|zip` | TIFF only, default `none` |
| `--overwrite` | replace `OUTFILE` if it exists; otherwise that is an error |
| `--fast [SIZE]` | use the fast export pipeline (like the `-f` option of `ART-cli`). With `SIZE`, the long edge of the result is at most `SIZE` pixels (1 to 100000), overriding the fast export size set in the preferences (`options` file); without it, that size is used. `SIZE` is the number that follows `--fast`, as in `--fast 1600` |
| `--profile FILE` | a partial profile (an `.arp` sidecar) with settings that override those of the image **for this export only**: only the keys that are in `FILE` are changed (as with `apply`), and the image in the editor, its history and its sidecar are not touched. Useful for, e.g., a different resize, output profile, sharpening or watermark for a web copy. It is an error if `FILE` does not exist or cannot be read |

`OUTFILE` is written exactly as named (its extension is not changed to match
the format), in an existing folder, and cannot be the image being edited. An
option that does not apply to the format is an error. On success the result is
`{"file", "width", "height", "format"}`:

    $ ART-cli --cmd export /tmp/out.jpg --quality 95
    {"ok":true,"result":{"file":"/tmp/out.jpg","width":6240,"height":4160,"format":"jpg"}}

`export --list-formats` returns the available formats as an array of strings
(the formats beyond the three built in ones, such as `webp` or `jxl`, need
their external encoders, as for the `-T` option of `ART-cli`). An export takes
from seconds to minutes, cannot be interrupted, and keeps the server busy: other
commands wait for it, so give clients a generous timeout. Errors include
`<path> already exists (use --overwrite)`, `unknown format "<f>" (available:
...)`, `--bits is only valid for tif and png` (and similar for the other
options), `no such directory: <path>`, `cannot overwrite the input file: <path>`
and `failure in saving to <path>`.

##### Export in the GUI

`ART --cmd export` takes the same options, but it does not write the file: it
**adds the image to the batch queue**, with its current parameters and these
format settings, like the "add to queue" button of the Save as dialog. The
command returns at once with `{"file", "format", "queued": true}`. The
limitations compared with the server are:

- **Nothing is written when the command returns.** The reply has no `width` and
  `height` (the image has not been rendered yet), and neither the completion nor
  a failure of the export is reported to the command: a processing or saving
  error is shown in the GUI, as for any queued image.
- **The queue has to run.** The image is processed when the queue is started: by
  its auto-start switch, or by you.
- **The file name is up to the queue.** It gives `OUTFILE` the extension of the
  format (`file` in the reply is the name with that extension), and creates its
  folder if needed. If the file exists it does what its preferences say: by
  default it adds a numeric suffix (`name-1.jpg`), and with the "overwrite
  output file" preference it replaces the file. The command cannot choose
  between the two, so `--overwrite` is an error in the GUI. The name in the reply
  is the one asked for, not necessarily the final one.
- **The parameters are those of the moment of the command:** edits made later do
  not change the queued export. As with Save as, the batch profile of the queue
  is not applied, and no `.arp` file is saved next to the output.
- Like the other commands, it acts on the visible editor tab.

### History

#### `get-history`

Lists the history entries of the image in the editor, oldest first. The result
has the `selected` index (`-1` if no entry is selected, as when a snapshot is
active) and the `entries`, each with its `index`, a `selected` boolean, its
description (`text`) and its `value`.

    $ ART --cmd get-history
    {"ok":true,"result":{"selected":2,"entries":[{"index":0,"selected":false,"text":"Initial","value":""},{"index":1,"selected":false,"text":"Exposure","value":"Compensation 0.5"},{"index":2,"selected":true,"text":"Saturation","value":"20"}]}}

(Example only: the descriptions are those shown in the History panel.)

#### `undo [N]`, `redo [N]`

Select the history entry N steps (default 1) before or after the selected
one. The result is the new state: `{"selected":1,"count":3,"text":"Exposure","snapshot":null}`
(the selected index, the number of entries, the description of the selected
entry, and the name of the active snapshot; `text` and `snapshot` are `null`
when there is none). Errors: `nothing to undo`, `nothing to redo`, `usage: undo [N]` (N must be a
positive integer).

When a snapshot is active, no history entry is selected (`selected` is `-1`
and `snapshot` is its name). In that
case `undo` behaves like the Undo button of the History panel and starts
from the latest entry, while `redo` fails with `no history entry is selected
(a snapshot is active): use history-goto`.

#### `history-goto INDEX`

Selects the history entry with the given index (see `get-history`). The result
is the new state, as for `undo`. Error: `no such history entry (valid: 0..<last>)`.

### Snapshots

#### `get-snapshots`

Lists the snapshots of the image: an array of objects with the `name` of the
snapshot and an `active` boolean.

    $ ART --cmd get-snapshots
    {"ok":true,"result":[{"name":"Snapshot 1","active":false},{"name":"before crop","active":true}]}

#### `snapshot-add [NAME]`

Creates a snapshot named `NAME` and returns the name as `{"name": ...}`. If no name is given, the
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

All the snapshot commands (apart from `snapshot-add`) return no result. They all need an image in the editor: `no image is open in the editor`.

### Server only commands

#### `save`

Writes the current parameters and the snapshots of the active image to its
sidecar (`FILE.arp`, replacing it) and returns the path of the sidecar as
`{"file": ...}`. Together with `export` and `preview` it is what writes to
disk: see [above](#the-headless-server).

#### `ping`

Returns `"pong"`: checks that the server is running and answers.

#### `quit`

Stops the server.

## Scripting

### Parsing the output

The reply is a single line of JSON on standard output, so any JSON tool will do
(`jq`, Python's `json`, ...). There is no need to filter the output: nothing
but the reply is ever printed on standard output, whatever platform you are on.
Messages that the client process may print on its own, such as the harmless GTK
warnings on startup on macOS, go to standard error. Check `ok` (or the exit
status) before using `result`:

    ART --cmd get-info | jq -e '.ok' >/dev/null && ART --cmd get-info | jq .result.model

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

The commands can also be run without starting `ART-cli` or `ART` for each of
them, through **libART**, a C library (in `src/libart` in the ART source tree,
and installed in the `libART` folder of the packages, with its header `ART.h`, a
`pkg-config` file and its documentation) that is easy to bind to other
languages. An engine created with it either talks to a running
`ART-cli --server` (the *remote* backend), or to a running ART GUI (the *GUI*
backend), or, with the *in-process* backend, hosts the server inside the calling
process, so that no socket and no other process are needed (for example in a
sandboxed application). The commands,
their arguments and their output are those described on this page: the reply
of each command, the line of JSON described [above](#output-format), goes to the
output callback (or to a collected result), the `ART: error: ...` line of a
failed command to the error callback, and the return code
is 0 on success, 1 if the command failed, and another value for a failure of the
library itself (no server, connection lost, timeout, ...).

In C:

    #include <ART.h>
    ART_engine *e = ART_engine_create(NULL);      /* the default server socket */
    const char *open[] = {"open", "photo.arw", NULL};
    const char *spot[] = {"get-spot-wb", "1500", "2000", "20", "20", NULL};
    ART_exec_cmd(e, open);
    ART_exec_cmd(e, spot);                        /* the reply is printed on stdout */
    ART_engine_destroy(e);

compiled with `cc prog.c $(pkg-config --cflags --libs ART)` (with
`PKG_CONFIG_PATH` set to the `libART/lib/pkgconfig` folder). In Python (a ctypes
module is provided):

    from artlib import Engine
    with Engine() as art:
        art.run("open", "photo.arw", check=True)
        wb = art.run("get-spot-wb", 1500, 2000, 20, 20).data   # the parsed "result"
        print(wb["temperature"], wb["tint"])

To drive a running [GUI](#the-gui) instead of a server, ask for the GUI
backend: `Engine(gui=True)` in Python, or `ART_options_set_gui(opts, NULL)` in
C. libART speaks D-Bus itself, like `ART --cmd`, so nothing else has to be
installed. Everything said [above](#requirements-on-each-platform) about the
session bus applies: without an address, it uses `DBUS_SESSION_BUS_ADDRESS`,
else `$XDG_RUNTIME_DIR/bus` on Linux, else the private bus of the macOS
application (`$TMPDIR/ART-$USER/dbus.sock`); pass a D-Bus address (`bus="unix:path=..."` in
Python, the second argument in C) to use another one. As with `ART --cmd`, a
command never starts the GUI: if none is running the call fails with a
"connection" error (code 3). The GUI backend is available on macOS and Linux,
not on Windows yet, and the commands are those of the GUI (which has no `ping`).

For the in-process backend, give the directory of ART's data files (the
`Resources` folder of the macOS application, for instance):
`Engine(inprocess=True, data_dir="...")` in Python, or
`ART_options_set_inprocess(opts, data_dir, NULL, NULL)` in C.

With the in-process backend, set your own output callback
(`ART_options_set_output`) if the program uses its own standard output: the
replies then go only to the callback. The engine itself prints nothing unless
you turn on its diagnostics (`ART_options_set_verbose`, for debugging).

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
- **libART: `no running ART GUI (nobody owns us.pixls.art.ART on the bus ...)`**
  (or `cannot connect to the D-Bus bus`): the same as `no running instance`
  above, for the GUI backend of libART. The message names the bus addresses that
  were tried: start ART, or pass the address of its bus.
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
  on macOS are harmless warnings, printed on standard error: the reply of the
  command is always the only thing on standard output.
