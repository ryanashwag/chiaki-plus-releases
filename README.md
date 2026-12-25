<img src="icon.png" width="96" alt="">

# Chiaki+

PlayStation Remote Play for Windows, for PS4 and PS5. A fork of
[chiaki-ng](https://github.com/chiaki-ng/chiaki-ng) by Street Pea, which is itself a fork of
Chiaki by Florian Markl.

Chiaki+ adds FSR upscaling, VFG frame generation, a redesigned interface that works fully
with a controller, one-file settings backup and updates from inside the app.

## Install

1. Download `Chiaki-Plus-…-windows-x64.zip` from the [latest release](../../releases/latest).
2. Extract it into a new folder and run `chiaki.exe`.

The programs are not signed with a Windows certificate, so Windows may ask before the first
start. Later versions show "Update available" on the home screen.

## Frame generation (VFG)

VFG needs `nvVFXVideoFrameGeneration.dll` from the NVIDIA Video Effects SDK. NVIDIA does not
allow others to share it, so it is not in the download. If your license covers your use, copy
the file from your own SDK to `runtime/amd-vfg` in the Chiaki+ folder and restart the app.
Everything else works without it.

## Source code and license

Each release has a source ZIP with the complete code of that version. Chiaki+ is licensed
under the GNU AGPL v3. The VFG shaders and bridge come from
[Veyra](https://github.com/Likely7/Veyra-NRVideo) (GPL v3).

Chiaki+ is not affiliated with, endorsed by or certified by Sony Interactive Entertainment.
