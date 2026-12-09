**Warning:** in the following wiki documentation, we assume TARZAN will be installed and used on a macOS-based machine.
The documentation also provides details on Linux installation.

**Warning:** the execution of TARZAN automatically terminates after a **forward** reachability function is called.
This assumes that no further actions are required once the result is obtained (as it happens in other state-of-the-art tools).
To avoid this behavior (e.g., for debugging purposes), it is possible to comment the `#define EARLY_EXIT` preprocessor directive contained in the `RTS.cpp` file **before** installing TARZAN.

## MacOS Installation 

Installing TARZAN is as simple as running the `install_library.sh` script, which is already available in the repository.
We assume that all the required dependencies have already been installed as detailed in the README.

If you want to manually install TARZAN, we report the content of such script for completeness:

```bash
#!/bin/bash

mkdir -p build

cd build

cmake ..

# Build only the TARZAN library target (skip executables).
cmake --build . --target TARZAN -j

# Build the complete Abseil library.
# CMakeLists.txt does not use an Abseil already installed on the system (e.g., by Homebrew):
# it downloads its own copy (FetchContent, version pinned in CMakeLists.txt) and installs it
# together with TARZAN, so that programs linking libTARZAN.a use the same Abseil version it
# was compiled with. The step above builds only the Abseil libraries TARZAN uses, but the
# install step below copies all of them, and fails if any is missing, e.g.:
#   file INSTALL cannot find ".../output/TARZAN/lib/libabsl_scoped_set_env.a"
# This happens on a fresh clone; on a machine where the full project was already built, the
# libraries already exist in output/TARZAN/lib and this step finishes immediately.
cmake --build _deps/abseil-cpp-build -j

cmake --install .

# Remember to run this shell script with sudo permissions.

# Library will be located at:
# /usr/local/include/TARZAN        - This contains the headers.
# /usr/local/lib/cmake/TARZAN      - This contains cmake files.
# /usr/local/lib/libTARZAN.a       - This is the library archive.

# You can install the library in a custom directory by specifying the installation path as follows:
# cmake --install . --prefix=/path/to/custom/install

```

As you can see from the above code, when installing TARZAN no executable files will be generated.
If you want to run the pre-built benchmarks, you must build TARZAN, as detailed in the README.
Also note that installing TARZAN may require root permissions on macOS.

When running the above code, TARZAN will be installed in your O/S default paths, which on macOS running on an Apple Silicon chip correspond to the following:

- `/usr/local/include/TARZAN`: this contains the headers.
-  `/usr/local/lib/cmake/TARZAN`: this contains cmake files.
- `/usr/local/lib/libTARZAN.a`: this is the library archive.

If you want, you can specify a custom directory for installation by replacing the last command with the following:
```bash
cmake --install . --prefix=/path/to/custom/install
```
However, in this case CMake may not automatically detect TARZAN when using `find_package(TARZAN REQUIRED)` in your CMakeLists.txt file.

## Linux Installation

Linux users can install TARZAN by performing the following commands.
Noice that these contain commands to install the required dependencies (you can skip these if dependencies are already installed).

```bash
# Dependencies
sudo apt-get update
sudo apt-get install -y build-essential clang libomp-dev cmake git ca-certificates libboost-dev libboost-filesystem-dev libboost-json-dev
                                                              
# Sources
git clone https://github.com/andreamanini98/TARZAN.git
cd TARZAN
                                                              
# Build and install into /usr/local
sudo ./install_library.sh
sudo ldconfig
```

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/0-%E2%80%90-A-Refined-Region-Abstraction">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/2-%E2%80%90-Running-pre%E2%80%90built-Benchmarks">
<strong>Next</strong> →
</a>
