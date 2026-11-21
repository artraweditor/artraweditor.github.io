*(This is currently available only on a development version of ART)*

# MCP Server (editing with an LLM)

Since version 1.26.12, 
ART comes with an [MCP](https://modelcontextprotocol.io) server that lets a large language model (LLM), for example Claude, edit photos in a **running** ART (or, without a GUI, in an `ART-cli` [server](RemoteCmd#the-headless-server)) from natural-language requests.
The model opens the image, looks at it, changes the processing parameters through the same machinery that the GUI uses, renders a preview to check its own work, and iterates.

The server is the Python script `tools/mcp/art_mcp_server.py` in the ART source tree (see also `tools/mcp/README.md` there). It is built on ART's [remote commands](RemoteCmd), or on the [server mode](RemoteCmd#the-headless-server) of `ART-cli` (see [Without the GUI](#without-the-gui-the-server-backend)).

> **The MCP server is strictly opt-in and is not enabled by default.** It is
> not part of the ART application or of its installers, ART never starts it,
> and there is no setting in ART that turns it on. Nothing happens unless you
> yourself obtain the script, install Python and an MCP client, and add the
> server to that client's configuration (see [Setup](#setup)). If you do not
> do all of that, no data about your images leaves your computer because of
> this feature. You can switch it off at any time by removing the server from
> your MCP client's configuration (or by quitting the client).

> **Privacy warning.** Using this feature means that **your photographs and
> information about them are sent to the company that runs the language model**
> (for example Anthropic, if you use Claude), over the internet, in order to be
> analysed. The images are not processed only on your computer. Read the
> [Privacy](#privacy) section before using it, and do not use it on images that
> you are not allowed or do not want to share with that provider.

## What you can ask

Some examples of requests:

* *"Open DSC0412.ARW, make the sky moodier and recover highlights, show me."*
* *"Straighten and crop to 4:5."*
* *"Rate these files 3 stars."* (given a list of files, or the files of a folder)
* *"Go back to the version before the contrast change."*
* *"Save this as a snapshot called moody."*
* *"The wall at the bottom left is neutral grey: fix the white balance from it."*
* *"Too much noise in the shadows, reduce it without losing detail."*

## How it works

* The LLM does not click in the GUI: it calls *tools* exposed by the server (see the [list](#tools) below).
* To change an image, the model sends a description of the edit as groups and keys of the processing profile, e.g. `Exposure` / `Compensation`. The server **validates** the names against the list of valid groups and keys (a typo gives a "did you mean ..." error instead of being silently ignored), writes them as a *partial profile*, and applies it to the image through the remote commands. Only the listed keys change; everything else is left untouched.
* After an edit, the model can ask for a **preview image** (optionally of a crop, to inspect details) and look at it, so that it can check and correct its own work.
* Edits go through the editor, exactly as if you had moved the sliders: each change appears in the **History** panel and can be undone from there (or by asking the model to undo).
* As usual, the `.arp` sidecar is saved when the image is closed or the editor tab is left (with the [server backend](#without-the-gui-the-server-backend), only when the model calls `art_save`).
* With the GUI backend nothing is exported: the server never writes output files, and exporting is left to you (or to the queue). The [server backend](#without-the-gui-the-server-backend) has an `art_export` tool that writes the final image to a file you can name in the conversation.

## Requirements

This feature is **opt-in**: none of the following is installed or configured for you.

* ART must be running (the GUI, not `ART-cli`). The remote commands fail with "no running instance" otherwise. Without a GUI, use the [server backend](#without-the-gui-the-server-backend) instead.
* Python 3. No extra packages are needed: the server uses only the standard library.
* An MCP client, such as Claude Desktop or Claude Code. The model needs to be able to look at images in order to judge the previews.

ART's remote commands use a D-Bus session bus, which each platform provides in a different way:

| Platform | Bus | Notes |
|---|---|---|
| macOS | the app launcher (`ART.app/Contents/MacOS/ART`) starts a private bus, with its socket in `$TMPDIR/ART-$USER/dbus.sock` | the server runs ART through the launcher, and supplies `TMPDIR` if the client has none (Claude Desktop does not) |
| Linux | the desktop session bus (`DBUS_SESSION_BUS_ADDRESS`, normally `/run/user/UID/bus`) | the environment is inherited; falls back to `$XDG_RUNTIME_DIR/bus` |
| Windows | GLib starts a per-install bus through the bundled `gdbus.exe` | `ART_BIN` must be the same installation as the running ART (detected automatically) |

**Only macOS has been tested.** The Linux and Windows notes are inferred from the way the packages are built, and have not been tested: if you try them, feedback is welcome.

## Setup

In both cases, replace `/path/to/ART` with the location of your ART source tree (the server is in `tools/mcp/`).

`ART_BIN` is the ART GUI executable or launcher: `ART.app/Contents/MacOS/ART` on macOS, the `ART` script of the bundle (or the AppImage-launched binary) on Linux, `ART.exe` on Windows. It must be the GUI program, not `ART-cli`. If it is not set, the server looks for it automatically: the running instance first, then the usual install locations (`~/Applications`, `/Applications`, `/opt/ART`, `%ProgramFiles%\ART`, ...), the build tree and the `PATH`. Setting it explicitly is the safest choice.

### Claude Desktop

Add the server to `claude_desktop_config.json` (Settings, Developer, Edit Config):

```json
{
  "mcpServers": {
    "art": {
      "command": "python3",
      "args": ["/path/to/ART/tools/mcp/art_mcp_server.py"],
      "env": {"ART_BIN": "/Applications/ART.app/Contents/MacOS/ART"}
    }
  }
}
```

Then restart Claude Desktop. On Windows use `python` or `py` as the `command` if `python3` does not exist.

### Claude Code

```
claude mcp add art -- python3 /path/to/ART/tools/mcp/art_mcp_server.py
```

If needed, pass the executable as an environment variable; the option goes before the server name:

```
claude mcp add --env ART_BIN=/path/to/ART art -- python3 /path/to/ART/tools/mcp/art_mcp_server.py
```

### Checking the installation

```
python3 art_mcp_server.py --check
```

prints the list of tools and how much reference material was found (this does not need ART to be running). Once the client is connected, ask it to run `art_status`: it reports the ART executable and bus in use, the folder shown in the file browser and the images open in the editor.

### Without the GUI: the server backend

The server can drive a headless `ART-cli --server` (see [Server mode](RemoteCmd#the-headless-server)) instead of the GUI: no desktop session and no D-Bus are needed, so it also works over ssh, in a container or on a machine without a display. Start the server, then set `ART_MCP_BACKEND=server` in the environment of the MCP server (and `ART_CLI_BIN` to the `ART-cli` executable, the same way, if it is not found automatically: it is looked for next to `ART_BIN`, in the usual install locations, in the build tree and in the `PATH`). For Claude Code:

```
ART-cli --server &
claude mcp add --env ART_MCP_BACKEND=server art -- python3 /path/to/ART/tools/mcp/art_mcp_server.py
```

and in the JSON configuration of Claude Desktop, add `"ART_MCP_BACKEND": "server"` to the `env` of the server (see [Setup](#setup)).

The MCP server and `ART-cli --server` have to use the same socket: the default one, or the one in `ART_SERVER_SOCKET` (set it for both). With this backend:

* the image that the model works on is the one the server has open: `art_open_image` opens it;
* the tools for the file browser, ratings, colour labels and the session are not offered, because the server has no file browser;
* the `art_export` tool is offered: it writes the image, with its current edits, at full size to an image file (JPEG, TIFF or PNG), exactly as a conversion with `ART-cli` would, unlike `art_preview`, which is a quick approximation. It takes seconds to minutes, and the server waits for it for at least ten minutes (or `ART_MCP_TIMEOUT`, if larger). An existing file is replaced only if the model asks for it explicitly. With `fast_size` the result is scaled so that its longest edge is that many pixels (the fast export pipeline, whatever the size set in the preferences), which is handy for web-sized copies;
* the `art_save` tool is offered: **nothing is written to the `.arp` sidecar until the model calls it** (the GUI saves when an image is closed), and opening another image drops unsaved edits. Ask the model to save when you are happy with the result;
* `art_status` shows which backend is in use and whether the server is reachable.

The default is the GUI backend (`ART_MCP_BACKEND=gui`).

## Tools

| Tool | What it does | Main arguments |
|---|---|---|
| `art_status` | checks that ART is running and reachable; shows the open folder and the open images | none |
| `art_reference` | reads the built-in documentation of the editing tools (see [below](#the-built-in-reference)) | `group`, `topic` (none = index) |
| `art_open_directory` | shows a folder in the file browser | `path` |
| `art_get_directory` | the folder currently shown (`:session:` in session mode) | none |
| `art_open_image` | opens an image in the editor (waits until loaded); it becomes the image edits act on | `path` |
| `art_list_open_images` | the images open in the editor; the first is the visible tab | none |
| `art_get_info` | size, camera, lens, ISO, aperture, shutter, focal length, raw or not | none |
| `art_get_edit` | the current processing parameters (`.arp` text) of the visible image | `groups` (optional filter) |
| `art_apply_edit` | changes parameters of the visible image, validated first | `edit` (`{"Group": {"Key": value}}`), or `arp` (raw `.arp` text), `append` |
| `art_apply_profile_file` | applies a profile (`.arp`) file from disk | `path`, `append` |
| `art_preview` | renders the image with its current edits and returns it as an image, always in sRGB (whatever the output profile, working profile or display profile) | `max_size` (default 1280), `scale`, `crop` (`x`, `y`, `w`, `h`), `format` (`jpeg`/`png`) |
| `art_get_spot_wb` | measures the white balance (temperature, tint and channel multipliers) that makes a rectangle of the image neutral, e.g. a grey card; it does not change the image (apply the result with `art_apply_edit`) | `x`, `y`, `w`, `h` (full-image pixels, at most 1,000,000 of them) |
| `art_thumbnail` | returns a small image of any image file, as fast as possible and without opening it, so the image being edited is not touched: handy to look at several files. By default the sidecar profile, if there is one, is applied (an approximation); with `profile=false` it is ignored and a raw file gives the preview embedded in it. Always in sRGB (see [`thumbnail`](RemoteCmd#thumbnail-infile-outfile-size---no-profile)) | `path` (absolute), `max_size` (default 256, longest edge, never enlarged), `profile` (default true), `format` (`jpeg`/`png`) |
| `art_get_clut_params` | lists the parameters of a LUT or CTL script, i.e. the controls that Film Simulation shows for it (name, type, label, range, default values, choices), and its presets; a plain LUT has none. It does not need an image and does not change anything (see [`get-clut-params`](RemoteCmd#get-clut-params-file)) | `path` (absolute) |
| `art_get_history` | the history of the visible image, oldest first, current entry marked | none |
| `art_undo` | undoes the last edit(s) | `steps` (default 1) |
| `art_redo` | redoes undone edits | `steps` (default 1) |
| `art_history_goto` | jumps to a history entry | `index` |
| `art_get_snapshots` | the named snapshots of the visible image | none |
| `art_snapshot` | manages snapshots: `add` (current state), `activate`, `overwrite`, `remove` | `operation`, `name` |
| `art_set_rating` | sets the star rating (0-5) of files | `files`, `rating` |
| `art_set_color_label` | sets the colour label of files (0 none, 1 red, 2 yellow, 3 green, 4 blue, 5 purple) | `files`, `label` |
| `art_session` | operates on the [session](Session): `add`, `remove`, `clear`, `show`, `open`, `load`, `save` | `operation`, `files` |
| `art_save` | writes the edits and snapshots of the active image to its `.arp` sidecar (**server backend only**) | none |
| `art_export` | writes the image with its current edits, at full size, to a file, as `ART-cli` would (**server backend only**) | `path` (absolute), `format`, `quality`, `subsampling`, `bits`, `float`, `compression`, `overwrite`, `fast`, `profile` (absolute path of a partial `.arp` that overrides settings for this export only), `fast_size` (long edge in pixels; implies `fast`, and overrides the fast export size of the preferences) |

With the server backend, `art_open_directory`, `art_get_directory`, `art_set_rating`, `art_set_color_label` and `art_session` are not available.

For `art_apply_edit`, tools that have an `Enabled` key are enabled automatically unless the model sets it explicitly. With `append` false, the region lists of the local-editing tools (ColorCorrection, Smoothing, Local Contrast, TextureBoost) are replaced; with `append` true, new regions are added to the existing ones.

## The built-in reference

The LLM does not know ART's profile format by heart, so the server gives it a reference, available through the `art_reference` tool (and as MCP resources named `art://reference/*`). It contains:

* all the groups and keys of the `.arp` profile, with types, defaults, ranges, effect and pitfalls;
* the syntax of curves and of local-editing masks and regions;
* the order of the processing pipeline;
* worked recipes, e.g. darkening the sky with a gradient mask.

The reference is plain Markdown, so it can be read by people too: it is in `tools/mcp/reference/` in the source tree. It is also a good place to learn what the keys of a profile mean.

## Tips for good results

* Be concrete: *"lift the shadows a bit and add warmth to the highlights"* works better than *"make it nicer"*.
* Ask the model to check the preview, and to zoom into a crop (for instance to judge noise or sharpening at 100%).
* Ask for a snapshot before an experiment (*"save a snapshot called before, then try a high-contrast black and white look"*): you can return to it at any time.
* Describe the style you want in words (*"soft, faded, film-like"*, *"like a moody late-autumn evening"*); the model has no access to a reference photo unless you give it one.
* Say if the image is a raw file or not, and anything else that is not obvious from the picture (the intended crop, what must not change, ...). The model also reads the metadata of the image.
* Work in small steps: one concern at a time is easier to check and to undo.

## Learning ART with the assistant

Besides editing your own photos, the assistant can be used as a **tutor**. Because it can read the reference of every tool and parameter, apply an edit, show you the result, and undo it, it is a good way to learn what ART's tools do and how they combine. For instance, you can ask it to:

* explain a tool and then demonstrate it on an image (*"show me what Highlight Recovery and the Tone Equalizer each do on this photo"*);
* produce a look step by step, explaining every change, so that you can repeat the steps by hand in the GUI (*"make this look like a faded film photo, one tool at a time, and tell me which sliders you move"*);
* give several variations of the same edit, saved as snapshots, so that you can compare them;
* review your own edit and suggest improvements (the model sees the current parameters and a preview).

A good way to practice is to use **freely-available raw files**, which also avoids the [privacy](#privacy) concerns of sending your own photographs to a third party. Some sources:

* the *Play Raw* category of the [pixls.us discussion forum](https://discuss.pixls.us), where photographers share raw files that others are invited to edit and share the results (with their processing profiles). Every Play Raw image must have a license attached to it: check the license of the file you pick, which is stated in its post;
* the free raw files offered by [Signature Edits](https://signatureedits.com), made available for practicing, under the [free RAW license terms](https://www.signatureedits.com/free-raw-license-terms/) that are published on their site.

Read the license of each file (or the terms of the site) before you reuse or share the results, and give credit to the author when it is required.

## Limitations and safety

* The model acts on the image visible in the editor, i.e. the current tab. If you switch tabs while it works, edits go to the new tab.
* The model needs image input to judge previews. With a text-only model, it can still edit, but blindly.
* Vague requests are interpreted: the result is the model's reading of them, not a precise recipe. Use the History panel and snapshots to compare and to go back.
* Privacy: everything the model sees is sent to the provider of the model, including your images. See [Privacy](#privacy) below.
* MCP clients ask for approval before a tool is run. Read those prompts, especially for the tools that act on many files (`art_set_rating`, `art_set_color_label`, `art_session`) and for `art_apply_profile_file`.
* Edits are saved in the sidecar like any other edit. Nothing is exported unless the model uses `art_export` (server backend), and the original files are never modified.

## Privacy

The feature is **opt-in**: as long as you have not added the server to an MCP client, nothing described below happens. It also stops when you remove the server from the client's configuration. Only the images and folders that you work on while the server is connected, and the conversation you have with the model, are affected.

**The ART MCP server itself runs on your computer and does not contact any
server. But the MCP client (Claude Desktop, Claude Code, ...) sends everything
that the tools return, and everything you type, to the language model, which is
normally run by a third-party company.** Anything the model "sees" leaves your
computer. Think of it as uploading those images to that company.

What is sent, in practice:

* **Your images.** `art_preview` returns a rendered picture of the image you are editing (by default with the longest side at 1280 pixels, as a JPEG). The model can ask for as many previews as it wants, and for **crops at full resolution**, so details such as faces, license plates, documents, screens, or text on a page can be legible to the model even if they are not readable in a small preview.
* **Information about the images.** File names and full paths (which often contain names of people, places, clients, or events), the folder that is open in the file browser, the camera make and model, the lens, ISO, aperture, shutter speed, focal length, exposure compensation, orientation, and the size of the image (`art_get_info`). The tools do **not** return GPS coordinates, the owner/copyright fields, or serial numbers, but file names and paths can reveal as much.
* **Your edits.** The processing parameters of the image (`art_get_edit`), which also contain whatever is stored in the profile such as the rank and colour label and any notes in the metadata settings, the history of edits, the names of your snapshots, and anything you write in the conversation.
* **Ratings, colour labels and session contents**, when you ask the model to use them.

What this means:

* The provider's terms decide how long the data is kept, who can access it, and whether it can be used to improve their models. Read them, and check the settings of your account and of your client (for instance whether conversations are used for training, and what the retention period is). ART's authors have no control over this.
* A conversation, including the pictures in it, may be stored on the provider's servers and may be visible to people in your organisation, depending on your plan and settings.
* Once data has been sent, you cannot take it back.
* **Do not use this feature on images you are not allowed to share with a third party**: images covered by a confidentiality agreement (NDA) or a client contract, unreleased or embargoed work, images of other people who have not agreed to it (especially children), medical, legal, financial or identity documents, or anything else sensitive. Remember that the model also receives the folder and file names.
* Folders and files are only the ones that you (or the model, at your request) open in ART: the server provides no tool to list or read arbitrary files. Your MCP client may however have other tools enabled (for instance file-system access) that do. Check what else is enabled.
* The tools can change data on your disk: they can write the edits of an image to its `.arp` sidecar, change ratings and colour labels (which are stored in the sidecar or in the XMP file, depending on your settings), and change the session. Original files are never modified, and nothing is exported unless the server backend's `art_export` is used (it only writes the file you approve), but you should still keep backups. Review the approval prompts of your client before allowing a tool.

How to reduce the exposure:

* Practice on **freely-licensed sample raw files** (see [Learning ART with the assistant](#learning-art-with-the-assistant)) instead of your own images.
* Work on **copies** of the images, in a separate folder with neutral names, if the names or paths are sensitive.
* Ask the model to use **small previews** and to avoid unnecessary crops; do not allow it to zoom into regions that contain sensitive details.
* Use a client that **asks for approval for every tool call**, and read the prompts, instead of allowing the tools permanently.
* If you need to keep the data on your computer, use an MCP client with a **locally-run model** (the server works with any MCP client). Such models are currently much less capable at this task, and need image input.
* Close the conversation and delete it from the provider's history when you are done, if the provider allows it.

## Troubleshooting

The first thing to try is `art_status`. "No running instance" means that the client and the ART GUI do not share a session bus, or that ART is not running. Remote commands act on the visible editor tab and wait up to 60 seconds for the editor to finish loading; the environment variable `ART_MCP_TIMEOUT` (seconds, default 120) bounds each call.

**macOS, Claude Desktop (or any GUI client).** Such clients start the server with a minimal environment: no `TMPDIR` and no `DBUS_SESSION_BUS_ADDRESS`. The server compensates, supplying `TMPDIR` and running ART through the app launcher, which sets the bus. Set `ART_BIN` to `.../ART.app/Contents/MacOS/ART` of the copy that is actually running: a bare binary from a build tree has no launcher and no bus.

**Linux.** If the MCP client does not pass `DBUS_SESSION_BUS_ADDRESS` on (clients started from a launcher, a systemd user service, `sudo`, a container or sandbox, or over ssh), the server falls back to `$XDG_RUNTIME_DIR/bus` or `/run/user/<uid>/bus`. This works with systemd-style sessions, but not with a bus at another path (e.g. started by `dbus-launch`) or with a sandbox that hides `/run/user/<uid>`. In that case set `DBUS_SESSION_BUS_ADDRESS` in the `env` of the server to the value that ART itself sees (`echo $DBUS_SESSION_BUS_ADDRESS` in a terminal of the same session). The server and ART must run as the same user. An ART started with `-N`, `-s` or `-gimp` does not use the bus and cannot be driven. AppImage is fine; Flatpak and Snap are not covered.

**Windows (untested).** The bus is started on demand by the `gdbus.exe` in the ART install directory, and is tied to that installation, so `ART_BIN` must be the very `ART.exe` of the running instance (if PowerShell is unavailable or several copies are running, set it explicitly). Known risks:

* `ART.exe` is a GUI program, so its output reaches the server only through redirected standard handles. If every command fails with an empty or "cannot run" error, run `ART.exe --cmd get-dir` from a terminal to see whether any output appears.
* If the first command is issued while no ART is running, GLib may start an empty bus and the command fails: start ART first.
* Use `python` or `py -3` as the client's command if `python3` does not exist.
* Paths in tool arguments can use either `\` or `/`.
