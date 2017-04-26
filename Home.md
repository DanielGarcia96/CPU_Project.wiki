Welcome to the CPU_Project wiki!


Help with CMake (Unix Version):

1. Install CMake (should be a tutorial for that online)
2. In the source folder, there's a file called "CMakeLists.txt". That defines what executable is being built and what it's dependencies are.
3. In the main folder, if there isn't a build directory already made, `mkdir build`.
4. `cd build`
5. `cmake ../source`
6. `make`
7. Program is now compiled