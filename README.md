<img src="icon.png" width="96" alt="">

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

VFG turns 30 fps into 60 fps, or 90 fps with the experimental 3x setting, on AMD graphics
cards. It needs one file from NVIDIA, `nvVFXVideoFrameGeneration.dll`, which is not in the
download. Set it up in the app:

1. Open **Settings > Video > Video frame generation**.
2. Choose **Download** to get NVIDIA's own package (416 MB).
3. Choose **Choose file** and pick the downloaded package. Chiaki+ takes out the file, checks
   it and puts it in place.

Then stream in 1080p at 30 fps without HDR, open the stream menu, choose **FG** and turn VFG
on. NVIDIA's license allows its file only on systems with NVIDIA hardware, so read the license
in the package and decide whether you may use it. Everything else works without it.

## Source code and license

Each release has a source ZIP with the complete code of that version. Chiaki+ is licensed
under the GNU AGPL v3. The VFG shaders and bridge come from
[Veyra](https://github.com/Likely7/Veyra-NRVideo) (GPL v3).

Chiaki+ is not affiliated with, endorsed by or certified by Sony Interactive Entertainment.
