![MART](resources/mart-icon.png){: width="96" style="float: right; margin: 0 0 0.5em 1em;"}

*(This is currently available only on a development version of ART)*

# ART on Android and iOS: MART

**MART** (*Mobile ART*) is a touch-first editor for one raw file at a time, for
tablets and phones. It runs the ART engine on the device itself, so a picture
is developed with the same pipeline as in the desktop ART, and it saves the
edits in the standard ART **sidecar** (`photo.arw.arp`, next to the picture):
a shoot can be started on a tablet and finished on the computer, or the other
way round.

MART is not a port of the whole ART. It edits one image, with the tools that
work well on a touch screen (see [The tools](#the-tools)); it has no file
browser, no queue and no batch processing. The tools of a sidecar that MART has
no controls for are kept as they are when you save.

**Contents**:

- [Installing](#installing)
- [Opening pictures](#opening-pictures)
- [The screen](#the-screen)
- [The tools](#the-tools)
- [Profiles and saving](#profiles-and-saving)
- [Exporting](#exporting)
- [Working with desktop ART](#working-with-desktop-art)
- [Limits and tips](#limits-and-tips)
- [Troubleshooting](#troubleshooting)
- [How it works](#how-it-works)

## Installing

The apps are built by the project from the source code; the file for Android
(`MART-android-arm64.apk`) and the one for iOS (`MART-ios-unsigned.ipa`) are
attached to each release of MART, on [the releases page](https://github.com/artraweditor/MART/releases)
(see also the [Downloads](Downloads) page).

### Android

You need a phone or tablet with a 64-bit ARM processor (nearly all of them
since 2017) and Android 8.0 or later.

1. Download `MART-android-arm64.apk` on the device (or copy it there).
2. Open it. Android asks you to allow the installation of apps from this
   source (your browser or file manager): allow it, then install. If Play
   Protect warns about an app it does not know, choose to install anyway: the
   app is not distributed through the Play Store.
3. To update, install the new file over the old one. If Android refuses
   because the signature is different (files from different releases or
   builds can be signed with different keys), uninstall MART first; the
   pictures and sidecars stay where they are, but the profiles and LUTs that
   you imported into the app are removed with it.

### iOS (iPhone and iPad)

MART runs on iPhones and iPads, with iOS or iPadOS 16 or later. It is not on the App Store, and
the `.ipa` file is **not signed**: whoever installs it signs it with their own
Apple ID, which is what the "sideloading" tools do. With
[AltStore](https://altstore.io) (the classic version):

1. Install AltServer on a Mac or a PC and AltStore on the device, as AltStore
   explains.
2. Put `MART-ios-unsigned.ipa` on the device (for example in the Files app).
3. In AltStore, open **My Apps**, tap **+** and choose the file (or open the
   file with AltStore from the Files app). AltStore signs the app and installs
   it.
4. With a free Apple ID an app lasts **7 days**, and you can have 3 sideloaded
   apps at a time. Keep AltServer running on the same network: AltStore
   refreshes the app before it expires.

[Sideloadly](https://sideloadly.io), or any other tool that signs an `.ipa` with your
Apple ID and installs it, works as well; with a paid developer account the app lasts a year.

The first start takes longer (up to a minute): the app copies the data of the
engine (profiles, lens database, ...) to its own storage.

## Opening pictures

Tap the **folder** icon (or **Open…** on the first screen). The list shows the
folders where MART can find pictures, with a thumbnail for each one.

![The list of pictures](resources/mart-open.png){: width="300"}

 A dot
after the name means that the picture already has a sidecar. Tap a picture to
open it. If the picture that is open has edits that are not saved, MART asks
whether to save them first or to discard them.

Pictures are edited **in place** when they can be, so the sidecar is written
next to the file. When they cannot (see below), MART edits a copy in its own
folder, and the sidecar is next to the copy.

### On Android

The list has:

- **MART (this device)**: the app's own folder (`Android/data/us.pixls.mart/files/Images`;
  recent versions of Android hide it from most file managers);
- **Pictures** and **Camera (DCIM)**: the folders of the device;
- **Received**: the copies of pictures that other apps sent to MART (see
  below);
- the folders you chose with **Choose another folder…**, which opens the
  system folder picker. Android does not let apps use the root of the storage:
  choose a folder inside it. The list shows the pictures that are directly
  in the folder, so choose the folder that has them.

To read and write the files of the device, MART needs the permission **All
files access** (Android calls it "Allow access to manage all files"). Without
it the folders are listed, but MART says so and offers **Allow access…**,
which opens the page of the settings where you switch it on for MART; then
come back to MART and choose the folder again. MART uses the permission only to
open the pictures you choose and to write their sidecars and your exports; the app
does not use the network for anything else than talking to its own engine
inside the device.

### On iOS

The list has:

- **MART (this device)**: the app's own folder, which you can also see in the
  Files app, under *On My iPhone* or *On My iPad*, *MART > Images*; copy the pictures there to
  edit them;
- **Received**: the copies of pictures that you opened in MART from the Files
  app or the share sheet (see below);
- **Photos (imported)**: the pictures that you imported from the Photos
  library;
- the folders you chose with **Choose another folder…**, which opens the Files
  app: the device, iCloud Drive, a connected disk or any other location. These are
  edited in place. The list shows the pictures that are directly in the
  folder.

**Import from Photos…** opens the picker of the Photos library (it needs no
permission: you only give MART the pictures you choose). The app copies the
originals (a raw photo stays a raw file) into *Photos (imported)*, and edits
the copies: the Photos library itself is never changed.

### "Open with" and "Send to"

MART appears among the apps that can open pictures:

- on **Android**, in "Open with" and in the share menu ("Send to") of a file
  manager, a gallery or a mail app: choose **MART**. The picture is edited in
  place if the app that sent it gave a file that MART can write next to (this needs
  the *All files access*), and is copied into *Received* otherwise;
- on **iOS**, in the Files app (long press on a picture, *Share*, then *MART*, or
  *Open in…*) and in the share sheet of other apps. The picture is copied to
  *Received* and opened. A picture that is sent again keeps the sidecar that
  its copy already has.

## The screen

![MART on a phone: the top bar, the picture and the tools](resources/mart-screen.png){: width="300"}

The title of the picture is at the top left, with a dot before it when there
are edits that are not saved. The icons of the top bar are, from left to right:

| icon | what it does |
|---|---|
| ↶ ↷ | **Undo** and **redo**. Every slider drag is one step. |
| layers | **Manage profiles**: apply a profile, save the current settings as one, import, rename, delete (see [Profiles](#profiles-and-saving)). |
| arrow out of a tray | **Export** the picture (see [Exporting](#exporting)). |
| i in a circle | **Image information**: the main data of the picture (camera, lens, size, ISO, aperture, shutter, ...) and **All metadata**, with a filter, an option to show the tags with your edits and one for the maker notes. |
| folder | **Open another image**. |
| floppy disk | **Save profile**: writes the edits to the sidecar of the picture. It is dimmed when there is nothing to save. |
| round dot | The connection with the engine: green is normal. While the preview is being rendered it turns into an hourglass. |

Below the picture (on a phone, floating over it) are the **tabs** of the tools:
*Tone*, *Color*, *Detail*, *Retouch*, *Geometry* and *Other*. Tap a tab to open it
and tap it again, or tap the picture, to fold the panel away. In a tab, tap a
section title to open it; the sections start folded, and only one section of a
tab is open at a time.

- **Sliders**: drag, or tap on the bar. A small arrow (↺) next to the name of a
  slider that has been changed puts it back to its default. While you drag, a quick
  preview follows your finger, and the picture is rendered in full quality when
  you lift it.
- **Chips** (the rounded buttons) are choices (one of them is always selected) or
  switches (they are on or off).
- **The picture**: pinch to zoom and drag to move it. At 100% you see the
  real pixels, which is where the sharpening and the noise reduction can be
  judged.

### On a tablet

On a tablet the picture is larger, and in **landscape** the tools are in a panel at the
side of it, which starts on the first tab (*Tone*). In portrait, as on a phone, the panel floats over the picture (tap the picture,
or the open tab, to fold it away). The sheets of the top bar (opening, profiles, export,
information) open in the middle of the screen.

![MART on a tablet, in landscape](resources/mart-tablet-landscape.png)

MART never saves by itself. The app can be stopped by the system when it is in
the background for a long time, so **save the profile (the floppy disk) before
you leave**.

## The tools

The tools of a tab work on the whole picture. Switching a tool on is not needed:
moving a control turns the tool on.

### Tone

- **Exposure and haze**: *Exposure*, *Black point*, *Highlight recovery* (Off,
  Blend, Color, Balanced), and *Haze removal* (ART's dehaze, with a simple strength).
- **Contrast and curve**: *Contrast*, the *Base curve* (Linear, Rolloff,
  S-curve), *Auto-matched curve* (matches the look of the embedded JPEG
  preview of the raw) and the **tone curve**: tap on the curve to add a point,
  drag a point to move it, double-tap a point (or use *Remove point*) to delete it.
- **Tone equalizer**: *Blacks*, *Shadows*, *Midtones*, *Highlights*, *Whites*
  and *Pivot (EV)*.

### Color

- **White balance**: *Temperature*, *Tint*, and the choice *As shot* or *Auto*. The button
  **Pick a neutral gray on the image** sets the white balance from the spot you
  tap.
- **Saturation**: *Saturation* and *Vibrance*.
- **Primaries correction**: the hue and the saturation of red, green and blue.
- **Soft light**: a soft, glowing contrast (a switch and *Strength*).
- **Film simulation**: pick one of the **LUTs** of the app (those that come with it
  are in the group *Bundled*, and can be used but not renamed or deleted); LUTs that are
  CTL scripts show their own controls. **Manage LUTs** imports a LUT from a file
  of the device (a Hald CLUT image, a CLF file or a CTL script), renames and
  deletes them. A sidecar that uses a LUT of MART names it in the way ART names the
  LUTs of its own LUT folder (`file://R/<name>`: *R* stands for "relative"), so
  the desktop ART uses it if you install a LUT with the same name in its LUT folder.
  The LUTs can be in subfolders of the LUT folder: when importing, a name like
  `ctlscripts/My script` puts the file in the subfolder `ctlscripts` (made if needed).
  This is how to use a profile that has a CTL script of the *Color/tone correction*
  menu of ART (`file://U/ctlscripts/SCRIPT.ctl`): import the script as
  `ctlscripts/SCRIPT` and the profile finds it. The `ClutFilename` of a profile is read like this:

  | In the profile | It means |
  | --- | --- |
  | `file://R/<path>` | `<path>` in MART's LUT folder |
  | `file://U/<path>` | the same: the user folder (*U*) of ART is taken as MART's LUT folder |
  | `file://S/<path>` | `<path>` in the data folder of MART itself (*S* is ART's own data folder), where its bundled LUTs are: `file://S/luts/sigmoid.ctl` is the `sigmoid.ctl` that comes with the app |
  | `file://B/<path>` | `<path>` in the folder of the profile file (the folder of the picture only if the profile is its sidecar) |
  | `file://H/<path>` | `<path>` in the home folder |
  | `file:///<path>` or `/<path>` | that absolute path |
  | `<path>` | `<path>` in MART's LUT folder |

  A path can never leave its folder (`..` is refused). When MART saves a profile, a LUT
  under `ctlscripts/` is written as `file://U/ctlscripts/...`, a bundled one as `file://S/...` and any other as
  `file://R/...`, as ART does, so that the profile also works in ART. A CTL script that
  `import`s another one finds it in its own folder: keep them together.

### Detail

- **Capture sharpening**: Richardson-Lucy deconvolution (*Radius*, *Amount*,
  *Contrast threshold*). It acts at 100% zoom.
- **Noise reduction**: Off, Low, Medium, High.
- **Film grain**: *Strength*, *Coarseness (ISO)* and *Color grain*.
- **Halation**: the red glow around bright highlights, as on film (*Strength*,
  *Tint*). In desktop ART it is a region of the Smoothing tool called *MART
  halation*.
- **Local contrast**: *Fine* and *Coarse*, both from -100 to 100. *Coarse* is the
  *Residual contrast* of ART's Local Contrast tool; *Fine* raises or lowers the
  middle of its curve, which acts on the fine details. In desktop ART it is a region of
  the Local Contrast tool called *MART local contrast*, put after the regions
  that the sidecar already has.

### Retouch

Local corrections, in regions; each region is a section that starts folded. Tap **+ Add a region**, then set what it does:
*Hue shift*, *Saturation*, and a gain (highlights), lift (shadows), gamma
(midtones), pivot and compression, which are in stops (0 changes nothing).

A region can be limited with a **brush mask**: switch it on, and use **Edit the
mask** to paint where the region applies. Paint with one finger (or the mouse);
two fingers move and zoom the picture. The strokes show in red; **Commit** sends them
to the engine (leaving the tab does it too), and *Undo stroke*, *Clear* and *Discard*
undo the painting. The brush has a size, a hardness and an eraser; *Feather*,
*Opacity* and *Smoothness* shape the mask as in ART. The brush is the only mask: a
region with a brush mask and nothing painted does nothing.

In desktop ART the regions are ordinary regions of the *Color/tone correction*
tool called *MART retouch ...* (see [Local editing](Localediting)); the regions that a
sidecar already has are kept and come first.

### Geometry

- **Crop and straighten**: *Straighten* (with a slider), **rotate** by 90° and
  **flip**, **aspect ratios** (Free, the ratios of the list, *Swap* between
  landscape and portrait) and *Remove the crop*. Drag the corners and the sides
  of the frame on the picture to crop. The frame and its guides are shown only
  while this section is open; when it is folded, or you are in another tab, the
  picture is shown cropped.
- **Lens correction**: *Source* (Off, Automatic from the lens database, or Embedded
  in the file), and what to correct: *Distortion*, *Vignetting*, *Chromatic
  aberration*. The switch **Use the embedded flat field** uses the correction
  that some raw files (DNG from phones) carry; it is on by default for those.
- **Vignette filter**: ART's post-crop vignette; its center is placed by dragging
  on the picture.

### Other

A read-only list of what the sidecar or a profile sets that MART has no
controls for: the tools that have none (for instance the local adjustments made in
desktop ART), and the settings of the other tools that the controls do not edit (for
instance the curve mode of the tone curve), when they differ from the *Neutral*
profile. They are applied to the picture, and written back unchanged when you save.

## Profiles and saving

Two things are called "profile", and they are different:

- **Save profile** (the floppy-disk icon of the top bar) writes the edits to the
  **sidecar of the picture** (`photo.arw.arp`). It is what you do to keep your work
  on this picture. This is the file that desktop ART reads.
- A **profile** in the *Manage profiles* sheet is a named, reusable set of
  settings, kept in MART's own folder, that can be applied to any picture.

![The profiles sheet on an iPad](resources/mart-ios-profiles.png){: width="480"}

The **Manage profiles** sheet (the layers icon):

- tap a profile to **apply** it (undo takes all of it away). The profile replaces the
  settings it contains and leaves the others. **Neutral** sets every tool to its default.
  The switch *Add to my local adjustments instead of replacing them* keeps the local tools
  of the picture;
- **Save the current settings as a profile…** asks for a name and for the **sections** to put in
  it (exposure, tone curve, white balance, film simulation, lens correction, sharpening,
  grain, halation, local contrast, crop, ...). White balance and crop belong to the picture, so they are not
  checked at first;
- **Import a profile…** takes an `.arp` file from the device, under a name that you can change;
- **⋯** on a row renames or deletes a profile; the **star** marks the profile that is
  applied to every picture that is opened and has **no sidecar** yet (a new picture starts from
  *Neutral*, not from ART's default profile, and then gets the starred profile; this is not an
  edit that you have to save).

## Exporting

The **export** icon opens the export sheet:

![The export sheet on an iPad](resources/mart-ios-export.png){: width="480"}

- **Format**: JPEG (with *Quality*), PNG (8 or 16 bit) or TIFF (8, 16 or 32 bit, with ZIP
  compression);
- **Size**: *Full size* or a longest edge of 1920, 2560 or 3840 px. A reduced export is much
  faster;
- **File name**: the name of the picture by default.

Export renders the whole picture with the current edits, **saved or not**, in sRGB. It can take
from some seconds to a minute or more, depending on the device and the size; the panel says
"Exporting…" and editing waits until it is done. When it is ready, the system asks where to save
the file: the **Save as** screen of Android, or the Files app on iOS.

## Working with desktop ART

The sidecar that MART writes is the normal ART one, so a picture can go back and forth:

- put the pictures and their sidecars in a folder that both devices see (a synchronized folder,
  a shared disk, iCloud Drive, a cloud service of your choice), open the folder from MART with
  **Choose another folder…**, and open the same folder in ART;
- use the same or a newer ART than the one the app was built from;
- what MART adds shows as ordinary tools in ART (the retouch regions, the halation and the local contrast, see above),
  and the tools that MART has no controls for are kept.

Make sure that the sync has finished before you open a picture on the other device, and do not
edit the same picture on both at once: the last sidecar saved wins.

## Limits and tips

- It is a small raw editor: one picture at a time, no file browser, ratings, colour labels
  or batch processing, and no GPU: the engine uses the CPU. Very large files
  can be slow, and are the first to be stopped when the device runs out of memory.
- On **iOS**, a free Apple ID cannot ask for more memory than the system gives a normal
  app; if MART closes by itself while you work on a very large file, export at a smaller size, or
  edit a smaller file.
- A phone or a tablet that gets hot slows down: exports take longer then.
- The first edit of a picture, and a change of the lens correction or of the white balance,
  can take longer than a slider drag, since more is redone.
- Colours: the screen of the device and the preview are in sRGB; the preview is tagged, so wide
  gamut screens show it right. Exports are sRGB.
- **Everything stays on the device.** The app has no account and sends nothing anywhere.

## Troubleshooting

| the problem | what to do |
|---|---|
| "MART could not start" | Close the app (remove it from the list of recent apps) and open it again. If it persists, free some storage: the app needs some hundreds of MB for its data. |
| A folder is listed but says it needs access (Android) | Tap **Allow access…**, switch on the permission for MART, come back and choose the folder again. |
| The folder shows "No images in this folder" | The list shows the pictures that are directly in the folder; choose the subfolder that has them. Only the formats that ART can open are shown (raw files, JPEG, TIFF, PNG). |
| A thumbnail is missing | Open the picture anyway: if it opens, the file is fine. |
| Sliders move but the picture does not change | Switching a tool on happens when you move one of its controls; check that the picture is not busy exporting. |
| The edits are gone after leaving the app for a while | The system stopped the app. MART never saves by itself: use **Save profile** before you leave. |
| The app on iOS stops working after a week | A free Apple ID gives apps 7 days: refresh the app from AltStore (it does it by itself when AltServer is running on the same network) or install it again. |

## How it works

The apps are a window that shows the same interface that MART shows in a web browser, and,
inside the app, the ART engine (as the library **libART**) and a small local server that connects the
two. The interface asks the engine for what to do in the commands that ART's
[remote commands](RemoteCmd) have: `apply` for the edits, `preview` for the picture you see,
`export` for the files, `thumbnail` for the
thumbnails of the file list, and so on; [From C and Python: libART](RemoteCmd#from-c-and-python-libart)
describes the library. The same interface can be used from a computer, with the engine of
desktop ART, in a web browser (a tablet on the same network can then use it too): see the README of
MART in its repository.
