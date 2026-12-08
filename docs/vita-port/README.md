# LEGO Racers on the PlayStation Vita: documentation

Private, educational project built on the LEGO Racers decompilation and racers-portable.
Nothing here is for distribution; the game data comes from the owner's own PC copy.

Build:

```
export VITASDK=/usr/local/vitasdk; export PATH=$VITASDK/bin:$PATH
cmake -S . -B build-vita -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build-vita        # -> build-vita/LEGORacers.vpk
```

Device loop (VitaShell FTP, port 1337):

```
python3 tools/vita/deploy.py --host <vita-ip> install      # first time, then install in VitaShell
python3 tools/vita/deploy.py --host <vita-ip> data <dir>   # LEGO.JAM, *.TUN, *.AVI -> ux0:data/racers/
python3 tools/vita/deploy.py --host <vita-ip> eboot        # every later build
python3 tools/vita/deploy.py --host <vita-ip> log          # fetch ux0:data/racers/racers.log
python3 tools/vita/parse_core.py <psp2core dump>           # decode a crash against build-vita/legoracers
```

Test levers are read from `ux0:data/racers/env.txt` (`KEY=VALUE` per line); see the
"Testing aids" list in the top-level CLAUDE.md.

Branches: `main` is upstream racers-portable `master` plus this fork's release builds, tooling and docs.
