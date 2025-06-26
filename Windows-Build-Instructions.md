This page discusses how to build the Magic Lantern Rehearsal Player for Microsoft Windows platforms. The Rehearsal Player is written in C++. 

## Table of Contents
* [Dependencies](#dependencies)
* [Assumptions](#assumptions)
* [Environment Variables](#environment-variables)
* [Details](#details)
  * [Build the Core util Library for Tools](#build-the-core-util-library-for-tools)
  * [Build the Core math Libraries](#build-the-core-math-libraries)
  * [Build the Digital Workprint Libraries](#build-the-digital-workprint-libraries)
  * [Build the Magic Lantern Runtime Engine Libraries](#build-the-magic-lantern-runtime-engine-libraries)
  * [Build the Magic Lantern Authoring Toolkit (ATK)](#build-the-magic-lantern-authoring-toolkit-(atk))
  * [Build the Magic Lantern SDK Properties Distribution](#build-the-magic-lantern-sdk-properties-distribution)
  * [Rehearsal Player Dependency Workaround](#rehearsal-player-dependency-workaround)
  * [Build the Magic Lantern SDK Roles](#build-the-magic-lantern-sdk-roles)
  * [Build the Magic Lantern SDK Sets](#build-the-magic-lantern-sdk-sets)
  * [Build the Magic Lantern SDK Behavior Packages](#build-the-magic-lantern-sdk-behavior-packages)
  * [Build the Magic Lantern SDK Actors](#build-the-magic-lantern-sdk-actors)
  * [Build the Magic Lantern SDK MediaRefs](#build-the-magic-lantern-sdk-mediarefs)
  * [Build the Magic Lantern SDK Stages](#build-the-magic-lantern-sdk-stages)
  * [Build the Magic Lantern Rehearsal Player](#build-the-magic-lantern-rehearsal-player)
  * [Build the Magic Lantern Rehearsal Player ActiveX Control](#build-the-magic-lantern-rehearsal-player-activex-control)
* [Rehearsal Player Titles](#rehearsal-player-titles)

## Dependencies

This section identifies dependencies for building the Magic Lantern Rehearsal Player. 

1. **Microsoft Visual Studio 2022** is installed. 
2. Version 4.0.0 of **Coin 3D** is built and installed. The patches from Wizzer Works must be applied.
    * Instructions assume that the installation directory is _C:\Coin3D_.
    * Coin3D is an implementation of the SGI Inventor framework. It is required by the Magic Lantern Rehearsal Player. Note that the Rehearsal Player will be bound to the GNU General Public License if built with Coin3D. Alternative options are currently being investigated.
    * The most recent version can be found at [Coin 4.0.0 Build Instructions for Windows](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Windows).
    * To build the source, use _cmake_ instructions. 
3. Version 1.6.2 of **SoWin** is built and installed. The patches from Wizzer Works must be applied. 
    * Instructions assume that the installation directory is _C:\Coin3D_. 
    * The most recent version can be found at [SoWin 1.6.2 Build Environment](https://github.com/magic-lantern-studio/sowin/wiki/SoWin-1.6.2-Build-Environment). 
    * To build the source, use _cmake_ instructions. 
4. Version 1.8.0 of **simage** is built and installed. 
    * Instructions assume that the installation directory is _C:\Coin3D_. 
    * The most recent version can be found at [simage 1.8.x Build Instructions for Wndows](https://github.com/magic-lantern-studio/simage/wiki/simage-1.8.x-Build-Instructions-for-Windows). 
    * To build the source, use _cmake_ instructions.
5. Version 3.15.0 of **FreeImage**
    * Instructions assume that the installation directory is _M:\FreeImage_. 
    * The most recent version can be found at https://github.com/magic-lantern-studio/freeimage. 

## Assumptions

These instructions assume the following 

  * The dependencies above are installed under a Windows drive labeled _"M"_ (e.g. M:). 
  * The Magic Lantern software has been downloaded into the _"M:\projects\MagicLantern"_ directory and the **MLE_HOME** environment variable is set to _"M:\projects\MagicLantern"_. 
  * You already know how to use Microsoft Visual Studio 2022. 

## Environment Variables

### **_MLE_HOME_ Environment Variable**

Set the variable **MLE_HOME** to reference the home of the Magic Lantern source. This document assumes that it is set to _"M:\projects\MagicLantern"_. 

### **_MLE_ROOT_ Environment Variable**

Set the variable **MLE_ROOT** to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to _"C:/MagicLantern"_. 

Note that this variable uses the UNIX-style path delimiter ('/'). 

### **_MLE_WORKPRINTS_ Environment Variable**

Set the variable **MLE_WORKPRINTS** to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to _//M/projects/MagicLantern_. 

The Magic Lantern Studio assumes that the Digital Workprints will be located under the _$MLE_WORKPRINTS/workprints_ directory. 

Note that this variable uses a canonical path style for the drive (i.e. //M/). 

### **_MLEDEV_CORE_ Environment Variable** (Optional)

Set the **MLEDEV_CORE** variable to the development directory where the Core library source is. This value will most likely be _$MLE_HOME\Core_. 

### **_MLEDEV_DWP_ Environment Variable** (Optional)

Set the **MLEDEV_DWP** variable to the development directory where the Digital Workprint library source is. This value will most likely be _$MLE_HOME\DigitalWorkprint_. 

### **_COINDIR_ Environment Variable**

Set the **COINDIR** variable to the installation directory for _Coin3D_. For these instructions, use _C:\Coin3D_. 

### **_FREEIMAGEDIR_ Environment Variable**

Set the **FREEIMAGEDIR** variable to the installation directory for _FreeImage_. For these instructions, use _M:\FreeImage\Dist_. 

### **_PATH_ Environment Variable**

Make sure the following paths are part of the **PATH** environment variable. 

  * _C:\MagicLantern\bin64_
  * _C:\MagicLantern\bin64\rehearsal_
  * _C:\Coin3d\bin_

## Details

To build the Magic Lantern components using Microsoft Visual Studio 2022, use the following instructions. 

* * *

### **Build the Core _util_ Library for Tools**

These instructions build the Core util libraries for the Magic Lantern Studio tools. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\Core\util\win32\build\msvc17\mleutil.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Core\util\win32\build\msvc15\mleutil.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Core\util\win32\build\msvc10\mleutil.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\util\win32\build\msvc8\mleutil.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\util\win32\build\msvc6\MleUtil.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlutil.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio (Release) 
_**mlutild.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio (Debug) 

* * *

### **Build the Core _math_ Libraries**

These instructions build the Core math libraries for the Magic Lantern Lantern Rehearsal Player. 

  * Visual Studio 202 Solution: _"$MLE_HOME\Core\math\win32\build\msvc17\mlmath.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Core\math\win32\build\msvc15\mlmath.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Core\math\win32\build\msvc10\mlmath.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\math\win32\build\msvc8\mlmath.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\math\win32\build\msvc6\mlmath.dsw"_ (**Obsolete**) 

  
The library components that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlmath.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Magic Lantern Studio (Floating-point Release DLL)
_**mlmath.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio (Floating-point Release DLL Symbols)
_**mlmathd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Magic Lantern Studio (Floating-point Debug DLL)
_**mlmathd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio (Floating-point Debug DLL Symbols)

* * *

### **Build the Digital Workprint Libraries**

These instructions build the Digital Workprint libraries for the Magic Lantern Rehearsal Player. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc17\DWPAccess.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc15\DWPAccess.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc10\DWPAccess.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc8\DWPAccess.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc6\DWPAccess.dsw"_ (**Obsolete**) 

  
The library components that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DWP.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Release DLL) 
_**DWP.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Release DLL Symbols) 
_**DWPd.dll**_ | _"$MLE_ROOT\bin64\rehearsal_ | DWP SDK library, Magic Lantern Studio (Debug DLL)
_**DWPd.lib**_ | _"$MLE_ROOT\lib46\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Debug DLL Symbols)


* * *

### **Build the Magic Lantern Runtime Engine Libraries**

These instructions build the Magic Lantern SDK Runtime Engine libraries for the Rehearsal Player. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\Core\mlert\win32\build\msvc17\MleRT.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Core\mlert\win32\build\msvc15\MleRT.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Core\mlert\win32\build\msvc10\MleRT.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\mlert\win32\build\msvc8\MleRT.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\mlert\win32\build\msvc6\MleRT.dsw"_ (**Obsolete**) 

  
The library components that are built for the Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlert.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Magic Lantern Runtime Engine (Release DLL)
_**mlert.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Runtime Engine (Release DLL Symbols)
_**mlertd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Magic Lantern Runtime Engine (Debug DLL)
_**mlertd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Runtime Engine (Debug DLL Symbols)

* * *

### **Build the Magic Lantern Authoring Toolkit (ATK**)

These instructions build the Magic Lantern Studio Authoring Toolkit for the Inventor platform. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\ATK\win32\build\msvc17\ATK.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\ATK\win32\build\msvc15\ATK.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\ATK\win32\build\msvc10\ATK.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\ATK\win32\build\msvc8\ATK.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\ATK\win32\build\msvc6\ATK.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mleatk.dll**_ | _"$MLE_ROOT\bin\rehearsal"_ | Magic Lantern Studio ATK (Release DLL)
_**mleatk.lib**_ | _"$MLE_ROOT\lib\rehearsal"_ | Magic Lantern Studio ATK (Release DLL Symbols)
_**mleatkd.dll**_ | _"$MLE_ROOT\bin\rehearsal"_ | Magic Lantern Studio ATK (Debug DLL)
_**mleatkd.lib**_ | _"$MLE_ROOT\lib\rehearsal"_ | Magic Lantern Studio ATK (Debug DLL Symbols)

* * *

### **Build the Magic Lantern SDK Properties Distribution**

These instructions discuss how to build the Properties and Digital Workprints for Magic Lantern SDK. 

  1. cd _$MLE_HOME\build\win32_
  2. msbuild build.msvc17.proj /t:BuildProperties64 

This distributes the props header files to _"$MLE_ROOT\include\mle"_ and the props workprint files to _"$MLE_ROOT\include\workprints"_. 

* * *

### **Rehearsal Player Dependency Workaround**

**NOTE**: There are some dependency issues with building the Roles, Sets and Stages for the Rehearsal Player platform. This affects steps X, XI and XIV below. Essentially, there is a circular dependency chain: 

  * Mle2dRole[d].dll "depends on" Mle2dSet[d].lib 
  * Mle2dSet[d].dll "depends on" MleIvStage[d].lib and Mle2dRole[d].lib 
  * Mle3dSet[d].dll "depends on" MleIvStage[d].lib 
  * MleIvStage[d].dll "depends on" Mle2dRole[d].lib and Mle2dSet[d].lib and Mle3dSet[d].lib 

To break this dependency chain, we need to generate the .lib files independently of when the .dll files are built. 

**Manual Steps**

  1. Build the MleIvStage object files first. This will generate the .obj files but fail to create the MleIvStage[d].dll and MleIvStage[d].lib files. See section [Build the Magic Lantern SDK Stages](#build-the-magic-lantern-sdk-stages) below for the Microsoft workspace location. 
  2. In a shell window, _cd "$MLE_HOME\Parts\stages\rehearsal\build\msvc8\Win32\Debug_. 
  3. Run **"lib.exe /out:MleIvStaged.lib /def *.obj"**. This will generate the MleIvStaged.lib file. Copy the library to _$MLE_HOME\lib\rehearsal_. 
  4. cd _"$MLE_HOME\Parts\stages\rehearsal\build\msvc8\Win32\Release_. 
  5. Run **"lib.exe /out:MleIvStage.lib /def *.obj"**. This will generate the MleIvStage.lib file. Copy the library to _$MLE_HOME\lib\rehearsal_. 
  6. Build the Mle2dRole object files. This will generate the .obj files but fail to create the Mle2dRole[d].dll and Mle2dRole[d].lib files. See section [Build the Magic Lantern SDK Roles](#build-the-magic-lantern-sdk-roles) below for the Microsoft workspace location. 
  7. In a shell window, cd _"$MLE_HOME\Parts\roles\win32\build\msvc8\Win32\Mle2dRoleDebug"_. 
  8. Run **"lib.exe /out:Mle2dRoled.lib /def *.obj"**. This will generate the Mle2dRoled.lib file. Copy the library to _$MLE_HOME\lib\rehearsal_. 
  9. cd _"$MLE_HOME\Parts\roles\win32\build\msvc8\Win32\Mle2dRoleRelease_. 
  10. Run **"lib.exe /out:Mle2dRole.lib /def *.obj"**. This will generate the Mle2dRole.lib file. Copy the library to _$MLE_HOME\lib\rehearsal_. 
  11. Build the Sets. See section [Build the Magic Lantern SDK Sets](#build-the-magic-lantern-sdk-sets) below for the Microsoft workspace location.

OR 

**Using MSBuild**

  1. cd _$MLE_HOME\build\win32_
  2. msbuild build.msvc10.proj /t:_processStage 
  3. msbuild build.msvc10.proj /t:_processRoles 
  4. msbuild build.msvc10.proj /t:BuildRehearsalSets32 

* * *

### **Build the Magic Lantern SDK Roles**

These instructions build the Magic Lantern Roles for the Inventor (Rehearsal) platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\roles\inventor\build\msvc15\inventor.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\roles\win32\build\msvc15\MleRoles.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\roles\inventor\build\msvc10\inventor.sln"_ (**Deprecated**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\roles\win32\build\msvc10\MleRoles.sln"_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\roles\inventor\build\msvc8\inventor.sln"_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\roles\win32\build\msvc8\MleRoles.sln"_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\roles\inventor\build\msvc6\inventor.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\roles\win32\build\msvc6\MleRoles.dsw"_ (**Obsolete**) 

  
The roles that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**ivroles.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern Studio SDK(Inventor Release) 
_**ivrolesd.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern Studio SDK (Inventor Debug) 
_**Mle2dRole.dll**_ | _"$MLE_HOME\bin\rehearsal"_  | Role for 2-dimensional rendering (Release DLL) 
_**Mle2dRole.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 2-dimensional rendering (Release DLL Symbols) 
_**Mle2dRoled.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL)
_**Mle2dRoled.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL Symbols)
_**Mle2dImageRole.dll**_  | _"$MLE_HOME\bin\rehearsal"_ | Role for 2-dimensional images (Release DLL)
_**Mle2dImageRole.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 2-dimensional images (Release DLL Symbols)
_**Mle2dImageRoled.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Role for 2-dimensional images (Debug DLL)
_**Mle2dImageRoled.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 2-dimensional images (Debug DLL Symbols)
_**Mle3dRole.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Role for 3-dimensional rendering (Release DLL)
_**Mle3dRole.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 3-dimensional rendering (Release DLL Symbols)
_**Mle3dRoled.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL)
_**Mle3dRoled.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL Symbols)

* * *

### **Build the Magic Lantern SDK Sets**

These instructions build the Magic Lantern Sets for the Inventor (Rehearsal) platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\sets\win32\build\msvc15\MleSets.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\sets\win32\build\msvc10\MleSets.sln"_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\sets\win32\build\msvc8\MleSets.sln"_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\sets\win32\build\msvc6\MleSets.dsw"_ (**Obsolete**) 

  
The sets that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle2dSet.dll**_  | _"$MLE_HOME\bin\rehearsal"_ | Set for 2-dimensional rendering (Release DLL)
_**Mle2dSet.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Set for 2-dimensional rendering (Release DLl Symbols)
_**Mle2dSetd.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL) 
_**Mle2dSetd.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Set for 2-dimensional rendering (Debug DLl Symbols) 
_**Mle3dSet.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Set for 3-dimensional rendering (Release DLL)
_**Mle3dSet.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Set for 3-dimensional rendering (Release DLL Symbols)
_**Mle3dSetd.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL)
_**Mle3dSetd.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL Symbols)

* * *

### **Build the Magic Lantern SDK Behavior Packages**

**Note: These libraries are not yet available for Rehearsal Player Actors. This is a place-holder for them.**

These instructions build the Magic Lantern Behavior Packages for the Rehearsal Player platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc15\MlePackages.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc10\MlePackages.sln"_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc8\MlePackages.sln"_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\packages\win32\build\msvc6\MlePackages.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**pkgs.lib**_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern Studio SDK (Floating-point Release) 
_**pkgsd.lib**_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern Studio SDK (Floating-point Debug) 
_**fpkgs.lib**_ | _"$MLE_HOME\lib\runtime\cdecl"_ |Magic Lantern Studio SDK(Fixed-point Release) 
_**fpkgsd.lib**_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern Studio SDK (Fixed-point Debug) 

* * *

### **Build the Magic Lantern SDK Actors**

These instructions build the Magic Lantern Actors for the Inventor (Rehearsal) platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc15\MleActors.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc10\MleActors.sln"_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc8\MleActors.sln"_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc6\MleActors.dsw"_ (**Obsolete**) 

  
The actors that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleEscapeActor.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Escape Key Actor (Release DLL)
_**MleEscapeActor.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Escape Key Actor (Release DLl Symbols)
_**MleEscapeActord.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Escape Key Actor (Debug DLL) 
_**MleEscapeActord.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Escape Key Actor (Debug DLl Symbols) 
_**Mle3dCameraActor.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Camera Actor (Release DLL) 
_**Mle3dCameraActor.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Camera Actor (Release DLl Symbols) 
_**Mle3dCameraActord.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Camera Actor (Debug DLL)
_**Mle3dCameraActord.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Camera Actor (Debug DLl Symbols)
_**Mle2dImageActor.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Image Actor (Release DLL)
_**Mle2dImageActor.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Image Actor (Release DLl Symbols)
_**Mle2dImageActord.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Image Actor (Debug DLL)
_**Mle2dImageActord.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Image Actor (Debug DLl Symbols)

* * *

### **Build the Magic Lantern SDK MediaRefs**

These instructions build the Magic Lantern Media References for the Inventor (Rehearsal) platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc15\MleMediaRefs.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc10\MleMediaRefs.sln"_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc8\MleMediaRefs.sln"_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc6\MleMediaRefs.dsw"_ (**Obsolete**) 

  
The media references that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle2dImageMediaRef.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 2D Image MediaRef (Release DLL)
_**Mle2dImageMediaRef.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 2D Image MediaRef (Release DLL Symbols) 
_**Mle2dImageMediaRefd.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 2D Image MediaRef (Debug DLL)
_**Mle2dImageMediaRefd.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 2D Image MediaRef (Debug DLL Symbols)
_**Mle3dColorMapMediaRef.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Color Map MediaRef (Release DLL)
_**Mle3dColorMapMediaRef.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Color Map MediaRef (Release DLL Symbols)
_**Mle3dColorMapMediaRefd.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Color Map MediaRef (Debug DLL)
_**Mle3dColorMapMediaRefd.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Color Map MediaRef (Debug DLL Symbols)
_**Mle3dModelMediaRef.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Model MediaRef (Release DLL)
_**Mle3dModelMediaRef.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Model MediaRef (Release DLL Symbols)
_**Mle3dModelMediaRefd.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Model MediaRef (Debug DLL) 
_**Mle3dModelMediaRefd.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Model MediaRef (Debug DLL Symbols) 
_**Mle3dTextureMapMediaRef.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Texture Map MediaRef (Release DLL) 
_**Mle3dTextureMapMediaRef.lib**_ |_"$MLE_HOME\lib\rehearsal"_ | 3D Texture Map MediaRef (Release DLL Symbols)
_**Mle3dTextureMapMediaRefd.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL)
_**Mle3dTextureMapMediaRefd.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL Symbols)
 

* * *

### **Build the Magic Lantern SDK Stages**

These instructions build the Magic Lantern Stages for the Inventor (Rehearsal) platforms. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc15\MleStages.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc10\MleStages.sln"_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc8\MleStages.sln"_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc6\MleStages.dsw"_ (**Obsolete**)

  
The stages that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvStage.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Inventor Stage (Release DLL)
_**MleIvStage.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Inventor Stage (Release DLL Symbols)
_**MleIvStaged.dll**_ | _"$MLE_HOME\bin\rehearsal"_ | Inventor Stage (Debug DLL)
_**MleIvStaged.lib**_ | _"$MLE_HOME\lib\rehearsal"_ | Inventor Stage (Debug DLL Symbols)

* * *

### **Build the Magic Lantern Rehearsal Player**

These instructions are used to build the Magic Lantern Rehearsal Player. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Players\rehearsal\build\msvc15\MlePlayers.sln_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Players\rehearsal\build\msvc10\MlePlayers.sln_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Players\rehearsal\build\msvc8\MlePlayers.sln_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Players\rehearsal\build\msvc6\MlePlayers.dsw_ (**Obsolete**) 

  
The executable components that are built for the Magic Lantern SDK include 

Executable | Directory Location | Component
---------- | ------------------ | ---------
player.exe | _"$MLE_HOME\bin\rehearsal"_ | Magic Lantern Rehearsal Player (Release) 

  
Note: Make sure that _$MLE_HOME\bin\rehearsal_ is in your environment **PATH**. 

* * *

### **Build the Magic Lantern Rehearsal Player ActiveX Control**

These instructions are used to build the Rehearsal Player as an ActiveX control. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Players\win32\src\msvc15\RehearsalPlayer.sln_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Players\win32\src\msvc10\RehearsalPlayer.sln_ (**Deprecated**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Players\win32\src\msvc8\RehearsalPlayer.sln_ (**Deprecated**)

When the ActiveX control is successfully built, the component will be registered with the Windows Registry. 

* * *

## **Rehearsal Player Titles**

The following titles may be used to test the Magic Lantern Rehearsal Player:

* [Null Title for Rehearsal Player](https://github.com/magic-lantern-studio/mle-titles/wiki/Null-Title-for-Rehearsal-Player)
* [Moving Teapot Title for Rehearsal Player](https://github.com/magic-lantern-studio/mle-titles/wiki/Moving-Teapot-Title-for-Rehearsal-Player)