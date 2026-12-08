GitHub Actions is used to perform continuous integration for the mle-players project. Both builds run on each push to `master`, and can also be started by hand.

## Ubuntu 24.04 LTS 64-bit

<a href="https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Build (Ubuntu 24.04)"></a>

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the rehearsal player with CMake, in Release and Debug, against the newest builds of mle-parts (which include the Core libraries, the Runtime Engine, Coin and SoXt) and mle-loaders (which includes the ATK).

Artifacts: `mle-players-ubuntu-24.04-Release` and `mle-players-ubuntu-24.04-Debug`.

## Windows (Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Build (Windows, Visual Studio 2022)"></a>

[Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-windows-msvc17.yml) builds the rehearsal player and its installer package with the Visual Studio 2022 solution (`Players/rehearsal/build/msvc17`), against the newest Windows builds of mle-parts (which include Coin and SoWin) and mle-atk. Only the Release configuration is built.

Artifact: `mle-players-windows-Release`.
