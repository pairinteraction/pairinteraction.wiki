The build system uses CMake and has some configuration switches.  These are

    WITH_GUI      : Build with Python GUI                (default ON)
    WITH_DATABASE : Generate the quantum defect database (default ON)
    WITH_DMG      : Generate a DMG file (Mac OS X only)  (default OFF)

These options can be passed directly to `cmake`, i.e.

    cmake -DWITH_GUI=OFF -DWITH_DATABASE=OFF ..

This way we can only build the C++ backend.

The option `WITH_DMG` is always available but will only be considered when the build is executed on Mac OS X.