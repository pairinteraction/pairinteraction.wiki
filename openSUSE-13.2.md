# Dependencies

The build system relies on CMake.  To build the Python GUI we need the PyQT5 toolkit.  The library Eigen3 is header only and thus cross platform.  Thus you have to install the following packages

    cmake eigen3-devel python3-qt5-devel

For the backend we need the following packages

    patterns-openSUSE-devel_C_C++ openmpi openmpi-devel sqlite3 sqlite3-devel boost-devel libboost_filesystem1_54_0 libboost_system1_54_0 gsl-devel

The GUI builds with only `pyqt5-dev-tools` but to run it we additionally need

    python3-numpy python3-psutil python3-scipy python3-pip

The package manager `pip` is needed to install the `pint` package which we also need

    pip install pint

# Build Instructions

To build for GNU/Linux checkout the latest version of pairinteraction using `git`

    $ git clone --recursive https://github.com/pairinteraction/pairinteraction.git

> Don't forget the `--recursive` switch.  Otherwise all the submodules will be missing an you won't be able to build pairinteraction successfully.

Then proceed with the usual CMake workflow

    $ cd pairinteraction
    $ mkdir build
    $ cd build
    $ cmake ..
    $ make -j 8

This will build pairinteraction for real and complex matrices.  Afterwards you can start the program from the build directory

    $ ./pairinteraction

For the GUI to work you need Python3 with the packages `numpy`, `scipy`, `pint`, `psutil`, and `pyqt5`.