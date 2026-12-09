This page describes how to build and install the Magic Lantern Rehearsal Player (`player`, from `mle-players`) on Linux using CMake. The CMake build produces the same program as the autotools build and installs it under `$MLE_ROOT`. For the Microsoft Windows platform, see [Windows Build Instructions](Windows-Build-Instructions).

The CMake project is `Players/rehearsal/build/linux`. The Qt build under `Players/rehearsal/build/qt` is not covered here.

## Prerequisites

### Magic Lantern components

The player is linked with the Runtime Engine, the authoring toolkit, the loaders and the parts that it plays. Build and install these into `$MLE_ROOT` first, in this order:

1. `mle-core-util`, `mle-core-math`, `mle-core-dwp`, `mle-core-dpp` and `mle-core-mlert` (the Core). The player uses the libraries in `lib/rehearsal` (`mlert`) and `lib` (`dwp`, `mlmath` and `mlutil`).
2. `mle-parts`: the props, mediaref, roles, sets and stages, built in their `rehearsal` variants. The player is linked with `Mle3dRole`, `Mle3dColorMapMediaRef`, `Mle3dModelMediaRef`, `Mle3dTextureMapMediaRef`, `Mle3dSet`, `MleIvStage`, `Mle2dRole` and `Mle2dSet`, which are installed in `lib/rehearsal`.
3. `mle-atk`, the authoring toolkit (`mleatk`, in `lib/rehearsal`).
4. `mle-loaders`, the rehearsal variant (`mlloaders`, in `lib/rehearsal`).

See the CMake build instructions of each of those repositories: [mle-parts](https://github.com/magic-lantern-studio/mle-parts/wiki/CMake-Build-Instructions), [mle-atk](https://github.com/magic-lantern-studio/mle-atk/wiki/CMake-Build-Instructions) and [mle-loaders](https://github.com/magic-lantern-studio/mle-loaders/wiki/CMake-Build-Instructions).

### Coin, SoXt and FreeImage

The player is linked with Coin and SoXt (the Magic Lantern forks, branch `magiclantern`) and with FreeImage, which the media references use. Instructions for building Coin and SoXt with CMake are on the [mle-parts CMake build page](https://github.com/magic-lantern-studio/mle-parts/wiki/CMake-Build-Instructions). Give their install locations to the player build in `CMAKE_PREFIX_PATH`. If they are installed in `/usr/local`, nothing more is needed.

### Environment

`MLE_ROOT` is the Magic Lantern installation directory. If it is not set, the build uses `/opt/MagicLantern`.

```bash
export MLE_ROOT=/opt/MagicLantern
```

Pass the same location as `CMAKE_INSTALL_PREFIX` so the player is installed next to the libraries.

### Tools and packages (Ubuntu 24.04)

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake freeglut3-dev libfreeimage-dev \
    libx11-dev libxt-dev libxmu-dev libxi-dev libxpm-dev libmotif-dev
```

Motif is needed because SoXt uses it.

## Building

```bash
cd mle-players
cmake -S Players/rehearsal/build/linux -B build/player -G "Unix Makefiles" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$HOME/coin_install;$HOME/soxt_install"
cmake --build build/player --parallel 4
cmake --install build/player
```

Change the Coin and SoXt locations to where you installed them.

The configure step stops with an error that names the missing file if a library or a part is not installed:

* a Magic Lantern library (`mlert`, `mleatk`, `mlloaders`, `dwp`, `mlmath` or `mlutil`), with the directory that was searched;
* one of the parts that the player is linked with, with its path in `$MLE_ROOT/lib/rehearsal`;
* Coin, SoXt, FreeImage, Motif (`Xm`), `Xt`, `Xmu`, `Xext` or X11.

### Debug builds

Use `-DCMAKE_BUILD_TYPE=Debug`. A Debug build defines `MLE_DEBUG` and links the Debug libraries and parts, which have the suffix `d` (`libmlertd.so`, `Mle3dRoled.so`), so install the Debug versions of the Magic Lantern components first. Release and Debug can be installed side by side, but both install the program as `bin/rehearsal/player`, so the later install replaces the earlier one.

## What gets installed

| File | Location |
|------|----------|
| `player` | `$MLE_ROOT/bin/rehearsal` |

The parts and libraries that the player uses are not installed by this build: they are installed by the repositories that build them.

## Running the player

The player plays a Digital Workprint. It needs an X server.

```bash
export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$HOME/coin_install/lib:$HOME/soxt_install/lib
$MLE_ROOT/bin/rehearsal/player [-v] <workprint>
```

The libraries and the parts of a title are found through `LD_LIBRARY_PATH`. On a machine without a display, run it under a virtual X server, for example `xvfb-run -a`.

## Unit tests

The tests in `Players/test/linux/playerTest` run the installed player, with a test actor, role and set, against the libraries in `$MLE_ROOT`. They need an X server.

```bash
cmake -S Players/test/linux/playerTest -B build/playerTest -G "Unix Makefiles" \
    -DCMAKE_BUILD_TYPE=Release
cmake --build build/playerTest --parallel 4
xvfb-run -a ctest --test-dir build/playerTest --output-on-failure
```

Install Google Test first (`sudo apt-get install -y libgtest-dev xvfb xauth`). If Coin and SoXt are not in `/usr/local`, set `COIN_ROOT` and `SOXT_ROOT` to their install locations. To test a player that is not in `$MLE_ROOT/bin/rehearsal`, give its path with `-DPLAYER_PROGRAM=<path>`.

## Continuous integration

The GitHub Actions workflow `.github/workflows/continuous-integration-ubuntu-24.04.yml` builds the Release and Debug configurations on Ubuntu 24.04 on every push to `master`, and can also be started manually.

It downloads the newest `mle-parts-actors-ubuntu-24.04-<type>` artifact, which contains the Core and all the parts, the Coin and SoXt of the same build (`coin-soxt-ubuntu-24.04`), and the `mle-loaders-ubuntu-24.04-<type>` artifact, which contains the authoring toolkit and the loaders. It builds and installs the player, and uploads the installed files as `mle-players-ubuntu-24.04-<type>`, where `<type>` is `Release` or `Debug`. The workflow `unit-tests-ubuntu-24.04.yml` then runs the unit tests with that artifact. See [Continuous Integration](Continuous-Integration).

## Troubleshooting

| Message | Cause and fix |
|---------|---------------|
| `Could not find lib<name> in .../lib/rehearsal` | A Magic Lantern component is not installed in `$MLE_ROOT`. Install the Core, the parts, `mle-atk` and `mle-loaders` first. |
| `Could not find .../lib/rehearsal/<part>.so` | A part that the player is linked with is not installed. Build the rehearsal variants of the mediaref, roles, sets and stages of `mle-parts`. |
| `COIN_LIBRARY not found` or `SOXT_LIBRARY not found` | Coin or SoXt is not installed, or its prefix is not in `CMAKE_PREFIX_PATH`. |
| `XM_LIBRARY not found` | Install `libmotif-dev`. |
| `fatal error: X11/...: No such file or directory` | Install `libx11-dev` and `libxt-dev`. |
| The player ends with `Failed to open display` | There is no X server. Set `DISPLAY` or run under `xvfb-run`. |
| An X error (`BadWindow`) when SoXt starts | Motif must be loaded before Xt. The CMake build links them in that order; keep it if you change the link line. |
