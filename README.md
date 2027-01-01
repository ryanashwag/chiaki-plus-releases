![Chiaki+](images/banner.png)

# Chiaki+

Play your PS4 or PS5 on a Windows PC. Chiaki+ is a Remote Play app with sharper upscaling,
frame generation and an interface you can use entirely with a controller.

**[Download the latest version](../../releases/latest)**
· [Install](#install) · [Frame generation](#frame-generation) · [Shortcuts](#keyboard-shortcuts) · [Build](#build-from-source)

![Choosing a console on the home screen and starting to play](images/play.gif)

<sub>These pictures show the real interface with sample artwork instead of a game.</sub>

## What it adds

Chiaki+ is a fork of [chiaki-ng](https://github.com/chiaki-ng/chiaki-ng). On top of it you get:

- **Upscaling:** MWSR, Crisp, ArtCNN and FSR make a 1080p stream look sharper on a bigger screen.
- **Frame generation:** turn a 30 fps game into 60 fps, or 90 fps with the experimental 3× setting.
- **Higher bitrate:** up to 200 Mbps from a PS5 at home.
- **A new interface:** every screen works with a controller, a keyboard or a mouse.
- **Controls over the game:** change sound, picture and motion without leaving the stream.
- **Step away:** cover the picture and mute the microphone. The console can rest when time runs out.
- **Connection help:** see when the connection is weak, and lower the quality without leaving the game.
- **Backup and updates:** save all settings in one file, and update from inside the app.

## Change things while you play

Press **Ctrl+O**, or hold **L1 + R1 + L3 + R3** and let go. The buttons can be changed under
**Settings > While playing**. With a mouse, move to the top of the picture and click **Controls**.

![Turning on frame generation and MWSR, then opening the stream status](images/stream-controls.gif)

| Stream status | Step away |
| --- | --- |
| ![The last minute of the stream as a graph](images/stream-status.png) | ![The Step away panel](images/step-away.png) |
| See the last minute and find out where a frame was lost. | Take a break and choose what happens when time is up. |

## Pick a theme

Choose **Light**, **Dark**, **Palms** or **Match system** under **Settings > General**. The home screen
shows the last picture of your game, or a painting if you prefer.

![Switching from Dark to Light to Palms](images/themes.gif)

| Dark | Light | Palms |
| --- | --- | --- |
| ![Home screen in Dark](images/home-dark.png) | ![Home screen in Light](images/home-light.png) | ![Home screen in Palms](images/home-palms.png) |

## Install

You need 64-bit Windows and a graphics driver with Vulkan and Direct3D 12. Chiaki+ is tested on
AMD Radeon cards.

1. Download `Chiaki-Plus-…-windows-x64.zip` from the
   [latest release](../../releases/latest).
2. Extract the whole ZIP into a new folder and run `chiaki.exe`.
3. Turn on Remote Play on your console and connect it to the same network as your PC.
4. Choose **Find my console** and follow the steps.

The programs are not signed with a Windows certificate, so Windows may ask before the first start.
To play away from home, sign in to PlayStation Network in the app.

**Using Steam?** Open the **Chiaki+** menu and choose **Add to Steam**. Then turn off Steam Input for
the shortcut, or the PS button and touchpad won't reach the console.

## Picture quality

For a PS5 at home, start with 1080p, 60 fps and H265 without HDR under **Settings > Quality > Fine-tune**.

With a very good connection, try a **Bitrate** of 100 to 150 Mbps. It looks better and delivers each
picture sooner. The limit is 200 Mbps. If the picture stutters or breaks up, lower it.

## Upscaling

Press **Ctrl+O** and open **Motion and upscaling**.

| Upscaler | Good for | HDR |
| --- | --- | --- |
| **MWSR** | The best place to start. Crisp and light on the graphics card. | Yes |
| **Crisp** | The sharpest picture. A little heavier than MWSR. | Yes, not tested |
| **ArtCNN** | Less compression noise with **Soft**, crisper edges with **Sharp**. Needs more graphics power. | Yes |
| **FSR** | Experimental and the heaviest. Uses FSR 4.1, or 3.1 where 4.1 is not available. | No |

`FSR41.md` in the download has more about FSR and ArtCNN.

## Frame generation

Start with 1080p, 60 fps, without HDR. Frame generation finds the repeated pictures of a 30 fps
game by itself. Games running at 60 fps are usually left as they are. If one looks choppy, turn
frame generation off. It adds roughly 30 to 35 ms of delay. A 30 fps stream also works.

Motion can still hitch for a moment when the picture cuts to another scene. Frame generation on a
60 fps stream was tested with a PS5 at home and one AMD Radeon card, not with a PS4 or away from home.

| Generator | Needs | Result |
| --- | --- | --- |
| **VFG** | An AMD card and a file from NVIDIA that isn't included | 60 fps, or 90 fps with 3× |
| **FSR ML** | A Radeon RX 9000 card. Not tested on one yet. | 60 fps |

To set up VFG:

1. Go to **Settings > Picture > NVIDIA frame generation**.
2. Click **Download** (416 MB, from NVIDIA).
3. Click **Choose file** and select what you downloaded.
4. While playing, press **Ctrl+O**, open **Motion and upscaling** and set **Frame generation** to **2×**.

The file is not included because of NVIDIA's license, which covers only systems with NVIDIA hardware.
Read it and decide whether you may use the file.

If the graphics card cannot keep up with **3×** on a 60 fps stream, 2× runs instead and the menu says so.

If the crosshair or minimap wobbles, turn on **Protect HUD** under **More options**. On a 60 fps
stream, motion is a little less even with it.
`VFG.md` in the download has more about frame generation.

## Keyboard shortcuts

| Keys | What they do |
| --- | --- |
| Ctrl+O | Open the stream controls |
| Ctrl+P | Save a screenshot to Pictures/Chiaki+ |
| Ctrl+M | Mute or unmute the microphone |
| Ctrl+G | Show or hide the frame time graph |
| Ctrl+Z | Switch between Fill and Fit |
| Ctrl+S | Switch between Stretch and Fit |
| F11 | Turn fullscreen on or off |
| Ctrl+F | Find a setting, while in Settings |
| Ctrl+Q | Quit |

`README.md` in the download covers every setting, portable mode, updates and
troubleshooting.

## Build from source

Only Windows builds of Chiaki+ are released. The source ZIP still has the code for the other
chiaki-ng platforms, but it is not tested with these changes.

Download and extract the source ZIP from the [latest release](../../releases/latest). Set up the 64-bit
MSYS2 packages and libraries listed in `.github/workflows/build-msys2.yml`. Then run this in the MinGW64 shell:

```sh
cmake -S . -B build-clean -G Ninja -DCMAKE_BUILD_TYPE=Release -DCHIAKI_ENABLE_CLI=OFF -DCHIAKI_FSR41=ON
cmake --build build-clean --target chiaki
```

The program is `build-clean/gui/chiaki.exe`. VFG needs a separate bridge, see
`gui/vfg/README.md`.

## Credits

- [chiaki-ng](https://github.com/chiaki-ng/chiaki-ng) by Street Pea and contributors
- [Chiaki](https://git.sr.ht/~thestr4ng3r/chiaki), the original, by Florian Märkl
- [Veyra](https://github.com/Likely7/Veyra-NRVideo), the source of the VFG shaders and bridge (GPL v3)
- [PushFPS](https://github.com/DosukaSOL/PushFPS) by DosukaSOL and contributors, the origin of HUD Lock in **Protect HUD** (GPL v3)
- [MWSR](https://github.com/linckosz/moonlight-web) by Bruno Martin (MIT)
- [RAVU](https://github.com/bjin/mpv-prescalers) by Bin Jin (LGPL v3 or later), used by Crisp
- [Chroma From Luma Prediction](https://github.com/Artoriuz/glsl-chroma-from-luma-prediction) by João Chrisóstomo (MIT), used by Crisp
- [ArtCNN](https://github.com/Artoriuz/ArtCNN) by Joao Chrisostomo and Kacper Michajłow (MIT)

## License

Chiaki+ is licensed under the [GNU AGPL v3](LICENSE). Each release has a source ZIP with the complete
code of that version.

Chiaki+ is not affiliated with, endorsed by or certified by Sony Interactive Entertainment.
