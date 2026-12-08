# LEGO Racers for the PlayStation Vita

A native PS Vita port of LEGO Racers (1999), built on
[racers-portable](https://github.com/isledecomp/racers-portable), the SDL3 port of the
[LEGO Racers decompilation](https://github.com/isledecomp/racers). The port itself is merged
into racers-portable; this fork adds the release builds, the device tooling (`tools/vita/`,
`tools/data/`) and the port's documentation on top of upstream's `master`.

The game runs on a stock Vita at stock clocks (333 / 222 / 111 MHz), with no overclock. The
target is "no heavier than a retail Vita 3D game".

**You need your own copy of LEGO Racers.** Nothing from the game ships here: no executable,
no data, no music, no movies. The port reads the data files from a PC installation of the game.

## What works

- The whole game, played on the device from start to finish: intro movies, menus, driver's
  license, car and driver builders, every circuit, sound and music, saving and loading.
- The race renders at the Vita's full 960x544 with 4x MSAA on a native GXM renderer. The menus,
  loading screens and 2D cinematics are the game's fixed 640x480 layouts, stretched to the
  screen.
- The three intro movies (Indeo 5 AVI) decode on a second core with sound fed ahead of the
  picture, and any button skips them, the LEGO logo included.
- Face buttons that behave like a console game in the menus: Cross selects, Circle goes back,
  Square deletes a letter in name entry, L/R or the D-pad pick letters.
- A LiveArea bubble with cover-art icon, background and startup image.
- Crash dumps decode against the build with `tools/vita/parse_core.py`.

## Installing on a Vita

Requirements: a Vita with HENkaku or h-encore and VitaShell, and the PC game (CD or an
installed copy).

1. **Download `LEGORacers-1.0.1.vpk`** from the
   [latest release](https://github.com/mc5qu4r3/racers-vita/releases/latest).
2. **Get the game data** from your PC copy: `LEGO.JAM`, the `*.TUN` music files and the `*.AVI`
   intro movies, from the folder where the game is installed. If you only have the CD and do
   not want to install the game, `tools/data/isextract.py` unpacks its InstallShield cabinet:
   ```
   python3 tools/data/isextract.py <cd>/data1.hdr <cd>/data1.cab extract <outdir>
   ```
3. **Copy everything to the Vita** with VitaShell, over USB or its FTP server (press Select
   in VitaShell to start it, it shows the address):
   - the data files to `ux0:data/racers/`
   - the VPK anywhere, for example `ux0:/`
4. **Install the VPK** in VitaShell: go to the file and press X.

The game then appears as a bubble on the LiveArea.

## Controls

Race, in the order the game lists its default bindings:

| Button | Action |
| - | - |
| Left stick / D-pad | Steer |
| Cross | Accelerate |
| Square | Brake / reverse |
| L | Use power-up |
| R | Power slide |
| Triangle | Change camera |
| Circle | Look back |
| Select | Toggle HUD |
| Start | Pause |

Menus: Cross selects, Circle is the back arrow, Square deletes a letter while naming a driver,
Left/Right or L/R change the letter. The touchscreen is off by default (see below).

## Settings: `ux0:data/racers/env.txt`

The Vita has no command line, so optional settings go in a text file, one `KEY=VALUE` per line.
The file is optional; the defaults are the Vita screen at 960x544, stretched menus, and the
touchscreen off.

| Line | Effect |
| - | - |
| `RACERS_ARGS=--scale letterbox` | Pass the game's command-line options. `--scale letterbox` keeps 4:3 menus with black bars; `-novideo` skips all movies; `--language <index>` picks the language. |
| `RACERS_SKIP_MOVIES=lmicmp.avi,hvscmp.avi,introcmp.avi` | Skip the named intro movies without showing a frame (the LEGO logo, the High Voltage Software logo, the story intro). |
| `RACERS_GXM_MSAA=0` | Anti-aliasing level: `0`, `2` or `4` (default 4). |
| `RACERS_TOUCH=1` | Turn on the touch controls: drag the left half of the screen to steer, on-screen buttons for power-up, slide and brake, tap-to-click in menus. |
| `RACERS_GL_STATS=1` | Log draw counts and frame times every 100 frames to `racers.log`. |
| `RACERS_VITA_CLOCKS=cpu,bus,gpu` | Clocks in MHz at start (stock is `333,222,111`), to measure lower settings. |

The log is `ux0:data/racers/racers.log`; `python3 tools/vita/deploy.py --host <vita-ip> log`
fetches it.

## Building

Needs [vitasdk](https://vitasdk.org/) and CMake 3.25 or newer.

```bash
export VITASDK=/usr/local/vitasdk
export PATH=$VITASDK/bin:$PATH
cmake -S . -B build-vita -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build-vita        # -> build-vita/LEGORacers.vpk
```

The GXM shaders are tracked as prebuilt `.gxp` files next to their `.cg` sources
(`miniwin/src/d3d/backends/gxm/shaders/`) and embedded into the executable, so no Cg compiler is
needed. With `psp2cgc` on the PATH a changed `.cg` is recompiled by the build; without it the
build warns when a source is newer than its `.gxp`.

For the edit, build, test loop: `deploy.py eboot` overwrites just the executable of the
installed app, so the VPK is installed once and later builds take seconds.

```bash
python3 tools/vita/deploy.py --host <vita-ip> eboot
```

## Credits and license

- [isledecomp/racers](https://github.com/isledecomp/racers) for the decompilation and
  [isledecomp/racers-portable](https://github.com/isledecomp/racers-portable) for the SDL3
  port this is built on. Upstream's README, library table and contribution guide apply to the
  shared code.
- [isle-portable](https://github.com/isledecomp/isle-portable)'s Vita build was the model for
  the GXM backend.
- [vitasdk](https://vitasdk.org/), [SDL3](https://www.libsdl.org/),
  [miniaudio](https://miniaud.io/), the Indeo 5 decoder from [FFmpeg](https://ffmpeg.org/).

The code is under the [LGPL 3.0](LICENSE), like upstream.

This is an unofficial fan project. It is not affiliated with, endorsed by or supported by the
LEGO Group, Sony Interactive Entertainment or the original developers and publishers. LEGO,
LEGO Racers and PlayStation Vita are trademarks of their respective owners. This project
contains no game content and requires an original copy of the game.
