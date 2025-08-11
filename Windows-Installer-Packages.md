An installer project is available for generating MSI packages for the Windows platform.

* **player_wix_package**: WIX project used to build Rehearsal Player MSI packages for Release and Debug executable


# WIX Project for MSI Packages

This is the preferred way to build the MSI packages for the Magic Lantern Rehearsal Player.

## Build player Release Package

Select the Release configuration in Visual Studio 2022 MlePlayers Solution. Build the package by right-clicking on the _player_wix_package_ Visual Studio 2022 project and selecting **Build**. The player executable will be built and the artifacts will be placed into the MSI package.

The Release **player_wix_package.msi** file will be found in the _%MLE_HOME%\Players\rehearsal\build\msvc17\player_wix_package\bin\x64\Release\en-US_ directory.

### Install player Release Package

TBD

## Build player Debug Package

Select the Debug configuration in Visual Studio 2022 MlePlayers Solution. Build the package by right-clicking on the _player_wix_package_ Visual Studio 2022 project and selecting **Build**. The player executable will be built and the artifacts will be placed into the MSI package.

The Debug **player_wix_package.msi** file will be found in the _%MLE_HOME%\Players\rehearsal\build\msvc17\player_wix_package\bin\x64\Debug\en-US_ directory.

### Install player Debug Package

TBD
