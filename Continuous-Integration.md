GitHub Actions is used to perform continuous integration for the mle-players project. The two builds run on each push to `master`, and can also be started by hand. The unit tests run after a successful Ubuntu build.

## Ubuntu 24.04 LTS 64-bit

<a href="https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Build (Ubuntu 24.04)"></a>

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the rehearsal player with CMake, in Release and Debug, against the newest builds of mle-parts (which include the Core libraries, the Runtime Engine, Coin and SoXt) and mle-loaders (which includes the ATK).

Artifacts: `mle-players-ubuntu-24.04-Release` and `mle-players-ubuntu-24.04-Debug`.

## Windows (Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Build (Windows, Visual Studio 2022)"></a>

[Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-windows-msvc17.yml) builds the rehearsal player and its installer package with the Visual Studio 2022 solution (`Players/rehearsal/build/msvc17`), against the newest Windows builds of mle-parts (which include Coin and SoWin), mle-atk and mle-loaders. Only the Release configuration is built. The unit tests are not run on Windows.

Artifact: `mle-players-windows-Release`.

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-players/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-players/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

[Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/unit-tests-ubuntu-24.04.yml) runs after a successful Ubuntu build, and can also be started by hand. For Release and Debug:

1. It downloads the `mle-players-ubuntu-24.04-<type>` artifact of the build that started it (of the newest build, when started by hand), and the Coin and SoXt of the newest mle-parts build.
2. It builds the tests in `Players/test/linux/playerTest` with CMake.
3. It runs them with `ctest` under a virtual X server (`xvfb-run`).

The tests run the player as a program, with a test actor, role and set that record what it does: the command line and start-up, and the playing of a title. See [CMake Build Instructions](CMake-Build-Instructions) to run them on your own system.
