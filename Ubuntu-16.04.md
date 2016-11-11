# Dependencies

The build system relies on CMake.  To build the Python GUI we need the PyQT5 toolkit.  The library Eigen3 is header only and thus cross platform.  Thus you have to install the following packages

    cmake libeigen3-dev pyqt5-dev-tools

For the backend we need the following packages

    g++ libboost-dev libboost-filesystem-dev libboost-system-dev libgsl-dev libopenmpi-dev libsqlite3-dev openmpi-bin sqlite3

The GUI builds with only `pyqt5-dev-tools` but to run it we additionally need

    python3-numpy python3-pint python3-psutil python3-pyqt5.qtsvg python3-scipy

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