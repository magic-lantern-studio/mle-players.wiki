This page provides information on the Magic Lantern Rehearsal Player.

The Magic Lantern Rehearsal Player is a tool used to rehearse a Digital Workprint. The user can exercise a Magic Lantern title using the Rehearsal Player without mastering the title to a specific target. The player currently runs on the Microsoft Windows 7 platforms.

# Dependencies

The Rehearsal Player has the following dependencies:

1. Kongsberg SIM's Coin library, version 1.3.1. You can download the library from [Coin3D](https://github.com/coin3d/mle-coin3d).
2. Kongsberg SIM's SoWin library, version 1.5.0. You can download the library from [Coin3D-SoWin](https://github.com/coin3d/mle-SoWin).
3. Kongsberg SIM's simage library, version 1.7.0. You can download the library from [Coin3D-simage](https://github.com/coin3d/mle-simage).
4. FreeImage, version 3.15.0. You can download the library from [FreeImage](http://freeimage.sourceforge.net/).
5. Microsoft Visual Studio 2010. Note that project workspaces are available for Microsoft Visual Studio 2005 and Visual Studio 6; however, Wizzer Works will no longer support the VC6 tool chain and support for VS 2005 is limited.

# Build Instructions

The Rehearsal Player is built upon Silicon Graphics [Open Inventor](http://en.wikipedia.org/wiki/Open_Inventor) technology. It currently uses Kongsberg SIM's [Coin](https://bitbucket.org/Coin3D/coin/wiki/Home) library, an independent implementation of the API.

## Coin Build Environment

Wizzer Works has made some minor modifications to the Coin implementation to facilitate new UI components, SoTransformer2Dragger and SoTransformer2Manip. A patch identifying these modifications for version 3.1.3 of the Coin library will soon be available. For now, the modifications can be tracked here:

* [Coin 3.1.3 Modifications](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-3.1.3-Modifications)
* [Building Coin](https://github.com/magic-lantern-studio/mle-documentation/wiki/Building-Coin)

## Microsoft Windows Platform

Instructions for building the Rehearsal Player for the Microsoft Windows platform can be found on the [Rehearsal Player Build Environment using Microsoft Visual Studio](https://github.com/magic-lantern-studio/mle-documentation/wiki/Rehearsal-Player-Build-Environment-using-Microsoft-Visual-Studio) wiki page.

## Linux Platform

TBD - Coming Soon