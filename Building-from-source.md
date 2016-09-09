# Build dependencies

## Ubuntu 16.04 Xenial

### All builds

The build system relies on CMake.  To build the Python GUI we need the PyQT5 toolkit.  The library Eigen3 is header only and thus cross platform.  Thus you have to install the following packages

   cmake libeigen3-dev pyqt5-dev-tools

### GNU/Linux Build

For the backend we need the following packages

    g++ gfortran libboost-filesystem-dev libboost-system-dev libgsl-dev libjsoncpp-dev libopenmpi-dev libsqlite3-dev openmpi-bin sqlite3

The GUI builds with only `pyqt5-dev-tools` but to run it we additionally need

    python3-numpy python3-pint python3-psutil python3-pyqt5.qtsvg python3-scipy

# Build for GNU/Linux

## Instructions

To build for GNU/Linux checkout the latest version of pairinteraction using `git`

    $ git clone --recursive https://github.com/pairinteraction/pairinteraction.git

> Don't forget the `--recursive` switch.  Otherwise all the submodule will be missing an you won't be able to build pairinteraction successfully.

Then proceed with the usual CMake workflow

    $ cd pairinteraction
    $ mkdir build
    $ cd build
    $ cmake ..
    $ make -j 8

This will build pairinteraction for real and complex matrices.  Afterwards you can start the program from the build directory

    $ ./pairinteraction

For the GUI to work you need Python3 with the packages `numpy`, `scipy`, `pint`, `psutil`, and `pyqt5`.

# Cross Compilation for Windows

## Instructions

Checkout the latest version of pairinteraction using `git`

    $ git clone --recursive https://github.com/pairinteraction/pairinteraction.git

> Don't forget the `--recursive` switch.  Otherwise all the submodule will be missing an you won't be able to build pairinteraction successfully.

Change to the directory where you cloned and make a separate build directory.  Change also to that

    $ cd pairinteraction
    $ mkdir build
    $ cd build

On OpenSUSE, one of our development platforms, there exist proxy scripts for MinGW to call CMake with appropriate compilers.  However, these are platform dependent, so to build for 32-bit Windows use

    $ cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/mingw32.cmake ..

for 64-bit Windows use

    $ cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/mingw64.cmake ..

Next you can proceed to build pairinteraction for real and complex matrices.

    $ make -j 8

To be able to run pairinteraction on Windows you need to place the required DLLs in the same directory as the executable.  On OpenSUSE, e.g., these are located in `/usr/i686-w64-mingw32/sys-root/mingw/bin/` or `/usr/x86_64-w64-mingw32/sys-root/mingw/bin/`, depending on your build target.

For the GUI to work you need Python3 with additional packages.  We use [Anaconda3](https://www.continuum.io/downloads) or, if you like it more minimalistic, [Miniconda3](http://conda.pydata.org/miniconda.html).  Install Anaconda3 or Miniconda3 using the installer from the linked website and open a Windows command prompt (`cmd.exe`).  Anaconda3 already provides most dependencies so we only need

    > pip install pint pyqt5

Miniconda3 being more slimmed down needs more packages to be installed.  We need to invoke the `conda` package manager *and* the `pip` package manager.

    > conda install numpy scipy
    > pip install psutil pint pyqt5

## A Note on Dependencies

Not all packages required by pairinteraction are part of the standard MinGW suite.  Most GNU/Linux distributions ship precompiled GSL, Boost, and SQLite3.  Furthermore we need [Eigen3](http://eigen.tuxfamily.org/) and [JsonCpp](https://github.com/open-source-parsers/jsoncpp), both of which you have to download the latest release version and compile from source.

For Eigen3, we have to comment out two lines in the file `cmake/EigenDetermineOSVersion.cmake`.  Otherwise CMake refuses to generate Makefiles.

    list(GET ver_list 0 _major)
    list(GET ver_list 1 _minor)

For JsonCpp we have to disable the testsuite, by setting the option `JSONCPP_WITH_TESTS` to `OFF`.  It needs extra libraries we don't want to install and in addition to that, I believe that the tests pass anyway.

## Known Bugs

The program crashes on 32-bit Windows when the basis is chosen too
large.  This is due to the fact that 32-bit Windows limits the user
address space for an individual process to 2GB.  If you run
`pairinteraction` from CMD you will see that the `std::bad_alloc`
exception was thrown.  This can be resolved by compiling
for 64-bit but your operating system also has to be 64-bit then.