This page provides information on the Magic Lantern Rehearsal Player.

The Magic Lantern Rehearsal Player is a tool used to rehearse a Digital Workprint. The user can exercise a Magic Lantern title using the Rehearsal Player without mastering the title to a specific target. The player currently runs on the following platforms:

* Microsoft Windows 10/11
* Ubuntu 22.04 LTS 64-bit Linux

# Dependencies

The Rehearsal Player has the following dependencies:

1. Kongsberg SIM's Coin library, version 4.x.x. You can download the library from [coin](https://github.com/magic-lantern-studio/coin).
2. Kongsberg SIM's SoWin library, version 1.6.2. You can download the library from [sowin](https://github.com/magic-lantern-studio/sowin).
3. Kongsberg SIM's simage library, version 1.7.0. You can download the library from [simage](https://github.com/magic-lantern-studio/simage).
4. FreeImage, version 3.15.0. You can download the library from [FreeImage](https://github.com/magic-lantern-studio/freeimage).
5. Microsoft Visual Studio 2022. Older projects based on previous versions of Visual Studio have been deprecated and are no longer supported.
6. Ubuntu 22.04 LTS 64-bit Linux

# Build Instructions

The Rehearsal Player is built upon Silicon Graphics [Open Inventor](http://en.wikipedia.org/wiki/Open_Inventor) technology. It currently uses Kongsberg SIM's [Coin](https://github.com/coin3d) libraries, an independent implementation of the API.

## Coin Build Environment

Wizzer Works has made some minor modifications to the Coin implementation to facilitate new UI components, SoTransformer2Dragger and SoTransformer2Manip. A patch identifying these modifications for version 4.x.x of the Coin library will soon be available. For now, the modifications have been captured in the **magiclantern** branch and can be tracked here:

* [Coin 4.0.0 Modifications](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Modifications)
* [Building Coin](https://github.com/magic-lantern-studio/mle-documentation/wiki/Building-Coin)

## Microsoft Windows Platform

Instructions for building the Rehearsal Player for the Microsoft Windows platform can be found on the [Rehearsal Player Build Environment using Microsoft Visual Studio](https://github.com/magic-lantern-studio/mle-documentation/wiki/Rehearsal-Player-Build-Environment-using-Microsoft-Visual-Studio) wiki page.

## Linux Platform

Instructions for building the Rehearsal Player for the Linux platform with CMake can be found on the [CMake Build Instructions](CMake-Build-Instructions) wiki page.
