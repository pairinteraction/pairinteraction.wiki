The pairinteraction program comes with a Python 3 library wich can be installed under the most popular operating systems. Note that we recommend using a Python 3.6 distribution. Older Python distributions might not work together with the pairinteraction library.

# Installation for GNU/Linux

By installing a [pairinteraction software package for GNU/Linux](https://github.com/pairinteraction/pairinteraction/releases), the pairinteraction Python 3 library gets installed as well. Everything should work out-of-the-box.

# Installation for Windows

1. If not already done, download the [Windows installer of the the pairinteraction software](https://github.com/pairinteraction/pairinteraction/releases) and execute it. For the following, we assume that the software is installed to the location `C:\Program Files\pairinteraction`.

2. We recommend using the Python 3.6 distribution [Miniconda](https://conda.io/miniconda.html) or [Anaconda](https://www.anaconda.com/distribution/). Then, the pairinteraction Python 3 library and its dependencies are installed by executing the following commands in the Anaconda command prompt:
        
        conda install numpy scipy pyzmq matplotlib conda-build

        conda develop "C:\Program Files\pairinteraction"

    Alternatively, without Miniconda or Anaconda, you can install the dependencies `numpy`, `scipy`, and `pyzmq` manually and copy or link the folder `C:\Program Files\pairinteraction\libpairinteraction` to the Python package search path.

# Installation for OS X

1. If not already done, download the [OS X installer of the the pairinteraction software](https://github.com/pairinteraction/pairinteraction/releases) and execute it. For the following, we assume that the software is installed to the location `/Applications/pairinteraction.app`.

2. We recommend to use the Python 3.6 distribution [Miniconda](https://conda.io/miniconda.html) or [Anaconda](https://www.anaconda.com/distribution/). Then, the pairinteraction Python 3 library and its dependencies are installed by executing the following commands in the terminal:
        
        conda install numpy scipy pyzmq matplotlib conda-build

        conda develop /Applications/pairinteraction.app/Contents/Resources

        ln -s $CONDA_PREFIX/lib/libpython3.6m.dylib /Applications/pairinteraction.app/Contents/Resources/libpairinteraction/libraries/libpython3.6m.dylib

   Alternatively, without Miniconda or Anaconda, you can install the dependencies `numpy`, `scipy`, and `pyzmq` manually and copy or link the folder `/Applications/pairinteraction.app/Contents/Resources/libpairinteraction` to the Python package search path. In addition, you have to link the Python dylib to `libpairinteraction/libraries/Python`.