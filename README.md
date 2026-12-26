<img src="icon.png" width="96" align="middle" alt=""> <img src="banner.png" width="85%" align="middle" alt="Chiaki+ banner">

# Chiaki+

PlayStation Remote Play for Windows, for PS4 and PS5. A fork of
[chiaki-ng](https://github.com/chiaki-ng/chiaki-ng) by Street Pea, which is itself a fork of
Chiaki by Florian Markl.

Chiaki+ adds FSR upscaling, VFG frame generation, a redesigned interface that works fully
with a controller, one-file settings backup and updates from inside the app.

# Install

1. Download `Chiaki-Plus-…-windows-x64.zip` from the [latest release](../../releases/latest).
2. Extract it into a new folder and run `chiaki.exe`.

The programs are not signed with a Windows certificate, so Windows may ask before the first
start. Later versions show "Update available" on the home screen.

## Frame generation (VFG)

Get 60 fps from a 30 fps stream, or 90 fps with the experimental 3x setting. VFG runs on AMD
graphics cards and needs one NVIDIA file that isn't included.

1. Go to **Settings > Video > Video frame generation**.
2. Click **Download** (416 MB, from NVIDIA).
3. Click **Choose file** and select what you downloaded.

Stream in 1080p, 30 fps, HDR off, then turn on VFG under **FG** in the stream menu.

NVIDIA's license only allows this file on systems with NVIDIA hardware. Check it before you
use it. The rest of Chiaki+ works without VFG.

## Source code and license

Each release has a source ZIP with the complete code of that version. Chiaki+ is licensed
under the GNU AGPL v3. The VFG shaders and bridge come from
[Veyra](https://github.com/Likely7/Veyra-NRVideo) (GPL v3).

Chiaki+ is not affiliated with, endorsed by or certified by Sony Interactive Entertainment.
