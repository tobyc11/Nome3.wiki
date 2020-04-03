Welcome to the Nome3 wiki!

The compilation prerequisite list below is more up-to-date than the one in COMPILE.md, so please refer to it below.

### Compile prerequisites
- C/C++ compiler
- CMake
- Java runtime
- ANTLR parser generator (https://www.antlr.org/download/antlr-4.8-complete.jar)
- qt5-devel
- OpenMesh-devel
- libuuid-devel (for ANTLR C++ runtime)

Most likely, CMake is going to complain about `Could NOT find ANTLR (missing: ANTLR_EXECUTABLE)`. If this happens, you just need to manually set `ANTLR_EXECUTABLE=<path to antlr-4.8-complete.jar>`. You can either manually edit the `CMakeCache.txt` file under your build directory, or pass it as a command line argument to CMake.

#### Fedora package list for the aforementioned reprequisites
gcc-c++
cmake
pugixml-devel
qt5-devel
OpenMesh-devel
libuuid-devel