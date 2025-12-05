**Warning:** in the following wiki documentation, we assume TARZAN will be installed and used on a macOS-based machine.
Documentation will be updated (if necessary) once testing on Linux is completed.

**Warning:** the execution of TARZAN automatically terminates after a **forward** reachability function is called.
This assumes that no further actions are required once the result is obtained (as it happens in other state-of-the-art tools).
To avoid this behavior (e.g., for debugging purposes), it is possible to comment the `#define EARLY_EXIT` preprocessor directive contained in the `RTS.cpp` file **before** installing TARZAN.

Installing TARZAN is as simple as running the `install_library.sh` script, which is already available in the repository.

If you want to manually install TARZAN, we report the content of such script for completeness:

```bash
#!/bin/bash

mkdir -p build

cd build

cmake ..

# Build only the TARZAN library target (skip executables).
cmake --build . --target TARZAN

cmake --install .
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

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/0-%E2%80%90-A-Refined-Region-Abstraction">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/2-%E2%80%90-Running-pre%E2%80%90built-Benchmarks">
<strong>Next</strong> →
</a>
