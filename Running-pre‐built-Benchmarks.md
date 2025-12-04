## Build

To run pre-built benchmarks comparing the performance of TARZAN against Uppaal and TChecker, you must first build (not install) TARZAN.
To do this, simply clone the repository and execute the following commands:
```bash
mkdir build
cd build
cmake ..
make
```
Since several executables need to be created, building TARZAN may require some seconds.

Once the build has completed, you can find the executables under the `executables` directory.
The executables `backwardReachabilityTester` and `executableFile` were used for debugging and testing purposes.
They are left here for completeness, but their functioning depends on the `backwardReachabilityTester.cpp` and `executableFile.cpp` files, respectively.
For `backwardReachabilityTester.cpp`, you can manually declare the tests to be generated (before building TARZAN) by calling the functions included in the headers contained in the `testing/backwardReachability` directory, while for `executableFile.cpp` by calling the functions included in the `successorsAndPredecessorsTesting.h` header.
However, these executables need specific parameters in order to correctly run.
It is therefore suggested to use the scripts available in the `TARZAN/benchmark_scripts` directory.