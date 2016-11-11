# Dependencies

The build system relies on CMake.  To build the Python GUI we need the PyQT5 toolkit.  The library Eigen3 is header only and thus cross platform.  Thus you have to install the following packages

    cmake eigen3-devel python3-qt5-devel

For the backend we need to install MinGW.  Add the following repo

    http://download.opensuse.org/repositories/windows:/mingw:/win64/openSUSE_13.2/

Then install the following packages

    patterns-openSUSE-devel_C_C++ mingw64-cross-gcc-c++ mingw64-boost-devel mingw64-libboost_filesystem mingw64-libboost_system mingw64-libgsl-devel sqlite3 mingw64-sqlite-devel

During configuration CMake will download MSMPI from the Microsoft website.  To successfully download and unpack it install

    curl p7zip

Eigen3 is a header-only library and does need to be built for usage with MinGW.  However, the MinGW toolchain will only search its own directories for dependencies (which makes sense).  To have Eigen3 available there, we just symlink it

    sudo ln -s /usr/include/eigen3 /usr/x86_64-w64-mingw32/sys-root/mingw/include/eigen3

# Build Instructions

Checkout the latest version of pairinteraction using `git`

    $ git clone --recursive https://github.com/pairinteraction/pairinteraction.git

> Don't forget the `--recursive` switch.  Otherwise all the submodules will be missing an you won't be able to build pairinteraction successfully.

Change to the directory where you cloned and make a separate build directory.  Change also to that

    $ cd pairinteraction
    $ mkdir build
    $ cd build

To build using MinGW we need to select the appropriate compilers and libraries.  We provide special toolchain files for 32-bit and 64-bit Windows.  It makes most sense to build for 64-bit Windows, so we use

    $ cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/mingw64.cmake ..

Next you can proceed to build pairinteraction for real and complex matrices.

    $ make -j 8

To be able to run pairinteraction on Windows you need to place the required DLLs in the same directory as the executable.  On OpenSUSE, e.g., these are located in `/usr/i686-w64-mingw32/sys-root/mingw/bin/` or `/usr/x86_64-w64-mingw32/sys-root/mingw/bin/`, depending on your build target.

For the GUI to work you need Python3 with additional packages.  We use [Anaconda3](https://www.continuum.io/downloads) or, if you like it more minimalistic, [Miniconda3](http://conda.pydata.org/miniconda.html).  Install Anaconda3 or Miniconda3 using the installer from the linked website and open a Windows command prompt (`cmd.exe`).  Anaconda3 already provides most dependencies so we only need

    > pip install pint pyqt5

Miniconda3 being more slimmed down needs more packages to be installed.  We need to invoke the `conda` package manager *and* the `pip` package manager.

    > conda install numpy scipy
    > pip install psutil pint pyqt5

## Known Bugs

The program crashes on 32-bit Windows when the basis is chosen too
large.  This is due to the fact that 32-bit Windows limits the user
address space for an individual process to 2GB.  If you run
`pairinteraction` from CMD you will see that the `std::bad_alloc`
exception was thrown.  This can be resolved by compiling
for 64-bit but your operating system also has to be 64-bit then.