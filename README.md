# LEGO Racers for the PlayStation Vita

A native PS Vita port of LEGO Racers (1999), built on
[racers-portable](https://github.com/isledecomp/racers-portable), the SDL3 port of the
[LEGO Racers decompilation](https://github.com/isledecomp/racers). This repository is a fork
of racers-portable; the port lives on the `vita` branch, and `master` mirrors upstream.

The game runs on a stock Vita at stock clocks (333 / 222 / 111 MHz), with no overclock. The
target is "no heavier than a retail Vita 3D game".

**You need your own copy of LEGO Racers.** Nothing from the game ships here: no executable,
no data, no music, no movies. The port reads the data files from a PC installation of the game.

## What works

- Played through on the device: the intro movies, the menus, the driver's license and the
  builders, and complete circuit races with sound and music. The rest of the game is the same
  code and is expected to work, but has not been checked on the Vita yet.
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

1. **Game data.** From an installed PC copy, take `LEGO.JAM`, the `*.TUN` music files and the
   `*.AVI` intro movies. From the CD without installing, `tools/data/isextract.py` unpacks the
   InstallShield cabinet:
   ```
   python3 tools/data/isextract.py <cd>/data1.hdr <cd>/data1.cab extract <outdir>
   ```
2. **Copy the data** to `ux0:data/racers/` on the Vita (same folder as the log and the
   settings file). Over VitaShell's FTP server (press Select in VitaShell to start it):
   ```
   python3 tools/vita/deploy.py --host <vita-ip> data <dir-with-LEGO.JAM>
   ```
   Or copy the files with VitaShell's USB mode or any FTP client.
3. **Install the VPK.** Build `LEGORacers.vpk` (below) and upload it
   with `python3 tools/vita/deploy.py --host <vita-ip> install` (or any FTP client, to
   `ux0:/`), then open it in VitaShell and press X.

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

### For the Vita

Needs [vitasdk](https://vitasdk.org/) and CMake 3.25 or newer.

```bash
export VITASDK=/usr/local/vitasdk
export PATH=$VITASDK/bin:$PATH
cmake -S . -B build-vita -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build-vita        # -> build-vita/LEGORacers.vpk
```

The GXM shaders ship prebuilt (`miniwin/src/d3d/backends/gxm/shaders/*.gxp`), so no Cg
compiler is needed. If a shader source changes, the game compiles it on the device with the
firmware's own compiler module (`libshacccg.suprx` in `ur0:data/`, the one vitaGL uses) and caches
the result in `ux0:data/racers/`; fetch the `.gxp` over FTP and check it in.

For the edit, build, test loop: `deploy.py eboot` overwrites just the executable of the
installed app, so the VPK is installed once and later builds take seconds.

```bash
python3 tools/vita/deploy.py --host <vita-ip> eboot
```

### For the desktop

The branch still builds for Windows, Linux and macOS exactly like upstream:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build
./build/LEGORacers --path <gamedir>
```

## How the port is built

The game code (`LEGORacers/`, `GolDP/`, `common/`, `util/`) is the decompilation and stays
mergeable with it. Everything the Vita needs is in the platform layer:

- `miniwin/src/d3d/backends/gxm/` — the renderer. The game hands the backend pre-transformed
  Direct3D 6 triangles; this backend draws them with the Vita's native GXM API, with a
  multisampled scene target and the 640x480 menu canvas presented scaled at wide modes. Not
  vitaGL: the game never needs a GL state machine, so an emulation layer would only add cost.
- `LEGORacers/src/app/main.cpp` — the Vita entry: `env.txt`, logging to the card, the 960x544
  defaults, clocks.
- `LEGORacers/src/video/` — the movie player: an AVI demuxer, the Indeo 5 decoder vendored
  from FFmpeg, a reader thread and a decode thread.
- `packaging/vita/sce_sys/` — LiveArea assets, generated from the cover art by
  `tools/vita/make_livearea.py`.
- `tools/vita/` — the FTP deploy script and the crash-dump decoder.
- Small game-side hooks for the Vita's buttons and the 2D canvas, tagged `// [library:input]`
  and `// [library:2d]` so they are easy to find and to keep out of upstream's way.

Development logs of the port (what broke, the real cause, the fix, the numbers) are kept in a
separate repository, `vita-dev-notes`, for other Vita porting projects.

## Credits and license

- [isledecomp/racers](https://github.com/isledecomp/racers) for the decompilation and
  [isledecomp/racers-portable](https://github.com/isledecomp/racers-portable) for the SDL3
  port this is built on. Upstream's README, library table and contribution guide apply to the
  shared code.
- [isle-portable](https://github.com/isledecomp/isle-portable)'s Vita build was the model for
  the GXM backend.
- [vitasdk](https://vitasdk.org/), [SDL3](https://www.libsdl.org/),
  [miniaudio](https://miniaud.io/), the Indeo 5 decoder from [FFmpeg](https://ffmpeg.org/).

The code is under the [LGPL 3.0](LICENSE), like upstream. LEGO Racers is the property of its
owners; this project contains none of it and requires an original copy.
