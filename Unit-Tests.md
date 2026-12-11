The unit tests of the Magic Lantern **Rehearsal Player**, the application that plays a Digital Workprint on the Open Inventor mastering target, are in the "_Players/test/linux/playerTest_" directory of [mle-players](https://github.com/magic-lantern-studio/mle-players). They use [Google Test](https://github.com/google/googletest) and run on the Linux platform. The test plan is "_Players/test/doc/mle-players-Test-Plan.docx_".

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests run the **installed player** (`$MLE_ROOT/bin/rehearsal/player`) as a program, the way a user does, and check what it does. They do not link the player: the test program, _playerTest_, starts it with a Digital Workprint and reads back what a set of test parts recorded. The test parts are four libraries that the test build makes: the actor _TestPlayActor_, the role _TestPlayRole_, the set _TestPlaySet_ and the actor _TestAskActor_. The titles that the player plays are the Digital Workprints in the test directory ("_Title.dwp_", "_Play.dwp_", "_Tagged.dwp_" and "_NoStage.dwp_"). For the tests of the authoring tool, _playerTest_ is also a stand-in for the tool: it uses the wire of the authoring toolkit (libmleatk) to talk to the player.

There are 26 tests, in Release and in Debug. Each Google Test case is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases.

| Area | Tests | Source | What it checks |
|------|------:|--------|----------------|
| Command line | 4 | _testPlayer.cxx_ (`PlayerTest`, `PlayerArgumentsTest`) | without a workprint the usage is shown; a title starts, plays its frames and ends; the verbose option is not taken for the workprint; an unknown option or a second workprint shows the usage |
| Start-up | 6 | _testPlayer.cxx_ (`PlayerStartTest`) | a workprint that cannot be read is refused; an unknown stage class, a stage without a class and an unknown play mode are refused; without a display the player ends; and a title plays in a directory that cannot be written |
| Playing a title | 7 | _testTitle.cxx_ (`TitleTest`) | the boot scene is played and the other scenes are not; each actor runs each frame in the order of the group, and a role runs each frame for its actor; the set of the roles is made once and the roles are attached; a title without a stage is played on the Inventor stage; items are chosen by their tags for the rehearsal stage; and closing the window ends the title |
| Authoring tool | 9 | _testTool.cxx_ (`ToolTest`) | the player sends its window and ends when it is told to quit; a group of the tool is loaded, and the player asks the tool for what it loads, by name; pause stops the title and frame advance runs one frame; when the tool has sent everything the title stops until it is told to play; statistics are sent while the tool asks for them; the player ends when the tool is lost; the stage is chosen by the environment; and a tool that gives no connection is refused |

The tests of a player need an X server (see [Dependencies](#dependencies)). A run takes a few seconds with a display.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.14 or greater | configuring the build, and ctest |
| Google Test | | the test framework, with `gtest_main` (`libgtest-dev` on Ubuntu) |
| X11 development files | | linked by the tests (`libx11-dev`) |
| **A display, or `xvfb`** (and `xauth`) | | the player opens a window on the Inventor stage |
| **Coin** and **SoXt**, with FreeImage, Xt and Motif | | what the player is linked with (CI installs `freeglut3-dev`, `libfreeimage-dev`, `libxt-dev`, `libxmu-dev`, `libxi-dev`, `libxpm-dev` and `libmotif-dev`) |
| **The rehearsal player**, installed as "_$MLE\_ROOT/bin/rehearsal/player_" | the same build type as the tests | the program under test |
| **libmleatk** and **libmlert** in "_$MLE\_ROOT/lib/rehearsal_" | the same build type | linked by the stand-in for the tool; loaded by the player |
| **libdwp**, **libmlmath** and **libmlutil** in "_$MLE\_ROOT/lib_" | the same build type | linked by the stand-in for the tool; loaded by the player |
| The Magic Lantern headers in "_$MLE\_ROOT/include_" | | building the test parts |

On Ubuntu, install the tools and the libraries with:
~~~~
$ sudo apt-get install build-essential cmake libgtest-dev xvfb xauth freeglut3-dev \
    libfreeimage-dev libx11-dev libxt-dev libxmu-dev libxi-dev libxpm-dev libmotif-dev
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where the player and the libraries are installed. If it is not set, the build uses "_/opt/MagicLantern_". The configuration stops with an error if it cannot find the player or one of the libraries (a Debug library has the postfix `d`). If Coin and SoXt are not on the library path, set **COIN_ROOT** and **SOXT_ROOT** to the directories where they are installed; their "_lib_" directories are added to the library path of the player. Build and install the player first, with the libraries that it needs: see the [CMake Build Instructions](CMake-Build-Instructions).

>[!Important]
> * **The player and the tests must be the same build type.** The test parts of a Debug build have the postfix `d`, which a Debug player looks for. Debug tests run against a Release player hang, and each one waits until ctest stops it after the time limit (120 seconds). Use a Debug player for the Debug tests, and a Release player for the Release tests. To test a player that is not in "_$MLE\_ROOT/bin/rehearsal_", give its path with `-DPLAYER_PROGRAM=<path>`.
> * **Without a display the tests fail; they are not skipped.** 18 of the 26 tests fail without an X server (and without `xvfb-run`). Run them under `xvfb-run`, as below.

# Run the Tests Locally

The tests are built in a build directory of their own, for one build type. The build type chooses the libraries that the stand-in for the tool is linked with: a Release build is linked with the Release libraries, and a Debug build with the libraries with the postfix `d`. The Debug build defines `MLE_DEBUG`, which changes the layout of some classes of the libraries, so use the same build type for the player, the libraries and the tests.

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env, which runs ctest under `xvfb-run`:
~~~~
$ make -f Makefile.tests players-test          # build the tests, in Release and Debug
$ make -f Makefile.tests players-test_check    # build and run both
$ make -f Makefile.tests players-test_clobber  # remove the build folders
~~~~

For one build type, use `players-test_release`, `players-test_check_release` and `players-test_clobber_release`, or the same with `_debug`. The build folders, "_playerTest\_release_" and "_playerTest\_debug_", are made in "_$MLE\_HOME/Players/test/linux_". Both builds run the one player that is installed in "_$MLE\_ROOT_", so run the check for the build type of that player (or install the Debug player and run the Debug check, then the Release player and the Release check).

## Using CMake

From the directory of the repository, with `MLE_ROOT` set (and `COIN_ROOT` and `SOXT_ROOT` if Coin and SoXt are not on the library path):
~~~~
$ cmake -S Players/test/linux/playerTest -B build/playerTest \
    -DCMAKE_BUILD_TYPE=Debug
$ cmake --build build/playerTest --parallel 4
$ xvfb-run -a -s "-screen 0 1280x1024x24" ctest --test-dir build/playerTest --output-on-failure
~~~~

Use `-DCMAKE_BUILD_TYPE=Release` with the Release player. If Google Test is not installed in a standard place, add `-DCMAKE_PREFIX_PATH=<directory>`. The `-S` and `-B` options need CMake 3.13, and `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). A successful run ends with:
~~~~
100% tests passed, 0 tests failed out of 26
~~~~

## Running a Subset of the Tests

Each case is a ctest test, so select them by name:
~~~~
$ cd build/playerTest
$ xvfb-run -a ctest -R TitleTest --output-on-failure
$ ctest -R "ToolTest|PlayerStartTest" -N     # list the tests without running them
~~~~

Or run _playerTest_ with a Google Test filter. It finds the player, the test parts and the libraries by itself, so it can run from any directory, but it needs a display:
~~~~
$ ./playerTest --gtest_list_tests
$ xvfb-run -a ./playerTest --gtest_filter='TitleTest.*'
~~~~

# Continuous Integration

Three workflows run these tests, all after the [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds on the `master` branch (each can also be started by hand):

* [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/unit-tests-ubuntu-24.04.yml) runs the tests for Release and Debug (two jobs). It installs the tools above and `xvfb`, downloads the player that the build made, with its libraries (the artifact `mle-players-ubuntu-24.04-Release` or `-Debug`), and the Coin and SoXt of mle-parts (`coin-soxt-ubuntu-24.04`), builds the tests, and runs `xvfb-run -a ctest`, as in [Using CMake](#using-cmake).
* [Sanitizers (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/sanitizers-ubuntu-24.04.yml) builds the player and the tests with AddressSanitizer and UndefinedBehaviorSanitizer, and runs the tests under them. A memory error, undefined behavior or a leak in Magic Lantern code fails the job; the leaks of Coin, SoXt, X11 and the other libraries that are not Magic Lantern's are left out ("_lsan.supp_").
* [Coverage (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-players/actions/workflows/coverage-ubuntu-24.04.yml) builds the player with gcov instrumentation, runs the tests, and reports the line coverage of the sources of the player (_main.cxx_ and _title.cxx_) in the summary of the run. The gcov files are the artifact `mle-players-coverage`. Nothing fails on the numbers.

See also [Continuous Integration](Continuous-Integration). The tests are not run on Windows.
