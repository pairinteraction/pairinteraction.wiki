To generate the code documentation Doxygen is needed (in addition to all other build dependencies).  On Ubuntu or Debian it can be obtained using

    sudo apt-get install doxygen graphviz

Then checkout the latest version of pairinteraction using `git`

    $ git clone --recursive https://github.com/pairinteraction/pairinteraction.git

> Here the `--recursive` switch is not necessary but if we want to build the executable as well, we need it.

Then proceed with the usual CMake workflow

    $ cd pairinteraction
    $ mkdir build
    $ cd build
    $ cmake ..

Instead of calling `make` you now call the documentation target

    $ make doc

This will build the documentation in the subdirectory `doc/doxygen/html` of the build directory.  Open the file `index.html` in your browser to see the result.